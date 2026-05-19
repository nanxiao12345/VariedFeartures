### 第一阶段：地基与核心思想（2周）

**目标**：掌握C++不同于C的核心基础，建立RAII思维。

- **关键特性**：
  - `const`的各种用法（顶层/底层const, const成员函数）
  - 引用（左值引用、const引用延长生命周期）
  - 命名空间与作用域
  - `auto`与`decltype`
  - **RAII与构造/析构**：深刻理解资源获取即初始化
  - `explicit`、`default`、`delete`关键字
- **实践**：编写一个简单的`IntArray`类，管理动态内存，实现构造/析构/拷贝构造/拷贝赋值。

------

### 第二阶段：类的进阶与多态（2周）

**目标**：掌握面向对象精髓及现代C++中的改进。

- **关键特性**：
  - 继承与虚函数（`override`/`final`）
  - 虚表与多态机制（了解即可）
  - 抽象类与纯虚函数
  - 友元、内部类
  - 移动语义与右值引用（`std::move`）
  - 三/五法则扩展为**零/五/三法则**
- **实践**：实现一个`Shape`继承体系（Shape -> Circle, Rect），利用多态计算面积；尝试为IntArray添加移动构造/移动赋值。

------

### 第三阶段：泛型编程基础（2周）

**目标**：掌握模板基础及现代C++中的改进。

- **关键特性**：
  - 函数模板与类模板
  - 模板特化与偏特化
  - 可变参数模板（C++11）
  - `typename`与`template`关键字在依赖类型中的使用
  - **概念（Concepts）**：C++20，有效约束模板参数
- **实践**：编写一个简单的`max`函数模板；实现一个通用的`Vector<T>`容器（类似std::vector）。

------

### 第四阶段：标准库的精髓（2周）

**目标**：学会用标准库代替手写轮子，熟悉现代C++风格。

- **关键特性**：
  - 容器：`vector`, `deque`, `list`, `unordered_map`, `set`
  - 迭代器与范围for循环
  - 算法：`sort`, `find`, `accumulate`, `transform` + Lambda
  - **智能指针**：`unique_ptr`, `shared_ptr`, `weak_ptr`（重中之重）
  - `std::optional`, `std::variant`, `std::any`（C++17）
  - `std::string_view`（C++17）
- **实践**：用`std::vector`和`std::sort`+Lambda对学生成绩排序；用智能指针改写IntArray。

------

### 第五阶段：现代C++进阶特性（2周）

**目标**：掌握C++11/14/17/20中改善日常编码的特性。

- **关键特性**：
  - Lambda表达式（捕获方式、泛型Lambda、模板Lambda C++20）
  - `std::function`与类型擦除
  - 结构化绑定（C++17）
  - `if constexpr`（C++17）用于编译期分支
  - 协程基础（C++20）—— 只了解概念和使用场景
  - 模块（C++20）—— 替代`#include`
- **实践**：使用Lambda+`std::find_if`过滤容器；用结构化绑定遍历map。

------

### 第六阶段：并发与实用技巧（1-2周 + 持续）

**目标**：能够编写简单的多线程代码，了解常见陷阱。

- **关键特性**：
  - `std::thread`, `std::jthread`（C++20）
  - `std::mutex`, `std::lock_guard`, `std::unique_lock`
  - `std::async`, `std::future`, `std::promise`
  - `std::atomic`
  - 内存序（粗略了解即可）
- **实践**：用两个线程交替打印奇偶数；用`std::async`计算斐波那契数列。