---
title: "内存管理：线性分配器"
categories:
  - C
tags:
  - Memory Management
excerpt: "介绍线性分配器的原理、适用场景与一个 C 语言参考实现。"
description: "线性分配器原理与实现"
last_modified_at: 2026-12-14
---

线性分配器（Linear Allocator，也称 Arena Allocator）只做两件事：分配时移动偏移量，销毁时整体释放。它适合生命周期一致、可以批量回收的内存。

# 示例 1：Web 请求处理

Web 服务器处理一个 HTTP 请求通常遵循一系列线性步骤：

```text
接收请求 (Receive)
  => 解析请求 (Parse)
    => 权限验证 (Validate)
      => 业务处理 (Process)
        => 构建响应 (Generate)
          => 发送响应 (Send)
```

这些步骤依次依赖前一步的结果，过程中产生的行缓冲区、解析出的请求头与请求体、JSON 数据以及响应缓冲区都只在本次请求内有效。请求完成后，它们可以一起销毁，不需要单独释放。

线性分配器正好匹配这种生命周期：请求开始时初始化，解析、验证和处理过程中需要的动态数据都从同一块内存顺序分配；请求结束时整体释放，既省去逐个跟踪对象，也减少了大量小块 `malloc/free`。每次分配只需移动偏移量，开销很低；代价是固定预分配可能提高峰值内存，容量需要按实际请求估算。

示例代码如下。

```c
// 伪代码：ParseRequest、ValidateRequest 等需按实际业务实现。
int OnHttpRequest(const char* request, size_t length)
{
    LinearAllocatorContext ctx = {0};
    if (LinearAllocator_Initialize(&ctx, 10 * 1024 * 1024) != 0)
        return 500;

    Request req = {0};
    Response res = {0};
    if (ParseRequest(&ctx, request, length, &req) != 0 ||
        ValidateRequest(&ctx, &req) != 0 ||
        ProcessRequest(&ctx, &req, &res) != 0)
    {
        LinearAllocator_Free(&ctx);
        return 400;
    }

    SendResponse(&res); // 假设是同步发送
    LinearAllocator_Free(&ctx);
    return 0;
}
```

`ParseRequest` 等函数内部通过 `LinearAllocator_Alloc` 从 `ctx` 分配临时数据。示例为了突出生命周期，每次请求都初始化并释放；生产环境可以让每个工作线程持有一个分配器，请求开始时 `Reset` 复用。

> 如果发送是异步的，必须等发送完成后再释放，否则队列会持有已释放的内存。

# 示例 2：游戏引擎中生成帧

游戏引擎以很高频率渲染画面（例如 30 fps、60 fps 或更高）。每一帧都要更新游戏对象状态、计算可见性、构建渲染队列，并处理光照、碰撞、粒子等效果。这些过程会产生大量只在当前帧有效的临时数据，例如可见性列表、渲染队列和粒子数据。

帧渲染完成后，这些数据就可以整体丢弃，下一帧从头开始。因此线性分配器非常适合“帧级”内存管理：每帧开始时 `Reset`，把偏移量归零，然后复用同一块内存，不需要为每个临时对象单独释放。分配操作只是偏移量加法，在每帧高频分配的场景下开销很小。

需要区分两类数据：游戏对象、组件等跨帧持久的数据应使用长生命周期分配器；只有帧内临时数据才放进帧分配器。否则下一帧 `Reset` 会把持久数据一并丢弃。

```c
// 伪代码：UpdateVisibility、BuildRenderQueue 等需按实际引擎实现。
void RenderFrame(LinearAllocatorContext* arena)
{
    if (LinearAllocator_Reset(arena) != 0)
        return;

    UpdateVisibility(arena);
    BuildRenderQueue(arena);
    SubmitRenderCommands(arena);
}

int main(void)
{
    LinearAllocatorContext arena = {0};
    if (LinearAllocator_Initialize(&arena, 64 * 1024 * 1024) != 0)
        return 1;

    while (GameEngine_IsRunning())
        RenderFrame(&arena);

    LinearAllocator_Free(&arena);
    return 0;
}
```

> 如果 GPU 异步读取这些数据，不能在下一帧直接 `Reset`，需要双缓冲或等待 fence。多线程渲染时，每个线程应使用独立的分配器。

# 参考实现

线性分配器只需要一块连续内存、总容量和当前偏移量。

```c
#include <stddef.h>
#include <stdlib.h>

typedef struct LinearAllocatorContext {
    unsigned char* head; // 内存块起始地址
    size_t length;       // 总容量（字节）
    size_t offset;       // 已使用偏移量（字节）
} LinearAllocatorContext;
```

> `ctx` 必须先零初始化，例如 `LinearAllocatorContext ctx = {0};`。`Initialize` 通过 `head != NULL` 判断是否已初始化；未初始化时读取 `head` 属于未定义行为，`Free` 也可能释放垃圾指针。需要重新初始化时，先调用 `Free`。

基于上面的结构，实现如下。

```c
// 初始化。返回 0 成功，1 参数错误，2 内存不足，3 已初始化。
int LinearAllocator_Initialize(LinearAllocatorContext* ctx, size_t length)
{
    if (ctx == NULL || length == 0)
        return 1;

    if (ctx->head != NULL)
        return 3;

    ctx->head = malloc(length);
    if (ctx->head == NULL)
        return 2;

    ctx->length = length;
    ctx->offset = 0;
    return 0;
}

// 分配 size 字节。返回 0 成功，1 参数错误，2 size 为 0，3 空间不足。
// 失败时 *target 会被置为 NULL。
int LinearAllocator_Alloc(LinearAllocatorContext* ctx, size_t size, void** target)
{
    if (target == NULL)
        return 1;

    *target = NULL;

    if (ctx == NULL || ctx->head == NULL)
        return 1;

    if (size == 0)
        return 2;

    // malloc 返回的地址已按 max_align_t 对齐，按同样大小推进 offset 即可。
    const size_t alignment = _Alignof(max_align_t);
    size_t offset = (ctx->offset + alignment - 1) & ~(alignment - 1);

    // 用减法判断剩余空间，避免加法溢出。
    if (offset > ctx->length || size > ctx->length - offset)
        return 3;

    *target = ctx->head + offset;
    ctx->offset = offset + size;
    return 0;
}

// 重置偏移量，保留底层内存以便复用。返回 0 成功，1 未初始化。
int LinearAllocator_Reset(LinearAllocatorContext* ctx)
{
    if (ctx == NULL || ctx->head == NULL)
        return 1;

    ctx->offset = 0;
    return 0;
}

// 释放底层内存。返回 0 成功，1 参数错误。
int LinearAllocator_Free(LinearAllocatorContext* ctx)
{
    if (ctx == NULL)
        return 1;

    free(ctx->head);

    ctx->head = NULL;
    ctx->length = 0;
    ctx->offset = 0;
    return 0;
}
```

> 以上代码需要 C11 的 `_Alignof` 和 `max_align_t`。`max_align_t` 的对齐值通常是 8 或 16，代码会随平台适配；SIMD 等过对齐类型需要额外的对齐参数或专用分配器。

# 注意事项

- 不能单独 `free`，也没有 `realloc`；对象的生命周期不能超过分配器。
- `Reset` 和 `Free` 会使所有指针失效；`Reset` 只归零偏移量，不会清零内存，`Alloc` 返回的也是未初始化内存。
- 分配器不是线程安全的；多线程应使用线程本地实例，或由外部加锁。
- 分配器用尽时 `Alloc` 返回 3，调用方必须处理；固定大块预分配也可能提高峰值内存。
- 网络发送队列、GPU 等异步消费者可能比分配器活得更久，必须等它们完成后再 `Reset`/`Free`。
