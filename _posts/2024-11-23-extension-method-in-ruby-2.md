---
title: "Ruby 中的扩展方法（二）：单例类"
categories:
  - Ruby
tags:
  - Syntax
excerpt: "介绍 Ruby 单例类，以及通过 class << self 定义类方法的两种写法。"
description: "Ruby 单例类与类方法"
---

在上一篇文章 [Ruby 中的扩展方法（一）](/2024/11/19/extension-method-in-ruby) 中，通过对比 Scala 扩展方法，介绍了一种在 Ruby 中给现有类添加新方法的方式，称为“打开类”。本文继续这个主题，介绍 Ruby 中的单例类（Singleton Class）。

在 Ruby 中，类是方法的集合，同时 Ruby 是一门完全面向对象语言，一个类也是一个对象。当说“打开一个类，并在其中添加方法”时，实际上是在做“给集合中添加元素”这种操作。

我们提到的打开类的语法：

```ruby
class Integer
  def is_even? = self % 2 == 0
  def is_odd?  = self % 2 != 0
end
```

就可以理解为（以下为伪代码，仅供理解，不是有效的 Ruby 代码）：

```ruby
# 伪代码，仅供理解，不是有效的 Ruby 代码
Integer['is_even?'] = { self % 2 == 0 }
# Integer.define_method(:is_even?) { self % 2 == 0 }
Integer['is_odd?']  = { self % 2 != 0 }
# Integer.define_method(:is_odd?)  { self % 2 != 0 }
```

这将为 `Integer` 类的所有实例添加 `is_even?` 和 `is_odd?` 方法。

那么如何给一个类添加类方法呢？也就是 Scala 中定义在伴生对象里的方法。

```ruby
class Greeter; end
```

以这个 `Greeter` 类为例，需要打开它的单例类（Singleton Class），然后在单例类中添加方法：

```ruby
class Greeter
  # 打开单例类
  class << self
    def hello = puts "Hello!"
  end
end

Greeter.hello # Hello!
```

前面定义的 `Greeter` 类在某种程度上可理解为自身单例类的一个实例，它类似于：

```ruby
# 不是有效的 Ruby 代码，仅供理解
# 注释掉的行是有效的 Ruby 代码

GreeterSingleton['hello'] = { puts "Hello!" }
Greeter = GreeterSingleton.new
# Greeter.singleton_class.define_method(:hello) { puts 'Hello!' }
# Greeter.define_singleton_method(:hello) { puts 'Hello!' }
```

这种 `class << self` 语法初看可能觉得奇怪，初学者可能会将其与列表的 `<<` 追加运算符混淆。当你理解了“类是方法的集合”“类是对象”这两点，就会明白 Ruby 设计者选择这个语法是非常贴切的表达。

两种写法的选用建议：

- `class << self`：适合在一个块中定义多个类方法，语法更紧凑。
- `def self.hello`：适合只定义一个类方法，更直观，读起来更像普通方法定义。

可根据具体场景选择合适语法。
