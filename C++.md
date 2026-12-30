

## 1.构造方法

| 函数 | 签名 | 触发写法 | 本质动作 |
|---|---|---|---|
| 默认构造 | `A()` | `A a;` | 从无到有，无参初始化 |
| 转换构造 | `A(int)` | `A a(5);` / `A a{5};` | 从无到有，用参数初始化 |
| 拷贝构造 | `A(const A&)` | `A b(a);` / `A b = a;` / 按值传参 / 返回 | 从无到有，复制已有对象 |
| 移动构造 | `A(A&&)` | `A b(std::move(a));` / 临时对象 / 返回 | 从无到有，窃取即将销毁对象的资源 |
| 拷贝赋值 | `operator=(const A&)` | `b = a;`（b 已存在） | 替换已有对象内容（先释放旧资源） |
| 移动赋值 | `operator=(A&&)` | `b = std::move(a);` | 替换已有对象内容（窃取 + 源置空） |

#### 1. 默认构造 `A() = default;`
- 用 `= default` 生成平凡版本；`{}` 空函数体会阻止类型保持 trivial。
- 一旦声明了其他构造函数（如 `A(int)`），编译器**不再**自动生成默认构造，需显式 `= default`。
#### 2. 转换构造 `A(int x) : x_(x) {}`
- **必须用成员初始化列表**：直接构造成员，避免"默认构造 + 赋值"的额外开销；`const` 成员、引用成员**只能**用列表初始化。
- 初始化顺序按**成员声明顺序**，与列表书写顺序无关；列表顺序错会引发未初始化读取。
- 单参构造建议加 `explicit`，禁止隐式转换（`f(5)` → `f(A(5))`）。
#### 3. 拷贝构造 `A(const A& o)`
- 参数必须是 `const` 引用（非 const 引用无法绑定 const 对象与临时对象）。
- 默认行为是**浅拷贝**（指针成员只复制指针值）；持有资源时须**深拷贝**，否则双重 `delete`。
- `A b = a;` 调用的是拷贝构造，不是赋值。
#### 4. 移动构造 `A(A&& o) noexcept`
- 参数是右值引用；**窃取资源后必须把源对象置空**（指针置 `nullptr`），否则源析构时重复释放。
- 源对象移动后处于**有效但未指定状态**：可析构、可赋值，不应读取其值。
- `noexcept` 关键：`vector` 扩容时，若移动构造 `noexcept` 则用移动，否则为保强异常安全**退化为拷贝**。
- 对纯 `int` 成员，移动与拷贝行为等价；收益只体现在持有堆资源/句柄时（O(1) vs O(n)）。
#### 5. 拷贝赋值 `operator=(const A& o)`
- 标准四步：**自赋值检查**（`if (this == &o)`）→ 释放旧资源 → 拷贝新资源 → `return *this`。
- 返回 `A&` 支持链式赋值；返回 `A` 值会多一次拷贝。
- **copy-and-swap**（按值传参 + `swap`）提供强异常保证。
- 漏自赋值保护：`a = a` 时先释放自身再读自身 → UB。
#### 6. 移动赋值 `operator=(A&& o) noexcept`
- 先释放自身旧资源，再窃取源资源，最后源置空。
- 同样需要自赋值检查（`a = std::move(a)`）与 `noexcept`。
## 二，应用与指针

| 特性 | 引用 `T&` | 指针 `T*` |
|---|---|---|
| 本质 | 对象的**别名** | 存放对象**地址**的独立对象 |
| 是否可为空 | 否（语义上必须绑定对象） | 是（`nullptr`） |
| 是否必须初始化 | 是 | 否 |
| 能否重新绑定 | 否（一旦绑定终身不变） | 是（可随时改指向） |
| 有无独立地址/大小 | 无独立值，`sizeof(T&)` = `sizeof(T)` | 有独立值，`sizeof(T*)` = 指针大小 |
| 多级 | 无（没有引用的引用） | 有（`T**`） |
| 算术运算 | 无 | 有（`p++`、`p + n`） |
| 数组退化 | 无（引用的数组非法） | 有（数组传参退化为指针） |
| 指向引用的指针 | 非法 | — |
| 引用的引用 | 折叠（`T& &` → `T&`） | — |
| 能否指向成员/函数 | 可以（成员引用、函数引用） | 可以（成员指针、函数指针） |
| 是否拥有资源 | 否（都是非拥有） | 否（裸指针非拥有） |
## 三，delete关键字

- `delete p;` → 运行时释放 new 的内存
- `f() = delete;` → 编译期禁止调用该函数（C++11）

```c++
FileGuard(const FileGuard&) = delete;             // 禁止拷贝（避免双重释放）
FileGuard& operator=(const FileGuard&) = delete;  

int* p = new int(42);
delete p;          // 释放 new 分配的内存
delete[] arr;      // 释放 new[] 分配的数组
```

## 四，智能指针

### 定义

用 RAII 封装裸指针的类模板，析构时自动释放所管理资源，避免手动 `delete` 导致的泄漏、重复释放、悬垂。

```cpp
#include <memory>
std::unique_ptr<T>   // 独占所有权
std::shared_ptr<T>   // 共享所有权（引用计数）
std::weak_ptr<T>     // 观察者，不拥有
```

### 作用

- 自动释放资源（构造接管、析构释放）
- 明确所有权语义：独占 / 共享 / 观察
- 异常安全：栈展开时析构必执行，不泄漏

### 用法

#### `unique_ptr`：独占

```cpp
auto u = std::make_unique<A>(arg);   // 创建，唯一拥有
u->method();                          // 像指针用
auto u2 = std::move(u);               // 转移，u 变空（不可拷贝）
u2.reset();                           // 释放并置空
A* raw = u2.get();                    // 取裸指针（非拥有，勿 delete）
```

#### `shared_ptr`：共享

```cpp
auto s = std::make_shared<A>(arg);   // 创建，计数 = 1
auto s2 = s;                          // 拷贝，计数 +1
s.use_count();                        // 查看计数
// 最后一个销毁时对象释放
```

#### `weak_ptr`：观察

```cpp
std::weak_ptr<A> w = s;               // 观察，不增加强计数
if (auto sp = w.lock()) {             // 升级并判活
    sp->method();
} else {
    // 对象已销毁
}
w.expired();                          // 是否已销毁
```

#### 传参选择

| 方式 | 语义 |
|---|---|
| `unique_ptr<T>` 按值 | 转移所有权 |
| `const unique_ptr<T>&` | 只读借用 |
| `shared_ptr<T>` 按值 | 共享，计数 +1 |
| `const shared_ptr<T>&` | 只读借用，不改计数 |
| `T*` / `T&` | 非拥有观察 |

### 控制对象：实例

#### 被控制的对象

```cpp
#include <memory>
#include <iostream>

class Buffer {
public:
    explicit Buffer(size_t n) : n_(n), data_(new int[n]()) {
        std::cout << "Buffer(" << n_ << ") 构造\n";
    }
    ~Buffer() {
        std::cout << "Buffer(" << n_ << ") 析构，释放内存\n";
        delete[] data_;
    }
    void set(size_t i, int v) { data_[i] = v; }
    int get(size_t i) const { return data_[i]; }
    size_t size() const { return n_; }

private:
    size_t n_;
    int* data_;
};
```

- 对象自己管理堆内存，析构里 `delete[]`。
- 智能指针控制的是"什么时候调用析构"，不是对象行为。

#### `unique_ptr`：独占控制

```cpp
void demo_unique() {
    auto u = std::make_unique<Buffer>(4);   // 构造，u 唯一拥有
    u->set(0, 42);

    auto u2 = std::move(u);                 // 转移所有权，u 变空
    // u2 离开作用域 → Buffer 析构
}
```

**控制点**：转移后原指针为空；唯一拥有者析构即释放。

#### `shared_ptr`：共享控制

```cpp
void demo_shared() {
    auto s1 = std::make_shared<Buffer>(4);  // 计数 = 1
    {
        auto s2 = s1;                       // 计数 = 2
        s2->set(1, 7);
    }                                       // s2 析构，计数回到 1，对象不析构
    // s1 析构 → 计数归零 → Buffer 析构
}
```

**控制点**：拷贝只增计数；最后一个销毁才析构。

#### `weak_ptr`：观察控制

```cpp
void demo_weak() {
    std::weak_ptr<Buffer> w;
    {
        auto s = std::make_shared<Buffer>(4);  // 计数 = 1
        w = s;                                  // 观察，不增加强计数
        if (auto sp = w.lock()) {               // 升级成功
            sp->set(2, 99);
        }
    }                                           // s 析构 → Buffer 析构

    w.expired();                                // true
    w.lock();                                   // 返回空 shared_ptr
}
```

**控制点**：不延长对象寿命；`lock()` 判活，返回空即已销毁。

#### `weak_ptr` 打破循环引用

```cpp
struct Parent;
struct Child {
    std::weak_ptr<Parent> parent;   // ✅ 弱引用，不增加计数
    ~Child() { std::cout << "Child 析构\n"; }
};
struct Parent {
    std::shared_ptr<Child> child;
    ~Parent() { std::cout << "Parent 析构\n"; }
};

void demo_cycle() {
    auto p = std::make_shared<Parent>();
    auto c = std::make_shared<Child>();
    p->child = c;
    c->parent = p;
}   // p 销毁 → Parent 析构 → Child 析构
```

若 `Child::parent` 也用 `shared_ptr`，两者计数永不归零 → 泄漏。

#### 函数边界的控制

```cpp
void takeOwnership(std::unique_ptr<Buffer> p) { p->set(0, 1); }  // 交出所有权
void borrow(const std::unique_ptr<Buffer>& p) { /* 只读 */ }      // 借用
void shareIt(std::shared_ptr<Buffer> s) { /* 计数至少 2 */ }       // 共享
```

### 要点

1. 默认 `unique_ptr`，需共享才 `shared_ptr`。
2. 用 `make_unique` / `make_shared`，不用裸 `new`。
3. 不要用同一裸指针构造多个 `shared_ptr`（多个控制块 → 双重释放）。
4. 循环引用用 `weak_ptr` 打断。
5. `weak_ptr::lock()` 后必须判空。
6. `get()` 返回裸指针不拥有对象，智能指针销毁后即悬垂。
7. `release()` 放弃控制，返回的裸指针须自己管理。
8. `unique_ptr` 转移后原指针为空，再用即空指针解引用。
9. `shared_ptr` 按值传参有计数开销，只读用 `const&`。

## 五，虚函数与虚析构

### 定义

**虚函数**：用 `virtual` 声明的成员函数，允许派生类重写（override），调用时按对象实际类型动态分派（运行时多态）。

```cpp
class Base {
public:
    virtual void speak() { std::cout << "Base\n"; }
};
class Derived : public Base {
public:
    void speak() override { std::cout << "Derived\n"; }   // 重写
};

Base* p = new Derived();
p->speak();   // 输出 "Derived"，按实际类型分派
```

**虚析构**：基类析构函数声明为 `virtual`，使通过基类指针 `delete` 派生对象时，能正确调用派生类析构再调用基类析构。

```cpp
class Base {
public:
    virtual ~Base() { std::cout << "~Base\n"; }
};
class Derived : public Base {
public:
    ~Derived() override { std::cout << "~Derived\n"; }
};

Base* p = new Derived();
delete p;   // 输出 "~Derived" 再 "~Base"，正确
```

### 作用

**虚函数**：
- 实现运行时多态：基类指针/引用调用派生类重写版本。
- 非虚函数静态绑定（按指针静态类型）；虚函数动态绑定（按对象实际类型）。

**虚析构**：
- 保证通过基类指针 `delete` 派生对象时，派生类析构被调用，资源不泄漏。
- 非虚析构：`delete p` 只调用 `Base::~Base`，`Derived::~Derived` 不执行 → 派生资源泄漏，UB。

### 用法

#### 虚函数

```cpp
class Base {
public:
    virtual void f() { ... }            // 声明虚函数
    virtual void g() = 0;               // 纯虚函数，抽象类（不能实例化）
};

class Derived : public Base {
public:
    void f() override { ... }           // 重写，推荐总写 override
    void g() override { ... }
};

class Final : public Derived {
public:
    void f() final { ... }              // 禁止进一步重写
};
```

| 写法 | 含义 |
|---|---|
| `virtual void f();` | 虚函数，派生可重写 |
| `void f() override;` | 显式重写，编译器检查签名 |
| `virtual void g() = 0;` | 纯虚函数，抽象类 |
| `void f() final;` | 禁止重写 |
| `class X final { };` | 禁止被继承 |

#### 虚析构

```cpp
class Base {
public:
    virtual ~Base() = default;          // 多态基类：析构必须虚
};

class Derived : public Base {
public:
    ~Derived() override { /* 释放派生资源 */ }
};
```

**何时必须虚析构**：
- 类可能被当作基类，且可能通过基类指针 `delete` 派生对象 → 析构必须 `virtual`。
- 多态基类（有虚函数）→ 析构几乎总要虚。
- 不打算被继承（加 `final`）→ 析构不必虚。
- 非多态类不要无脑加虚析构（引入 vptr 开销）。

### 原理

#### 虚函数：虚表（vtable）与虚表指针（vptr）

- 含虚函数的类，每个对象有一个 **vptr**，指向该类的 **vtable**。
- vtable 存放虚函数地址；派生类重写后，派生类 vtable 对应槽位指向派生版本。
- 调用 `p->speak()` 时通过 vptr 查表，找到实际类型的函数 → 动态分派。
- 代价：每个对象多一个指针（vptr），虚调用多一次间接寻址；每个类一张 vtable。

```cpp
// 概念示意（非真实内存布局）
// Base 对象:    [vptr] → Base vtable:    [ &Base::speak ]
// Derived 对象: [vptr] → Derived vtable: [ &Derived::speak ]
```

#### 虚析构：动态分派析构

- 析构声明为 `virtual` 后，`delete p` 通过 vptr 查表调用**实际类型**的析构函数。
- 派生类析构执行完自动调用基类析构（逆序）。
- 非虚析构：`delete p` 按静态类型 `Base` 直接调用 `Base::~Base`，派生析构不执行。

### 关键规则

| 规则 | 说明 |
|---|---|
| 默认参数静态绑定 | 虚函数默认参数按静态类型取，与动态分派不一致，易踩坑 |
| 构造函数不能虚 | 构造时对象类型尚未确定 |
| 静态函数不能虚 | 没有 `this`，不属于对象 |
| 析构可以是虚 | 多态基类必须虚 |
| 派生未重写 | 沿用基类版本 |
| 抽象类 | 含纯虚函数，不能实例化；析构仍要虚 |

```cpp
class Base {
public:
    virtual void f(int x = 1) { ... }
};
class Derived : public Base {
public:
    void f(int x = 2) override { ... }
};
Base* p = new Derived();
p->f();   // ⚠️ 调用 Derived::f，但默认参数用 Base 的 1（静态绑定）
```

### 易错点

1. 基类指针 `delete` 派生对象，基类析构非虚 → 派生析构不执行，UB/泄漏。
2. 虚函数默认参数静态绑定，与动态分派不一致。
3. 构造函数不能虚；静态函数不能虚。
4. 重写忘写 `override` → 签名不匹配时悄悄变成新函数，加 `override` 可捕获。
5. 非多态类别乱加虚析构（多 vptr 开销）。
6. 析构默认 `noexcept`，不要在析构里抛异常。
7. 抽象基类析构仍要虚，否则同样泄漏。
8. 多态基类：虚函数 + 虚析构，缺一不可。

## 六，异常与错误码返回

### 定义

**异常**：`throw` 抛出的对象，沿调用栈自动传播，直到被 `catch` 捕获；无法忽略，未捕获则 `std::terminate`。

```cpp
void f() { throw std::runtime_error("bad"); }

try { f(); }
catch (const std::runtime_error& e) { std::cerr << e.what(); }
```

**错误码**：函数通过返回值（或 out 参数）报告错误状态，调用方必须显式检查。

```cpp
int open_file(const char* path);   // 返回 0 成功，非 0 错误
int err = open_file("a.txt");
if (err != 0) { /* 处理 */ }
```

**`std::expected<T, E>`（C++23）**：返回值类型，要么是成功值 `T`，要么是错误值 `E`。

```cpp
std::expected<int, ParseError> parse(std::string_view s);
auto r = parse(input);
if (!r) return r.error();
int v = *r;
```

### 作用

**异常**：
- 错误无法被忽略，自动沿调用栈传播。
- 分离正常逻辑与错误处理，代码清晰。
- 与 RAII 配合：栈展开自动析构局部对象，资源不泄漏。

**错误码**：
- 无异常开销，适合高频错误路径。
- 可在禁用异常的环境（嵌入式、内核、部分游戏）使用。
- 错误处理显式，控制流清晰，适合可预期、需局部处理的错误。

**`std::expected`**：
- 返回值携带错误信息，语义清晰。
- 配合 `[[nodiscard]]` 强制检查，解决错误码易忽略。
- 支持 monadic 链式操作，错误传播不必层层 `if`。

### 用法

#### 异常

```cpp
#include <stdexcept>

void f() { throw std::runtime_error("bad"); }

try {
    f();
} catch (const std::runtime_error& e) {  // 按 const 引用捕获
    std::cerr << e.what();
} catch (...) {                           // 兜底
}
```

- 自定义异常继承 `std::exception`，重写 `what()`。
- 按 `const` 引用捕获，避免拷贝和切片。
- 析构函数不能抛异常（栈展开期间再抛 → `std::terminate`）。
- C++11 起析构默认 `noexcept`。

#### 错误码

```cpp
// C 风格
int open_file(const char* path) {
    if (!path) return -1;
    return 0;
}

// C++17 std::error_code
#include <system_error>
std::error_code ec;
auto n = std::filesystem::file_size(path, ec);
if (ec) { /* 处理 ec.message() */ }

// std::expected
std::expected<int, ParseError> parse(std::string_view s);
auto r = parse(input);
if (!r) return r.error();
int v = *r;
```

- `[[nodiscard]]` 强制检查返回值。
- `errno` 是线程局部但易被后续调用覆盖。
- 透传需每层 `if (err) return err;`。

#### 选择建议

| 场景 | 推荐 |
|---|---|
| 罕见、无法本地处理的错误（内存不足、文件不存在） | 异常 |
| 高频、可预期、需局部处理的错误（网络超时、解析失败） | 错误码 / `expected` |
| 禁用异常的环境 | 错误码 / `expected` |
| 跨层传播、不想层层透传 | 异常 |
| 需要携带丰富错误信息 | 异常对象 / `expected<T, E>` |
| 性能敏感的热路径 | 错误码 / `expected` |
| 与 C API 交互 | 错误码 |

**混合策略**：内部用异常，边界层（C 接口、公共 API）转换为错误码；热点路径用 `expected` + `[[nodiscard]]`。

### 原理

#### 异常：栈展开（stack unwinding）

- `throw` 后，运行时沿调用栈向上查找匹配的 `catch`。
- 查找过程中，**已构造的局部对象按逆序析构**（RAII 保证资源释放）。
- 找到 `catch` 后执行处理；找不到则调用 `std::terminate`。
- 正常路径零成本（零成本异常模型）：无异常时不查表；抛出路径有栈展开开销。
- 析构函数不能抛：栈展开期间再抛 → 两个异常同时存在 → `std::terminate`。

#### 异常安全三保证

1. **基本保证**：不泄漏资源，对象处于有效但未指定状态。
2. **强保证**：操作失败时状态完全回滚，如同从未调用（copy-and-swap）。
3. **不抛保证**：操作绝不抛异常（`noexcept`）。

#### 错误码：返回值 + 显式检查

- 无运行时机制，完全靠调用方检查。
- 透传成本：每层都要判断并返回，错误信息可能丢失。
- `std::error_code` = 错误码值 + 错误类别（`error_category`），可扩展自定义类别。
- `std::expected<T, E>` 是 `variant<T, E>` 的语义化封装：要么 `T` 要么 `E`，支持 `and_then`/`map` 链式传播。

### 要点

1. 异常无法忽略，错误码易忽略（用 `[[nodiscard]]` 缓解）。
2. 异常与 RAII 天然配合；错误码需手动清理路径。
3. 析构不能抛异常。
4. 按 `const` 引用捕获异常，避免切片。
5. 异常在禁用异常环境不可用。
6. 错误码透传繁琐，`expected` 折中。
7. `std::expected` 需 C++23（或 `tl::expected`）。
8. 内部异常 + 边界错误码是常见混合策略。

## Lambda 表达式

### 定义

Lambda 表达式是 C++11 引入的匿名函数对象语法，可以在使用处就地定义函数，常用于回调、谓词、排序比较器、Qt 槽函数等场景。

基本语法：

```cpp
[捕获列表](参数列表) -> 返回类型 { 函数体 }
```

- **捕获列表**：决定 lambda 能访问哪些外部变量以及如何访问。
- **参数列表**：与普通函数参数相同，可省略（无参数时）。
- **返回类型**：可省略，编译器自动推导；有多个 return 且类型不一致时需显式指定。
- **函数体**：lambda 的执行逻辑。

### 作用

- 就地定义短小函数，避免为一次性逻辑单独写命名函数或函数对象。
- 作为算法谓词（`std::sort`、`std::find_if`、`std::for_each`）。
- 作为 Qt 信号槽的槽函数（Qt5 函数指针语法支持）。
- 捕获上下文状态，简化回调逻辑。

### 用法

**捕获方式**

| 捕获        | 含义                             |
| --------- | ------------------------------ |
| `[]`      | 不捕获任何外部变量                      |
| `[x]`     | 按值捕获 `x`（拷贝一份，lambda 内修改不影响外部） |
| `[&x]`    | 按引用捕获 `x`（lambda 内修改影响外部）      |
| `[=]`     | 按值捕获所有用到的外部变量                  |
| `[&]`     | 按引用捕获所有用到的外部变量                 |
| `[this]`  | 捕获当前对象的指针，可访问成员                |
| `[*this]` | C++17，按值捕获当前对象副本               |
| `[=, &x]` | 默认按值，`x` 例外按引用                 |
| `[&, x]`  | 默认按引用，`x` 例外按值                 |

**mutable**

默认情况下，按值捕获的变量在 lambda 内是 `const` 的，不能修改。加 `mutable` 后允许修改副本（不影响外部原变量）：

```cpp
int x = 1;
auto f = [x]() mutable { x += 10; return x; };
f();   // 返回 11
// 外部 x 仍为 1
```

**返回类型推导**

```cpp
auto add = [](int a, int b) { return a + b; };          // 推导为 int
auto div = [](double a, double b) -> double { return a / b; }; // 显式指定
```

**典型场景**

```cpp
// 算法谓词
std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });

// 捕获外部变量
int threshold = 10;
auto it = std::find_if(v.begin(), v.end(),
                       [threshold](int x) { return x > threshold; });

// Qt 信号槽
connect(btn, &QPushButton::clicked, this, [this]() {
    doSomething();
});

// 立即调用
int result = [](int x) { return x * x; }(5);
```

**使用要点与易错点**

- 按引用捕获时，lambda 的生命周期不能超过被捕获变量的生命周期，否则悬垂引用。
- `[&]` 和 `[=]` 隐式捕获容易失控，优先显式列出要捕获的变量。
- 捕获 `this` 时，若对象已销毁而 lambda 仍被调用，会 UB；Qt 中可用 `QPointer` 或上下文对象保护。
- 按值捕获的变量在 lambda 创建时拷贝，之后外部修改不影响 lambda 内的副本。
- 捕获列表中的变量必须是 lambda 所在作用域可见的局部变量或 `this`。
- lambda 本质是编译器生成的匿名函数对象（闭包类型），每个 lambda 表达式有唯一类型。
- 无捕获的 lambda 可以转换为函数指针。
- C++14 起支持泛型 lambda：`[](auto x) { return x + 1; }`。
- C++20 起支持模板参数列表和 `[=]` 捕获 `this` 的弃用警告（推荐显式 `[this]` 或 `[*this]`）。

### 原理

编译器为每个 lambda 表达式生成一个唯一的匿名类（闭包类型）：

- 捕获的变量成为该类的成员变量（按值捕获是副本，按引用捕获是引用成员）。
- `operator()` 被重载为函数调用运算符，函数体即其实现。
- 默认 `operator()` 是 `const` 的；加 `mutable` 后变为非 `const`。
- 无捕获的 lambda 的闭包类型可隐式转换为函数指针。
- lambda 对象的大小取决于按值捕获的变量总大小；按引用捕获只存引用（通常是指针大小）。