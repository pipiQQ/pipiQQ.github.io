---
layout:     post
title:      "Performance hints 性能提醒"
subtitle:   "Performance"
date:       2026-02-24 20:40:00
author:     "[Jeff Dean](https://abseil.io/fast/hints.html)"
catalog: false
published: true
header-style: text
tags:
  - Performance hints
---

# 性能提示

[杰夫·迪恩](https://research.google/people/jeff/)， [桑杰·格马瓦特](https://research.google/people/sanjayghemawat/)

原始版本：2023年7月27日，最后更新：2025年12月16日

展开所有详情 收起所有详情

多年来，我们（Jeff 和 Sanjay）对各种代码的性能调优进行了大量的研究。自 Google 创立之初，提升软件性能就至关重要，因为它能让我们为更多用户提供更多服务。我们撰写本文档旨在总结我们在进行此类工作时使用的一些通用原则和具体技巧，并尝试选取一些示例源代码变更（变更列表，简称 CL）来展示各种方法和技巧。以下大多数具体建议都参考了 C++ 类型和变更列表，但其中的通用原则也适用于其他语言。本文档侧重于单个二进制文件的通用性能调优，不涉及分布式系统或机器学习 (ML) 硬件性能调优（这些领域本身就非常庞大）。我们希望本文能对其他人有所帮助。

*文档中的许多示例都包含演示相关技术的代码片段（点击小三角形！）。* *请注意，其中一些代码片段提到了各种 Google 内部代码库抽象概念。尽管如此，如果我们认为示例足够完整，即使不熟悉这些抽象概念细节的读者也能理解，我们仍然保留了这些抽象概念。*

## 思考绩效的重要性

克努特经常被断章取义地引用，说*过早优化是万恶之源*。他的 [完整引述](https://dl.acm.org/doi/pdf/10.1145/356635.356640)是：*“我们应该忽略小的效率提升，大约97%的时间都可以忽略：过早优化是万恶之源。然而，我们不应该错过那关键的3%的机会。”*本文正​​是探讨这关键的3%，以下是克努特另一句更有力的引述：

> 从示例 2 到示例 2a，速度提升只有大约 12%，很多人会认为这微不足道。如今许多软件工程师奉行的普遍观点是，在小细节上忽略效率提升；但我认为这仅仅是对那些因小失大、无法调试或维护其“优化”程序的程序员的过度反应。在成熟的工程领域，12% 的提升很容易实现，绝不会被认为是微不足道的；我认为软件工程也应该秉持同样的观点。当然，如果是一次性项目，我不会费心去做这样的优化，但如果涉及到编写高质量的程序，我不想局限于那些会限制我提升效率的工具。

很多人会说“让我们尽可能用简单的方式编写代码，性能问题以后再分析”。然而，这种方法通常是错误的：

1. 如果在开发大型系统时完全忽略性能问题，最终会得到一个性能分布平淡的系统，没有明显的性能热点，因为性能损失遍布各个角落。这样一来，就很难找到提升性能的切入点。
2. 如果你正在开发一个供其他人使用的库，那么遇到性能问题的人很可能是那些无法轻易进行性能改进的人（他们必须了解其他人/团队编写的代码细节，并且必须与他们协商性能优化的重要性）。
3. 当系统处于高强度使用状态时，对其进行重大更改会更加困难。
4. 此外，也很难判断是否存在可以轻松解决的性能问题，因此我们最终可能会采取一些代价高昂的解决方案，例如过度复制或严重过度配置服务来处理负载问题。

相反，我们建议在编写代码时，如果不会对代码的可读性/复杂性产生显著影响，则尽量选择速度更快的替代方案。

## 估算

如果你能培养出对代码性能重要性的直觉，就能做出更明智的决策（例如，为了提升性能，增加多少复杂性是值得的）。以下是一些在编写代码时评估性能的技巧：

- 这是测试代码吗？如果是，你主要需要关注算法和数据结构的渐近复杂度。（顺便一提：开发周期很重要，所以要避免编写运行时间过长的测试。）
- 这段代码是特定于某个应用程序的吗？如果是，请尝试确定这段代码的性能影响有多大。这通常并不难：只需弄清楚这段代码是初始化/设置代码，还是最终会进入热点路径（例如，处理服务中的每个请求）的代码就足够了。
- 这是会被许多应用程序使用的库代码吗？如果是，就很难判断它对资源的敏感程度。因此，遵循本文档中介绍的一些简单技巧就显得尤为重要。例如，如果您需要存储一个通常元素数量较少的向量，请使用 `absl::InlinedVector` 而不是 `std::vector`。这些技巧并不难掌握，也不会增加系统的非局部复杂度。而且，如果您编写的代码最终确实会占用大量资源，那么从一开始就能获得更高的性能。此外，在查看性能分析时，也更容易找到下一个需要关注的重点。

在选择性能特征可能不同的方案时，您可以借助 [粗略的估算](https://en.wikipedia.org/wiki/Back-of-the-envelope_calculation)进行更深入的分析。这类估算可以快速粗略地估计不同方案的性能，并可用于排除某些方案而无需实际实施。

以下是这种估算方法的运作方式：

1. 估算需要进行的各种底层操作的数量，例如磁盘寻道次数、网络往返次数、传输字节数等。
2. 将每种昂贵操作与其粗略成本相乘，然后将结果加在一起。
3. 以上内容列出了系统在资源使用方面的*成本。如果您关注的是延迟，并且系统存在并发性，则部分成本可能会重叠，您可能需要进行更复杂的分析来估算延迟。*

下表是 [2007 年斯坦福大学演讲](https://static.googleusercontent.com/media/research.google.com/en//people/jeff/stanford-295-talk.pdf)中表格的更新版本 （2007 年演讲的视频已不存在，但有一个 [2011 年斯坦福大学相关演讲的视频，涵盖了一些相同的内容](https://www.youtube.com/watch?v=modXC5IWTJI)），它可能很有用，因为它列出了需要考虑的操作类型及其大致成本：

```
L1 cache reference                             0.5 nsL2 cache reference                             3 ns
Branch mispredict                              5 ns
Mutex lock/unlock (uncontended)               15 ns
Main memory reference                         50 ns
Compress 1K bytes with Snappy              1,000 ns
Read 4KB from SSD                         20,000 ns
Round trip within same datacenter         50,000 ns
Read 1MB sequentially from memory         64,000 ns
Read 1MB over 100 Gbps network           100,000 ns
Read 1MB from SSD                      1,000,000 ns
Disk seek                              5,000,000 ns
Read 1MB sequentially from disk       10,000,000 ns
Send packet CA->Netherlands->CA      150,000,000 ns
```

上表列出了一些基本底层操作的粗略成本。您可能还会发现，跟踪与系统相关的更高级操作的预估成本也很有用。例如，您可能想知道从 SQL 数据库读取一个点的粗略成本、与云服务交互的延迟，或者渲染一个简单的 HTML 页面所需的时间。如果您不知道不同操作的相关成本，就无法进行准确的估算！

### 例如：对十亿个 4 字节数字进行快速排序所需的时间

粗略估计，一个好的快速排序算法需要对大小为 N 的数组进行 log(N) 次遍历。每次遍历时，数组内容都会从内存流式传输到处理器缓存，并且分区代码会将每个元素与一个基准元素进行比较一次。让我们来计算一下主要开销：

1. 内存带宽：该阵列占用 4 GB 内存（每个数字 4 字节，共 10 亿个数字）。假设每个核心的内存带宽约为 16 GB/s。这意味着每次遍历大约需要 0.25 秒。N 约为 2^30，因此我们需要进行约 30 次遍历，所以总的内存传输成本约为 7.5 秒。
2. 分支预测错误：我们将进行总共 N*log(N) 次比较，即约 300 亿次比较。假设其中一半（即 150 亿次）预测错误。每次预测错误耗时 5 纳秒，则预测错误的成本为 75 秒。在此分析中，我们假设正确预测的分支不消耗任何资源。
3. 将前面的数字加起来，我们估计大约需要 82.5 秒。

如有必要，我们可以进一步完善分析，将处理器缓存考虑在内。虽然根据上述分析，分支预测错误是主要开销，因此这种完善可能并非必要，但我们仍将其作为另一个示例列出。假设我们有一个 32MB 的 L3 缓存，并且从 L3 缓存向处理器传输数据的成本可以忽略不计。L3 缓存可以存储 2^23 个数字，因此最后 22 次遍历可以操作 L3 缓存中的数据（倒数第 23 次遍历将数据加载到 L3 缓存中，其余遍历操作这些数据）。这样，内存传输成本就从 7.5 秒（30 次内存传输）降低到 2.5 秒（10 次 4GB 内存传输，速率为 16GB/s）。

### 例如：生成一个包含 30 张图片缩略图的网页所需时间

让我们比较两种可能的设计方案，其中原始图像存储在磁盘上，每张图像的大小约为 1MB。

1. 按顺序读取 30 张图像的内容，并为每张图像生成缩略图。每次读取需要一次寻道和一次传输，寻道耗时 5 毫秒，传输耗时 10 毫秒，30 张图像乘以每张图像 15 毫秒，即 450 毫秒。
2. 假设图像均匀分布在 K 个磁盘上，并行读取时，之前的资源使用量估算仍然有效，但延迟将降低约 K 倍（忽略方差，例如，有时运气不好，某个磁盘上的图像数量可能超过读取总数的 1/K）。因此，如果运行在拥有数百个磁盘的分布式文件系统上，预期延迟将降至约 15 毫秒。
3. 我们考虑这样一种情况：所有图像都位于单个 SSD 上。这将使顺序读取性能变为每张图像 20µs + 1ms，总共约 30ms。

## 测量

上一节提供了一些关于如何在编写代码时考虑性能的技巧，而无需过多担心如何衡量你的选择对性能的影响。然而，在你真正开始改进代码，或者需要在性能、简洁性等各种因素之间进行权衡之前，你需要衡量或评估潜在的性能提升。能够有效地衡量性能是你在进行性能相关工作时最重要的工具。

顺便一提，值得一提的是，分析你不熟悉的代码也是了解代码库结构和运行方式的好方法。检查程序动态调用图中复杂例程的源代码，可以让你大致了解代码运行时“发生了什么”，从而增强你对略微不熟悉的代码进行性能优化修改的信心。

### 个人资料工具和技巧

有很多实用的性能分析工具可供选择。pprof 是一个不错的入门工具， [因为](https://github.com/google/pprof/blob/main/doc/README.md)它能提供良好的高层次性能信息，而且易于在本地和生产环境中使用。 如果需要更详细的性能分析，可以试试[perf 。](https://perf.wiki.kernel.org/index.php/Main_Page)

一些用户画像方面的建议：

- 构建生产二进制文件时，请使用适当的调试信息和优化标志。
  
- 如果可以，请编写一个涵盖您正在改进的代码的[微基准测试。微基准测试可以缩短性能改进的周转时间，帮助验证性能改进的效果，并有助于防止未来出现性能退化。然而，微基准测试也可能存在](https://abseil.io/fast/75)[一些缺陷](https://abseil.io/fast/39)，导致其无法代表完整的系统性能。以下是一些用于编写微基准测试的实用库： [C++](https://github.com/google/benchmark/blob/main/README.md) [、Go、](https://pkg.go.dev/testing#hdr-Benchmarks) [Java](https://github.com/openjdk/jmh)。
  
- 使用基准测试库来[输出性能计数器读数，](https://abseil.io/fast/53)这样既可以提高精度，又能更深入地了解程序行为。
  
- 锁争用通常会人为地降低 CPU 使用率。一些互斥锁实现提供了对锁争用性能分析的支持。
  
- 使用[机器学习性能分析器](https://www.tensorflow.org/tensorboard/tensorboard_profiling_keras#debug_performance_bottlenecks)进行机器学习性能分析。
  

### 当个人资料扁平时该怎么办

你经常会遇到CPU性能曲线平稳的情况（没有明显的性能瓶颈）。这种情况通常发生在所有容易排查的问题都已排除之后。如果你遇到这种情况，可以考虑以下几点建议：

- 不要低估众多小优化的价值！在某个子系统中进行二十次独立的 1% 改进通常是完全可行的，而且这些改进加起来就能带来相当大的提升（这类工作通常依赖于稳定且高质量的微基准测试）。“ [展示多种技术的改进”](https://abseil.io/fast/hints.html#cls-that-demonstrate-multiple-techniques) 部分提供了一些此类改进的示例。
- 找到调用栈顶部附近的循环（CPU性能分析的火焰图视图在这里会很有帮助）。循环本身或其调用的代码可能可以重构，以提高效率。最初，一些代码通过遍历输入的节点和边来逐步构建复杂的图结构，现在改为一次性传递整个输入来构建图结构。这消除了初始代码中针对每条边进行的大量内部检查。
- 与其专注于微优化，不如退后一步，从调用栈更上层寻找结构性变化。[算法改进](https://abseil.io/fast/hints.html#algorithmic-improvements)部分列出的技术在进行此类操作时会很有帮助。
- 检查是否存在过于通用的代码。将其替换为自定义或更底层的实现。例如，如果应用程序反复使用正则表达式匹配，而简单的前缀匹配就足够了，则应考虑放弃使用正则表达式。
- 尝试减少内存分配次数： [获取内存分配概况](https://gperftools.github.io/gperftools/heapprofile.html)，并找出分配次数最多的部分。这将产生两个效果：(1) 直接减少内存分配器（以及带垃圾回收机制的语言的垃圾回收器）的运行时间；(2) 通常可以减少缓存未命中，因为在使用 tcmalloc 的长时间运行程序中，每次内存分配都倾向于分配到不同的缓存行。
- 收集其他类型的性能分析数据，特别是基于硬件性能计数器的分析数据。这类分析数据可以指出缓存未命中率较高的函数。 [性能分析工具和技巧](https://abseil.io/fast/hints.html#profiling-tools-and-tips)部分介绍的技术可能会有所帮助。

## API注意事项

下面建议的一些技术需要更改数据结构和函数签名，这可能会对调用者造成干扰。尽量组织代码，以便在不影响公共接口的情况下，在封装边界内实现建议的性能改进。如果你的 [模块很深](https://web.stanford.edu/~ouster/cgi-bin/book.php) （通过狭窄的接口访问重要功能），这将更容易实现。

广泛使用的 API 面临着添加新功能的巨大压力。添加新功能时务必谨慎，因为这些功能会限制未来的实现，并给不需要这些新功能的用户增加不必要的成本。例如，许多 C++ 标准库容器都承诺迭代器稳定性，这在典型的实现中会显著增加内存分配的次数，即使许多用户并不需要指针稳定性。

以下列出了一些具体技术。请仔细权衡这些更改带来的性能提升与任何 API 可用性问题。

### 批量 API

提供批量操作以减少昂贵的 API 边界跨越或利用算法改进。

添加批量 MemoryManager::LookupMany 接口。

除了添加批量接口之外，这也简化了新批量变体的签名：事实证明，客户端只需要知道是否找到了所有键，因此我们可以返回一个布尔值而不是一个状态对象。

memory_manager.h

```c++
class MemoryManager {
 public:
  ...
  util::StatusOr<LiveTensor> Lookup(const TensorIdProto& id);
```

```c++
class MemoryManager {
 public:
  ...
  util::StatusOr<LiveTensor> Lookup(const TensorIdProto& id);

  // Lookup the identified tensors
  struct LookupKey {
    ClientHandle client;
    uint64 local_id;
  };
  bool LookupMany(absl::Span<const LookupKey> keys,
                  absl::Span<tensorflow::Tensor> tensors);
```

添加批量 ObjectStore::DeleteRefs API 以分摊锁定开销。

object_store.h

```c++
template <typename T>
class ObjectStore {
 public:
  ...
  absl::Status DeleteRef(Ref);
```

```c++
template <typename T>
class ObjectStore {
 public:
  ...
  absl::Status DeleteRef(Ref);

  // Delete many references.  For each ref, if no other Refs point to the same
  // object, the object will be deleted.  Returns non-OK on any error.
  absl::Status DeleteRefs(absl::Span<const Ref> refs);
  ...
template <typename T>
absl::Status ObjectStore<T>::DeleteRefs(absl::Span<const Ref> refs) {
  util::Status result;
  absl::MutexLock l(&mu_);
  for (auto ref : refs) {
    result.Update(DeleteRefLocked(ref));
  }
  return result;
}
```

memory_tracking.cc

```c++
void HandleBatch(int, const plaque::Batch& input) override {
  for (const auto& t : input) {
    auto in = In(t);
    PLAQUE_OP_ASSIGN_OR_RETURN(const auto& handles, in.handles());
    for (const auto handle : handles.value->handles()) {
      PLAQUE_OP_RETURN_IF_ERROR(in_buffer_store_                                    ? bstore_->DeleteRef(handle)
                                    : tstore_->DeleteRef(handle));
    }
  }
}
```

```c++
void HandleBatch(int, const plaque::Batch& input) override {
  for (const auto& t : input) {
    auto in = In(t);
    PLAQUE_OP_ASSIGN_OR_RETURN(const auto& handles, in.handles());
    if (in_buffer_store_) {
      PLAQUE_OP_RETURN_IF_ERROR(
          bstore_->DeleteRefs(handles.value->handles()));
    } else {
      PLAQUE_OP_RETURN_IF_ERROR(
          tstore_->DeleteRefs(handles.value->handles()));
    }
  }
}
```

使用[Floyd 堆构造](https://en.wikipedia.org/wiki/Heapsort#Variations)进行高效初始化。

批量初始化堆可以在 O(N) 时间内完成，而一次添加一个元素并在每次添加后更新堆属性则需要 O(N lg(N)) 时间。

有时很难让调用者直接使用新的批量 API。在这种情况下，在内部使用批量 API 并将结果缓存起来以供将来非批量 API 调用使用可能更有利：

缓存块解码结果，以便在后续调用中使用。

每次查找都需要解码包含 K 个条目的完整数据块。将解码后的条目存储在缓存中，并在后续查找时访问缓存。

lexicon.cc

```c++
void GetTokenString(int pos, std::string* out) const {
  ...
  absl::FixedArray<LexiconEntry, 32> entries(pos + 1);

  // Decode all lexicon entries up to and including pos.
  for (int i = 0; i <= pos; ++i) {
    p = util::coding::TwoValuesVarint::Decode32(p, &entries[i].remaining,
                                                &entries[i].shared);
    entries[i].remaining_str = p;
    p += entries[i].remaining;  // remaining bytes trail each entry.
  }
```

```c++
mutable std::vector<absl::InlinedVector<std::string, 16>> cache_;
...
void GetTokenString(int pos, std::string* out) const {
  ...
  DCHECK_LT(skentry, cache_.size());
  if (!cache_[skentry].empty()) {
    *out = cache_[skentry][pos];
    return;
  }
  ...
  // Init cache.
  ...
  const char* prev = p;
  for (int i = 0; i < block_sz; ++i) {
    uint32 shared, remaining;
    p = TwoValuesVarint::Decode32(p, &remaining, &shared);
    auto& cur = cache_[skentry].emplace_back();
    gtl::STLStringResizeUninitialized(&cur, remaining + shared);

    std::memcpy(cur.data(), prev, shared);
    std::memcpy(cur.data() + shared, p, remaining);
    prev = cur.data();
    p += remaining;
  }
  *out = cache_[skentry][pos];
```

### 视图类型

对于函数参数，优先使用视图类型（例如，`<T>` `std::string_view`、`<T> `std::Span<T>``、`<T> `absl::FunctionRef<R(Args...)>``）（除非要转移数据的所有权）。这些类型可以减少复制操作，并允许调用者选择自己的容器类型（例如，一个调用者可能使用 `<T>`，`std::vector`而另一个调用者可能使用 `<T> `absl::InlinedVector``）。

### 预分配/预计算参数

对于频繁调用的例程，有时允许上层调用者传入其拥有的数据结构或被调用例程所需的、客户端已拥有的信息会很有用。这可以避免底层例程被迫分配自己的临时数据结构或重新计算已存在的信息。

添加 RPC_Stats::RecordRPC 变体，允许客户端传入已有的 WallTime 值。

rpc-stats.h

```c++
static void RecordRPC(const Name &name, const RPC_Stats_Measurement& m);
```

```c++
static void RecordRPC(const Name &name, const RPC_Stats_Measurement& m,
                      WallTime now);
```

clientchannel.cc

```c++
const WallTime now = WallTime_Now();
...
RPC_Stats::RecordRPC(stats_name, m);
```

```c++
const WallTime now = WallTime_Now();
...
RPC_Stats::RecordRPC(stats_name, m, now);
```

### 线程兼容类型与线程安全类型

类型可以是线程兼容的（外部同步）或线程安全的（内部同步）。大多数常用类型应该是线程兼容的。这样，不需要线程安全的调用者就不会为此付出额外的代价。

由于调用者已经是同步的，因此需要使类与线程兼容。

hitless-transfer-phase.cc

```c++
TransferPhase HitlessTransferPhase::get() const {
  static CallsiteMetrics cm("HitlessTransferPhase::get");
  MonitoredMutexLock l(&cm, &mutex_);
  return phase_;
}
```

```c++
TransferPhase HitlessTransferPhase::get() const { return phase_; }
```

hitless-transfer-phase.cc

```c++
bool HitlessTransferPhase::AllowAllocate() const {
  static CallsiteMetrics cm("HitlessTransferPhase::AllowAllocate");
  MonitoredMutexLock l(&cm, &mutex_);
  return phase_ == TransferPhase::kNormal || phase_ == TransferPhase::kBrownout;
}
```

```c++
bool HitlessTransferPhase::AllowAllocate() const {
  return phase_ == TransferPhase::kNormal || phase_ == TransferPhase::kBrownout;
}
```

但是，如果某个类型的典型用法需要同步，最好将同步机制放在类型内部。这样，就可以根据需要调整同步机制以提高性能（例如，使用分片来减少争用），而不会影响调用者。

## 算法改进

提升性能的关键机会来自于算法改进，例如，将 O(N²) 算法优化为 O(N lg(N)) 或 O(N)，避免潜在的指数级增长等。这些机会在稳定的代码中并不常见，但在编写新代码时值得关注。以下是一些展示如何对现有代码进行此类改进的示例：

向循环检测结构中按后序遍历添加节点。

我们之前是逐个向循环检测数据结构中添加图节点和边，这导致每条边的处理成本很高。现在我们以反向后序的方式添加整个图，这使得循环检测变得非常简单。

graphcycles.h

```c++
class GraphCycles : public util_graph::Graph {
 public:
  GraphCycles();
  ~GraphCycles() override;

  using Node = util_graph::Node;
```

```c++
class GraphCycles : public util_graph::Graph {
 public:
  GraphCycles();
  ~GraphCycles() override;

  using Node = util_graph::Node;

  // InitFrom adds all the nodes and edges from src, returning true if
  // successful, false if a cycle is encountered.
  // REQUIRES: no nodes and edges have been added to GraphCycles yet.
  bool InitFrom(const util_graph::Graph& src);
```

graphcycles.cc

```c++
bool GraphCycles::InitFrom(const util_graph::Graph& src) {
  ...
  // Assign ranks in topological order so we don't need any reordering during
  // initialization. For an acyclic graph, DFS leaves nodes in reverse
  // topological order, so we assign decreasing ranks to nodes as we leave them.
  Rank last_rank = n;
  auto leave = [&](util_graph::Node node) {
    DCHECK(r->rank[node] == kMissingNodeRank);
    NodeInfo* nn = &r->nodes[node];
    nn->in = kNil;
    nn->out = kNil;
    r->rank[node] = --last_rank;
  };
  util_graph::DFSAll(src, std::nullopt, leave);

  // Add all the edges (detect cycles as we go).
  bool have_cycle = false;
  util_graph::PerEdge(src, [&](util_graph::Edge e) {
    DCHECK_NE(r->rank[e.src], kMissingNodeRank);
    DCHECK_NE(r->rank[e.dst], kMissingNodeRank);
    if (r->rank[e.src] >= r->rank[e.dst]) {
      have_cycle = true;
    } else if (!HasEdge(e.src, e.dst)) {
      EdgeListAddNode(r, &r->nodes[e.src].out, e.dst);
      EdgeListAddNode(r, &r->nodes[e.dst].in, e.src);
    }
  });
  if (have_cycle) {
    return false;
  } else {
    DCHECK(CheckInvariants());
    return true;
  }
}
```

graph_partitioner.cc

```c++
absl::Status MergeGraph::Init() {
  const Graph& graph = *compiler_->graph();
  clusters_.resize(graph.NodeLimit());
  graph.PerNode([&](Node node) {
    graph_->AddNode(node);
    NodeList* n = new NodeList;
    n->push_back(node);
    clusters_[node] = n;
  });
  absl::Status s;
  PerEdge(graph, [&](Edge e) {
    if (!s.ok()) return;
    if (graph_->HasEdge(e.src, e.dst)) return;  // already added
    if (!graph_->InsertEdge(e.src, e.dst)) {
      s = absl::InvalidArgumentError("cycle in the original graph");
    }
  });
  return s;
}
```

```c++
absl::Status MergeGraph::Init() {
  const Graph& graph = *compiler_->graph();
  if (!graph_->InitFrom(graph)) {
    return absl::InvalidArgumentError("cycle in the original graph");
  }
  clusters_.resize(graph.NodeLimit());
  graph.PerNode([&](Node node) {
    NodeList* n = new NodeList;
    n->push_back(node);
    clusters_[node] = n;
  });
  return absl::OkStatus();
}
```

用更好的算法替换互斥锁实现中内置的死锁检测系统。

用一种速度提升约 50 倍且能轻松扩展到数百万个互斥锁的算法替换了原有的死锁检测算法（原算法依赖于 2K 的互斥锁数量限制来避免性能断崖式下降）。新代码基于以下论文：David J. Pearce 和 Paul HJ Kelly 合著的《有向无环图的动态拓扑排序算法》，发表于《实验算法学杂志》(JEA)，JEA 主页存档，第 11 卷，2006 年，文章编号 1.7。

新算法占用 O(|V|+|E|) 的空间（而旧算法需要 O(|V|^2) 位）。由于锁获取顺序图非常稀疏，因此占用空间大大减少。该算法也相当简单：其核心代码仅约 100 行 C++ 代码。由于代码现在可以扩展到更大的互斥锁数量，我们得以放宽之前人为设定的 2K 限制，从而在实际程序中发现了一些潜在的死锁。

基准测试结果：由于死锁检测主要在调试模式下启用，因此这些测试是在调试模式下运行的。基准测试参数（例如 /2k）表示跟踪的节点数。在旧算法默认的 2k 节点限制下，新算法每次插入边仅需 0.5 微秒，而旧算法则需要 22 微秒。此外，新算法可以轻松扩展到更大的图而不会出现问题，而旧算法则很快就会崩溃。

```{.old}
DEBUG: Benchmark            Time(ns)    CPU(ns) Iterations
----------------------------------------------------------
DEBUG: BM_StressTest/2k        23553      23566      29086
DEBUG: BM_StressTest/4k        45879      45909      15287
DEBUG: BM_StressTest/16k      776938     777472        817
```

```{.new}
DEBUG: BM_StressTest/2k          392        393   10485760
DEBUG: BM_StressTest/4k          392        393   10485760
DEBUG: BM_StressTest/32k         407        407   10485760
DEBUG: BM_StressTest/256k        456        456   10485760
DEBUG: BM_StressTest/1M          534        534   10485760
```

将 IntervalMap（需要 O(lg N) 次查找）替换为哈希表（需要 O(1) 次查找）。

最初的代码使用了 IntervalMap，因为它似乎是支持合并相邻块的合适数据结构，但哈希表就足够了，因为可以通过哈希表查找找到相邻块。这（加上 CL 中的其他更改）使 tpu::BestFitAllocator 的性能提高了约 4 倍。

best_fit_allocator.h

```c++
using Block = gtl::IntervalMap<int64, BlockState>::Entry;
...
// Map of pairs (address range, BlockState) with one entry for each allocation
// covering the range [0, allocatable_range_end_).  Adjacent kFree and
// kReserved blocks are coalesced. Adjacent kAllocated blocks are not
// coalesced.
gtl::IntervalMap<int64, BlockState> block_list_;

// Set of all free blocks sorted according to the allocation policy. Adjacent
// free blocks are coalesced.
std::set<Block, BlockSelector> free_list_;
```

```c++
// A faster hash function for offsets in the BlockTable
struct OffsetHash {
  ABSL_ATTRIBUTE_ALWAYS_INLINE size_t operator()(int64 value) const {
    uint64 m = value;
    m *= uint64_t{0x9ddfea08eb382d69};
    return static_cast<uint64_t>(m ^ (m >> 32));
  }
};

// Hash table maps from block start address to block info.
// We include the length of the previous block in this info so we
// can find the preceding block to coalesce with.
struct HashTableEntry {
  BlockState state;
  int64 my_length;
  int64 prev_length;  // Zero if there is no previous block.
};
using BlockTable = absl::flat_hash_map<int64, HashTableEntry, OffsetHash>;
```

用哈希表查找 (O(N)) 代替排序列表交集 (O(N log N))。

旧代码用于检测两个节点是否共享同一个数据源，它会先按排序顺序获取每个节点的数据源，然后进行排序交集运算。新代码则将一个节点的数据源放入哈希表中，然后遍历另一个节点的数据源并检查哈希表。

```{.bench}
name             old time/op  new time/op  deltaBM_CompileLarge   28.5s ± 2%   22.4s ± 2%  -21.61%  (p=0.008 n=5+5)
```

实现一个好的哈希函数，使事情的时间复杂度为 O(1) 而不是 O(N)。

location.h

```c++
// Hasher for Location objects.
struct LocationHash {
  size_t operator()(const Location* key) const {
    return key != nullptr ? util_hash::Hash(key->address()) : 0;
  }
};
```

```c++
size_t HashLocation(const Location& loc);
...
struct LocationHash {
  size_t operator()(const Location* key) const {
    return key != nullptr ? HashLocation(*key) : 0;
  }
};
```

location.cc

```c++
size_t HashLocation(const Location& loc) {
  util_hash::MurmurCat m;

  // Encode some simpler features into a single value.
  m.AppendAligned((loc.dynamic() ? 1 : 0)                    //
                  | (loc.append_shard_to_address() ? 2 : 0)  //
                  | (loc.is_any() ? 4 : 0)                   //
                  | (!loc.any_of().empty() ? 8 : 0)          //
                  | (loc.has_shardmap() ? 16 : 0)            //
                  | (loc.has_sharding() ? 32 : 0));

  if (loc.has_shardmap()) {
    m.AppendAligned(loc.shardmap().output() |
                    static_cast<uint64_t>(loc.shardmap().stmt()) << 20);
  }
  if (loc.has_sharding()) {
    uint64_t num = 0;
    switch (loc.sharding().type_case()) {
      case Sharding::kModShard:
        num = loc.sharding().mod_shard();
        break;
      case Sharding::kRangeSplit:
        num = loc.sharding().range_split();
        break;
      case Sharding::kNumShards:
        num = loc.sharding().num_shards();
        break;
      default:
        num = 0;
        break;
    }
    m.AppendAligned(static_cast<uint64_t>(loc.sharding().type_case()) |
                    (num << 3));
  }

  auto add_string = [&m](absl::string_view s) {
    if (!s.empty()) {
      m.Append(s.data(), s.size());
    }
  };

  add_string(loc.address());
  add_string(loc.lb_policy());

  // We do not include any_of since it is complicated to compute a hash
  // value that is not sensitive to order and duplication.
  return m.GetHash();
}
```

## 更好的记忆表征

仔细考虑重要数据结构的内存占用和缓存占用通常可以显著节省性能。以下数据结构着重于通过减少对缓存行的访问来支持常用操作。这样做可以 (a) 避免代价高昂的缓存未命中，(b) 减少内存总线流量，从而加快目标程序以及在同一台机器上运行的其他程序的速度。它们运用了一些常用技巧，您在设计自己的数据结构时可能会发现这些技巧很有用。

### 紧凑型数据结构

对于经常访问或占用应用程序大量内存的数据，请使用紧凑表示形式。紧凑表示形式可以显著降低内存占用，并通过减少对缓存行的访问和降低内存总线带宽的使用来提高性能。但是，请注意[缓存行争用问题](https://abseil.io/fast/hints.html#reduce-false-sharing)。

### 内存布局

仔细考虑内存或缓存占用量较大的类型的内存布局。

- 重新排列字段以减少具有不同对齐要求的字段之间的填充（参见 [类布局讨论](https://stackoverflow.com/questions/9989164/optimizing-memory-layout-of-class-instances-in-c)）。
- 如果存储的数据能够容纳在较小的数值类型中，请使用较小的数值类型。
- 枚举值有时会占用整个单词，除非你格外小心。考虑使用更小的表示形式（例如，使用 `[]``enum class OpType : uint8_t { ... }`而不是 `[] `enum class OpType { ... }``）。
- 对字段进行排序，使经常一起访问的字段彼此靠近——这将减少常见操作访问的缓存行数。
- 将热只读字段与热可变字段分开放置，这样对可变字段的写入就不会导致只读字段从附近的缓存中被驱逐。
- 将冷数据移开，使其不与热数据相邻，方法是将冷数据放在结构体的末尾，或者放在间接寻址层之后，或者放在单独的数组中。
- 考虑使用位级和字节级编码将数据压缩到更少的字节中。这可能比较复杂，因此仅当相关数据封装在一个经过充分测试的模块中，并且内存使用量显著减少时才应考虑这样做。此外，还要注意一些副作用，例如常用数据的欠对齐，或者访问压缩表示时代码开销增加。使用基准测试来验证这些更改。

### 使用索引而非指针

在现代 64 位机器上，指针占用 64 位。如果你的数据结构包含大量指针，使用 T* 进行间接寻址很容易消耗大量内存。因此，可以考虑使用整数索引来访问数组 T[] 或其他数据结构。这样不仅可以减少引用（如果索引数量足够少，可以用 32 位或更少的位来表示），而且所有 T[] 元素的存储空间都是连续的，通常可以提高缓存局部性。

### 批量存储

避免使用为每个存储元素分配单独对象的内存结构（例如 C++ 中的 `int`）。相反，应考虑使用分块`std::map`或`std::unordered_map`扁平表示法将多个元素紧密地存储在内存中的类型（例如C++ 中的`std::vector`` `absl::flat_hash_{map,set}`int`）。这类类型通常具有更好的缓存性能，并且分配器开销也更小。

一种有效的方法是将元素分割成若干块，每块可以容纳固定数量的元素。这种方法可以显著减少数据结构的缓存占用，同时保持良好的渐近性能。

对于某些数据结构，单个数据块足以容纳所有元素（例如字符串和向量）。其他类型（例如`absl::flat_hash_map`）也使用这种技术。

### 内嵌式储物

某些容器类型针对存储少量元素进行了优化。这些类型在顶层提供少量元素的空间，并且在元素数量较少时完全避免内存分配。当需要频繁创建此类类型的实例（例如，作为频繁执行代码中的栈变量）或同时存在多个实例时，这将非常有用。如果容器通常只包含少量元素，请考虑使用内联存储类型，例如 `InlinedVector`。

注意：如果`sizeof(T)`体积较大，内衬式存储容器可能不是最佳选择，因为内衬式存储容器的体积也会很大。

### 不必要的嵌套地图

有时，嵌套映射数据结构可以用带有复合键的单层映射来替代。这可以显著降低查找和插入操作的成本。

通过将 btree<a,btree<b,c>> 转换为 btree<pair<a,b>,c> 来减少分配并改善缓存占用。

graph_splitter.cc

```c++
absl::btree_map<std::string, absl::btree_map<std::string, OpDef>> ops;
```

```c++
// The btree maps from {package_name, op_name} to its const Opdef*.
absl::btree_map<std::pair<absl::string_view, absl::string_view>,
                const OpDef*>
    ops;
```

注意：如果第一个映射键很大，最好还是使用嵌套映射：

切换到嵌套映射可使微基准测试性能提升 76%。

我们之前使用的是单层哈希表，其中键由一个（字符串）路径和一些其他数字子键组成。平均而言，每个路径大约出现在 1000 个键中。我们将哈希表拆分为两层，第一层以路径作为键，而每个第二层哈希表仅保留特定路径的子键到数据的映射关系。这使得存储路径的内存占用减少了 1000 倍，并且提高了同时访问同一路径的多个子键的速度。

### 竞技场

竞技场可以帮助降低内存分配成本，同时还能将独立分配的数据项集中在一起，通常占用更少的缓存行，并消除大部分销毁成本。对于包含大量子对象的复杂数据结构，竞技场可能最为有效。建议为竞技场设置合适的初始大小，这有助于减少内存分配。

注意：在生命周期较长的 Arena 中放置过多生命周期较短的对象很容易导致 Arena 被滥用，从而不必要地占用大量内存。

### 使用数组而不是映射

如果映射的定义域可以用一个较小的整数表示，或者是一个枚举，或者映射的元素很少，那么有时可以将映射替换为某种形式的数组或向量。

请使用数组代替 flat_map。

rtp_controller.h

```c++
const gtl::flat_map<int, int> payload_type_to_clock_frequency_;
```

```c++
// A map (implemented as a simple array) indexed by payload_type to clock freq
// for that paylaod type (or 0)
struct PayloadTypeToClockRateMap {
  int map[128];
};
...
const PayloadTypeToClockRateMap payload_type_to_clock_frequency_;
```

### 使用位向量代替集合

如果一个集合的定义域可以用一个较小的整数表示，那么这个集合就可以用位向量代替（InlinedBitVector 通常是一个不错的选择）。在这些表示形式上，使用按位布尔运算（例如，OR 运算表示并集，AND 运算表示交集等）也可以非常高效地进行集合运算。

跨接角放置系统。将 dense_hash_set<ZoneId> 替换为位向量，每个区域一位。

zone_set.h

```c++
class ZoneSet: public dense_hash_set<ZoneId> {
 public:
  ...
  bool Contains(ZoneId zone) const {
    return count(zone) > 0;
  }
```

```c++
class ZoneSet {
  ...
  // Returns true iff "zone" is contained in the set
  bool ContainsZone(ZoneId zone) const {
    return zone < b_.size() && b_.get_bit(zone);
  }
  ...
 private:
  int size_;          // Number of zones inserted
  util::bitmap::InlinedBitVector<256> b_;
```

基准测试结果：

```{.bench}
CPU: AMD Opteron (4 cores) dL1:64KB dL2:1024KB
Benchmark                          Base (ns)  New (ns) Improvement
------------------------------------------------------------------
BM_Evaluate/1                            960       676    +29.6%
BM_Evaluate/2                           1661      1138    +31.5%
BM_Evaluate/3                           2305      1640    +28.9%
BM_Evaluate/4                           3053      2135    +30.1%
BM_Evaluate/5                           3780      2665    +29.5%
BM_Evaluate/10                          7819      5739    +26.6%
BM_Evaluate/20                         17922     12338    +31.2%
BM_Evaluate/40                         36836     26430    +28.2%
```

使用位矩阵来跟踪操作数之间的可达性属性，而不是使用哈希表。

hlo_computation.h

```c++
using TransitiveOperandMap =
    std::unordered_map<const HloInstruction*,
                       std::unordered_set<const HloInstruction*>>;
```

```c++
class HloComputation::ReachabilityMap {
  ...
  // dense id assignment from HloInstruction* to number
  tensorflow::gtl::FlatMap<const HloInstruction*, int> ids_;
  // matrix_(a,b) is true iff b is reachable from a
  tensorflow::core::Bitmap matrix_;
};
```

## 减少拨款

内存分配会增加成本：

1. 这会增加分配器花费的时间。
2. 新分配的对象可能需要昂贵的初始化，并且在不再需要时有时也需要相应的昂贵销毁。
3. 每次分配都倾向于使用新的缓存行，因此分布在多个独立分配中的数据比分布在较少分配中的数据占用更大的缓存空间。

垃圾回收运行时有时会通过将连续分配的内存按顺序放入内存中来避免问题 #3。

### 避免不必要的分配

减少资源分配可使基准吞吐量提高 21%。

memory_manager.cc

```c++
LiveTensor::LiveTensor(tf::Tensor t, std::shared_ptr<const DeviceInfo> dinfo,
                       bool is_batched)
    : tensor(std::move(t)),
      device_info(dinfo ? std::move(dinfo) : std::make_shared<DeviceInfo>()),
      is_batched(is_batched) {
```

```c++
static const std::shared_ptr<DeviceInfo>& empty_device_info() {
  static std::shared_ptr<DeviceInfo>* result =
      new std::shared_ptr<DeviceInfo>(new DeviceInfo);
  return *result;
}

LiveTensor::LiveTensor(tf::Tensor t, std::shared_ptr<const DeviceInfo> dinfo,
                       bool is_batched)
    : tensor(std::move(t)), is_batched(is_batched) {
  if (dinfo) {
    device_info = std::move(dinfo);
  } else {
    device_info = empty_device_info();
  }
```

尽可能使用静态分配的零向量，而不是分配向量并用零​​填充它。

embedding_executor_8bit.cc

```c++
// The actual implementation of the EmbeddingLookUpT using template parameters
// instead of object members to improve the performance.
template <bool Mean, bool SymmetricInputRange>
static tensorflow::Status EmbeddingLookUpT(...) {
    ...
  std::unique_ptr<tensorflow::quint8[]> zero_data(
      new tensorflow::quint8[max_embedding_width]);
  memset(zero_data.get(), 0, sizeof(tensorflow::quint8) * max_embedding_width);
```

```c++
// A size large enough to handle most embedding widths
static const int kTypicalMaxEmbedding = 256;
static tensorflow::quint8 static_zero_data[kTypicalMaxEmbedding];  // All zeroes
...
// The actual implementation of the EmbeddingLookUpT using template parameters
// instead of object members to improve the performance.
template <bool Mean, bool SymmetricInputRange>
static tensorflow::Status EmbeddingLookUpT(...) {
    ...
  std::unique_ptr<tensorflow::quint8[]> zero_data_backing(nullptr);

  // Get a pointer to a memory area with at least
  // "max_embedding_width" quint8 zero values.
  tensorflow::quint8* zero_data;
  if (max_embedding_width <= ARRAYSIZE(static_zero_data)) {
    // static_zero_data is big enough so we don't need to allocate zero data
    zero_data = &static_zero_data[0];
  } else {
    // static_zero_data is not big enough: we need to allocate zero data
    zero_data_backing =
        absl::make_unique<tensorflow::quint8[]>(max_embedding_width);
    memset(zero_data_backing.get(), 0,
           sizeof(tensorflow::quint8) * max_embedding_width);
    zero_data = zero_data_backing.get();
  }
```

此外，当对象生命周期受作用域限制时，应优先选择栈分配而不是堆分配（尽管对于大型对象，要注意栈帧大小）。

### 调整或预留容器

当事先知道向量（或其他容器类型）的最大或预期最大大小时，预先调整容器的后备存储大小（例如， 在 C++ 中使用`resize`或）。`reserve`

预先确定向量的大小并填充它，而不是执行 N 次 push_back 操作。

indexblockdecoder.cc

```c++
for (int i = 0; i < ndocs-1; i++) {
  uint32 delta;
  ERRORCHECK(b->GetRice(rice_base, &delta));
  docs_.push_back(DocId(my_shard_ + (base + delta) * num_shards_));
  base = base + delta + 1;
}
docs_.push_back(last_docid_);
```

```c++
docs_.resize(ndocs);
DocId* docptr = &docs_[0];
for (int i = 0; i < ndocs-1; i++) {
  uint32 delta;
  ERRORCHECK(b.GetRice(rice_base, &delta));
  *docptr = DocId(my_shard_ + (base + delta) * num_shards_);
  docptr++;
  base = base + delta + 1;
}
*docptr = last_docid_;
```

注意：不要使用`resize``for` 或 ` `reserve`for` 函数一次只添加一个元素，因为这可能会导致二次方增长。此外，如果元素构造开销很大，建议先`reserve`调用一次 `for` 或 `for` 函数，然后再调用几次 ` `push_back`for` 或 ` `emplace_back`for` 函数，而不是只调用一次 ` for` 或 `for` 函数`resize`，因为后者会使构造函数调用次数翻倍。

### 尽量避免抄袭

- 尽可能选择移动数据结构而不是复制数据结构。
- 如果生命周期不是问题，则在瞬态数据结构中存储指针或索引，而不是对象的副本。例如，如果使用局部映射从传入的 proto 列表中选择一组 proto，我们可以让映射仅存储指向传入 proto 的指针，而不是复制可能嵌套很深的数据。另一个常见的例子是，对索引向量进行排序，而不是直接对大型对象向量进行排序，因为后者会产生大量的复制/移动开销。

通过 gRPC 接收张量时，避免创建额外的副本。

基准测试中，发送约 400KB 张量的数据速度提升了约 10-15%：

```{.old}
Benchmark              Time(ns)    CPU(ns) Iterations
-----------------------------------------------------
BM_RPC/30/98k_mean    148764691 1369998944       1000
```

```{.new}
Benchmark              Time(ns)    CPU(ns) Iterations
-----------------------------------------------------
BM_RPC/30/98k_mean    131595940 1216998084       1000
```

移动大型期权结构，而不是复制它。

index.cc

```c++
return search_iterators::DocPLIteratorFactory::Create(opts);
```

```c++
return search_iterators::DocPLIteratorFactory::Create(std::move(opts));
```

使用 std::sort 而不是 std::stable_sort，这样可以避免在稳定排序实现内部进行复制。

encoded-vector-h

```c++
std::stable_sort(hits_.begin(), hits_.end(),
                 gtl::OrderByField(&HitWithPayloadOffset::docid));
```

```c++
struct HitWithPayloadOffset {
  search_iterators::LocalDocId64 docid;
  int first_payload_offset;  // offset into the payload vector.
  int num_payloads;

  bool operator<(const HitWithPayloadOffset& other) const {
    return (docid < other.docid) ||
           (docid == other.docid &&
            first_payload_offset < other.first_payload_offset);
  }
};
    ...
    std::sort(hits_.begin(), hits_.end());
```

### 重用临时对象

在循环内部声明的容器或对象会在每次循环迭代时被重新创建。这会导致耗费大量资源的构造、销毁和调整大小操作。将声明提升到循环外部可以实现重用，并显著提升性能。（由于语言语义的限制或编译器无法确保程序等效性，它们通常无法自行完成这种提升操作。）

将变量定义提升到循环迭代之外。

autofdo_profile_utils.h

```c++
auto iterator = absl::WrapUnique(sstable->GetIterator());
while (!iterator->done()) {
  T profile;
  if (!profile.ParseFromString(iterator->value_view())) {
    return absl::InternalError(
        "Failed to parse mem_block to specified profile type.");
  }
  ...
  iterator->Next();
}
```

```c++
auto iterator = absl::WrapUnique(sstable->GetIterator());
T profile;
while (!iterator->done()) {
  if (!profile.ParseFromString(iterator->value_view())) {
    return absl::InternalError(
        "Failed to parse mem_block to specified profile type.");
  }
  ...
  iterator->Next();
}
```

在循环外部定义一个 protobuf 变量，以便其分配的存储空间可以在循环迭代之间重复使用。

stats-router.cc

```c++
for (auto& r : routers_to_update) {
  ...
  ResourceRecord record;
  {
    MutexLock agg_lock(r.agg->mutex());
    r.agg->AddResourceRecordUsages(measure_indices, &record);
  }
  ...
}
```

```c++
ResourceRecord record;
for (auto& r : routers_to_update) {
  ...
  record.Clear();
  {
    MutexLock agg_lock(r.agg->mutex());
    r.agg->AddResourceRecordUsages(measure_indices, &record);
  }
  ...
}
```

重复序列化为同一个 std::string。

program_rep.cc

```c++
std::string DeterministicSerialization(const proto2::Message& m) {
  std::string result;
  proto2::io::StringOutputStream sink(&result);
  proto2::io::CodedOutputStream out(&sink);
  out.SetSerializationDeterministic(true);
  m.SerializePartialToCodedStream(&out);
  return result;
}
```

```c++
absl::string_view DeterministicSerializationTo(const proto2::Message& m,
                                               std::string* scratch) {
  scratch->clear();
  proto2::io::StringOutputStream sink(scratch);
  proto2::io::CodedOutputStream out(&sink);
  out.SetSerializationDeterministic(true);
  m.SerializePartialToCodedStream(&out);
  return absl::string_view(*scratch);
}
```

注意：protobuf、字符串、向量、容器等类型的数据往往会增长到它们曾经存储过的最大值的大小。因此，定期（例如，每使用 N 次后）重建它们有助于减少内存需求和重新初始化的成本。

## 避免不必要的工作

提升性能最有效的方法之一或许就是避免不必要的工作。这可以采取多种形式，包括为常见情况创建专门的代码路径以避免执行更通用的昂贵计算、预计算、将工作延迟到真正需要时再执行、将工作提升到执行频率较低的代码段，以及其他类似方法。以下列举了许多此类方法的示例，并将其归类为几个代表性类别。

### 常见案例的快速路径

通常，代码会编写得面面俱到，涵盖所有情况，但其中一些情况远比其他情况简单常见。例如，`vector::push_back`通常情况下，内存空间足以容纳新元素，但代码中也包含了在空间不足时调整底层存储大小的机制。稍微关注一下代码结构，就能在不显著影响不常见情况性能的前提下，提升常见简单情况的运行速度。

让快速路径涵盖更多常见情况。

此例程不仅处理 4 字节的倍数，还增加了对尾随单个 ASCII 字节的处理。这样可以避免调用速度较慢的通用例程来处理例如 5 字节的全 ASCII 字符串。

utf8statetable.cc

```c++
// Scan a UTF-8 stringpiece based on state table.
// Always scan complete UTF-8 characters
// Set number of bytes scanned. Return reason for exiting
// OPTIMIZED for case of 7-bit ASCII 0000..007f all valid
int UTF8GenericScanFastAscii(const UTF8ScanObj* st, absl::string_view str,
                             int* bytes_consumed) {
                             ...
  int exit_reason;
  do {
    //  Skip 8 bytes of ASCII at a whack; no endianness issue
    while ((src_limit - src >= 8) &&
           (((UNALIGNED_LOAD32(src + 0) | UNALIGNED_LOAD32(src + 4)) &
             0x80808080) == 0)) {
      src += 8;
    }
    //  Run state table on the rest
    int rest_consumed;
    exit_reason = UTF8GenericScan(
        st, absl::ClippedSubstr(str, src - initial_src), &rest_consumed);
    src += rest_consumed;
  } while (exit_reason == kExitDoAgain);

  *bytes_consumed = src - initial_src;
  return exit_reason;
}
```

```c++
// Scan a UTF-8 stringpiece based on state table.
// Always scan complete UTF-8 characters
// Set number of bytes scanned. Return reason for exiting
// OPTIMIZED for case of 7-bit ASCII 0000..007f all valid
int UTF8GenericScanFastAscii(const UTF8ScanObj* st, absl::string_view str,
                             int* bytes_consumed) {
                             ...
  int exit_reason = kExitOK;
  do {
    //  Skip 8 bytes of ASCII at a whack; no endianness issue
    while ((src_limit - src >= 8) &&
           (((UNALIGNED_LOAD32(src + 0) | UNALIGNED_LOAD32(src + 4)) &
             0x80808080) == 0)) {
      src += 8;
    }
    while (src < src_limit && Is7BitAscii(*src)) { // Skip ASCII bytes
      src++;
    }
    if (src < src_limit) {
      //  Run state table on the rest
      int rest_consumed;
      exit_reason = UTF8GenericScan(
          st, absl::ClippedSubstr(str, src - initial_src), &rest_consumed);
      src += rest_consumed;
    }
  } while (exit_reason == kExitDoAgain);

  *bytes_consumed = src - initial_src;
  return exit_reason;
}
```

更简单的 InlinedVector 快速路径。

inlined_vector.h

```c++
auto Storage<T, N, A>::Resize(ValueAdapter values, size_type new_size) -> void {
  StorageView storage_view = MakeStorageView();

  IteratorValueAdapter<MoveIterator> move_values(
      MoveIterator(storage_view.data));

  AllocationTransaction allocation_tx(GetAllocPtr());
  ConstructionTransaction construction_tx(GetAllocPtr());

  absl::Span<value_type> construct_loop;
  absl::Span<value_type> move_construct_loop;
  absl::Span<value_type> destroy_loop;

  if (new_size > storage_view.capacity) {
  ...
  } else if (new_size > storage_view.size) {
    construct_loop = {storage_view.data + storage_view.size,
                      new_size - storage_view.size};
  } else {
    destroy_loop = {storage_view.data + new_size, storage_view.size - new_size};
  }
```

```c++
auto Storage<T, N, A>::Resize(ValueAdapter values, size_type new_size) -> void {
  StorageView storage_view = MakeStorageView();
  auto* const base = storage_view.data;
  const size_type size = storage_view.size;
  auto* alloc = GetAllocPtr();
  if (new_size <= size) {
    // Destroy extra old elements.
    inlined_vector_internal::DestroyElements(alloc, base + new_size,
                                             size - new_size);
  } else if (new_size <= storage_view.capacity) {
    // Construct new elements in place.
    inlined_vector_internal::ConstructElements(alloc, base + size, &values,
                                               new_size - size);
  } else {
  ...
  }
```

初始化 1 维到 4 维张量的常见情况的快速路径。

tensor_shape.cc

```c++
template <class Shape>
TensorShapeBase<Shape>::TensorShapeBase(gtl::ArraySlice<int64> dim_sizes) {
  set_tag(REP16);
  set_data_type(DT_INVALID);
  set_ndims_byte(0);
  set_num_elements(1);
  for (int64 s : dim_sizes) {
    AddDim(internal::SubtleMustCopy(s));
  }
}
```

```c++
template <class Shape>
void TensorShapeBase<Shape>::InitDims(gtl::ArraySlice<int64> dim_sizes) {
  DCHECK_EQ(tag(), REP16);

  // Allow sizes that are under kint64max^0.25 so that 4-way multiplication
  // below cannot overflow.
  static const uint64 kMaxSmall = 0xd744;
  static_assert(kMaxSmall * kMaxSmall * kMaxSmall * kMaxSmall <= kint64max,
                "bad overflow check");
  bool large_size = false;
  for (auto s : dim_sizes) {
    if (s > kMaxSmall) {
      large_size = true;
      break;
    }
  }

  if (!large_size) {
    // Every size fits in 16 bits; use fast-paths for dims in {1,2,3,4}.
    uint16* dst = as16()->dims_;
    switch (dim_sizes.size()) {
      case 1: {
        set_ndims_byte(1);
        const int64 size = dim_sizes[0];
        const bool neg = Set16(kIsPartial, dst, 0, size);
        set_num_elements(neg ? -1 : size);
        return;
      }
      case 2: {
        set_ndims_byte(2);
        const int64 size0 = dim_sizes[0];
        const int64 size1 = dim_sizes[1];
        bool neg = Set16(kIsPartial, dst, 0, size0);
        neg |= Set16(kIsPartial, dst, 1, size1);
        set_num_elements(neg ? -1 : (size0 * size1));
        return;
      }
      case 3: {
      ...
      }
      case 4: {
      ...
      }
    }
  }

  set_ndims_byte(0);
  set_num_elements(1);
  for (int64 s : dim_sizes) {
    AddDim(internal::SubtleMustCopy(s));
  }
}
```

使 varint 解析器的快速路径仅涵盖 1 字节的情况，而不是涵盖 1 字节和 2 字节的情况。

减小（内联）快速路径的大小可以减小代码大小和缓存压力，从而提高性能。

parse_context.h

```c++
template <typename T>
PROTOBUF_NODISCARD const char* VarintParse(const char* p, T* out) {
  auto ptr = reinterpret_cast<const uint8_t*>(p);
  uint32_t res = ptr[0];
  if (!(res & 0x80)) {
    *out = res;
    return p + 1;
  }
  uint32_t byte = ptr[1];
  res += (byte - 1) << 7;
  if (!(byte & 0x80)) {
    *out = res;
    return p + 2;
  }
  return VarintParseSlow(p, res, out);
}
```

```c++
template <typename T>
PROTOBUF_NODISCARD const char* VarintParse(const char* p, T* out) {
  auto ptr = reinterpret_cast<const uint8_t*>(p);
  uint32_t res = ptr[0];
  if (!(res & 0x80)) {
    *out = res;
    return p + 1;
  }
  return VarintParseSlow(p, res, out);
}
```

parse_context.cc

```c++
std::pair<const char*, uint32_t> VarintParseSlow32(const char* p,
                                                   uint32_t res) {
  for (std::uint32_t i = 2; i < 5; i++) {
  ...
}
...
std::pair<const char*, uint64_t> VarintParseSlow64(const char* p,
                                                   uint32_t res32) {
  uint64_t res = res32;
  for (std::uint32_t i = 2; i < 10; i++) {
  ...
}
```

```c++
std::pair<const char*, uint32_t> VarintParseSlow32(const char* p,
                                                   uint32_t res) {
  for (std::uint32_t i = 1; i < 5; i++) {
  ...
}
...
std::pair<const char*, uint64_t> VarintParseSlow64(const char* p,
                                                   uint32_t res32) {
  uint64_t res = res32;
  for (std::uint32_t i = 1; i < 10; i++) {
  ...
}
```

如果没有发生错误，则跳过 RPC_Stats_Measurement 添加过程中的重要工作。

rpc-stats.h

```c++
struct RPC_Stats_Measurement {
  ...
  double errors[RPC::NUM_ERRORS];
```

```c++
struct RPC_Stats_Measurement {
  ...
  double get_errors(int index) const { return errors[index]; }
  void set_errors(int index, double value) {
    errors[index] = value;
    any_errors_set = true;
  }
 private:
  ...
  // We make this private so that we can keep track of whether any of
  // these values have been set to non-zero values.
  double errors[RPC::NUM_ERRORS];
  bool any_errors_set;  // True iff any of the errors[i] values are non-zero
```

rpc-stats.cc

```c++
void RPC_Stats_Measurement::operator+=(const RPC_Stats_Measurement& x) {
  ...
  for (int i = 0; i < RPC::NUM_ERRORS; ++i) {
    errors[i] += x.errors[i];
  }
}
```

```c++
void RPC_Stats_Measurement::operator+=(const RPC_Stats_Measurement& x) {
  ...
  if (x.any_errors_set) {
    for (int i = 0; i < RPC::NUM_ERRORS; ++i) {
      errors[i] += x.errors[i];
    }
    any_errors_set = true;
  }
}
```

对字符串的第一个字节进行数组查找，通常可以避免对整个字符串进行指纹识别。

soft-tokens-helper.cc

```c++
bool SoftTokensHelper::IsSoftToken(const StringPiece& token) const {
  return soft_tokens_.find(Fingerprint(token.data(), token.size())) !=
      soft_tokens_.end();
}
```

soft-tokens-helper.h

```c++
class SoftTokensHelper {
 ...
 private:
  ...
  // Since soft tokens are mostly punctuation-related, for performance
  // purposes, we keep an array filter_.  filter_[i] is true iff any
  // of the soft tokens start with the byte value 'i'.  This avoids
  // fingerprinting a term in the common case, since we can just do an array
  // lookup based on the first byte, and if filter_[b] is false, then
  // we can return false immediately.
  bool          filter_[256];
  ...
};

inline bool SoftTokensHelper::IsSoftToken(const StringPiece& token) const {
  if (token.size() >= 1) {
    char first_char = token.data()[0];
    if (!filter_[first_char]) {
      return false;
    }
  }
  return IsSoftTokenFallback(token);
}
```

soft-tokens-helper.cc

```c++
bool SoftTokensHelper::IsSoftTokenFallback(const StringPiece& token) const {
  return soft_tokens_.find(Fingerprint(token.data(), token.size())) !=
      soft_tokens_.end();
}
```

### 预先计算一次昂贵的信息

预先计算 TensorFlow 图执行节点属性，以便我们能够快速排除某些异常情况。

executor.cc

```c++
struct NodeItem {
  ...
  bool kernel_is_expensive = false;  // True iff kernel->IsExpensive()
  bool kernel_is_async = false;      // True iff kernel->AsAsync() != nullptr
  bool is_merge = false;             // True iff IsMerge(node)
  ...
  if (IsEnter(node)) {
  ...
  } else if (IsExit(node)) {
  ...
  } else if (IsNextIteration(node)) {
  ...
  } else {
    // Normal path for most nodes
    ...
  }
```

```c++
struct NodeItem {
  ...
  bool kernel_is_expensive : 1;  // True iff kernel->IsExpensive()
  bool kernel_is_async : 1;      // True iff kernel->AsAsync() != nullptr
  bool is_merge : 1;             // True iff IsMerge(node)
  bool is_enter : 1;             // True iff IsEnter(node)
  bool is_exit : 1;              // True iff IsExit(node)
  bool is_control_trigger : 1;   // True iff IsControlTrigger(node)
  bool is_sink : 1;              // True iff IsSink(node)
  // True iff IsEnter(node) || IsExit(node) || IsNextIteration(node)
  bool is_enter_exit_or_next_iter : 1;
  ...
  if (!item->is_enter_exit_or_next_iter) {
    // Fast path for nodes types that don't need special handling
    DCHECK_EQ(input_frame, output_frame);
    ...
  } else if (item->is_enter) {
  ...
  } else if (item->is_exit) {
  ...
  } else {
    DCHECK(IsNextIteration(node));
    ...
  }
```

预先计算 256 个元素的数组，并在三元组初始化期间使用。

byte_trigram_classifier.cc

```c++
void ByteTrigramClassifier::VerifyModel(void) const {
  ProbT class_sums[num_classes_];
  for (int cls = 0; cls < num_classes_; cls++) {
    class_sums[cls] = 0;
  }
  for (ByteNgramId id = 0; id < trigrams_.num_trigrams(); id++) {
    for (int cls = 0; cls < num_classes_; ++cls) {
      class_sums[cls] += Prob(trigram_probs_[id].log_probs[cls]);
    }
  }
  ...
}                         
```

```c++
void ByteTrigramClassifier::VerifyModel(void) const {
  CHECK_EQ(sizeof(ByteLogProbT), 1);
  ProbT fast_prob[256];
  for (int b = 0; b < 256; b++) {
    fast_prob[b] = Prob(static_cast<ByteLogProbT>(b));
  }

  ProbT class_sums[num_classes_];
  for (int cls = 0; cls < num_classes_; cls++) {
    class_sums[cls] = 0;
  }
  for (ByteNgramId id = 0; id < trigrams_.num_trigrams(); id++) {
    for (int cls = 0; cls < num_classes_; ++cls) {
      class_sums[cls] += fast_prob[trigram_probs_[id].log_probs[cls]];
    }
  }
  ...
}                         
```

一般建议：在模块边界检查格式错误的输入，而不是在内部重复检查。

### 将耗时的计算移到循环之外。

将边界计算移到循环之外。

literal_linearizer.cc

```c++
for (int64 i = 0; i < src_shape.dimensions(dimension_numbers.front());
     ++i) {
```

```c++
int64 dim_front = src_shape.dimensions(dimension_numbers.front());
const uint8* src_buffer_data = src_buffer.data();
uint8* dst_buffer_data = dst_buffer.data();
for (int64 i = 0; i < dim_front; ++i) {
```

### 推迟昂贵的计算

将 GetSubSharding 调用延迟到需要时再执行，这样可以将 43 秒的 CPU 时间减少到 2 秒。

分片传播.cc

```c++
HloSharding alternative_sub_sharding =
    user.sharding().GetSubSharding(user.shape(), {i});
if (user.operand(i) == &instruction &&
    hlo_sharding_util::IsShardingMoreSpecific(alternative_sub_sharding,
                                              sub_sharding)) {
  sub_sharding = alternative_sub_sharding;
}
```

```c++
if (user.operand(i) == &instruction) {
  // Only evaluate GetSubSharding if this operand is of interest,
  // as it is relatively expensive.
  HloSharding alternative_sub_sharding =
      user.sharding().GetSubSharding(user.shape(), {i});
  if (hlo_sharding_util::IsShardingMoreSpecific(
          alternative_sub_sharding, sub_sharding)) {
    sub_sharding = alternative_sub_sharding;
  }
}
```

不要急于更新统计数据；按需计算。

不要在频繁的内存分配/释放调用中更新统计信息。而是在调用频率低得多的 Stats() 方法时按需计算统计信息。

在谷歌的 Web 服务器中，为查询处理预先分配 10 个节点，而不是 200 个。

一个简单的改动，就使网络服务器的 CPU 使用率降低了 7.5%。

查询树.h

```c++
static const int kInitParseTreeSize = 200;   // initial size of querynode pool
```

```c++
static const int kInitParseTreeSize = 10;   // initial size of querynode pool
```

更改搜索顺序可提高 19% 的吞吐量。

一个旧的搜索系统（大约在2000年左右）分为两层：一层包含全文索引，另一层仅包含标题和锚词的索引。我们过去通常先搜索较小的标题/锚词层。但出乎意料的是，我们发现先搜索较大的全文索引层效率更高，因为如果搜索到全文层的末尾，就可以完全跳过搜索标题/锚词层（全文层的子集）。这种情况经常发生，使我们能够减少处理查询所需的平均磁盘寻道次数。

有关背景信息，请参阅[《大型超文本网络搜索引擎剖析》](https://research.google/pubs/the-anatomy-of-a-large-scale-hypertextual-web-search-engine/)中关于标题和锚文本处理的讨论 。

### 专业代码

某些对性能要求较高的调用点可能并不需要通用库提供的全部功能。在这种情况下，如果编写专门的代码能够提升性能，则应考虑编写专门的代码，而不是调用通用代码。

自定义直方图类的打印代码比 sprintf 快 4 倍。

这段代码对性能要求很高，因为它会在监控系统从各种服务器收集统计信息时被调用。

histogram_export.cc

```c++
void Histogram::PopulateBuckets(const string &prefix,
                                expvar::MapProto *const var) const {
                                ...
  for (int i = min_bucket; i <= max_bucket; ++i) {
    const double count = BucketCount(i);
    if (!export_empty_buckets && count == 0.0) continue;
    acc += count;
    // The label format of exported buckets for discrete histograms
    // specifies an inclusive upper bound, which is the same as in
    // the original Histogram implementation.  This format is not
    // applicable to non-discrete histograms, so a half-open interval
    // is used for them, with "_" instead of "-" as a separator to
    // make possible to distinguish the formats.
    string key =
        options_.export_cumulative_counts() ?
            StringPrintf("%.12g", boundaries_->BucketLimit(i)) :
        options_.discrete() ?
            StringPrintf("%.0f-%.0f",
                         ceil(boundaries_->BucketStart(i)),
                         ceil(boundaries_->BucketLimit(i)) - 1.0) :
            StringPrintf("%.12g_%.12g",
                         boundaries_->BucketStart(i),
                         boundaries_->BucketLimit(i));
    EscapeMapKey(&key);
    const double value = options_.export_cumulative_counts() ? acc : count;
    expvar::AddMapFloat(StrCat(prefix,
                               options_.export_bucket_key_prefix(),
                               key),
                        value * count_mult,
                        var);
  }
```

```c++
// Format "val" according to format.  If "need_escape" is true, then the
// format can produce output with a '.' in it, and the result will be escaped.
// If "need_escape" is false, then the caller guarantees that format is
// such that the resulting number will not have any '.' characters and
// therefore we can avoid calling EscapeKey.
// The function is free to use "*scratch" for scratch space if necessary,
// and the resulting StringPiece may point into "*scratch".
static StringPiece FormatNumber(const char* format,
                                bool need_escape,
                                double val, string* scratch) {
  // This routine is specialized to work with only a limited number of formats
  DCHECK(StringPiece(format) == "%.0f" || StringPiece(format) == "%.12g");

  scratch->clear();
  if (val == trunc(val) && val >= kint32min && val <= kint32max) {
    // An integer for which we can just use StrAppend
    StrAppend(scratch, static_cast<int32>(val));
    return StringPiece(*scratch);
  } else if (isinf(val)) {
    // Infinity, represent as just 'inf'.
    return StringPiece("inf", 3);
  } else {
    // Format according to "format", and possibly escape.
    StringAppendF(scratch, format, val);
    if (need_escape) {
      EscapeMapKey(scratch);
    } else {
      DCHECK(!StringPiece(*scratch).contains("."));
    }
    return StringPiece(*scratch);
  }
}
...
void Histogram::PopulateBuckets(const string &prefix,
                                expvar::MapProto *const var) const {
                                ...
  const string full_key_prefix = StrCat(prefix,
                                        options_.export_bucket_key_prefix());
  string key = full_key_prefix;  // Keys will start with "full_key_prefix".
  string start_scratch;
  string limit_scratch;
  const bool cumul_counts = options_.export_cumulative_counts();
  const bool discrete = options_.discrete();
  for (int i = min_bucket; i <= max_bucket; ++i) {
    const double count = BucketCount(i);
    if (!export_empty_buckets && count == 0.0) continue;
    acc += count;
    // The label format of exported buckets for discrete histograms
    // specifies an inclusive upper bound, which is the same as in
    // the original Histogram implementation.  This format is not
    // applicable to non-discrete histograms, so a half-open interval
    // is used for them, with "_" instead of "-" as a separator to
    // make possible to distinguish the formats.
    key.resize(full_key_prefix.size());  // Start with full_key_prefix.
    DCHECK_EQ(key, full_key_prefix);

    const double limit = boundaries_->BucketLimit(i);
    if (cumul_counts) {
      StrAppend(&key, FormatNumber("%.12g", true, limit, &limit_scratch));
    } else {
      const double start = boundaries_->BucketStart(i);
      if (discrete) {
        StrAppend(&key,
                  FormatNumber("%.0f", false, ceil(start), &start_scratch),
                  "-",
                  FormatNumber("%.0f", false, ceil(limit) - 1.0,
                               &limit_scratch));
      } else {
        StrAppend(&key,
                  FormatNumber("%.12g", true, start, &start_scratch),
                  "_",
                  FormatNumber("%.12g", true, limit, &limit_scratch));
      }
    }
    const double value = cumul_counts ? acc : count;

    // Add to map var
    expvar::AddMapFloat(key, value * count_mult, var);
  }
}
```

为 VLOG(1)、VLOG(2)、… 添加特殊功能，以提高速度并减小代码大小。

`VLOG`是代码库中广泛使用的一个宏。此更改避免了几乎每次调用时都传递一个额外的整数常量（如果调用处的日志级别是常量，而这种情况几乎总是如此，例如在 `log_level` 中`VLOG(1) << ...`），从而节省了代码空间。

vlog_is_on.h

```c++
class VLogSite final {
 public:
  ...
  bool IsEnabled(int level) {
    int stale_v = v_.load(std::memory_order_relaxed);
    if (ABSL_PREDICT_TRUE(level > stale_v)) {
      return false;
    }

    // We put everything other than the fast path, i.e. vlogging is initialized
    // but not on, behind an out-of-line function to reduce code size.
    return SlowIsEnabled(stale_v, level);
  }
  ...
 private:
  ...
  ABSL_ATTRIBUTE_NOINLINE  bool SlowIsEnabled(int stale_v, int level);
  ...
};
```

```c++
class VLogSite final {
 public:
  ...
  bool IsEnabled(int level) {
    int stale_v = v_.load(std::memory_order_relaxed);
    if (ABSL_PREDICT_TRUE(level > stale_v)) {
      return false;
    }

    // We put everything other than the fast path, i.e. vlogging is initialized
    // but not on, behind an out-of-line function to reduce code size.
    // "level" is almost always a call-site constant, so we can save a bit
    // of code space by special-casing for levels 1, 2, and 3.
#if defined(__has_builtin) && __has_builtin(__builtin_constant_p)
    if (__builtin_constant_p(level)) {
      if (level == 0) return SlowIsEnabled0(stale_v);
      if (level == 1) return SlowIsEnabled1(stale_v);
      if (level == 2) return SlowIsEnabled2(stale_v);
      if (level == 3) return SlowIsEnabled3(stale_v);
      if (level == 4) return SlowIsEnabled4(stale_v);
      if (level == 5) return SlowIsEnabled5(stale_v);
    }
#endif
    return SlowIsEnabled(stale_v, level);
    ...
 private:
  ...
  ABSL_ATTRIBUTE_NOINLINE  bool SlowIsEnabled(int stale_v, int level);
  ABSL_ATTRIBUTE_NOINLINE bool SlowIsEnabled0(int stale_v);
  ABSL_ATTRIBUTE_NOINLINE bool SlowIsEnabled1(int stale_v);
  ABSL_ATTRIBUTE_NOINLINE bool SlowIsEnabled2(int stale_v);
  ABSL_ATTRIBUTE_NOINLINE bool SlowIsEnabled3(int stale_v);
  ABSL_ATTRIBUTE_NOINLINE bool SlowIsEnabled4(int stale_v);
  ABSL_ATTRIBUTE_NOINLINE bool SlowIsEnabled5(int stale_v);
  ...
};
```

vlog_is_on.cc

```c++
bool VLogSite::SlowIsEnabled0(int stale_v) { return SlowIsEnabled(stale_v, 0); }
bool VLogSite::SlowIsEnabled1(int stale_v) { return SlowIsEnabled(stale_v, 1); }
bool VLogSite::SlowIsEnabled2(int stale_v) { return SlowIsEnabled(stale_v, 2); }
bool VLogSite::SlowIsEnabled3(int stale_v) { return SlowIsEnabled(stale_v, 3); }
bool VLogSite::SlowIsEnabled4(int stale_v) { return SlowIsEnabled(stale_v, 4); }
bool VLogSite::SlowIsEnabled5(int stale_v) { return SlowIsEnabled(stale_v, 5); }
```

尽可能用简单的前缀匹配替换 RE2 调用。

read_matcher.cc

```c++
enum MatchItemType {
  MATCH_TYPE_INVALID,
  MATCH_TYPE_RANGE,
  MATCH_TYPE_EXACT,
  MATCH_TYPE_REGEXP,
};
```

```c++
enum MatchItemType {
  MATCH_TYPE_INVALID,
  MATCH_TYPE_RANGE,
  MATCH_TYPE_EXACT,
  MATCH_TYPE_REGEXP,
  MATCH_TYPE_PREFIX,   // Special type for regexp ".*"
};
```

read_matcher.cc

```c++
p->type = MATCH_TYPE_REGEXP;
```

```c++
term.NonMetaPrefix().CopyToString(&p->prefix);
if (term.RegexpSuffix() == ".*") {
  // Special case for a regexp that matches anything, so we can
  // bypass RE2::FullMatch
  p->type = MATCH_TYPE_PREFIX;
} else {
  p->type = MATCH_TYPE_REGEXP;
```

请使用 StrCat 而不是 StringPrintf 来格式化 IP 地址。

ipaddress.cc

```c++
string IPAddress::ToString() const {
  char buf[INET6_ADDRSTRLEN];

  switch (address_family_) {
    case AF_INET:
      CHECK(inet_ntop(AF_INET, &addr_.addr4, buf, INET6_ADDRSTRLEN) != NULL);
      return buf;
    case AF_INET6:
      CHECK(inet_ntop(AF_INET6, &addr_.addr6, buf, INET6_ADDRSTRLEN) != NULL);
      return buf;
    case AF_UNSPEC:
      LOG(DFATAL) << "Calling ToString() on an empty IPAddress";
      return "";
    default:
      LOG(FATAL) << "Unknown address family " << address_family_;
  }
}
...
string IPAddressToURIString(const IPAddress& ip) {
  switch (ip.address_family()) {
    case AF_INET6:
      return StringPrintf("[%s]", ip.ToString().c_str());
    default:
      return ip.ToString();
  }
}
...
string SocketAddress::ToString() const {
  return IPAddressToURIString(host_) + StringPrintf(":%u", port_);
}
```

```c++
string IPAddress::ToString() const {
  char buf[INET6_ADDRSTRLEN];

  switch (address_family_) {
    case AF_INET: {
      uint32 addr = gntohl(addr_.addr4.s_addr);
      int a1 = static_cast<int>((addr >> 24) & 0xff);
      int a2 = static_cast<int>((addr >> 16) & 0xff);
      int a3 = static_cast<int>((addr >> 8) & 0xff);
      int a4 = static_cast<int>(addr & 0xff);
      return StrCat(a1, ".", a2, ".", a3, ".", a4);
    }
    case AF_INET6:
      CHECK(inet_ntop(AF_INET6, &addr_.addr6, buf, INET6_ADDRSTRLEN) != NULL);
      return buf;
    case AF_UNSPEC:
      LOG(DFATAL) << "Calling ToString() on an empty IPAddress";
      return "";
    default:
      LOG(FATAL) << "Unknown address family " << address_family_;
  }
}
...
string IPAddressToURIString(const IPAddress& ip) {
  switch (ip.address_family()) {
    case AF_INET6:
      return StrCat("[", ip.ToString(), "]");
    default:
      return ip.ToString();
  }
}
...
string SocketAddress::ToString() const {
  return StrCat(IPAddressToURIString(host_), ":", port_);
}
```

### 使用缓存避免重复工作

基于预先计算的大型序列化原型指纹的缓存。

dp_ops.cc

```c++
InputOutputMappingProto mapping_proto;
PLAQUE_OP_REQUIRES(
    mapping_proto.ParseFromStringPiece(GetAttrMappingProto(state)),
    absl::InternalError("Failed to parse InputOutputMappingProto"));
ParseMapping(mapping_proto);
```

```c++
uint64 mapping_proto_fp = GetAttrMappingProtoFp(state);
{
  absl::MutexLock l(&fp_to_iometa_mu);
  if (fp_to_iometa == nullptr) {
    fp_to_iometa =
        new absl::flat_hash_map<uint64, std::unique_ptr<ProgramIOMetadata>>;
  }
  auto it = fp_to_iometa->find(mapping_proto_fp);
  if (it != fp_to_iometa->end()) {
    io_metadata_ = it->second.get();
  } else {
    auto serial_proto = GetAttrMappingProto(state);
    DCHECK_EQ(mapping_proto_fp, Fingerprint(serial_proto));
    InputOutputMappingProto mapping_proto;
    PLAQUE_OP_REQUIRES(
        mapping_proto.ParseFromStringPiece(GetAttrMappingProto(state)),
        absl::InternalError("Failed to parse InputOutputMappingProto"));
    auto io_meta = ParseMapping(mapping_proto);
    io_metadata_ = io_meta.get();
    (*fp_to_iometa)[mapping_proto_fp] = std::move(io_meta);
  }
}
```

### 让编译器的工作更轻松

编译器可能难以优化多层抽象，因为它必须对代码的整体行为做出保守的假设，或者可能无法在速度和大小之间做出正确的权衡。应用程序员通常更了解系统的行为，可以通过重写代码使其在更低的层次上运行来帮助编译器。但是，只有在性能分析显示存在问题时才应这样做，因为编译器通常能够自行解决问题。查看性能关键例程生成的汇编代码可以帮助您了解编译器是否“正确”。Pprof 提供了一个非常有用的[显示方式，它将源代码与反汇编代码交错显示](https://github.com/google/pprof/blob/main/doc/README.md#annotated-source-code) ，并标注了性能数据。

一些可能有用的技巧：

1. 避免在热点函数中调用函数（允许编译器避免帧设置成本）。
2. 将执行缓慢过程的代码移到一个单独的尾调用函数中。
3. 在大量使用数据之前，先将少量数据复制到局部变量中。这样可以让编译器假定数据与其他数据不存在别名，从而可能改善自动向量化和寄存器分配。
4. 用手展开非常热的线圈。

通过将 absl::Span 替换为指向底层数组的原始指针来加快 ShapeUtil::ForEachState 的速度。

shape_util.h

```c++
struct ForEachState {
  ForEachState(const Shape& s, absl::Span<const int64_t> b,
               absl::Span<const int64_t> c, absl::Span<const int64_t> i);
  ~ForEachState();

  const Shape& shape;
  const absl::Span<const int64_t> base;
  const absl::Span<const int64_t> count;
  const absl::Span<const int64_t> incr;
```

```c++
struct ForEachState {
  ForEachState(const Shape& s, absl::Span<const int64_t> b,
               absl::Span<const int64_t> c, absl::Span<const int64_t> i);
  inline ~ForEachState() = default;

  const Shape& shape;
  // Pointers to arrays of the passed-in spans
  const int64_t* const base;
  const int64_t* const count;
  const int64_t* const incr;
```

手动展开 [循环冗余校验](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)(CRC) 计算循环。

crc.cc

```c++
void CRC32::Extend(uint64 *lo, uint64 *hi, const void *bytes, size_t length)
                      const {
                      ...
  // Process bytes 4 at a time
  while ((p + 4) <= e) {
    uint32 c = l ^ WORD(p);
    p += 4;
    l = this->table3_[c & 0xff] ^
        this->table2_[(c >> 8) & 0xff] ^
        this->table1_[(c >> 16) & 0xff] ^
        this->table0_[c >> 24];
  }

  // Process the last few bytes
  while (p != e) {
    int c = (l & 0xff) ^ *p++;
    l = this->table0_[c] ^ (l >> 8);
  }
  *lo = l;
}
```

```c++
void CRC32::Extend(uint64 *lo, uint64 *hi, const void *bytes, size_t length)
                      const {
                      ...
#define STEP {                                  \    uint32 c = l ^ WORD(p);                     \    p += 4;                                     \    l = this->table3_[c & 0xff] ^               \        this->table2_[(c >> 8) & 0xff] ^        \        this->table1_[(c >> 16) & 0xff] ^       \        this->table0_[c >> 24];                 \
}

  // Process bytes 16 at a time
  while ((e-p) >= 16) {
    STEP;
    STEP;
    STEP;
    STEP;
  }

  // Process bytes 4 at a time
  while ((p + 4) <= e) {
    STEP;
  }
#undef STEP  // Process the last few bytes
  while (p != e) {
    int c = (l & 0xff) ^ *p++;
    l = this->table0_[c] ^ (l >> 8);
  }
  *lo = l;
}
```

解析 Spanner 键时，一次处理四个字符。

1. 手动展开循环一次处理四个字符，而不是使用 memchr
  
2. 手动展开循环以查找名称的分隔部分
  
3. 要查找名称中用“#”分隔符分隔的各个部分，应该向后查找（而不是向前查找），因为名称的第一部分可能是其中最长的部分。
  

key.cc

```c++
void Key::InitSeps(const char* start) {
  const char* base = &rep_[0];
  const char* limit = base + rep_.size();
  const char* s = start;

  DCHECK_GE(s, base);
  DCHECK_LT(s, limit);

  for (int i = 0; i < 3; i++) {
    s = (const char*)memchr(s, '#', limit - s);
    DCHECK(s != NULL);
    seps_[i] = s - base;
    s++;
  }
}
```

```c++
inline const char* ScanBackwardsForSep(const char* base, const char* p) {
  while (p >= base + 4) {
    if (p[0] == '#') return p;
    if (p[-1] == '#') return p-1;
    if (p[-2] == '#') return p-2;
    if (p[-3] == '#') return p-3;
    p -= 4;
  }
  while (p >= base && *p != '#') p--;
  return p;
}

void Key::InitSeps(const char* start) {
  const char* base = &rep_[0];
  const char* limit = base + rep_.size();
  const char* s = start;

  DCHECK_GE(s, base);
  DCHECK_LT(s, limit);

  // We go backwards from the end of the string, rather than forwards,
  // since the directory name might be long and definitely doesn't contain
  // any '#' characters.
  const char* p = ScanBackwardsForSep(s, limit - 1);
  DCHECK(*p == '#');
  seps_[2] = p - base;
  p--;

  p = ScanBackwardsForSep(s, p);
  DCHECK(*p == '#');
  seps_[1] = p - base;
  p--;

  p = ScanBackwardsForSep(s, p);
  DCHECK(*p == '#');
  seps_[0] = p - base;
}
```

通过将 ABSL_LOG(FATAL) 转换为 ABSL_DCHECK(false) 来避免帧建立成本。

arena_cleanup.h

```c++
inline ABSL_ATTRIBUTE_ALWAYS_INLINE size_t Size(Tag tag) {
  if (!EnableSpecializedTags()) return sizeof(DynamicNode);

  switch (tag) {
    case Tag::kDynamic:
      return sizeof(DynamicNode);
    case Tag::kString:
      return sizeof(TaggedNode);
    case Tag::kCord:
      return sizeof(TaggedNode);
    default:
      ABSL_LOG(FATAL) << "Corrupted cleanup tag: " << static_cast<int>(tag);
      return sizeof(DynamicNode);
  }
}
```

```c++
inline ABSL_ATTRIBUTE_ALWAYS_INLINE size_t Size(Tag tag) {
  if (!EnableSpecializedTags()) return sizeof(DynamicNode);

  switch (tag) {
    case Tag::kDynamic:
      return sizeof(DynamicNode);
    case Tag::kString:
      return sizeof(TaggedNode);
    case Tag::kCord:
      return sizeof(TaggedNode);
    default:
      ABSL_DCHECK(false) << "Corrupted cleanup tag: " << static_cast<int>(tag);
      return sizeof(DynamicNode);
  }
}
```

### 降低统计数据收集成本

权衡统计数据和其他系统行为信息的效用与维护这些信息的成本。额外信息通常有助于人们理解和改进高层行为，但维护成本也可能很高。

无用的统计数据可以完全删除。

停止在 SelectServer 中维护有关警报和关闭数量的昂贵统计数据。

部分更改将设置警报的时间从 771 ns 减少到 271 ns。

selectserver.h

```c++
class SelectServer {
 public:
 ...
 protected:
  ...
  scoped_ptr<MinuteTenMinuteHourStat> num_alarms_stat_;
  ...
  scoped_ptr<MinuteTenMinuteHourStat> num_closures_stat_;
  ...
};
```

```c++
// Selectserver class
class SelectServer {
 ...
 protected:
 ...
};
```

/selectserver.cc

```c++
void SelectServer::AddAlarmInternal(Alarmer* alarmer,
                                    int offset_in_ms,
                                    int id,
                                    bool is_periodic) {
                                    ...
  alarms_->insert(alarm);
  num_alarms_stat_->IncBy(1);
  ...
}
```

```c++
void SelectServer::AddAlarmInternal(Alarmer* alarmer,
                                    int offset_in_ms,
                                    int id,
                                    bool is_periodic) {
                                    ...
  alarms_->Add(alarm);
  ...
}
```

/selectserver.cc

```c++
void SelectServer::RemoveAlarm(Alarmer* alarmer, int id) {
      ...
      alarms_->erase(alarm);
      num_alarms_stat_->IncBy(-1);
      ...
}
```

```c++
void SelectServer::RemoveAlarm(Alarmer* alarmer, int id) {
      ...
      alarms_->Remove(alarm);
      ...
}
```

通常，可以维护系统处理的部分元素（例如，RPC 请求、输入记录、用户）的统计信息或其他属性。许多子系统都采用这种方法（tcmalloc 分配跟踪、/requestz 状态页面、Dapper 示例）。

抽样时，应考虑在适当情况下降低抽样率。

仅保留部分文档信息请求的统计数据。

通过抽样，我们可以避免大多数请求涉及 39 个直方图和 MinuteTenMinuteHour 统计数据。

generic-leaf-stats.cc

```c++
... code that touches 39 histograms to update various stats on every request ...
```

```c++
// Add to the histograms periodically
if (TryLockToUpdateHistogramsDocInfo(docinfo_stats, bucket)) {
  // Returns true and grabs bucket->lock only if we should sample this
  // request for maintaining stats
  ... code that touches 39 histograms to update various stats ...
  bucket->lock.Unlock();
}
```

降低采样频率，加快采样决策速度。

这项更改将采样率从 1/10 降低到 1/32。此外，我们现在仅保留已采样事件的执行时间统计信息，并通过使用 2 的幂模数来加快采样决策。这段代码在 Google Meet 视频会议系统中的每个数据包上都会被调用，并且在 COVID 疫情爆发初期，由于用户迅速转向更多在线会议，需要进行性能优化以满足容量需求。

packet_executor.cc

```c++
class ScopedPerformanceMeasurement {
 public:
  explicit ScopedPerformanceMeasurement(PacketExecutor* packet_executor)
      : packet_executor_(packet_executor),
        tracer_(packet_executor->packet_executor_trace_threshold_,
                kClosureTraceName) {
    // ThreadCPUUsage is an expensive call. At the time of writing,
    // it takes over 400ns, or roughly 30 times slower than absl::Now,
    // so we sample only 10% of closures to keep the cost down.
    if (packet_executor->closures_executed_ % 10 == 0) {
      thread_cpu_usage_start_ = base::ThreadCPUUsage();
    }

    // Sample start time after potentially making the above expensive call,
    // so as not to pollute wall time measurements.
    run_start_time_ = absl::Now();
  }

  ~ScopedPerformanceMeasurement() {
```

```c++
ScopedPerformanceMeasurement::ScopedPerformanceMeasurement(
    PacketExecutor* packet_executor)
    : packet_executor_(packet_executor),
      tracer_(packet_executor->packet_executor_trace_threshold_,
              kClosureTraceName) {
  // ThreadCPUUsage is an expensive call. At the time of writing,
  // it takes over 400ns, or roughly 30 times slower than absl::Now,
  // so we sample only 1 in 32 closures to keep the cost down.
  if (packet_executor->closures_executed_ % 32 == 0) {
    thread_cpu_usage_start_ = base::ThreadCPUUsage();
  }

  // Sample start time after potentially making the above expensive call,
  // so as not to pollute wall time measurements.
  run_start_time_ = absl::Now();
}
```

packet_executor.cc

```c++
~ScopedPerformanceMeasurement() {
  auto run_end_time = absl::Now();
  auto run_duration = run_end_time - run_start_time_;

  if (thread_cpu_usage_start_.has_value()) {
  ...
  }

  closure_execution_time->Record(absl::ToInt64Microseconds(run_duration));
```

```c++
ScopedPerformanceMeasurement::~ScopedPerformanceMeasurement() {
  auto run_end_time = absl::Now();
  auto run_duration = run_end_time - run_start_time_;

  if (thread_cpu_usage_start_.has_value()) {
    ...
    closure_execution_time->Record(absl::ToInt64Microseconds(run_duration));
  }
```

基准测试结果：

```{.bench}
Run on (40 X 2793 MHz CPUs); 2020-03-24T20:08:19.991412535-07:00
CPU: Intel Ivybridge with HyperThreading (20 cores) dL1:32KB dL2:256KB dL3:25MB
Benchmark                                      Base (ns)    New (ns) Improvement
----------------------------------------------------------------------------
BM_PacketOverhead_mean                               224          85    +62.0%
```

### 避免在热代码路径上记录日志

即使语句的日志级别实际上不记录任何内容，日志语句的执行也可能代价高昂。例如，`ABSL_VLOG``x` 的实现至少需要一次加载和一次比较，这在热代码路径中可能会造成问题。此外，日志代码的存在可能会抑制编译器的优化。考虑完全从热代码路径中移除日志记录。

从内存分配器内部移除日志记录。

这只是更大变革中的一小部分。

gpu_bfc_allocator.cc

```c++
void GPUBFCAllocator::SplitChunk(...) {
  ...
  VLOG(6) << "Adding to chunk map: " << new_chunk->ptr;
  ...
}
...
void GPUBFCAllocator::DeallocateRawInternal(void* ptr) {
  ...
  VLOG(6) << "Chunk at " << c->ptr << " no longer in use";
  ...
}
```

```c++
void GPUBFCAllocator::SplitChunk(...) {
...
}
...
void GPUBFCAllocator::DeallocateRawInternal(void* ptr) {
...
}
```

预先计算是否在嵌套循环之外启用日志记录。

图像相似度.cc

```c++
for (int j = 0; j < output_subimage_size_y; j++) {
  int j1 = j - rad + output_to_integral_subimage_y;
  int j2 = j1 + 2 * rad + 1;
  // Create a pointer for this row's output, taking into account the offset
  // to the full image.
  double *image_diff_ptr = &(*image_diff)(j + min_j, min_i);

  for (int i = 0; i < output_subimage_size_x; i++) {
    ...
    if (VLOG_IS_ON(3)) {
    ...
    }
    ...
  }
}
```

```c++
const bool vlog_3 = DEBUG_MODE ? VLOG_IS_ON(3) : false;

for (int j = 0; j < output_subimage_size_y; j++) {
  int j1 = j - rad + output_to_integral_subimage_y;
  int j2 = j1 + 2 * rad + 1;
  // Create a pointer for this row's output, taking into account the offset
  // to the full image.
  double *image_diff_ptr = &(*image_diff)(j + min_j, min_i);

  for (int i = 0; i < output_subimage_size_x; i++) {
    ...
    if (vlog_3) {
    ...
    }
  }
}
```

```{.bench}
Run on (40 X 2801 MHz CPUs); 2016-05-16T15:55:32.250633072-07:00
CPU: Intel Ivybridge with HyperThreading (20 cores) dL1:32KB dL2:256KB dL3:25MB
Benchmark                          Base (ns)  New (ns) Improvement
------------------------------------------------------------------
BM_NCCPerformance/16                   29104     26372     +9.4%
BM_NCCPerformance/64                  473235    425281    +10.1%
BM_NCCPerformance/512               30246238  27622009     +8.7%
BM_NCCPerformance/1k              125651445  113361991     +9.8%
BM_NCCLimitedBoundsPerformance/16       8314      7498     +9.8%
BM_NCCLimitedBoundsPerformance/64     143508    132202     +7.9%
BM_NCCLimitedBoundsPerformance/512   9335684   8477567     +9.2%
BM_NCCLimitedBoundsPerformance/1k   37223897  34201739     +8.1%
```

预先计算是否启用日志记录，并在辅助例程中使用结果。

periodic_call.cc

```c++
  VLOG(1) << Logid()
          << "MaybeScheduleAlarmAtNextTick. Time until next real time: "
          << time_until_next_real_time;
          ...
  uint64 next_virtual_time_ms =
      next_virtual_time_ms_ - num_ticks * kResolutionMs;
  CHECK_GE(next_virtual_time_ms, 0);
  ScheduleAlarm(now, delay, next_virtual_time_ms);
}

void ScheduleNextAlarm(uint64 current_virtual_time_ms)
    ABSL_EXCLUSIVE_LOCKS_REQUIRED(mutex_) {
  if (calls_.empty()) {
    VLOG(1) << Logid() << "No calls left, entering idle mode";
    next_real_time_ = absl::InfiniteFuture();
    return;
  }
  uint64 next_virtual_time_ms = FindNextVirtualTime(current_virtual_time_ms);
  auto delay =
      absl::Milliseconds(next_virtual_time_ms - current_virtual_time_ms);
  ScheduleAlarm(GetClock().TimeNow(), delay, next_virtual_time_ms);
}

// An alarm scheduled by this function supersedes all previously scheduled
// alarms. This is ensured through `scheduling_sequence_number_`.
void ScheduleAlarm(absl::Time now, absl::Duration delay,
                   uint64 virtual_time_ms)
    ABSL_EXCLUSIVE_LOCKS_REQUIRED(mutex_) {
  next_real_time_ = now + delay;
  next_virtual_time_ms_ = virtual_time_ms;
  ++ref_count_;  // The Alarm holds a reference.
  ++scheduling_sequence_number_;
  VLOG(1) << Logid() << "ScheduleAlarm. Time : "
          << absl::FormatTime("%M:%S.%E3f", now, absl::UTCTimeZone())
          << ", delay: " << delay << ", virtual time: " << virtual_time_ms          << ", refs: " << ref_count_          << ", seq: " << scheduling_sequence_number_          << ", executor: " << executor_;

  executor_->AddAfter(
      delay, new Alarm(this, virtual_time_ms, scheduling_sequence_number_));
}
```

```c++
  const bool vlog_1 = VLOG_IS_ON(1);

  if (vlog_1) {
    VLOG(1) << Logid()
            << "MaybeScheduleAlarmAtNextTick. Time until next real time: "
            << time_until_next_real_time;
  }
  ...
  uint64 next_virtual_time_ms =
      next_virtual_time_ms_ - num_ticks * kResolutionMs;
  CHECK_GE(next_virtual_time_ms, 0);
  ScheduleAlarm(now, delay, next_virtual_time_ms, vlog_1);
}

void ScheduleNextAlarm(uint64 current_virtual_time_ms, bool vlog_1)
    ABSL_EXCLUSIVE_LOCKS_REQUIRED(mutex_) {
  if (calls_.empty()) {
    if (vlog_1) {
      VLOG(1) << Logid() << "No calls left, entering idle mode";
    }
    next_real_time_ = absl::InfiniteFuture();
    return;
  }
  uint64 next_virtual_time_ms = FindNextVirtualTime(current_virtual_time_ms);
  auto delay =
      absl::Milliseconds(next_virtual_time_ms - current_virtual_time_ms);
  ScheduleAlarm(GetClock().TimeNow(), delay, next_virtual_time_ms, vlog_1);
}

// An alarm scheduled by this function supersedes all previously scheduled
// alarms. This is ensured through `scheduling_sequence_number_`.
void ScheduleAlarm(absl::Time now, absl::Duration delay,
                   uint64 virtual_time_ms,
                   bool vlog_1)
    ABSL_EXCLUSIVE_LOCKS_REQUIRED(mutex_) {
  next_real_time_ = now + delay;
  next_virtual_time_ms_ = virtual_time_ms;
  ++ref_count_;  // The Alarm holds a reference.
  ++scheduling_sequence_number_;
  if (vlog_1) {
    VLOG(1) << Logid() << "ScheduleAlarm. Time : "
            << absl::FormatTime("%M:%S.%E3f", now, absl::UTCTimeZone())
            << ", delay: " << delay << ", virtual time: " << virtual_time_ms            << ", refs: " << ref_count_            << ", seq: " << scheduling_sequence_number_            << ", executor: " << executor_;
  }

  executor_->AddAfter(
      delay, new Alarm(this, virtual_time_ms, scheduling_sequence_number_));
}
```

## 代码大小考虑因素

性能不仅仅体现在运行时速度上。有时，软件选择对生成代码大小的影响也值得考虑。代码体积过大意味着编译和链接时间更长、二进制文件臃肿、内存占用更高、缓存压力更大，以及对微架构结构（例如分支预测器等）产生其他负面影响。在编写将在多处使用的底层库代码，或者编写预期会被实例化为多种不同类型的模板代码时，考虑这些问题尤为重要。

用于减少代码体积的有效技术在不同的编程语言中差异很大。以下是我们发现的一些对 C++ 代码（C++ 代码容易过度使用模板和内联）有用的技术。

### 修剪常用内联代码

函数调用与内联相结合可以显著减小代码大小。

加快 TF_CHECK_OK 的运行速度。

避免创建 Ok 对象，并通过在代码外部对致命错误消息进行复杂的格式化（而不是在每个调用点都进行格式化）来节省代码空间。

状态.h

```c++
#define TF_CHECK_OK(val) CHECK_EQ(::tensorflow::Status::OK(), (val))
#define TF_QCHECK_OK(val) QCHECK_EQ(::tensorflow::Status::OK(), (val))
```

```c++
extern tensorflow::string* TfCheckOpHelperOutOfLine(
    const ::tensorflow::Status& v, const char* msg);
inline tensorflow::string* TfCheckOpHelper(::tensorflow::Status v,
                                           const char* msg) {
  if (v.ok()) return nullptr;
  return TfCheckOpHelperOutOfLine(v, msg);
}
#define TF_CHECK_OK(val)                                           \  while (tensorflow::string* _result = TfCheckOpHelper(val, #val)) \
  LOG(FATAL) << *(_result)
#define TF_QCHECK_OK(val)                                          \  while (tensorflow::string* _result = TfCheckOpHelper(val, #val)) \
  LOG(QFATAL) << *(_result)
```

status.cc

```c++
string* TfCheckOpHelperOutOfLine(const ::tensorflow::Status& v,
                                 const char* msg) {
  string r("Non-OK-status: ");
  r += msg;
  r += " status: ";
  r += v.ToString();
  // Leaks string but this is only to be used in a fatal error message
  return new string(r);
}
```

将每个 RETURN_IF_ERROR 调用点的代码缩减 79 字节。

1. 添加了仅供 RETURN_IF_ERROR 使用的特殊适配器类。
2. 不要在 RETURN_IF_ERROR 的快速路径上构造/销毁 StatusBuilder。
3. 不要内联某些 StatusBuilder 方法，因为它们现在在快速路径中不再需要了。
4. 避免不必要的状态调用。

将 CHECK_GE 的性能提高 4.5 倍，并将代码大小从 125 字节缩小到 77 字节。

logging.h

```c++
struct CheckOpString {
  CheckOpString(string* str) : str_(str) { }
  ~CheckOpString() { delete str_; }
  operator bool() const { return str_ == NULL; }
  string* str_;
};
...
#define DEFINE_CHECK_OP_IMPL(name, op) \  template <class t1, class t2> \  inline string* Check##name##Impl(const t1& v1, const t2& v2, \
                                   const char* names) { \    if (v1 op v2) return NULL; \    else return MakeCheckOpString(v1, v2, names); \  } \  string* Check##name##Impl(int v1, int v2, const char* names);
DEFINE_CHECK_OP_IMPL(EQ, ==)
DEFINE_CHECK_OP_IMPL(NE, !=)
DEFINE_CHECK_OP_IMPL(LE, <=)
DEFINE_CHECK_OP_IMPL(LT, < )
DEFINE_CHECK_OP_IMPL(GE, >=)
DEFINE_CHECK_OP_IMPL(GT, > )
#undef DEFINE_CHECK_OP_IMPL
```

```c++
struct CheckOpString {
  CheckOpString(string* str) : str_(str) { }
  // No destructor: if str_ is non-NULL, we're about to LOG(FATAL),
  // so there's no point in cleaning up str_.
  operator bool() const { return str_ == NULL; }
  string* str_;
};
...
extern string* MakeCheckOpStringIntInt(int v1, int v2, const char* names);

template<int, int>
string* MakeCheckOpString(const int& v1, const int& v2, const char* names) {
  return MakeCheckOpStringIntInt(v1, v2, names);
}
...
#define DEFINE_CHECK_OP_IMPL(name, op) \  template <class t1, class t2> \  inline string* Check##name##Impl(const t1& v1, const t2& v2, \
                                   const char* names) { \    if (v1 op v2) return NULL; \    else return MakeCheckOpString(v1, v2, names); \  } \  inline string* Check##name##Impl(int v1, int v2, const char* names) { \
    if (v1 op v2) return NULL; \    else return MakeCheckOpString(v1, v2, names); \  }
DEFINE_CHECK_OP_IMPL(EQ, ==)
DEFINE_CHECK_OP_IMPL(NE, !=)
DEFINE_CHECK_OP_IMPL(LE, <=)
DEFINE_CHECK_OP_IMPL(LT, < )
DEFINE_CHECK_OP_IMPL(GE, >=)
DEFINE_CHECK_OP_IMPL(GT, > )
#undef DEFINE_CHECK_OP_IMPL
```

logging.cc

```c++
string* MakeCheckOpStringIntInt(int v1, int v2, const char* names) {
  strstream ss;
  ss << names << " (" << v1 << " vs. " << v2 << ")";
  return new string(ss.str(), ss.pcount());
}
```

### 符合护理要求

内联通常可以提高性能，但有时它会增加代码大小，而没有相应的性能提升（在某些情况下，由于指令缓存压力增加，甚至会导致性能下降）。

减少TensorFlow中的内联。

此次更改停止了对许多非性能敏感型函数（例如，错误处理路径和操作注册代码）的内联。此外，一些性能敏感型函数的慢速路径被移至非内联函数中。

这些更改将典型二进制文件中 TensorFlow 符号的大小减少了 12.2%（从 8814545 字节减少到 7740233 字节）。

协议缓冲区库变更。对于长度≥128字节的消息，避免使用昂贵的内联代码空间进行编码，而是调用共享的外部例程。

不仅可以减小重要大型二进制文件的大小，而且还能提高运行速度。

单个大型二进制文件中，大量内联例程每行生成的代码字节数。第一个数字表示特定源代码行生成的总字节数，包括该代码所有内联位置。

前：

```c++
.           0   1825 template <typename MessageType>
.           0   1826 inline uint8* WireFormatLite::InternalWriteMessage(
.           0   1827     int field_number, const MessageType& value, uint8* target,
.           0   1828     io::EpsCopyOutputStream* stream) {
>>>    389246   1829   target = WriteTagToArray(field_number, WIRETYPE_LENGTH_DELIMITED, target);
>>>   5454640   1830   target = io::CodedOutputStream::WriteVarint32ToArray(
>>>    337837   1831       static_cast<uint32>(value.GetCachedSize()), target);
>>>   1285539   1832   return value._InternalSerialize(target, stream);
.           0   1833 }
```

更改后的代码大小输出如下所示：

```c++
.           0   1825 template <typename MessageType>
.           0   1826 inline uint8* WireFormatLite::InternalWriteMessage(
.           0   1827     int field_number, const MessageType& value, uint8* target,
.           0   1828     io::EpsCopyOutputStream* stream) {
>>>    450612   1829   target = WriteTagToArray(field_number, WIRETYPE_LENGTH_DELIMITED, target);
>>       9609   1830   target = io::CodedOutputStream::WriteVarint32ToArrayOutOfLine(
>>>    434668   1831       static_cast<uint32>(value.GetCachedSize()), target);
>>>   1597394   1832   return value._InternalSerialize(target, stream);
.           0   1833 }
```

coded_stream.h

```c++
class PROTOBUF_EXPORT CodedOutputStream {
  ...
  // Like WriteVarint32()  but writing directly to the target array, and with the
  // less common-case paths being out of line rather than inlined.
  static uint8* WriteVarint32ToArrayOutOfLine(uint32 value, uint8* target);
  ...
};
...
inline uint8* CodedOutputStream::WriteVarint32ToArrayOutOfLine(uint32 value,
                                                               uint8* target) {
  target[0] = static_cast<uint8>(value);
  if (value < 0x80) {
    return target + 1;
  } else {
    return WriteVarint32ToArrayOutOfLineHelper(value, target);
  }
}
```

coded_stream.cc

```c++
uint8* CodedOutputStream::WriteVarint32ToArrayOutOfLineHelper(uint32 value,
                                                              uint8* target) {
  DCHECK_GE(value, 0x80);
  target[0] |= static_cast<uint8>(0x80);
  value >>= 7;
  target[1] = static_cast<uint8>(value);
  if (value < 0x80) {
    return target + 2;
  }
  target += 2;
  do {
    // Turn on continuation bit in the byte we just wrote.
    target[-1] |= static_cast<uint8>(0x80);
    value >>= 7;
    *target = static_cast<uint8>(value);
    ++target;
  } while (value >= 0x80);
  return target;
}
```

减少 absl::flat_hash_set 和 absl::flat_hash_map 代码的大小。

1. 将不依赖于特定哈希表类型的代码提取到通用（非内联）函数中。
2. 请谨慎放置 ABSL_ATTRIBUTE_NOINLINE 指令。
3. 一些慢速路径偏离了轨道。

将某些大型二进制文件的大小减少约 0.5%。

不使用 protobuf 区域时，不要内联字符串的分配和释放。

public/arenastring.h

```c++
  if (IsDefault(default_value)) {
    std::string* new_string = new std::string();
    tagged_ptr_.Set(new_string);
    return new_string;
  } else {
    return UnsafeMutablePointer();
  }
}
```

```c++
  if (IsDefault(default_value)) {
    return SetAndReturnNewString();
  } else {
    return UnsafeMutablePointer();
  }
}
```

internal/arenastring.cc

```c++
std::string* ArenaStringPtr::SetAndReturnNewString() {
  std::string* new_string = new std::string();
  tagged_ptr_.Set(new_string);
  return new_string;
}
```

避免内联某些例程。创建接受“const char*”而不是“const std::string&”的例程变体，以避免在每个调用点都编写 std::string 构造代码。

op.h

```c++
class OpDefBuilderWrapper {
 public:
  explicit OpDefBuilderWrapper(const char name[]) : builder_(name) {}
  OpDefBuilderWrapper& Attr(std::string spec) {
    builder_.Attr(std::move(spec));
    return *this;
  }
  OpDefBuilderWrapper& Input(std::string spec) {
    builder_.Input(std::move(spec));
    return *this;
  }
  OpDefBuilderWrapper& Output(std::string spec) {
    builder_.Output(std::move(spec));
    return *this;
  }
```

```c++
class OpDefBuilderWrapper {
 public:
  explicit OpDefBuilderWrapper(const char name[]) : builder_(name) {}
  OpDefBuilderWrapper& Attr(std::string spec) {
    builder_.Attr(std::move(spec));
    return *this;
  }
  OpDefBuilderWrapper& Attr(const char* spec) TF_ATTRIBUTE_NOINLINE {
    return Attr(std::string(spec));
  }
  OpDefBuilderWrapper& Input(std::string spec) {
    builder_.Input(std::move(spec));
    return *this;
  }
  OpDefBuilderWrapper& Input(const char* spec) TF_ATTRIBUTE_NOINLINE {
    return Input(std::string(spec));
  }
  OpDefBuilderWrapper& Output(std::string spec) {
    builder_.Output(std::move(spec));
    return *this;
  }
  OpDefBuilderWrapper& Output(const char* spec) TF_ATTRIBUTE_NOINLINE {
    return Output(std::string(spec));
  }
```

### 减少模板实例化

模板代码在实例化时可以针对模板参数的每种可能组合进行复制。

将模板参数替换为常规参数。

修改了一个基于布尔值的大型例程，使其将该布尔值作为额外参数传递。（该布尔值仅使用一次，用于在两个字符串常量中选择一个，因此运行时检查即可。）这使得该大型例程的实例化次数从 287 次减少到 143 次。

分片工具操作.cc

```c++
template <bool Split>
Status GetAndValidateAttributes(OpKernelConstruction* ctx,
                                std::vector<int32>& num_partitions,
                                int& num_slices, std::vector<int32>& paddings,
                                bool& has_paddings) {
  absl::string_view num_partitions_attr_name =
      Split ? kNumSplitsAttrName : kNumConcatsAttrName;
      ...
  return OkStatus();
}
```

```c++
Status GetAndValidateAttributes(bool split, OpKernelConstruction* ctx,
                                std::vector<int32>& num_partitions,
                                int& num_slices, std::vector<int32>& paddings,
                                bool& has_paddings) {
  absl::string_view num_partitions_attr_name =
      split ? kNumSplitsAttrName : kNumConcatsAttrName;
      ...
  return OkStatus();
}
```

将模板化构造函数中的冗余代码移至非模板化的共享基类构造函数中。

同时将模板实例化次数从每个组合一个实例化次数减少 `<T, Device, Rank>`到每个`<T>`和每个组合一个实例化次数`<Rank>`。

分片工具操作.cc

```c++
template <typename Device, typename T>
class XlaSplitNDBaseOp : public OpKernel {
 public:
  explicit XlaSplitNDBaseOp(OpKernelConstruction* ctx) : OpKernel(ctx) {
    OP_REQUIRES_OK(
        ctx, GetAndValidateAttributes(/*split=*/true, ctx, num_splits_,
                                      num_slices_, paddings_, has_paddings_));
  }
```

```c++
// Shared base class to save code space
class XlaSplitNDShared : public OpKernel {
 public:
  explicit XlaSplitNDShared(OpKernelConstruction* ctx) TF_ATTRIBUTE_NOINLINE      : OpKernel(ctx),
        num_slices_(1),
        has_paddings_(false) {
    GetAndValidateAttributes(/*split=*/true, ctx, num_splits_, num_slices_,
                             paddings_, has_paddings_);
  }
```

减少 absl::flat_hash_set 和 absl::flat_hash_map 生成的代码大小。

- 将不依赖于特定哈希表类型的代码提取到通用（非内联）函数中。
- 请谨慎放置 ABSL_ATTRIBUTE_NOINLINE 指令。
- 把一些慢速路径移出轨道。

### 减少集装箱作业

考虑 map 和其他容器操作的影响，因为每次调用此类操作都可能产生大量生成的代码。

将连续多次用于初始化表情符号哈希表的映射插入调用，合并成一次批量插入操作（库中链接的 188KB 文本被压缩到 360 字节）。😊

textfallback_init.h

```c++
inline void AddEmojiFallbacks(TextFallbackMap *map) {
  (*map)[0xFE000] = &kFE000;
  (*map)[0xFE001] = &kFE001;
  (*map)[0xFE002] = &kFE002;
  (*map)[0xFE003] = &kFE003;
  (*map)[0xFE004] = &kFE004;
  (*map)[0xFE005] = &kFE005;
  ...
  (*map)[0xFEE7D] = &kFEE7D;
  (*map)[0xFEEA0] = &kFEEA0;
  (*map)[0xFE331] = &kFE331;
};
```

```c++
inline void AddEmojiFallbacks(TextFallbackMap *map) {
#define PAIR(x) {0x##x, &k##x}
  // clang-format off
  map->insert({
    PAIR(FE000),
    PAIR(FE001),
    PAIR(FE002),
    PAIR(FE003),
    PAIR(FE004),
    PAIR(FE005),
    ...
    PAIR(FEE7D),
    PAIR(FEEA0),
    PAIR(FE331)});
  // clang-format on
#undef PAIR
};
```

停止对大量使用 InlinedVector 操作的用户进行内联操作。

将原本内联的很长的例程从 .h 文件移到了 .cc 文件（内联此例程并没有带来实际的性能提升）。

reduction_ops_common.h

```c++
Status Simplify(const Tensor& data, const Tensor& axis,
                const bool keep_dims) {
  ... Eighty line routine body ...
}
```

```c++
Status Simplify(const Tensor& data, const Tensor& axis, const bool keep_dims);
```

## 并行化和同步

### 利用并行性

现代计算机拥有众多核心，但这些核心往往未能得到充分利用。因此，并行处理可以显著加快耗时任务的完成速度。最常见的方法是并行处理不同的任务，并在完成后合并结果。通常，为了避免为每个任务支付并行运行的成本，会先将任务分成多个批次。

四路并行化可将编码标记的速度提高约 3.6 倍。

blocked-token-coder.cc

```c++
MutexLock l(&encoder_threads_lock);
if (encoder_threads == NULL) {
  encoder_threads = new ThreadPool(NumCPUs());
  encoder_threads->SetStackSize(262144);
  encoder_threads->StartWorkers();
}
encoder_threads->Add
    (NewCallback(this,
                 &BlockedTokenEncoder::EncodeRegionInThread,
                 region_tokens, N, region,
                 stats,
                 controller_->GetClosureWithCost
                 (NewCallback(&DummyCallback), N)));
```

并行化使解码性能提升了 5 倍。

coding.cc

```c++
for (int c = 0; c < clusters->size(); c++) {
  RET_CHECK_OK(DecodeBulkForCluster(...);
}
```

```c++
struct SubTask {
  absl::Status result;
  absl::Notification done;
};

std::vector<SubTask> tasks(clusters->size());
for (int c = 0; c < clusters->size(); c++) {
  options_.executor->Schedule([&, c] {
    tasks[c].result = DecodeBulkForCluster(...);
    tasks[c].done.Notify();
  });
}
for (int c = 0; c < clusters->size(); c++) {
  tasks[c].done.WaitForNotification();
}
for (int c = 0; c < clusters->size(); c++) {
  RETURN_IF_ERROR(tasks[c].result);
}
```

应仔细评估对系统性能的影响——如果没有空闲的 CPU，或者内存带宽已饱和，并行化可能不会有帮助，甚至可能有害。

### 分期锁定收购

避免使用细粒度锁来降低热路径中互斥锁操作的成本。注意：只有在更改不会增加锁争用的情况下才应这样做。

只需获取一次锁即可释放整个查询节点树，而无需为树中的每个节点重新获取锁。

mustang-query.cc

```c++
// Pool of query nodes
ThreadSafeFreeList<MustangQuery> pool_(256);
...
void MustangQuery::Release(MustangQuery* node) {
  if (node == NULL)
    return;
  for (int i=0; i < node->children_->size(); ++i)
    Release((*node->children_)[i]);
  node->children_->clear();
  pool_.Delete(node);
}
```

```c++
// Pool of query nodes
Mutex pool_lock_;
FreeList<MustangQuery> pool_(256);
...
void MustangQuery::Release(MustangQuery* node) {
  if (node == NULL)
    return;
  MutexLock l(&pool_lock_);
  ReleaseLocked(node);
}

void MustangQuery::ReleaseLocked(MustangQuery* node) {
#ifndef NDEBUG  pool_lock_.AssertHeld();
#endif
  if (node == NULL)
    return;
  for (int i=0; i < node->children_->size(); ++i)
    ReleaseLocked((*node->children_)[i]);
  node->children_->clear();
  pool_.Delete(node);
}
```

### 关键部分要简短

避免在关键代码段内执行耗时的操作。尤其要注意那些看似无害的代码，它们可能正在进行远程过程调用 (RPC) 或访问文件。

减少临界区中访问的缓存行数。

仔细调整数据结构可以显著减少访问的缓存行数，并将机器学习训练运行的性能提高 3.3%。

1. 预先计算一些每个节点类型的属性作为 NodeItem 数据结构中的位，这意味着我们可以避免在临界区中对出边访问 Node* 对象。
2. 修改 ExecutorState::ActivateNodes，使其对每个出边使用目标节点的 NodeItem，而不是访问 *item->node 对象中的字段。通常这意味着我们总共只需要访问 1 或 2 行缓存即可访问所需的边数据（`~2 + O(num_outgoing edges)` 对于使用多个核心执行的大型图，TLB 压力也会降低）。

持有互斥锁时避免使用 RPC。

trainer.cc

```c++
{
  // Notify the parameter server that we are starting.
  MutexLock l(&lock_);
  model_ = model;
  MaybeRecordProgress(last_global_step_);
}
```

```c++
bool should_start_record_progress = false;
int64 step_for_progress = -1;
{
  // Notify the parameter server that we are starting.
  MutexLock l(&lock_);
  model_ = model;
  should_start_record_progress = ShouldStartRecordProgress();
  step_for_progress = last_global_step_;
}
if (should_start_record_progress) {
  StartRecordProgress(step_for_progress);
}
```

此外，还要注意在 Mutex 解锁之前运行的昂贵析构函数（当 Mutex 解锁由`~MutexUnlock`. 触发时，这种情况经常发生）。在 MutexLock 之前声明具有昂贵析构函数的对象可能会有所帮助（假设它是线程安全的）。

### 通过分片减少争用

有时，对于受互斥锁保护且竞争激烈的数据结构，可以安全地将其拆分为多个分片，每个分片使用自己的互斥锁。（注意：这要求不同分片之间不存在跨分片不变式。）

将缓存分片 16 次，在多线程负载下可将吞吐量提高约 2 倍。

cache.cc

```c++
class ShardedLRUCache : public Cache {
 private:
  LRUCache shard_[kNumShards];
  port::Mutex id_mutex_;
  uint64_t last_id_;

  static inline uint32_t HashSlice(const Slice& s) {
    return Hash(s.data(), s.size(), 0);
  }

  static uint32_t Shard(uint32_t hash) {
    return hash >> (32 - kNumShardBits);
  }
  ...
  virtual Handle* Lookup(const Slice& key) {
    const uint32_t hash = HashSlice(key);
    return shard_[Shard(hash)].Lookup(key, hash);
  }
```

用于跟踪调用的分片跨接数据结构。

transaction_manager.cc

```c++
absl::MutexLock l(&active_calls_in_mu_);
ActiveCallMap::const_iterator iter = active_calls_in_.find(m->tid());
if (iter != active_calls_in_.end()) {
  iter->second.ExtractElements(&m->tmp_calls_);
}
```

```c++
ActiveCalls::LockedShard shard(active_calls_in_, m->tid());
const ActiveCallMap& active_calls_map = shard.active_calls_map();
ActiveCallMap::const_iterator iter = active_calls_map.find(m->tid());
if (iter != active_calls_map.end()) {
  iter->second.ExtractElements(&m->tmp_calls_);
}
```

如果所涉及的数据结构是映射，请考虑改用并发哈希映射实现。

谨慎使用分片选择信息。例如，如果您使用哈希值的某些位进行分片选择，而这些位之后又被再次使用，那么后一次使用可能会性能下降，因为它会遇到哈希值分布不均的情况。

修复用于分片选择的信息，以防止哈希表问题。

netmon_map_impl.h

```c++
ConnectionBucket* GetBucket(Index index) {
  // Rehash the hash to make sure we are not partitioning the buckets based on
  // the original hash. If num_buckets_ is a power of 2 that would drop the
  // entropy of the buckets.
  size_t original_hash = absl::Hash<Index>()(index);
  int hash = absl::Hash<size_t>()(original_hash) % num_buckets_;
  return &buckets_[hash];
}
```

```c++
ConnectionBucket* GetBucket(Index index) {
  absl::Hash<std::pair<Index, size_t>> hasher{};
  // Combine the hash with 42 to prevent shard selection using the same bits
  // as the underlying hashtable.
  return &buckets_[hasher({index, 42}) % num_buckets_];
}
```

分片跨接器数据结构用于跟踪调用。

此 CL 将 ActiveCallMap 划分为 64 个分片。每个分片都由一个独立的互斥锁保护。给定的事务将被映射到唯一一个分片。新增了一个接口 LockedShard(tid)，用于以线程安全的方式访问事务的 ActiveCallMap。用法示例：

transaction_manager.cc

```c++
{
  absl::MutexLock l(&active_calls_in_mu_);
  delayed_locks_timer_ring_.Add(delayed_locks_flush_time_ms, tid);
}
```

```c++
{
  ActiveCalls::LockedShard shard(active_calls_in_, tid);
  shard.delayed_locks_timer_ring().Add(delayed_locks_flush_time_ms, tid);
}
```

结果显示，使用 8192 根光纤运行基准测试时，整体运行时间减少了 69%。

```{.old}
Benchmark                   Time(ns)        CPU(ns)     Iterations
------------------------------------------------------------------
BM_ActiveCalls/8k        11854633492     98766564676            10
BM_ActiveCalls/16k       26356203552    217325836709            10
```

```{.new}
Benchmark                   Time(ns)        CPU(ns)     Iterations
------------------------------------------------------------------
BM_ActiveCalls/8k         3696794642     39670670110            10
BM_ActiveCalls/16k        7366284437     79435705713            10
```

### SIMD 指令

[探索使用现代 CPU 上可用的SIMD](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data)指令一次处理多个项目是否 可以提高速度（例如，请参阅 下面的[批量操作](https://abseil.io/fast/hints.html#bulk-operations)`absl::flat_hash_map`部分中的讨论 ）。[](https://abseil.io/fast/hints.html#bulk-operations)

### 减少虚假分享

如果不同的线程访问不同的可变数据，可以考虑将不同的数据项放在不同的缓存行上，例如，在 C++ 中使用 `cache_line``alignas` 指令。但是，这些指令很容易被误用，并且可能会显著增加对象的大小，因此务必确保性能测试结果能够证明其合理性。

将经常发生更改的字段与其他字段隔离到不同的缓存行中。

直方图.h

```c++
HistogramOptions options_;
...
internal::HistogramBoundaries *boundaries_;
...
std::vector<double> buckets_;

double min_;             // Minimum.
double max_;             // Maximum.
double count_;           // Total count of occurrences.
double sum_;             // Sum of values.
double sum_of_squares_;  // Sum of squares of values.
...
RegisterVariableExporter *exporter_;
```

```c++
  HistogramOptions options_;
  ...
  internal::HistogramBoundaries *boundaries_;
  ...
  RegisterVariableExporter *exporter_;
  ...
  // Place the following fields in a dedicated cacheline as they are frequently
  // mutated, so we can avoid potential false sharing.
  ...
#ifndef SWIG  alignas(ABSL_CACHELINE_SIZE)
#endif
  std::vector<double> buckets_;

  double min_;             // Minimum.
  double max_;             // Maximum.
  double count_;           // Total count of occurrences.
  double sum_;             // Sum of values.
  double sum_of_squares_;  // Sum of squares of values.
```

### 减少上下文切换的频率

小工作项直接在设备线程池中处理，而不是在设备线程池中处理。

cast_op.cc

```c++
template <typename Device, typename Tout, typename Tin>
void CastMaybeInline(const Device& d, typename TTypes<Tout>::Flat o,
                     typename TTypes<Tin>::ConstFlat i) {
  if (o.size() * (sizeof(Tin) + sizeof(Tout)) < 16384) {
    // Small cast on a CPU: do inline
    o = i.template cast<Tout>();
  } else {
    o.device(d) = i.template cast<Tout>();
  }
}
```

### 使用缓冲通道进行流水线作业

通道可以是无缓冲的，这意味着写入操作会阻塞，直到读取操作准备好读取数据项。无缓冲通道在用于同步时非常有用，但在用于提高并行性时则不然。

### 考虑无锁方法

有时，无锁数据结构比传统的互斥锁保护数据结构更具优势。然而，直接操作原子变量可能很[危险](https://abseil.io/docs/cpp/atomic_danger)。最好使用更高层次的抽象。

使用无锁映射来管理 RPC 通道缓存。

RPC存根缓存中的条目每秒被读取数千次，但很少被修改。切换到合适的无锁映射可以将搜索延迟降低3%-5%。

使用固定词典+无锁哈希映射来加快确定 IsValidTokenId 的速度。

dynamic_token_class_manager.h

```c++
mutable Mutex mutex_;

// The density of this hash map is guaranteed by the fact that the
// dynamic lexicon reuses previously allocated TokenIds before trying
// to allocate new ones.
dense_hash_map<TokenId, common::LocalTokenClassId> tid_to_cid_    GUARDED_BY(mutex_);
```

```c++
// Read accesses to this hash-map should be done using
// 'epoch_gc_'::(EnterFast / LeaveFast). The writers should periodically
// GC the deleted entries, by simply invoking LockFreeHashMap::CreateGC.
typedef util::gtl::LockFreeHashMap<TokenId, common::LocalTokenClassId>
    TokenIdTokenClassIdMap;
TokenIdTokenClassIdMap tid_to_cid_;
```

## 协议缓冲区建议

Protobuf 是一种便捷的数据表示方式，尤其适用于需要通过网络传输或持久存储的数据。然而，它们可能会带来显著的性能损失。例如，一段用于填充包含 1000 个点的列表并计算 Y 坐标总和的代码，如果从 protobuf 转换为 C++ std::vector 结构体，速度可以提升**20 倍！**

两个版本的基准测试代码。

```{.bench}
name                old time/op  new time/op  delta
BenchmarkIteration  17.4µs ± 5%   0.8µs ± 1%  -95.30%  (p=0.000 n=11+12)
```

Protobuf 版本：

```proto
message PointProto {
  int32 x = 1;
  int32 y = 2;
}
message PointListProto {
  repeated PointProto points = 1;
}
```

```c++
void SumProto(const PointListProto& vec) {
  int sum = 0;
  for (const PointProto& p : vec.points()) {
    sum += p.y();
  }
  ABSL_VLOG(1) << sum;
}

void BenchmarkIteration() {
  PointListProto points;
  points.mutable_points()->Reserve(1000);
  for (int i = 0; i < 1000; i++) {
    PointProto* p = points.add_points();
    p->set_x(i);
    p->set_y(i * 2);
  }
  SumProto(points);
}
```

非 protobuf 版本：

```c++
struct PointStruct {
  int x;
  int y;
};

void SumVector(const std::vector<PointStruct>& vec) {
  int sum = 0;
  for (const PointStruct& p : vec) {
    sum += p.y;
  }
  ABSL_VLOG(1) << sum;
}

void BenchmarkIteration() {
  std::vector<PointStruct> points;
  points.reserve(1000);
  for (int i = 0; i < 1000; i++) {
    points.push_back({i, i * 2});
  }
  SumVector(points);
}
```

此外，protobuf 版本会在二进制文件中增加几千字节的代码和数据，这看起来似乎不多，但在包含多种 protobuf 类型的系统中会迅速累积。这种体积的增加会造成指令缓存 (i-cache) 和数据缓存 (d-cache) 的压力，从而导致性能问题。

以下是一些与protobuf性能相关的技巧：

不要不必要地使用 protobuf。

鉴于上文所述的 20 倍性能差异，如果某些数据从未被序列化或解析，则最好不要将其放入协议缓冲区。协议缓冲区的目的是简化数据结构的序列化和反序列化，但它们会带来显著的代码大小、内存和 CPU 开销。如果您仅仅需要一些其他便利功能（例如 `DebugString`可复制性），则无需使用协议缓冲区。

避免不必要的消息层级结构。

消息层次结构有助于以更易读的方式组织信息。然而，额外的消息层次结构会带来内存分配、函数调用、缓存未命中、更大的序列化消息等开销。

例如，而不是：

```proto
message Foo {
  optional Bar bar = 1;
}
message Bar {
  optional Baz baz = 1;
}
message Baz {
  optional int32 count = 1;
}
```

更喜欢：

```proto
message Foo {
  optional int32 count = 1;
}
```

协议缓冲区消息对应于 C++ 生成代码中的一个消息类，它会在传输过程中发送一个标签和有效载荷的长度。旧版本需要更多的内存分配（和释放）操作才能传输整数，并且会生成更多代码。因此，所有协议缓冲区操作（解析、序列化、大小测量等）都会因为需要遍历消息树而变得更加耗时。新版本则没有这种开销，效率更高。

对于频繁出现的字段，使用较小的字段编号。

Protobuf 使用可变长度整数表示字段编号和线格式的组合（参见 [protobuf 编码文档](https://protobuf.dev/programming-guides/encoding/)）。对于 1 到 15 之间的字段编号，此表示为 1 个字节；对于 16 到 2047 之间的字段编号，此表示为 2 个字节。（通常应避免使用 2048 或更大的字段编号。）

考虑预先预留一些小的字段编号，以便将来扩展对性能要求较高的 protobuf。

仔细选择 int32、sint32、fixed32 和 uint32（64 位变体也类似）。

一般情况下，使用`int32`或`int64`，但对于像哈希码这样的大值，使用`fixed32`或，对于通常为负值的值，使用 或 。`fixed64``sint32``sint64`

对于较小的整数，varint 类型占用的字节数较少，可以节省空间，但解码成本较高。然而，对于负数或较大的值，varint 类型可能会占用更多空间。在这种情况下，使用 fixed32 或 fixed64（而不是 uint32 或 uint64）可以显著降低编码和解码的成本，从而减小文件大小。对于较小的负整数，应使用 sint32 或 sint64 而不是 int32 或 int64。

对于 proto2，通过添加注释将重复的数字字段打包 `[packed=true]`。

在 proto2 中，重复值默认被序列化为 (标签, 值) 对序列。这种方式效率低下，因为每个元素的标签都需要解码。

重复的打包原语会先序列化有效载荷的长度，后跟不带标签的值。使用固定宽度值时，我们可以在开始解析时就知道最终大小，从而避免重新分配内存；也就是说，没有重新分配的开销。但我们仍然不知道有效载荷中有多少个可变长度整数（varint），因此可能需要付出重新分配的开销。

在 proto3 中，重复字段默认会被打包。

Packed 最适合固定宽度值，例如 fixed32、fixed64、float、double 等，因为可以通过将元素数量乘以固定值大小来预先确定整个编码长度，而无需计算每个单独元素的长度。

请改用`bytes`for 方法`string`来处理二进制数据和大值数据。

该`string`类型存储 UTF-8 编码的文本，有时需要进行验证。该`bytes`类型可以存储任意字节序列（非文本数据），通常比其他类型更合适、更高效`string`。

请尽量`string_type = VIEW`避免抄袭。

解析过程中复制大型字符串或字节字段的开销很大。通常可以通过用 . 标记该字段来避免这种开销`string_type = VIEW`。

```proto
message Image {
  ...
  bytes jpeg_encoding = 4 [features.(pb.cpp).string_type=VIEW];
}
```

如果没有`VIEW`注解，解析协议缓冲区时，可能很大的字段内容会从序列化的协议缓冲区复制到内存中的一个字符串对象。根据字符串或字节字段的数量和大小，复制开销可能相当大。

例程不会复制大型二进制数据块，而是 `ParseFromStringWithAliasing`引用`absl::string_view`原始的底层字符串。请注意，底层字符串（序列化的协议缓冲区）的生命周期必须长于包含别名的协议缓冲区实例。

考虑`Cord`用于大面积区域以降低复制成本。

对大型字段进行注解`bytes`可以降低复制成本。此注解会将字段的表示形式从 ` String`更改为 `String`。`String` 使用引用计数和基于树的存储来降低复制和追加成本。如果将协议缓冲区序列化为 CORD，则使用 `String` 解析字符串或字节字段可以避免复制字段内容。`string``[ctype=CORD]``std::string``absl::Cord``absl::Cord``[ctype=CORD]`

```proto
message Document {
  ...
  bytes html = 4 [ctype = CORD];
}
```

Cord 场的性能取决于长度分布和访问模式。使用基准测试来验证这些更改。

在 C++ 代码中使用 protobuf 区域。

考虑使用 arena 来节省分配和释放成本，特别是对于包含重复字段、字符串字段或消息字段的 protobuf。

消息字段和字符串字段都分配在堆上（即使顶层协议缓冲区对象分配在栈上）。如果协议缓冲区消息包含大量子消息字段和字符串字段，分配和释放的成本可能非常高。Arenas 可以分摊分配成本，使释放成本几乎为零。它还通过从连续的内存块分配内存来提高内存局部性。

保持 .proto 文件较小

不要在单个 .proto 文件中放置过多消息。一旦你依赖了某个 .proto 文件中的任何内容，即使大部分内容未使用，链接器也会加载整个文件。这会增加构建时间和二进制文件的大小。你可以使用扩展来`Any`避免对包含多种消息类型的大型 .proto 文件创建硬性依赖。

考虑将协议缓冲区以序列化形式存储在内存中。

内存中的 protobuf 对象占用大量内存（通常是网络传输格式大小的 5 倍），并且可能分布在多个缓存行中。因此，如果您的应用程序需要长时间保持大量 protobuf 对象的存活状态，请考虑将它们以序列化形式存储。

避免使用 protobuf 映射字段。

Protobuf 映射字段存在性能问题，通常远大于其提供的微小语法便利。建议使用从 protobuf 内容初始化的非 protobuf 映射：

msg.proto

```proto
map<string, bytes> env_variables = 5;
```

```proto
message Var {
  string key = 1;
  bytes value = 2;
}
repeated Var env_variables = 5;
```

使用 protobuf 消息定义，并仅包含部分字段。

如果您只想访问大型消息类型中的几个字段，可以考虑定义自己的协议缓冲区消息类型，该类型模仿原始类型，但只定义您关心的字段。例如：

```proto
message FullMessage {
  optional int32 field1 = 1;
  optional BigMessage field2 = 2;
  optional int32 field3 = 3;
  repeater AnotherBigMessage field4 = 4;
  ...
  optional int32 field100 = 100;
}
```

```proto
message SubsetMessage {
  optional int32 field3 = 3;
  optional int32 field88 = 88;
}
```

将序列化数据解析`FullMessage`为字符串时`SubsetMessage`，一百个字段中只有两个会被解析，其余字段都被视为未知字段。在适当情况下，可以考虑使用会丢弃未知字段的 API 来进一步提升性能。

尽可能重用 protobuf 对象。

在循环外部声明 protobuf 对象，以便可以在循环迭代之间重用其分配的存储空间。

## C++ 特有建议

### absl::flat_hash_map（和 set）

[Absl 哈希表](https://abseil.io/docs/cpp/guides/container)通常比 C++ 标准库容器（例如`std::map`和 ） 性能更好`std::unordered_map`。

加快 LanguageFromCode 的速度（使用 absl::flat_hash_map 而不是 __gnu_cxx::hash_map）。

languages.cc

```c++
class CodeToLanguage
    ...
    : public __gnu_cxx::hash_map<absl::string_view, i18n::languages::Language,
                                 CodeHash, CodeCompare> {
```

```c++
class CodeToLanguage
    ...
    : public absl::flat_hash_map<absl::string_view, i18n::languages::Language,
                                 CodeHash, CodeCompare> {
```

基准测试结果：

```{.bench}
name               old time/op  new time/op  deltaBM_CodeToLanguage  19.4ns ± 1%  10.2ns ± 3%  -47.47%  (p=0.000 n=8+10)
```

加快统计信息发布/取消发布速度（较早的更改，因此使用 dense_hash_map 而不是 absl::flat_hash_map，因为 absl::flat_hash_map 当时还不存在）。

publish.cc

```c++
typedef hash_map<uint64, Publication*> PublicationMap;
static PublicationMap* publications = NULL;
```

```c++
typedef dense_hash_map<uint64, Publication*> PublicationMap;;
static PublicationMap* publications GUARDED_BY(mu) = NULL;
```

使用 dense_hash_map 而不是 hash_map 来跟踪 SelectServer 警报（目前会使用 absl::flat_hash_map）。

报警器.h

```c++
typedef hash_map<int, Alarm*> AlarmList;
```

```c++
typedef dense_hash_map<int, Alarm*> AlarmList;
```

### absl::btree_map/absl::btree_set

absl::btree_map 和 absl::btree_set 为每个树节点存储多个条目。这相比于 C++ 标准库中有序的容器（例如 `<std::vector>`）具有诸多优势 `std::map`。首先，指向子树节点的指针开销通常显著降低。其次，由于给定 btree 树节点的条目或键值对在内存中是连续存储的，因此缓存效率通常更高。

使用 btree_set 而不是 std::set 来表示使用非常频繁的工作队列。

register_allocator.h

```c++
using container_type = std::set<WorklistItem>;
```

```c++
using container_type = absl::btree_set<WorklistItem>;
```

### util::bitmap::InlinedBitVector

`util::bitmap::InlinedBitvector``std::vector<bool>`可以内联存储短位向量，因此通常比其他位图类型更好。

使用 InlinedBitVector 代替 std::vector<bool>，然后使用 FindNextBitSet 查找下一个感兴趣的项。

block_encoder.cc

```c++
vector<bool> live_reads(nreads);
...
for (int offset = 0; offset < b_.block_width(); offset++) {
  ...
  for (int r = 0; r < nreads; r++) {
    if (live_reads[r]) {
```

```c++
util::bitmap::InlinedBitVector<4096> live_reads(nreads);
...
for (int offset = 0; offset < b_.block_width(); offset++) {
  ...
  for (size_t r = 0; live_reads.FindNextSetBit(&r); r++) {
    DCHECK(live_reads[r]);
```

### absl::InlinedVector

absl::InlinedVector 会将少量元素以内联方式存储（可通过第二个模板参数配置）。这使得元素数量不超过此数量的小型向量通常具有更高的缓存效率，并且在元素数量较少时完全避免分配后备存储数组。

在多处使用 InlinedVector 代替 std::vector。

bundle.h

```c++
class Bundle {
 public:
 ...
 private:
  // Sequence of (slotted instruction, unslotted immediate operands).
  std::vector<InstructionRecord> instructions_;
  ...
};
```

```c++
class Bundle {
 public:
 ...
 private:
  // Sequence of (slotted instruction, unslotted immediate operands).
  absl::InlinedVector<InstructionRecord, 2> instructions_;
  ...
};
```

### gtl::vector32

通过使用仅支持适合 32 位尺寸的自定义矢量类型来节省空间。

Spanner 中简单的类型更改可节省约 8TiB 内存。

表层.h

```c++
class TablePly {
    ...
    // Returns the set of data columns stored in this file for this table.
    const std::vector<FamilyId>& modified_data_columns() const {
      return modified_data_columns_;
    }
    ...
   private:
    ...
    std::vector<FamilyId> modified_data_columns_;  // Data columns in the table.
```

```c++
#include "util/gtl/vector32.h"
    ...
    // Returns the set of data columns stored in this file for this table.
    absl::Span<const FamilyId> modified_data_columns() const {
      return modified_data_columns_;
    }
    ...

    ...
    // Data columns in the table.
    gtl::vector32<FamilyId> modified_data_columns_;
```

### gtl::small_map

gtl::small_map 使用内联数组来存储最多一定数量的唯一键值对元素，但当空间不足时，它会自动升级为由用户指定的映射类型支持。

在 tflite_model 中使用 gtl::small_map。

tflite_model.cc

```c++
using ChoiceIdToContextMap = gtl::flat_hash_map<int, TFLiteContext*>;
```

```c++
using ChoiceIdToContextMap =
    gtl::small_map<gtl::flat_hash_map<int, TFLiteContext*>>;
```

### gtl::small_ordered_set

gtl::small_ordered_set 是针对关联容器（例如 std::set 或 absl::btree_multiset）的一种优化。它使用固定数组存储一定数量的元素，当空间不足时，则回退到使用 set 或 multiset。对于通常较小的 set，这种方法比直接使用 set 之类的容器要快得多，因为 set 是针对大型数据集优化的。此更改减少了缓存占用并缩短了临界区长度。

使用 gtl::small_ordered_set 来保存一组监听器。

broadcast_stream.h

```c++
class BroadcastStream : public ParsedRtpTransport {
 ...
 private:
  ...
  std::set<ParsedRtpTransport*> listeners_ ABSL_GUARDED_BY(listeners_mutex_);
};
```

```c++
class BroadcastStream : public ParsedRtpTransport {
 ...
 private:
  ...
  using ListenersSet =
      gtl::small_ordered_set<std::set<ParsedRtpTransport*>, 10>;
  ListenersSet listeners_ ABSL_GUARDED_BY(listeners_mutex_);
```

### gtl::intrusive_list

`gtl::intrusive_list<T>`是一个双向链表，其中链接指针嵌入在类型为 T 的元素中。与相比，它每个元素节省一个缓存行+间接寻址`std::list<T*>`。

使用 intrusive_list 来跟踪每个索引行更新的正在进行的请求。

row-update-sender-inflight-set.h

```c++
std::set<int64> inflight_requests_ GUARDED_BY(mu_);
```

```c++
class SeqNum : public gtl::intrusive_link<SeqNum> {
  ...
  int64 val_ = -1;
  ...
};
...
gtl::intrusive_list<SeqNum> inflight_requests_ GUARDED_BY(mu_);
```

### 限制 absl::Status 和 absl::StatusOr 的使用

尽管`absl::Status``and``absl::StatusOr`类型效率相当高，但即使在成功路径中，它们也存在非零开销，因此对于不需要返回任何有意义的错误详情（甚至可能永远不会失败！）的热例程，应该避免使用它们：

避免 RoundUpToAlignment() 函数返回 StatusOr<int64> 类型。

最佳拟合分配器.cc

```c++
absl::StatusOr<int64> BestFitAllocator::RoundUpToAlignment(int64 bytes) const {
  TPU_RET_CHECK_GE(bytes, 0);

  const int64 max_aligned = MathUtil::RoundDownTo<int64>(
      std::numeric_limits<int64>::max(), alignment_in_bytes_);
  if (bytes > max_aligned) {
    return util::ResourceExhaustedErrorBuilder(ABSL_LOC)
           << "Attempted to allocate "
           << strings::HumanReadableNumBytes::ToString(bytes)
           << " which after aligning to "
           << strings::HumanReadableNumBytes::ToString(alignment_in_bytes_)
           << " cannot be expressed as an int64.";
  }

  return MathUtil::RoundUpTo<int64>(bytes, alignment_in_bytes_);
}
```

best_fit_allocator.h

```c++
// Rounds bytes up to nearest multiple of alignment_.
// REQUIRES: bytes >= 0.
// REQUIRES: result does not overflow int64.
// REQUIRES: alignment_in_bytes_ is a power of 2 (checked in constructor).
int64 RoundUpToAlignment(int64 bytes) const {
  DCHECK_GE(bytes, 0);
  DCHECK_LE(bytes, max_aligned_bytes_);
  int64 result =
      ((bytes + (alignment_in_bytes_ - 1)) & ~(alignment_in_bytes_ - 1));
  DCHECK_EQ(result, MathUtil::RoundUpTo<int64>(bytes, alignment_in_bytes_));
  return result;
}
```

添加 ShapeUtil::ForEachIndexNoStatus 以避免为张量的每个元素创建一个 Status 返回对象。

shape_util.h

```c++
using ForEachVisitorFunction =
    absl::FunctionRef<StatusOr<bool>(absl::Span<const int64_t>)>;
    ...
static void ForEachIndex(const Shape& shape, absl::Span<const int64_t> base,
                         absl::Span<const int64_t> count,
                         absl::Span<const int64_t> incr,
                         const ForEachVisitorFunction& visitor_function);
```

```c++
using ForEachVisitorFunctionNoStatus =
    absl::FunctionRef<bool(absl::Span<const int64_t>)>;
    ...
static void ForEachIndexNoStatus(
    const Shape& shape, absl::Span<const int64_t> base,
    absl::Span<const int64_t> count, absl::Span<const int64_t> incr,
    const ForEachVisitorFunctionNoStatus& visitor_function);
```

字面值.cc

```c++
ShapeUtil::ForEachIndex(
    result_shape, [&](absl::Span<const int64_t> output_index) {
      for (int64_t i = 0, end = dimensions.size(); i < end; ++i) {
        scratch_source_index[i] = output_index[dimensions[i]];
      }
      int64_t dest_index = IndexUtil::MultidimensionalIndexToLinearIndex(
          result_shape, output_index);
      int64_t source_index = IndexUtil::MultidimensionalIndexToLinearIndex(
          shape(), scratch_source_index);
      memcpy(dest_data + primitive_size * dest_index,
             source_data + primitive_size * source_index, primitive_size);
      return true;
    });
```

```c++
ShapeUtil::ForEachIndexNoStatus(
    result_shape, [&](absl::Span<const int64_t> output_index) {
      // Compute dest_index
      int64_t dest_index = IndexUtil::MultidimensionalIndexToLinearIndex(
          result_shape, result_minor_to_major, output_index);

      // Compute source_index
      int64_t source_index;
      for (int64_t i = 0, end = dimensions.size(); i < end; ++i) {
        scratch_source_array[i] = output_index[dimensions[i]];
      }
      if (src_shape_dims == 1) {
        // Fast path for this case
        source_index = scratch_source_array[0];
        DCHECK_EQ(source_index,
                  IndexUtil::MultidimensionalIndexToLinearIndex(
                      src_shape, src_minor_to_major, scratch_source_span));
      } else {
        source_index = IndexUtil::MultidimensionalIndexToLinearIndex(
            src_shape, src_minor_to_major, scratch_source_span);
      }
      // Move one element from source_index in source to dest_index in dest
      memcpy(dest_data + PRIMITIVE_SIZE * dest_index,
             source_data + PRIMITIVE_SIZE * source_index, PRIMITIVE_SIZE);
      return true;
    });
```

在 TF_CHECK_OK 中，避免创建 Ok 对象以测试 ok()。

状态.h

```c++
#define TF_CHECK_OK(val) CHECK_EQ(::tensorflow::Status::OK(), (val))
#define TF_QCHECK_OK(val) QCHECK_EQ(::tensorflow::Status::OK(), (val))
```

```c++
extern tensorflow::string* TfCheckOpHelperOutOfLine(
    const ::tensorflow::Status& v, const char* msg);
inline tensorflow::string* TfCheckOpHelper(::tensorflow::Status v,
                                           const char* msg) {
  if (v.ok()) return nullptr;
  return TfCheckOpHelperOutOfLine(v, msg);
}
#define TF_CHECK_OK(val)                                           \  while (tensorflow::string* _result = TfCheckOpHelper(val, #val)) \
  LOG(FATAL) << *(_result)
#define TF_QCHECK_OK(val)                                          \  while (tensorflow::string* _result = TfCheckOpHelper(val, #val)) \
  LOG(QFATAL) << *(_result)
```

从远程过程调用 (RPC) 的热路径中移除 StatusOr。

从热路径中移除 StatusOr 消除了之前更改导致的 RPC 基准测试中 14% 的 CPU 性能下降。

privacy_context.h

```c++
absl::StatusOr<privacy::context::PrivacyContext> GetRawPrivacyContext(
    const CensusHandle& h);
```

privacy_context_statusfree.h

```c++
enum class Result {
  kSuccess,
  kNoRootScopedData,
  kNoPrivacyContext,
  kNoDDTContext,
  kDeclassified,
  kNoPrequestContext
};
...
Result GetRawPrivacyContext(const CensusHandle& h,
                            PrivacyContext* privacy_context);
```

## 散装作业

如果可能，尽量一次处理多个物品，而不是一次只处理一个。

absl::flat_hash_map 使用单个 SIMD 指令比较一组键中每个键的一个哈希字节。

请参阅Matt Kulukundis 的[Swiss Table Design Notes](https://abseil.io/about/design/swisstables)以及他在[CppCon 2017](https://www.youtube.com/watch?v=ncHmEUmJZf4)和 [CppCon 2019](https://www.youtube.com/watch?v=JZE3_0qvrMg)上的相关演讲。

raw_hash_set.h

```c++
// Returns a bitmask representing the positions of slots that match hash.
BitMask<uint32_t> Match(h2_t hash) const {
  auto ctrl = _mm_loadu_si128(reinterpret_cast<const __m128i*>(pos));
  auto match = _mm_set1_epi8(hash);
  return BitMask<uint32_t>(_mm_movemask_epi8(_mm_cmpeq_epi8(match, ctrl)));
}
```

用单个操作处理多个字节并修复问题，而不是检查每个字节该怎么做。

ordered-code.cc

```c++
int len = 0;
while (val > 0) {
  len++;
  buf[9 - len] = (val & 0xff);
  val >>= 8;
}
buf[9 - len - 1] = (unsigned char)len;
len++;
FastStringAppend(dest, reinterpret_cast<const char*>(buf + 9 - len), len);
```

```c++
BigEndian::Store(val, buf + 1);  // buf[0] may be needed for length
const unsigned int length = OrderedNumLength(val);
char* start = buf + 9 - length - 1;
*start = length;
AppendUpto9(dest, start, length + 1);
```

通过更高效地分块处理多个交错输入缓冲区，提高里德-所罗门处理速度。

```{.bench}
Run on (12 X 3501 MHz CPUs); 2016-09-27T16:04:55.065995192-04:00
CPU: Intel Haswell with HyperThreading (6 cores) dL1:32KB dL2:256KB dL3:15MB
Benchmark                          Base (ns)  New (ns) Improvement
------------------------------------------------------------------
BM_OneOutput/3/2                      466867    351818    +24.6%
BM_OneOutput/4/2                      563130    474756    +15.7%
BM_OneOutput/5/3                      815393    688820    +15.5%
BM_OneOutput/6/3                      897246    780539    +13.0%
BM_OneOutput/8/4                     1270489   1137149    +10.5%
BM_AllOutputs/3/2                     848772    642942    +24.3%
BM_AllOutputs/4/2                    1067647    638139    +40.2%
BM_AllOutputs/5/3                    1739135   1151369    +33.8%
BM_AllOutputs/6/3                    2045817   1456744    +28.8%
BM_AllOutputs/8/4                    3012958   2484937    +17.5%
BM_AllOutputsSetUpOnce/3/2            717310    493371    +31.2%
BM_AllOutputsSetUpOnce/4/2            833866    600060    +28.0%
BM_AllOutputsSetUpOnce/5/3           1537870   1137357    +26.0%
BM_AllOutputsSetUpOnce/6/3           1802353   1398600    +22.4%
BM_AllOutputsSetUpOnce/8/4           3166930   2455973    +22.4%
```

一次解码四个整数（约 2004 年）。

引入了一种名为 [GroupVarInt 的格式](https://static.googleusercontent.com/media/research.google.com/en//people/jeff/WSDM09-keynote.pdf) ，它一次编码/解码 4 个变长整数，占用 5-17 个字节，而不是一次解码一个整数。使用新格式解码一组 4 个整数所需的时间约为解码 4 个单独使用 varint 编码的整数所需时间的三分之一。

groupvarint.cc

```c++
const char* DecodeGroupVar(const char* p, int N, uint32* dest) {
  assert(groupvar_initialized);
  assert(N % 4 == 0);
  while (N) {
    uint8 tag = *p;
    p++;

    uint8* lenptr = &groupvar_table[tag].length[0];

#define GET_NEXT                                        \    do {                                                \      uint8 len = *lenptr;                              \      *dest = UNALIGNED_LOAD32(p) & groupvar_mask[len]; \      dest++;                                           \      p += len;                                         \      lenptr++;                                         \    } while (0)
    GET_NEXT;
    GET_NEXT;
    GET_NEXT;
    GET_NEXT;
#undef GET_NEXT    N -= 4;
  }
  return p;
}
```

一次编码 4 个 k 位数字。

新增了 KBitStreamEncoder 和 KBitStreamDecoder 类，用于一次性将 4 个 k 位数字编码/解码成比特流。由于 k 在编译时已知，因此编码和解码效率很高。例如，由于一次只编码四个数字，代码可以假定比特流始终是字节对齐的（对于偶数 k），或半字节对齐的（对于奇数 k）。

## 展示多种技术的CL

有时，单个变更请求 (CL) 会包含多项性能改进更改，这些更改会运用许多前面提到的技术。查看这些变更请求中的更改类型，有助于我们理解如何针对系统瓶颈进行通用更改，从而提升系统性能。

将 GPU 内存分配器速度提高约 40%。

GPUBFCAllocator 的分配/释放速度提升 36-48%：

1. 现在通过句柄编号而非指向 Chunk 的指针来标识数据块。Chunk 数据结构现在分配在一个向量中`vector<Chunk>`，句柄是指向该向量中特定数据块的索引。这样，Chunk 中的下一个指针和上一个指针就可以是 ChunkHandle（4 字节），而不是原来的指针 `Chunk*`（8 字节）。
  
2. 当一个 Chunk 对象不再使用时，我们会维护一个空闲的 Chunk 对象列表，列表头由 ChunkHandle 指定`free_chunks_list_`，并指向`Chunk->next`列表中的下一个空闲项。结合 (1)，这使我们能够在分配器中避免 Chunk 对象的堆分配/释放，除非（极少数情况下）堆内存`vector<Chunk>`增长。此外，它还能确保 Chunk 对象占用的内存连续。
  
3. 与其将 bins_ 数据结构设为 std::set 并使用 lower_bound 函数根据 byte_size 查找相应的 bin，我们不如使用一个 bins 数组，其索引函数为 log₂(byte_size/256)。这样，只需少量位运算即可定位 bin，而无需使用二叉搜索树。此外，它还允许我们将所有 bin 数据结构的存储空间分配到一个连续的数组中，而不是分散在多个不同的缓存行中。这减少了多个线程进行内存分配时需要在核心之间移动的缓存行数量。
  
4. 为 GPUBFCAllocator::AllocateRaw 添加了快速路径，该路径首先尝试在不调用 retry_helper_ 的情况下分配内存。如果初始尝试失败（返回 nullptr），则会调用 retry_helper_，但通常情况下，我们可以避免多层过程调用以及对带有多个参数的 std::function 进行分配/释放操作。
  
5. 大部分 VLOG 调用已被注释掉。如有需要进行调试，可通过取消注释并重新编译来选择性地启用这些调用。
  

增加了多线程基准测试，以测试竞争下的分配情况。

在我的台式机上，使用 Titan X 显卡后，ptb_word_lm 的速度从每秒 8036 个单词提高到每秒 8272 个单词（+2.9%）。

```{.bench}
Run on (40 X 2801 MHz CPUs); 2016/02/16-15:12:49
CPU: Intel Ivybridge with HyperThreading (20 cores) dL1:32KB dL2:256KB dL3:25MB
Benchmark                          Base (ns)  New (ns) Improvement
------------------------------------------------------------------
BM_Allocation                            347       184    +47.0%
BM_AllocationThreaded/1                  351       181    +48.4%
BM_AllocationThreaded/4                 2470      1975    +20.0%
BM_AllocationThreaded/16               11846      9507    +19.7%
BM_AllocationDelayed/1                   392       199    +49.2%
BM_AllocationDelayed/10                  285       169    +40.7%
BM_AllocationDelayed/100                 245       149    +39.2%
BM_AllocationDelayed/1000                238       151    +36.6%
```

通过一系列其他更改，将 Pathways 的吞吐量提高约 20%。

- 将许多特殊的快速描述符解析函数统一到一个 ParsedDescriptor 类中，并在更多地方使用此类，以避免代价高昂的完整解析调用。
  
- 将多个协议缓冲区字段从字符串更改为字节（避免不必要的 UTF-8 检查和相关的错误处理代码）。
  
- DescriptorProto.inlined_contents 现在是一个字符串，而不是 Cord 类型（预计仅用于较小的张量）。这导致 tensor_util.cc 中添加了一系列复制辅助函数（现在需要同时支持字符串和 Cord 类型）。
  
- 在一些地方使用 flat_hash_map 代替 std::unordered_map。
  
- 新增了 MemoryManager::LookupMany，供 Stack 操作使用，无需对每个批次元素调用 Lookup 函数。此更改减少了诸如锁定之类的设置开销。
  
- 删除了 TransferDispatchOp 中一些不必要的字符串创建。
  
- 在同一进程中，将一批 1000 个 1KB 张量从一个组件传输到另一个组件的性能结果：
  

```{.bench}
Before: 227.01 steps/sec
After:  272.52 steps/sec (+20% throughput)
```

通过一系列改进，XLA 编译器性能提升约 15%。

为了加快 XLA 编译速度，我们做了一些更改：

1. 在 SortComputationsByContent 中，如果比较函数中的 a == b，则返回 false，以避免序列化和识别长计算字符串。
  
2. 将 CHECK 改为 DCHECK 以避免在 HloComputation::ComputeInstructionPostOrder 中访问额外的缓存行
  
3. 避免在 CoreSequencer::IsVectorSyncHoldSatisfied() 中对前端指令进行昂贵的复制。
  
4. 修改 2 参数 HloComputation::ToString 和 HloComputation::ToCord 例程，使其主要工作是向 std::string 追加内容，而不是向 Cord 追加内容。
  
5. 将 PerformanceCounterSet::Increment 改为只执行一次哈希表查找，而不是两次。
  
6. 简化记分牌::更新代码
  

一个重要模型的 XLA 编译时间总体提高了 14%。

加快 Google Meet 应用代码中的底层日志记录速度。

加快 ScopedLogId 的速度，它是每个数据包的关键路径。

- 删除了那些`LOG_EVERY_N(ERROR, ...)`似乎只是为了查看是否违反不变性而存在的消息。
- 将 PushLogId 和 PopLogid() 例程内联（因为没有了 `LOG_EVERY_N_SECONDS(ERROR, ...)`语句，它们现在足够小，可以内联）。
- 我们改用大小为 4 的固定数组和一个 `int size` 变量来`InlinedVector<...>`维护线程局部状态，而不是使用 `InlinedVector`。由于数组大小从未超过 4，`InlinedVector` 的功能过于通用了。

```{.bench}
Base: Baseline plus the code in scoped_logid_test.cc to add the benchmark
New: This changelistCPU: Intel Ivybridge with HyperThreading (20 cores) dL1:32KB dL2:256KB dL3:25MB
Benchmark                                      Base (ns)    New (ns) Improvement
----------------------------------------------------------------------------
BM_ScopedLogId/threads:1                               8           4    +52.6%
BM_ScopedLogId/threads:2                               8           4    +51.9%
BM_ScopedLogId/threads:4                               8           4    +52.9%
BM_ScopedLogId/threads:8                               8           4    +52.1%
BM_ScopedLogId/threads:16                             11           6    +44.0%
```

通过改进形状处理，将 XLA 编译时间缩短约 31%。

为提升 XLA 编译器性能，进行了以下几项更改：

1. 通过以下几个方面改进了 ShapeUtil::ForEachIndex... 迭代的性能：
  
  - 在 ShapeUtil::ForEachState 中，只保存指向 span 表示的数组的指针，而不是完整的 span 对象。
    
  - 预先形成一个指向 ShapeUtil::ForEachState::indexes 向量的 ShapeUtil::ForEachState::indexes_span，而不是在每次循环迭代中从该向量构造此 span。
    
  - 将 ShapeUtil::ForEachState::indexes_ptr 指针保存到 ShapeUtil::ForEachState::indexes 向量的后备存储中，从而允许在 ShapeUtil::ForEachState::IncrementDim() 中进行简单的数组操作，而不是更昂贵的 vector::operator[] 操作。
    
  - 保存构造函数中初始化的 ShapeUtil::ForEachState::minor_to_major 数组指针，方法是调用 shape.layout().minor_to_major().data()，而不是在每次迭代中对每个维度调用 LayoutUtil::Minor(...)。
    
  - 内联了 ShapeUtil::ForEachState 构造函数和 ShapeUtil::ForEachState::IncrementDim() 例程
    
2. 针对不需要在传入函数中返回状态的调用点，改进了 ShapeUtil::ForEachIndex 迭代的性能。具体做法是引入 ShapeUtil::ForEachIndexNoStatus 变体，该变体接受一个 ForEachVisitorFunctionNoStatus 参数（返回一个普通的布尔值）。这比 ShapeUtil::ForEachIndex 例程更快，后者接受一个 ForEachVisitorFunction 参数（返回一个布尔值`StatusOr<bool>`，而`StatusOr<bool>`每次迭代都需要调用一个开销较大的析构函数）。
  
  - 在 LiteralBase::Broadcast 和 GenerateReduceOutputElement 中使用了 ShapeUtil::ForEachIndexNoStatus 的这个变体。
3. 从多个方面提升了 LiteralBase::Broadcast 的性能：
  
  - 在 literal.cc 中引入了模板化的 BroadcastHelper 例程，专门用于不同的原始字节大小（如果没有这个，primitive_size 是一个运行时变量，因此编译器无法很好地优化每个元素发生的 memcpy，并且会调用假定字节计数相当大的通用 memcpy 路径，即使在我们的情况下它是 2 的很小的幂（通常是 1、2、4 或 8））。
    
  - 通过在 LiteralBase::Broadcast 例程的开头调用一次 'shape()'，避免了除一次之外的所有虚函数调用（每次 Broadcast 调用大约需要 5 + num_dimensions + num_result_elements 次）。散布在各处的看似无害的 'shape()' 调用最终都简化为 'root_piece().subshape()'，其中 subshape() 是一个虚函数。
    
  - 在 BroadcastHelper 例程中，对源维度为 1 的情况进行了特殊处理，并避免了为此调用 IndexUtil::MultiDimensionalIndexToLinearIndex。
    
  - 在 BroadcastHelper 中，使用了一个名为 scratch_source_array 的指针变量，它指向 scratch_source_index 向量的底层存储，并直接使用该指针来避免在每个元素的代码中使用 vector::operator[] 操作。此外，还在 BroadcastHelper 的每个元素循环之外预先计算了一个指向 scratch_source_index 向量的 scratch_source_span，以避免在每个元素上都从该向量构建 span。
    
  - 引入了 IndexUtil::MultiDimensionalIndexToLinearIndex 的三参数变体，调用者需要传入与 shape 参数关联的 minor_to_major 跨度。在 BroadcastHelper 中使用了此功能，以便每次广播只计算一次 src 和 dst 形状的该跨度，而不是像以前那样每次复制元素都计算一次。
    
4. 在 ShardingPropagation::GetShardingFromUser 中，对于 HloOpcode::kTuple 的情况，仅当确定操作数是感兴趣的时才调用 user.sharding().GetSubSharding(...)。避免过早调用该函数，可以将此例程在一次长时间编译中的 CPU 时间从 43.7 秒缩短到 2.0 秒。
  
5. 为 ShapeUtil::ForEachIndex 和 Literal::Broadcast 以及新的 ShapeUtil::ForEachIndexNoStatus 添加了基准测试。
  

```{.bench}
Base is with the benchmark additions of
BM_ForEachIndex and BM_BroadcastVectorToMatrix (and BUILD file change to add
benchmark dependency), but no other changes.

New is this cl

Run on (72 X 1357.56 MHz CPU s) CPU Caches: L1 Data 32 KiB (x36)
L1 Instruction 32 KiB (x36) L2 Unified 1024 KiB (x36) L3 Unified 25344 KiB (x2)

Benchmark                                      Base (ns)    New (ns) Improvement
----------------------------------------------------------------------------
BM_MakeShape                                       18.40       18.90     -2.7%
BM_MakeValidatedShape                              35.80       35.60     +0.6%
BM_ForEachIndex/0                                  57.80       55.80     +3.5%
BM_ForEachIndex/1                                  90.90       85.50     +5.9%
BM_ForEachIndex/2                               1973606     1642197     +16.8%
```

新添加的 ForEachIndexNoStatus 比 ForEachIndex 变体快得多（它仅存在于这个新 cl 中，但 BM_ForEachIndexNoStatus/NUM 完成的基准测试工作与上面的 BM_ForEachIndex/NUM 结果相当）。

```{.bench}
Benchmark                                      Base (ns)    New (ns) Improvement
----------------------------------------------------------------------------
BM_ForEachIndexNoStatus/0                             0        46.90    ----
BM_ForEachIndexNoStatus/1                             0        65.60    ----
BM_ForEachIndexNoStatus/2                             0     1001277     ----
```

广播性能提升约 58%。

```{.bench}
Benchmark                                      Base (ns)    New (ns) Improvement
----------------------------------------------------------------------------
BM_BroadcastVectorToMatrix/16/16                   5556        2374     +57.3%
BM_BroadcastVectorToMatrix/16/1024               319510      131075     +59.0%
BM_BroadcastVectorToMatrix/1024/1024           20216949     8408188     +58.4%
```

宏的结果是预先编译大型语言模型（程序不仅仅执行 XLA 编译，但其花费在 XLA 相关代码上的时间略少于一半）：

基准程序总用时：573 秒；使用此 cl 程序后总用时：465 秒（提升 19%）

运行此程序所花费的时间，用于编译两个最大的 XLA 程序：

基线：141秒 + 143秒 = 284秒；在此CL条件下：99秒 + 95秒 = 194秒（提升31%）

Plaque（一种分布式执行框架）可将大型程序的编译时间缩短约 22%。

进行一些小调整，使编译速度提高约 22%。

1. 加快检测两个节点是否共享同一数据源的速度。之前，我们会先获取每个节点的数据源并进行排序，然后进行排序交集运算。现在，我们将一个节点的数据源放入哈希表中，然后遍历另一个节点的数据源并检查哈希表。
2. 重用步骤 1 中的同一个临时哈希表。
3. 生成编译后的 proto 时，保留一个以 为键的单个 btree，`pair<package, opname>`而不是 btree 的 btree。
4. 将指向前一个 b 树的 opdef 的指针存储起来，而不是将 opdef 复制到 b 树中。

大型程序（约 45K 次操作）运行速度测量：

```{.bench}
name             old time/op  new time/op  deltaBM_CompileLarge   28.5s ± 2%   22.4s ± 2%  -21.61%  (p=0.008 n=5+5)
```

MapReduce 性能提升（字数统计基准测试速度提升约 2 倍）。

MapReduce加速：

1. SafeCombinerMapOutput 类的组合器数据结构已更改。`hash_multimap<SafeCombinerKey, StringPiece>`我们不再使用哈希表（该哈希表为每个插入到表中的唯一键/值创建一个条目），而是使用链表`hash_map<SafeCombinerKey, ValuePtr*>`（其中 ValuePtr 是一个包含值和重复计数的链表）。这样做有三个好处：
  
  - 由于每个值仅使用“sizeof(ValuePtr) + value_len”字节，而不是“sizeof(SafeCombinerKey) + sizeof(StringPiece) + value_len + 新哈希表条目开销”，因此显著降低了内存使用量。这意味着我们可以减少刷新 reducer 缓冲区的频率。
    
  - 速度明显更快，因为当为表中已存在的键插入新值时，我们避免了额外的哈希表条目（而是将该值插入到该键的值链表中）。
    
  - 由于我们将链表中的每个值都关联到一个重复次数，因此我们可以表示这个序列：
    
    ```c++
    Output(key, "1");
    Output(key, "1");
    Output(key, "1");
    Output(key, "1");
    Output(key, "1");
    ```
    
  
  在链表中，键“key”被作为单个条目，重复次数为5。内部，我们将“1”五次传递给用户级合并函数。（或许也可以在归约端应用类似的技巧）。
  
2. （次要）向默认的 MapReductionBase::KeyFingerprintSharding 函数添加了“nshards == 1”的测试，这样，如果我们只使用 1 个 reduce 分片，就可以完全避免对键进行指纹识别（因为在这种情况下，我们可以直接返回 0 而无需检查键）。
  
3. 在为添加到组合器的每个键/值调用的代码路径中，将一些 VLOG(3) 语句转换为 DVLOG(3)。
  

将单次字数统计基准测试的时间从 12.56 秒缩短至 6.55 秒。

修改 SelectServer 中的告警处理代码，以显著提高其性能（将添加和删除告警的时间从 771 ns 缩短到 271 ns）。

重写了 SelectServer 中的报警处理代码，显著提高了其性能。

变更：

1. 已将 `AdjustablePriorityQueue` 替换`AdjustablePriorityQueue<Alarm>`为 `AdjustablePriorityQueue` `set<Alarm*>`。`AlarmQueue`这显著加快了告警处理速度，将添加和移除告警所需的时间从 771 纳秒缩短至 281 纳秒。此更改避免了每次设置告警时都需要进行内存分配/释放（针对 STL 集合对象中的红黑树节点），并且由于 `AdjustablePriorityQueue` 是在向量中实现的堆，而非红黑树，因此在 `AlarmQueue`每次执行 `selectserver` 循环时，访问的缓存行数更少，从而提高了缓存局部性。
  
2. 将 Alarmer 中的 AlarmList 从 hash_map 转换为 dense_hash_map，以避免每次添加/删除警报时进行额外的分配/释放（这在添加/删除警报时也能提高缓存局部性）。
  
3. 移除了 ` MinuteTenMinuteHourStat``num_alarms_stat_`和`num_closures_stat_` `MinuteTenMinuteHourStat` 对象及其对应的导出变量。虽然监控这些对象看似不错，但实际上它们会给关键的网络代码带来显著的开销。即使我当初将这些变量保留为 Atomic32 变量而不是 `MinuteTenMinuteHourStat`，添加和移除告警的开销仍然会从 281 纳秒增加到 340 纳秒。
  

基准测试结果

```{.old}
Benchmark                      Time(ns)  CPU(ns) Iterations
-----------------------------------------------------------
BM_AddAlarm/1                       902      771     777777
```

这一变化

```{.new}
Benchmark                      Time(ns)  CPU(ns) Iterations
-----------------------------------------------------------
BM_AddAlarm/1                       324      281    2239999
```

索引服务速度提升 3.3 倍！

我们在 2001 年计划从磁盘索引服务切换到内存索引服务时，发现了一些性能问题。这一改变解决了其中许多问题，使我们的内存查询速度从每秒 150 次提高到每秒 500 次以上（在双处理器奔腾 III 机器上，内存索引大小为 2 GB）。

- 索引块解码速度得到了大幅提升（微基准测试速度从 8.9 MB/s 提升至 13.1 MB/s）。
- 现在我们在解码过程中对数据块进行校验和。这使得我们所有的 getsymbol 操作都无需进行任何边界检查。
- 我们有一些粗糙的宏，它们在整个循环中将 BitDecoder 的各个字段保存在局部变量中，然后在循环结束时将它们存储回去。
- 我们使用内联汇编来获取 Intel 芯片上的 'bsf' 指令，该指令用于获取一元运算符（查找字中第一个 1 位的索引）。
- 当将值解码为向量时，我们在循环外调整向量的大小，然后沿着向量遍历指针，而不是进行边界检查访问来存储每个值。
- 在文档 ID 解码过程中，我们将文档 ID 保存在本地文档 ID 空间中，以避免乘以 num_shards_。只有当我们需要实际的文档 ID 值时，才会乘以 num_shards_ 并加上 my_shard_。
- IndexBlockDecoder 现在导出一个接口“AdvanceToDocid”，该接口返回第一个 docid ≥ "d" 的索引。这样就可以按本地 docid 进行扫描，而无需在客户端对块中的每个索引调用 GetDocid(index) 时强制将每个本地 docid 转换为全局 docid。
- 现在文档位置数据的解码是按需进行的，而不是像以前那样，当客户请求块内任何文档的位置数据时，就立即对整个块进行解码。
- 如果正在解码的索引块结束于距离页面边界 4 个字节以内，则将其复制到本地缓冲区。这样，我们始终可以通过 4 字节加载来加载位解码缓冲区，而无需担心超出内存映射页面末尾而导致的段错误。
- 我们只初始化各种评分数据结构的前 nterms_ 个元素，而不是初始化它们的所有 MAX_TERMS 个元素（在某些情况下，我们不必要地为每个评分文档设置了 20K 到 100K 个数据）。
- 当计算的值为 0 时，避免对中间评分值进行 round_to_int 和后续计算（后续计算只是将 '0' 写入我们 memset 的 0 上，这是最常见的情况）。
- 对评分数据结构进行了边界检查，并将其纳入调试模式断言。

## 延伸阅读

以下列出一些作者认为对表演训练有帮助的书籍和文章，排名不分先后：

- [《C++软件优化》，](https://www.agner.org/optimize/optimizing_cpp.pdf) 作者Agner Fog。本书介绍了许多用于提升软件性能的实用底层技术。
- [《理解软件动态》](https://www.oreilly.com/library/view/understanding-software-dynamics/9780137589692/) （作者：Richard L. Sites）涵盖了诊断和修复性能问题的专家方法和高级工具。
- [本周训练技巧精选](https://abseil.io/fast/)——一系列实用技巧。
- [绩效至关重要](https://travisdowns.github.io/)——一系列关于绩效的文章。
- [Daniel Lemire 的博客](https://lemire.me/blog/)——有趣算法的高性能实现。
- [在 Google 构建软件系统及经验教训](https://www.youtube.com/watch?v=modXC5IWTJI)- 一段描述 Google 十多年来遇到的系统性能问题的视频。
- [《编程珠玑](https://books.google.com/books/about/Programming_Pearls.html?id=kse_7qbWbjsC) 与 [更多编程珠玑：程序员的自白》，](https://books.google.com/books/about/More_Programming_Pearls.html?id=a2AZAQAAIAAJ) 作者：Jon Bentley。本书收录了从算法入手，最终实现简洁高效程序的文章。
- [《黑客的乐趣》](https://en.wikipedia.org/wiki/Hacker%27s_Delight)，作者：亨利·S·沃伦。本书介绍了一些常见问题的位级和算术算法。
- [《计算机体系结构：定量方法》](https://books.google.com/books/about/Computer_Architecture.html?id=cM8mDwAAQBAJ) （作者：John L. Hennessy 和 David A. Patterson）涵盖了计算机体系结构的许多方面，包括注重性能的软件开发人员应该了解的缓存、分支预测器、TLB 等。

## 建议引用

如果您想引用本文档，我们建议：

```
Jeffrey Dean & Sanjay Ghemawat, Performance Hints, 2025, https://abseil.io/fast/hints.html
```

或者用 BibTeX 编写：

```
@misc{DeanGhemawatPerformance2025,
  author = {Dean, Jeffrey and Ghemawat, Sanjay},
  title = {Performance Hints},
  year = {2025},
  howpublished = {\url{https://abseil.io/fast/hints.html}},
}
```

