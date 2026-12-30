
## Qt 信号与槽

### 定义

Qt 信号与槽是 `QObject` 类对象之间的通信机制。

- **信号（Signal）**：在类声明中用 `signals:` 标记的函数，只有声明没有实现，由 Qt 的元对象编译器（moc）自动生成。信号必须返回 `void`，用 `emit` 关键字触发。
- **槽（Slot）**：普通的 C++ 成员函数，用 `slots:` 标记（`public slots`、`protected slots` 或 `private slots`）。槽可以被正常调用，也可以通过信号连接被自动触发。槽的参数可以比信号少，多余参数被忽略。
- **前提条件**：任何包含信号或槽的类，必须继承自 `QObject`（或其子类如 `QWidget`），并在类声明顶部添加 `Q_OBJECT` 宏。

### 作用

- **解耦**：发送者发出信号时不需要知道谁在接收；接收者的槽函数被调用时也不需要知道信号来自哪里。
- **灵活连接**：支持一对多、多对一、信号连接信号。
- **跨线程通信**：通过连接类型控制槽在哪个线程执行。
- **自动清理**：对象被销毁时，与它相关的连接会自动断开，无需手动清理。

### 用法

**两种连接语法**

| 维度        | 基于字符串（Qt4 风格） | 基于函数指针（Qt5 推荐）                   |
| --------- | ------------- | -------------------------------- |
| 类型检查时机    | 运行时           | 编译时                              |
| 隐式类型转换    | 不支持           | 支持（如 `int` → `double`）           |
| 支持 lambda | 不支持           | 支持                               |
| 重载信号/槽    | 直接写签名即可       | 需 `QOverload` 或 `static_cast` 消歧 |

```cpp
// 基于字符串
connect(slider, SIGNAL(valueChanged(int)),
        spinBox, SLOT(setValue(int)));

// 基于函数指针（推荐）
connect(slider, &QSlider::valueChanged,
        spinBox, &QDoubleSpinBox::setValue);

// 重载消歧
connect(btn, QOverload<bool>::of(&MyButton::sigClicked),
        this, &Widget::onClicked);

// Lambda 槽
connect(btn, &QPushButton::clicked, this, [this]() {
    doSomething();
});
```

**连接类型（`connect` 第五个参数）**

| 类型 | 行为 | 适用场景 |
|---|---|---|
| `Qt::AutoConnection`（默认） | 同线程用 Direct，跨线程用 Queued | 一般情况 |
| `Qt::DirectConnection` | 在发送者线程立即调用槽 | 同线程、需要同步 |
| `Qt::QueuedConnection` | 放入接收者线程事件队列，异步执行 | 跨线程通信 |
| `Qt::BlockingQueuedConnection` | 同 Queued，但阻塞发送者直到槽返回 | 跨线程同步（慎用，易死锁） |
| `Qt::UniqueConnection` | 避免重复连接（可与其他类型组合） | 防止槽被多次触发 |

**使用要点**

- 信号必须返回 `void`，用 `emit` 触发。
- 槽参数可以比信号少，因为多余的参数可以被忽略。
- 一个信号可以连接多个槽，多个信号也可以连接同一个槽；信号甚至可以连接另一个信号。
- 多个槽连接到同一信号时，按连接建立的顺序依次执行。
- 跨线程队列连接时，参数类型必须是元对象系统认识的类型，自定义类型需用 `qRegisterMetaType()` 注册。
- 对象被销毁时，与它相关的连接会自动断开。
- 性能：信号槽比直接函数调用稍慢（官方文档提到约 10 倍差距），实际应用中通常可忽略。

### 原理

信号槽依赖 **元对象系统（Meta-Object System）**：

1. `Q_OBJECT` 宏让 moc 为类生成元对象代码，其中存储了信号和槽的索引信息。
2. `connect()` 时，Qt 将信号与槽的对应关系记录在连接列表中。
3. 信号发出时，遍历连接列表，通过索引找到对应的槽并调用。
4. 跨线程 `QueuedConnection` 时，调用被封装为事件投递到接收者线程的事件队列，异步执行。