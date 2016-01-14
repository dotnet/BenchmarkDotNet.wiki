# Developing

## Environment
BenchmarkDotNet sources uses C#6. So, you need VisualStudio 2015 to compile it from source.

## Branches
Please, use the `develop` branch for developing. The `master` branch should correspond the latest NuGet package of the library.

## Chat room
[![Join the chat at https://gitter.im/PerfDotNet/BenchmarkDotNet](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/PerfDotNet/BenchmarkDotNet?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

## Roadmap
* DNX/CoreCLR support: [#51](https://github.com/PerfDotNet/BenchmarkDotNet/issues/51), [#52](https://github.com/PerfDotNet/BenchmarkDotNet/issues/52)
* Improved diagnostics
  * [#53](https://github.com/PerfDotNet/BenchmarkDotNet/issues/53)
  * # of GC Collections (Gen 0, 1 & 2)
  * Memory Allocations (bytes/line)
  * CPU Sampling Profiler
  * Performance Counters
* Graphing results
* Multithreading support
* LinqPad support: [#66](https://github.com/PerfDotNet/BenchmarkDotNet/issues/66)