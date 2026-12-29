
## 一，基础

### 1.构造方法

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
