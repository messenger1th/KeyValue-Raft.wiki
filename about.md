# Project

## Introduction

**什么是分布式系统？**

相较于单服务器来说，分布式系统就是拥有多个服务器。多个服务器之间互相通过网络同步，从外界看来就像是使用单机服务器。



**为什么要设计分布式系统？**

* 负载均衡，提高性能。
* 更高容错
* 更易扩展



**分布式系统分类**

* 同步系统：synchronous
* 异步系统：asynchronous
* 半同步系统：semi-synchronous 



**分布式的难点**

由于是多个服务器，就有多份数据副本，多个副本就理所当然的需要数据同步，数据怎么同步，什么时候同步，这就涉及**一致性**的问题。

由于分布式不是单机，是遍布各地多个服务器，就需要涉及网络来同步数据，这就涉及到网络的所有可能出现的问题，比如

* **网络延迟**
* **数据丢失**
* **网络分区**

分析下来，主要难点是数据**一致性**和**网络分区**的问题。

当如还有其他问题，如

* 部分服务器故障
* 服务器没有统一时钟



**如何设计分布式系统**？

Raft是一种分布式共识算法，能够让分布式系统中的各个服务器节点达成数据的线性一致性，让设计分布式系统更为简单。基本原理是，选出一个leader负责管理，将请求作为日志分发到其它节点，一旦大多数节点将该日志持久化，即可认为是请求成功。



## Raft线性一致性

抽象定义上， 一个分布式系统里的所有进程要确定一个值v，如果这个系统满足如下几个性质， 就可以认为它解决了分布式一致性问题, 分别是:

- Termination: 所有正常的进程都会认同同一个值，不会出现一直在循环的进程。
- Agreement: 所有正常的进程选择的值都是一样的。
- Validity: 任何正常的进程确定的值v', 那么v'肯定是某个进程提交的。比如随机数生成器就不满足这个性质.

后来演变成更精炼、更常用的两个属性

* Safety：安全性
* Liveness：活性



而Raft是怎么保证的呢？

* Termination: 只要该log被commit，即可应用到state machine。即保证了Termination。
* Agreement(Safety): 由leader去除冲突的日志，并commit通过的日志。即保证了Agreement。
* Validity: 





## 项目难点

* 论文不是实现，需要自己理解把握原理。
* 分布式系统对我来说算是一个比较新的领域，接到的挺多新的原理，算法，概念等。
  * RPC
  * 需要自己实现状态机

* 环境和工具
  * 第一次在完全在Ubuntu系统下开发。
  * git，cmake和makefile进一步使用。
  * 理解了编译链接过程。

* Debug困难
  * 由于是多线程和多进程之间的通信，甚至是网络延迟的.
  * 由于网络分区的概率小，难以模拟。对于每次的模拟结果又难以复现。
* 需要自己设计架构
  * 需要自己解决race condition
  * 需要自己使用多线程优化，线程通信。
  * 当使用Linux系统提供的copy-on-write技术时，需要涉及进程通信。

* 考虑优化方面。
* 项目解耦，扩展性。
  * Callback-Timer的设计
  * Raft层和应用层的解耦




## Optimization

### Done

**`commit_index`更新优化**

* 版本1：数据排序找中点。时空复杂度$O(nlog n)$
* 版本2：二分查找找中点。时间复杂度$O(nlogm)$ 其中m为leader的commit_index - 最小的`match_index`.空间复杂度$O(1)$
* 版本3：使用增量来减少更新次数
  * 仅仅在`previous_match_index <= commit_index && previous_match_index <= this->commit_index && match_index[server_id] >= this->commit_index` 检查，并且需要满足`match_index_increments >= majority_count / 2`才更新。




**`append_entry`优化**

由follower告诉leader自己期待的下一个日志，而非由leader一个一个试。





### TODO

**`append_entries`**

* leader接到请求时，边写log边向follower复制该log。



**快照Snapshot**

1. 选择合适的快照生成时机。



**同步改异步优化**

* 网络分区只是小概率事件，我们可以使用异步RPC，直接返回，默认follower写入成功。
* 如果网络错误，或者跟随者返回错误。则leader重新调整nextIndex。



**log冲突仅仅删除冲突部分**



**由follower负责读取**

在日志最新的情况下，且leader一段时间内有给自己`append_entries`。可以在一点时间内负责读操作。
