Taro is an open-source heterogeneous task graph programming system using C++ Coroutine. Taro provides an expressive task graph programming model that relieves users from handling complex coroutine management. It also introduces a coroutine-aware work-stealing algorithm to support
the programming model while minimizing CPU migration overhead.

- [Getting Started]()
- [Installation]()
- [Documentation]()

**Taro is just about to start!** If you would like to report a bug or are having difficulty using Taro, please open a [github issue](https://github.com/dian-lun-lin/taro/issues). We are also happy to review and take [code contributions](https://github.com/dian-lun-lin/taro/pulls).

## Why Taro
The key design goal of Taro is the ability to enable multitasking within a heterogeneous task graph. Take the following task graph as an example:


This task graph contains task B, which incorporates a CPU operation (Bc) and a GPU operation (Bg). 
In existing task graph programming systems, they typically assume an _**atomic execution**_ per heterogeneous
task and do not anticipate _**multitasking**_ that can bring significant yet largely untapped performance benefits. 
Without multitasking, when the CPU thread executes B and finishes Bc, it will block until the GPU completes Bg, as shown in (b).

C++ Coroutine can solve this problem by allowing suspension and resumption of a function from its running thread. However, implementing coroutines correctly and efficiently requires a deep understanding of the underlying mechanisms and language rules.

### That's where Taro comes into play!
In Taro, we introduce a novel programming model to enable multitasking through an expressive graph description language. we also design an efficient work-stealing algorithm to avoid unnecessary context switches and cache misses. See [Getting Started]() for more details.

## License
Taro is licensed with the [MIT License](https://github.com/taskflow/taskflow/blob/master/LICENSE). You are completely free to re-distribute your work derived from Taro.