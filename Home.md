# Developing

## Environment
BenchmarkDotNet sources uses C#6. So, you need VisualStudio 2015 to compile it from source.

## Branches
Please, use the `develop` branch for developing. The `master` branch should correspond the latest NuGet package of the library.

## Roadmap
* DNX/CoreCLR support
  * https://github.com/PerfDotNet/BenchmarkDotNet/issues/51
  * https://github.com/PerfDotNet/BenchmarkDotNet/issues/52
* Improved diagnostics
  * https://github.com/PerfDotNet/BenchmarkDotNet/issues/53
  * # of GC Collections (Gen 0, 1 & 2)
  * Memory Allocations (bytes/line)
  * CPU Sampling Profiler
* Graphing results
* Multithreading support