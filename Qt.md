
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

## 定时器
### 定义
Qt 提供两套定时器机制：
- **QObject 定时器**：`QObject` 内置的底层定时能力，通过 `startTimer()` 启动、`timerEvent()` 响应，返回整数定时器 ID。
- **QTimer**：建立在 QObject 定时器之上的高层封装，是一个 `QObject` 子类，用 `timeout()` 信号替代事件处理，是官方推荐的主要 API。
### 作用
- **QObject 定时器**：提供最基础的周期性定时事件，适合已有 `QObject` 子类、不想引入额外对象、或需要极致轻量的场景。
- **QTimer**：以信号槽方式实现定时，支持单次触发、父对象自动销毁、与 lambda/槽无缝集成，适合绝大多数应用层定时需求。
### 用法
**QObject 定时器**
```cpp
class MyWidget : public QWidget {
    Q_OBJECT
    int timerId;
protected:
    void timerEvent(QTimerEvent *event) override {
        if (event->timerId() == timerId) {
            // 定时逻辑
        }
    }
public:
    MyWidget() {
        timerId = startTimer(1000);  // 每秒触发一次
    }
    ~MyWidget() {
        killTimer(timerId);          // 需手动停止
    }
};
```
**QTimer**
```cpp
// 循环定时器
QTimer *timer = new QTimer(this);
connect(timer, &QTimer::timeout, this, &MyWidget::processOneThing);
timer->start(1000);  // 每秒触发一次
// 单次定时器
QTimer::singleShot(200, this, &Foo::updateCaption);
// 或
QTimer *t = new QTimer(this);
t->setSingleShot(true);
connect(t, &QTimer::timeout, this, &Foo::updateCaption);
t->start(200);
```
**使用要点**
- 使用前必须有事件循环（`QCoreApplication::exec()` / `QApplication::exec()`）。
- `QTimer` 的间隔存在有符号整数中，最大约 24 天；Qt 6.8 的 `QChronoTimer` 支持更大范围（约 292 年）和纳秒精度。
- 定时器精度取决于操作系统和硬件，大多数平台支持 1ms 分辨率，但实际精度不等于该分辨率。
- `Qt::TimerType` 控制精度：`PreciseTimer`（1ms 精度，不会提前）、`CoarseTimer`（可提前间隔的 5%）、`VeryCoarseTimer`（可提前 500ms）。所有类型在系统繁忙时都可能晚于预期。
- 超时超限时 Qt 只触发一次 `timeout()`，然后恢复原始间隔。
- `QTimer` 的线程亲和性决定哪个线程发出 `timeout()`；必须在定时器所属线程中启动和停止，不能跨线程操作。
- 设置正在运行的 `QTimer` 的间隔会改变其 `timerId()`。
- Qt 6.10 起，设置负间隔会触发运行时警告并重置为 1ms。
- 零间隔 `QTimer` 在事件队列中所有事件处理完毕后尽快超时，可用于保持 UI 响应的繁重工作，但注意不要让事件循环一直忙碌。
### 原理
**QObject 定时器**
- `startTimer()` 向底层事件系统注册定时器，返回唯一 ID。
- 定时器到期时，Qt 向所属线程的事件循环投递 `QTimerEvent`，事件循环调用该对象的 `timerEvent()`。
- 必须重写 `timerEvent()` 并通过 `event->timerId()` 区分是哪个定时器；停止需手动 `killTimer(id)`。
- 不支持单次定时，只能循环触发。
**QTimer**
- `QTimer` 内部使用 `QObject` 的定时器机制（或 `QBasicTimer`），到期时在 `timerEvent()` 中发出 `timeout()` 信号。
- 通过信号槽连接，槽函数被调用；`setSingleShot(true)` 时触发一次后自动停止。
- `QTimer` 作为 `QObject` 可设置父对象，随父对象销毁自动清理，无需手动管理 ID 和 `killTimer()`。
### QObject 定时器与 QTimer 对比
| 特性 | QObject 定时器 | QTimer |
|---|---|---|
| 使用方式 | `startTimer()` + 重写 `timerEvent()` | 创建对象，连接 `timeout()` 信号到槽 |
| 编程模型 | 基于事件（Event-based） | 基于信号槽（Signal-Slot） |
| 单次定时 | 不支持 | 支持（`setSingleShot(true)` 或 `singleShot()`） |
| 便利性 | 较低，需手动管理 ID 和事件 | 较高，符合 Qt 常规编程习惯 |
| 自动清理 | 需手动 `killTimer()` | 可设父对象，随父对象自动销毁 |
| 与 lambda 集成 | 不支持 | 支持 |
| 定位 | 底层基础支持 | 高层推荐接口 |
| 适用场景 | 已有 QObject 子类、极致轻量、嵌入式 | 绝大多数应用层定时需求 |
**补充**：`QBasicTimer` 是围绕定时器 ID 的轻量级 RAII 包装类，仍需重写 `timerEvent()`，适合想避免 `QTimer` 对象开销但又不想直接处理裸 ID 的场景。