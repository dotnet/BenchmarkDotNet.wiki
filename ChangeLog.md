## 0.10.11

#### Highlights

*  ByRef and Stack-only support ([#492](https://github.com/dotnet/BenchmarkDotNet/issues/492), [sample](https://github.com/dotnet/BenchmarkDotNet/blob/edf20758871ec621fdbfd93d862769da46c4bf15/samples/BenchmarkDotNet.Samples/IL/IL_RefReturns.cs))
* .NET Core 2.1 support ([#587](https://github.com/dotnet/BenchmarkDotNet/issues/587))
* Improved LINQPad support
* Smart logic for precision in ScaledColumn ([#509](https://github.com/dotnet/BenchmarkDotNet/issues/509), [#590](https://github.com/dotnet/BenchmarkDotNet/issues/590))
* Better macOS version detection ([15d72388](https://github.com/dotnet/BenchmarkDotNet/commit/15d72388436c1060e87662b5f4519b9e7e071627))
* Minor fixes and improvements

#### Resolved Issues

* [#509](https://github.com/dotnet/BenchmarkDotNet/issues/509) Better formatting for the Scaled column
* [#579](https://github.com/dotnet/BenchmarkDotNet/issues/579) Improve error message about non-optimized dependencies
* [#580](https://github.com/dotnet/BenchmarkDotNet/issues/580) How to get benchmarks running from LINQPad? 
* [#587](https://github.com/dotnet/BenchmarkDotNet/issues/587) Support netcoreapp2.1
* [#588](https://github.com/dotnet/BenchmarkDotNet/issues/588) Broken appveyor build
* [#593](https://github.com/dotnet/BenchmarkDotNet/issues/593) BenchmarkDotNet is not working with LinqPad

#### Merged Pull Requests

* [#492](https://github.com/dotnet/BenchmarkDotNet/issues/492) ByRef and Stack-only support 
* [#575](https://github.com/dotnet/BenchmarkDotNet/issues/575) xUnit runner upgrade and small tests refactoring
* [#584](https://github.com/dotnet/BenchmarkDotNet/issues/584) Fixed typo
* [#589](https://github.com/dotnet/BenchmarkDotNet/issues/589) Add support for netcoreapp2.1
* [#590](https://github.com/dotnet/BenchmarkDotNet/issues/590) Add precision to Scaled Column 
* [#591](https://github.com/dotnet/BenchmarkDotNet/issues/591) Fix CI build 
* [#592](https://github.com/dotnet/BenchmarkDotNet/issues/592) Removed a xunit workaround because an issue has been fixed
* [#597](https://github.com/dotnet/BenchmarkDotNet/issues/597) Fix typo in WithCustomBuildConfiguration API

#### Commits and Contributors

This release includes [**18** commits](https://github.com/dotnet/BenchmarkDotNet/compare/v0.10.10...v0.10.11) by **8** contributors:
* [@adamsitnik](https://github.com/adamsitnik)
* [@AlekseiKudelia](https://github.com/AlekseiKudelia)
* [@AndreyAkinshin](https://github.com/AndreyAkinshin)
* [@benjamin-hodgson](https://github.com/benjamin-hodgson)
* [@Chrisgozd](https://github.com/Chrisgozd)
* [@cincuranet](https://github.com/cincuranet)
* [@eerhardt](https://github.com/eerhardt)
* [@Ky7m](https://github.com/Ky7m)

_Date: December 01, 2017_

_Milestone: [v0.10.11](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.11)_
([List of commits](https://github.com/dotnet/BenchmarkDotNet/compare/v0.10.10...v0.10.11))

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.11
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.11
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.11
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.11

## 0.10.10

Highlights:

* Disassembly Diagnoser (read more here: [Disassembling .NET Code with BenchmarkDotNet](http://adamsitnik.com/Disassembly-Diagnoser/))
* ParamsSources
* .NET Core x86 support
* Environment variables and Mono args support
* Better environment description
* More: additional sections in the documentation, bug fixes, build script improvements, internal refactoring.

Overview post: [BenchmarkDotNet v0.10.10](http://aakinshin.net/blog/post/bdn-v0_10_10/)

This release includes **95** commits by **12** contributors:
* [@adamsitnik](https://github.com/adamsitnik)
* [@aidmsu](https://github.com/aidmsu)
* [@AndreyAkinshin](https://github.com/AndreyAkinshin)
* [@ig-sinicyn](https://github.com/ig-sinicyn)
* [@ipjohnson](https://github.com/ipjohnson)
* [@jawn](https://github.com/jawn)
* Jiri Cincura
* [@Ky7m](https://github.com/Ky7m)
* [@lukasz-pyrzyk](https://github.com/lukasz-pyrzyk)
* [@pentp](https://github.com/pentp)
* [@rolshevsky](https://github.com/rolshevsky)
* [@Teknikaali](https://github.com/Teknikaali)

Thank you very much!

#### Resolved Issues

* [#160](https://github.com/dotnet/BenchmarkDotNet/issues/160) Make ClrMd Source diagnoser working with new ClrMD api
* [#167](https://github.com/dotnet/BenchmarkDotNet/issues/167) Detect virtual machine environment
* [#262](https://github.com/dotnet/BenchmarkDotNet/issues/262) Runtime knobs
* [#310](https://github.com/dotnet/BenchmarkDotNet/issues/310) Support 32bit benchmarks for .NET Core
* [#350](https://github.com/dotnet/BenchmarkDotNet/issues/350) ParamsSource
* [#437](https://github.com/dotnet/BenchmarkDotNet/issues/437) Add DisassemblyDiagnoser for outputting disassembled JITed code
* [#466](https://github.com/dotnet/BenchmarkDotNet/issues/466) MSBuild parameters are not passed to generated benchmark project
* [#495](https://github.com/dotnet/BenchmarkDotNet/issues/495) Attributes put on base methods are not considered in derived class
* [#500](https://github.com/dotnet/BenchmarkDotNet/issues/500) Borken compilation for net46 projects when .NET Framework 4.7 is installed
* [#505](https://github.com/dotnet/BenchmarkDotNet/issues/505) JsonExporterBase doesn't include MemoryDiagnoser stats in output 
* [#511](https://github.com/dotnet/BenchmarkDotNet/issues/511) [bug] Bug in GetTargetedMatchingMethod() logic
* [#513](https://github.com/dotnet/BenchmarkDotNet/issues/513) IterationSetup not run in Job.InProcess
* [#516](https://github.com/dotnet/BenchmarkDotNet/issues/516) Get a compilation error "CS1009: Unrecognized escape sequence" when using verbatim strings
* [#519](https://github.com/dotnet/BenchmarkDotNet/issues/519) BenchmarkSwitcher.RunAllJoined throws InvalidOperationException
* [#526](https://github.com/dotnet/BenchmarkDotNet/issues/526) Remove project.json support
* [#529](https://github.com/dotnet/BenchmarkDotNet/issues/529) No namespace in export filenames can lead to data loss
* [#530](https://github.com/dotnet/BenchmarkDotNet/issues/530) Build error on Appveyor with recent changes
* [#533](https://github.com/dotnet/BenchmarkDotNet/issues/533) When I clone, build, and run BenchmarkDotNet.Samples I get an error
* [#534](https://github.com/dotnet/BenchmarkDotNet/issues/534) Allow the users to compare 32 vs 64 RyuJit for .NET Core
* [#535](https://github.com/dotnet/BenchmarkDotNet/issues/535) No way to set RuntimeFrameworkVersion in multiple-version config
* [#536](https://github.com/dotnet/BenchmarkDotNet/issues/536) Strange disassembly ordering/truncation
* [#537](https://github.com/dotnet/BenchmarkDotNet/issues/537) Can't benchmark a netstandard2.0 project
* [#538](https://github.com/dotnet/BenchmarkDotNet/issues/538) Duplicate using causing benchmark not to work
* [#539](https://github.com/dotnet/BenchmarkDotNet/issues/539) Target .NET Core 2.0 to take advantage of the new APIs 
* [#540](https://github.com/dotnet/BenchmarkDotNet/issues/540) Artifacts for disassembler projects
* [#542](https://github.com/dotnet/BenchmarkDotNet/issues/542) Problems with Disassembler + Job.Dry
* [#555](https://github.com/dotnet/BenchmarkDotNet/issues/555) Test "CanDisassembleAllMethodCalls" fails on Ubuntu
* [#556](https://github.com/dotnet/BenchmarkDotNet/issues/556) Table in report is broken in VSCode markdown viewer
* [#558](https://github.com/dotnet/BenchmarkDotNet/issues/558) Warn the users when running Benchmarks from xUnit with shadow copy enabled 
* [#559](https://github.com/dotnet/BenchmarkDotNet/issues/559) DissassemblyDiagnoser jit/arch info seems to be wrong
* [#561](https://github.com/dotnet/BenchmarkDotNet/issues/561) Strange behaviour when benchmark project is build in debug mode
* [#562](https://github.com/dotnet/BenchmarkDotNet/issues/562) DisassemblyDiagnoser crashes on overloaded benchmark
* [#564](https://github.com/dotnet/BenchmarkDotNet/issues/564) [Bug] Benchmarking a method doesn't run global setup when filter is applied
* [#571](https://github.com/dotnet/BenchmarkDotNet/issues/571) Allow users to use non compile-time constants as Parameters

#### Merged Pull Requests

* [#507](https://github.com/dotnet/BenchmarkDotNet/pull/507) Fix a typo in Jobs.md 
* [#508](https://github.com/dotnet/BenchmarkDotNet/pull/508) Fixed some typos and grammar
* [#512](https://github.com/dotnet/BenchmarkDotNet/pull/512) Warning about antivirus software after benchmark failure
* [#514](https://github.com/dotnet/BenchmarkDotNet/pull/514) #495 - Unit test for reading attributes from the base class
* [#515](https://github.com/dotnet/BenchmarkDotNet/pull/515) Fix #513 - IterationSetup not run in Job.InProcess
* [#518](https://github.com/dotnet/BenchmarkDotNet/pull/518) Fixed information about MemoryDiagnoser
* [#520](https://github.com/dotnet/BenchmarkDotNet/pull/520) XML Exporter documentation and samples
* [#525](https://github.com/dotnet/BenchmarkDotNet/pull/525) adding validator for setup cleanup attributes
* [#527](https://github.com/dotnet/BenchmarkDotNet/pull/527) Detecting virtual machine hypervisor, #167
* [#531](https://github.com/dotnet/BenchmarkDotNet/pull/531) Remove --no-build argument for dotnet test & pack commands
* [#532](https://github.com/dotnet/BenchmarkDotNet/pull/532) Fix type of local in EmitInvokeMultipleBody
* [#547](https://github.com/dotnet/BenchmarkDotNet/pull/547) Fix markdown headers
* [#548](https://github.com/dotnet/BenchmarkDotNet/pull/548) Fix condition in package reference list and update dotnet cli version from 1.0.4 to 2.0.0 for non-Windows system
* [#549](https://github.com/dotnet/BenchmarkDotNet/pull/549) Project files cleanup
* [#552](https://github.com/dotnet/BenchmarkDotNet/pull/552) Fix exporters to use fully qualified filenames
* [#563](https://github.com/dotnet/BenchmarkDotNet/pull/563) Remove leading space character in a MD table row, #556
* [#565](https://github.com/dotnet/BenchmarkDotNet/pull/565) Single point of full config creation 
* [#569](https://github.com/dotnet/BenchmarkDotNet/pull/569) Update cakebuild scripts

_Date: November 03, 2017_

_Milestone: [v0.10.10](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.10)_
([List of commits](https://github.com/dotnet/BenchmarkDotNet/compare/v0.10.9...v0.10.10))

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.10
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.10
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.10
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.10

## 0.10.9
* Migrate from custom build scripts to Cake (C# Make) ([#426](https://github.com/dotnet/BenchmarkDotNet/issues/426), [#475](https://github.com/dotnet/BenchmarkDotNet/pull/475), thanks [@Ky7m](https://github.com/Ky7m))
* Target Setup methods for specific Benchmarks ([#469](https://github.com/dotnet/BenchmarkDotNet/issues/469), [#501](https://github.com/dotnet/BenchmarkDotNet/pull/501), thanks [@ipjohnson](https://github.com/ipjohnson))
* Many improvements in XmlExporter ([#476](https://github.com/dotnet/BenchmarkDotNet/pull/476), [#488](https://github.com/dotnet/BenchmarkDotNet/pull/488), thanks [@Teknikaali](https://github.com/Teknikaali))
* Add MemoryDiagnoser results to JsonExporter output ([#453](https://github.com/dotnet/BenchmarkDotNet/issues/453), [#478](https://github.com/dotnet/BenchmarkDotNet/pull/478), thanks [@Teknikaali](https://github.com/Teknikaali))
* Detect correct version of .NET Core (+ improved presentation for information about runtime) ([#448](https://github.com/dotnet/BenchmarkDotNet/issues/448), [ed586585...ed586585](https://github.com/dotnet/BenchmarkDotNet/compare/dc6dc411b4d8703d0a1abafe64fb1e0b0a83af1f...cea199f74923c99f88f4bb4d53e37f86b10269b7))
* Fix UnauthorizedAccessException ([#380](https://github.com/dotnet/BenchmarkDotNet/issues/380), [#390](https://github.com/dotnet/BenchmarkDotNet/issues/390), [#490](https://github.com/dotnet/BenchmarkDotNet/issues/490), [#491](https://github.com/dotnet/BenchmarkDotNet/issues/491), [8505abb5](https://github.com/dotnet/BenchmarkDotNet/commit/8505abb5416bad90cda03f4972b067f9ac44b304))
* Fix app.config generation ([#499](https://github.com/dotnet/BenchmarkDotNet/issues/499), [dc6dc411](https://github.com/dotnet/BenchmarkDotNet/commit/dc6dc411b4d8703d0a1abafe64fb1e0b0a83af1f))
* Fix incorrect order of IterationCleanup and Benchmark jitting ([#481](https://github.com/dotnet/BenchmarkDotNet/issues/481), [#503](https://github.com/dotnet/BenchmarkDotNet/pull/503))
* Fix test scripts for MacOS+zsh ([1177c8](https://github.com/dotnet/BenchmarkDotNet/commit/1177c80e2dbe931439e44bb0ce2ce25cad8b9ba2))
* Unix-related ProcessorAffinity fixes ([#474](https://github.com/dotnet/BenchmarkDotNet/issues/474), [26d44411](https://github.com/dotnet/BenchmarkDotNet/commit/26d44411ea47f28a9cc7df84b2df0ef89b2bbcf7))
* Minor fixes in docs ([#465](https://github.com/dotnet/BenchmarkDotNet/pull/465), [#467](https://github.com/dotnet/BenchmarkDotNet/pull/467), [#473](https://github.com/dotnet/BenchmarkDotNet/pull/473), [#480](https://github.com/dotnet/BenchmarkDotNet/pull/480), [#483](https://github.com/dotnet/BenchmarkDotNet/pull/483), thanks [@mtschneiders](https://github.com/mtschneiders), [@davkean](https://github.com/davkean), [@aarondandy](https://github.com/aarondandy), [@AmadeusW](https://github.com/AmadeusW))
* Temporary hacks for [appveyor connectivity incident](https://appveyor.statuspage.io/incidents/m2vdvw39kdk8) ([#497](https://github.com/dotnet/BenchmarkDotNet/pull/497), [#506](https://github.com/dotnet/BenchmarkDotNet/pull/506))
* Additional warnings for incorrect Configs ([#482](https://github.com/dotnet/BenchmarkDotNet/issues/482), [eb84825f](https://github.com/dotnet/BenchmarkDotNet/commit/eb84825ff08aa5d23d2d512d4d4bde3e95ca0815))
* Additional warnings for F# methods with spaces ([#479](https://github.com/dotnet/BenchmarkDotNet/issues/479), [3c2c8dec](https://github.com/dotnet/BenchmarkDotNet/commit/3c2c8dec28d6c570f2901001058cd9c6000e6ca2), [7ba1c809](https://github.com/dotnet/BenchmarkDotNet/commit/7ba1c809004e0b75eaa87724155480eaf623f8a9), [3ca39afe](https://github.com/dotnet/BenchmarkDotNet/commit/3ca39afe9f0d25359f9b092181beb02d57c5ad32))

_Date: July 28, 2017_

_Milestone: [v0.10.9](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.9)_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.9
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.9
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.9
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.9

## 0.10.8
* Legend for time units ([#349](https://github.com/dotnet/BenchmarkDotNet/issues/349), [#459](https://github.com/dotnet/BenchmarkDotNet/issues/459), [f14e508e](https://github.com/dotnet/BenchmarkDotNet/commit/f14e508e44b510a26cc3ec5aed30ee7843a92baf))
* XML exporter ([#157](https://github.com/dotnet/BenchmarkDotNet/issues/157), [#452](https://github.com/dotnet/BenchmarkDotNet/pull/452), [a0148db8](https://github.com/dotnet/BenchmarkDotNet/commit/a0148db80c518a9d255f496534a8d1666be52c69))
* .NET Framework 4.7 support ([#461](https://github.com/dotnet/BenchmarkDotNet/issues/461), [3f2b5c3c](https://github.com/dotnet/BenchmarkDotNet/commit/3f2b5c3c134c62f34f0ecf1a9c90d91ad37f2c6a), [5513873a](https://github.com/dotnet/BenchmarkDotNet/commit/5513873ac40d07583d6136e431e3b7c8cdf6c851))
* Public API for AllocationQuantum ([#450](https://github.com/dotnet/BenchmarkDotNet/issues/450), [#462](https://github.com/dotnet/BenchmarkDotNet/pull/462), [a0148db8](https://github.com/dotnet/BenchmarkDotNet/commit/a0148db80c518a9d255f496534a8d1666be52c69))

_Date: June 09, 2017_

_Milestone: [v0.10.8](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.8)_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.8
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.8
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.8
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.8

## 0.10.7

* LINQPad support (5.22.05+) ([#66](https://github.com/dotnet/BenchmarkDotNet/issues/66), [#445](https://github.com/dotnet/BenchmarkDotNet/issues/445))
* Benchmark filters and categories ([#248](https://github.com/dotnet/BenchmarkDotNet/issues/248))
* Updated setup/cleanup attributes: `[GlobalSetup]`, `[GlobalCleanup]`, `[IterationSetup]`, `[IterationCleanup]` ([#270](https://github.com/dotnet/BenchmarkDotNet/issues/270), [#274](https://github.com/dotnet/BenchmarkDotNet/issues/274), [#325](https://github.com/dotnet/BenchmarkDotNet/issues/325), [#456](https://github.com/dotnet/BenchmarkDotNet/issues/456))
* Better Value Types support ([afa803d0](https://github.com/dotnet/BenchmarkDotNet/commit/afa803d0e38c0e11864b2e4394d4a85d3801d944))
* Building Sources on Linux: it's possible to build the solution (with unloaded F#/VB projects), run samples (for both net46/netcoreapp1.1), run unit tests (for netcoreapp1.1 only)
* Fix minor bugs in `JsonExporter` ([#451](https://github.com/dotnet/BenchmarkDotNet/pull/451))

_Date: June 05, 2017_

_Milestone: [v0.10.7](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.7)_

_Overview post: http://aakinshin.net/blog/post/bdn-v0_10_7/_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.7
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.7
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.7
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.7

## 0.10.6

* Removed buggy allocation from Engine which was spoiling the results of MemoryDiagnoser for micro benchmarks. This part of the code is now guarded with very strict integration tests, it should never happen again. We now also exclude the side effects of the Allocation Quantum. **This bug was serious, you must update to `0.10.6`** ([#439](https://github.com/dotnet/BenchmarkDotNet/issues/439))
* Support of the `PackageTargetFallback` setting which allows to reference components that target old framework monikers (like `dotnet5.4` or `portable-net45+win8`) ([#438](https://github.com/dotnet/BenchmarkDotNet/issues/438))
* Added `InstructionRetiredPerCycleColumn` which shows up automatically when `HardwareCounter.InstructionRetired` and `HardwareCounter.TotalCycles` are used.
* Support benchmark classes without namespace ([#446](https://github.com/dotnet/BenchmarkDotNet/issues/446))
* Fix problem with RPlotExporter and quoted directories in %PATH% ([#446](https://github.com/dotnet/BenchmarkDotNet/issues/446))
* Show Windows brand version in summary

_Date: May 12, 2017_

_Milestone: [v0.10.6](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.6)_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.6
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.6
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.6
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.6

## 0.10.5

* Fixed SizeUnit presentation in the summary table ([#434](https://github.com/dotnet/BenchmarkDotNet/issues/434))
* In MemoryDiagnoser, now 1kB = 1024B (instead of 1000 in v0.10.4) ([#434](https://github.com/dotnet/BenchmarkDotNet/issues/434))
* Fix false allocations detection ([#436](https://github.com/dotnet/BenchmarkDotNet/pull/436) [9b44de70](https://github.com/dotnet/BenchmarkDotNet/commit/9b44de704b96e2333d762b14daa152d859b1917d))
* Hide ScaledSD column for small values ([da857ad7](https://github.com/dotnet/BenchmarkDotNet/commit/da857ad7eda77db813692d3c3678f8ad04f5af78))
* Autoselecting amount of digits after the decimal point ([#404](https://github.com/dotnet/BenchmarkDotNet/issues/404))

_Date: April 26, 2017_

_Milestone: [v0.10.5](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.5)_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.5
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.5
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.5
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.5

## 0.10.4

* New logo
* Update to Roslyn 2.0, drop .NET 4.5 support ([#303](https://github.com/dotnet/BenchmarkDotNet/issues/303))
* Initial support of HardwareCounters (Windows only)
* Initial experimental support of in-process benchmarks
* Optional configs for `BenchmarkSwitcher` ([#391](https://github.com/dotnet/BenchmarkDotNet/issues/391), [#392](https://github.com/dotnet/BenchmarkDotNet/pull/392))
* Host API interface ([#356](https://github.com/dotnet/BenchmarkDotNet/pull/356))
* Improved measurements for async benchmarks ([#415](https://github.com/dotnet/BenchmarkDotNet/issues/415))
* Improved precision level (MinIterationTimes is 500ms instead of 200ms; introduced `AccuracyMode.MaxAbsoluteError` and `AccuracyMode.MaxRelativeError` instead of `AccuracyMode.MaxStdErrRelative`; logic which select amount of iterations uses confidence intervals instead of standard errors; the Error column (half of CI99.9%) is shown by default instead of StdErr)
* Introduced `ISummaryStyle`, raw data in CSV reports ([#118](https://github.com/dotnet/BenchmarkDotNet/issues/118), [#146](https://github.com/dotnet/BenchmarkDotNet/issues/146), [#396](https://github.com/dotnet/BenchmarkDotNet/pull/396))
* Handle cases when report files are existed and locked ([#414](https://github.com/dotnet/BenchmarkDotNet/issues/414), [#416](https://github.com/dotnet/BenchmarkDotNet/pull/416))
* MarkdownExporter right-justifies numeric columns ([#421](https://github.com/dotnet/BenchmarkDotNet/pull/421))
* Better colors for console output ([#376](https://github.com/dotnet/BenchmarkDotNet/issues/376))
* Column legends
* Add information about CPU microarchitecture for well-known processors to summary
* Fix AssemblyInformationalVersionAttribute ([#382](https://github.com/dotnet/BenchmarkDotNet/issues/382))
* Fix incorrect method filtering in BenchmarkSwitcher ([#365](https://github.com/dotnet/BenchmarkDotNet/issues/365))
* Fix OS Version in Summary for Windows 10 ([#351](https://github.com/dotnet/BenchmarkDotNet/issues/351))
* Fix OS Version on Mono
* Fix --class and --method filtering  ([#249](https://github.com/dotnet/BenchmarkDotNet/issues/249))
* Fix --exporters option ([#189](https://github.com/dotnet/BenchmarkDotNet/issues/189))
* Fix escaping logic in CsvExporter ([#294](https://github.com/dotnet/BenchmarkDotNet/issues/294), [#409](https://github.com/dotnet/BenchmarkDotNet/pull/409))
* [Fix](https://github.com/dotnet/BenchmarkDotNet/commit/0a251b81b826876179740cc8b79c994a73a5cd51) MacOS detection
* Minor bugfixes and API improvements

_Date: April 21, 2017_

_Milestone: [v0.10.4](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.4)_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.4
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.4
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.4
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.4

## 0.10.3

* **New .csprojs** support for .NET Core. Also for F# ([#366](https://github.com/dotnet/BenchmarkDotNet/issues/366))!
* New plots and RPlotExporter (density plots for each job; cumulative mean plots)
* Fixed exporter order (now RPlotExporer uses the actual measurements instead of previous version)
* Xplat improvments in RuntimeInformation
* Introduced `RunStrategy.Monitoring`
* Possibility to set custom path for Mono ([#306](https://github.com/dotnet/BenchmarkDotNet/issues/306))
* Possibility to set any .NET Core version >= 1.1 ([#336](https://github.com/dotnet/BenchmarkDotNet/issues/336))
* **MemoryDiagnoser is now disabled by default (Breaking changes!!)** ([#369](https://github.com/dotnet/BenchmarkDotNet/issues/369))

_Date: March 01, 2017_

_Milestone: [v0.10.3](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.3)_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.3
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.3
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.3
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.3

## 0.10.2

* Closed [#307](https://github.com/dotnet/BenchmarkDotNet/issues/307): culture invariant statistics output
* Closed [#321](https://github.com/dotnet/BenchmarkDotNet/issues/321): persist optimized, auto-generated dll compiled from url/plain code
* Closed [#322](https://github.com/dotnet/BenchmarkDotNet/issues/332): always restore the console foreground color
* Closed [#337](https://github.com/dotnet/BenchmarkDotNet/issues/337): Better detection of Rscript.exe in RPlotExporter 
* Closed [#345](https://github.com/dotnet/BenchmarkDotNet/issues/345): fix bug in WelchTTestPValueColumn for DryJob
* VS 2017 [compatibility fix](https://github.com/dotnet/BenchmarkDotNet/commit/f4bdae5b7e203e0f0a7d283db5faa78107674f31)
* [fix](https://github.com/dotnet/BenchmarkDotNet/commit/24dea483b8312efba669d82a6fac3603e60050f5) bold markup for Atlassian exporter
* Improved precision of nanobenchmarks
* Minor infrastructure changes and misc fixes

_Date: January 21, 2017_

_Milestone: [v0.10.2](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.2)_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.2
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.2
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.2
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.2

## 0.10.1

* MemoryDiagnoser got improved. The changes:
  * Memory Diagnoser is now part of BenchmarkDotNet.Core.dll, and it's **enabled by default**
  * MemoryDiagnoser is **100% accurate** about allocated memory when using default settings or Job.ShortRun or any longer job. (see [#284](https://github.com/dotnet/BenchmarkDotNet/pull/284))
  * Memory Diagnoser no longer includes allocations from Cleanup/Setup methods (see [#186](https://github.com/dotnet/BenchmarkDotNet/issues/186))
  * the results are now scaled so they are stable across the runs. (see [#133](https://github.com/dotnet/BenchmarkDotNet/issues/133))
* .NET Core 1.1+ support, we no longer support 1.0, we target netcoreapp1.1 now. Reason: we wanted to use `GC.GetAllocatedBytesForCurrentThread` in MemoryDiagnoser which is available only in 1.1+
* Improved information about environment in summary
* Minor bugfixes

_Date: December 04, 2016_

_Milestone: [v0.10.1](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.1)_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.1
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.1
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.1
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.1

## 0.10.0

* Now BenchmarkDotNet is a part of .NET Foundation
* Job and Column API refactoring (see new documentation)
* Measurement engine improvements
* Horology enhancement (see `TimeInterval` and `Frequency`)
* Introduced `RankColumn` which is based on `WelchTTest` (see [157aabc3](https://github.com/PerfDotNet/BenchmarkDotNet/commit/cf839a0d7ecfdf93da709b63fe324fd2157aabc3))
* JsonExporters refactoring (see the Exporters/Json section in the documentation)
  * Renamed JsonExporters classed and attributes
  * JsonExporters with custom settings
  * JsonExporters now includes information about the target type namespace (see [#246](https://github.com/PerfDotNet/BenchmarkDotNet/issues/246)).
* Add `JetBrains.Annotations` (see [#253](https://github.com/PerfDotNet/BenchmarkDotNet/pull/253))
* RFC 4180 support in CSV exporters (see [#241](https://github.com/PerfDotNet/BenchmarkDotNet/issues/241))
* Many bugfixes

_Date: November 10, 2016_

_Milestone: [v0.10.0](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.0)_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.0
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.0
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.0
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.0

_Online Documentation:_ https://dotnet.github.io/BenchmarkDotNet/

## 0.9.9

* Attribute config style (see [#166](https://github.com/PerfDotNet/BenchmarkDotNet/issues/166))
* [Online documentation](https://perfdotnet.github.io/BenchmarkDotNet/index.htm) (see [#219](https://github.com/PerfDotNet/BenchmarkDotNet/issues/219))
* Mono LLVM support (see [#226](https://github.com/PerfDotNet/BenchmarkDotNet/issues/226))
* Async method support (see [#236](https://github.com/PerfDotNet/BenchmarkDotNet/issues/236))
* NuGet packages and repo layout restructuring (see [#225](https://github.com/PerfDotNet/BenchmarkDotNet/issues/225), [#228](https://github.com/PerfDotNet/BenchmarkDotNet/issues/228))
* `[Cleanup]` attribute (see [#215](https://github.com/PerfDotNet/BenchmarkDotNet/issues/215))
* New statistics columns: `Skewness`, `Kurtosis`, `WelchTTestPValue`, Improved math for the `Scaled` column
* Now current default branch is `master`
* Minor improvements and bug fixes

_Date: August 18, 2016_

_Milestone: [v0.9.9](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.9.9)_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.9
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.9.9
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.9.9
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.9.9

_Online Documentation:_ https://perfdotnet.github.io/BenchmarkDotNet/

## 0.9.8

* CoreCLR RTM support (see [#216](https://github.com/PerfDotNet/BenchmarkDotNet/issues/216)). **Breaking change:** we have dropped dnx451 and dnxcore50 support.
* Migration from MSBuild to Roslyn, which supports Mono on Linux and MacOS (see [#149](https://github.com/PerfDotNet/BenchmarkDotNet/issues/149)).  **Breaking change:** we have dropped .NET 4.0 support.
* Ability to manage GC mode: turn on/off the Server/Concurrent GC modes, extend to CPU groups, set gcAllowVeryLargeObjects and avoid BenchmarkDotNet from forcing GC.Collect (see [#188](https://github.com/PerfDotNet/BenchmarkDotNet/issues/188),  [#76](https://github.com/PerfDotNet/BenchmarkDotNet/issues/76) and [#211](https://github.com/PerfDotNet/BenchmarkDotNet/issues/211))
* Support CopyToOutput (see [#212](https://github.com/PerfDotNet/BenchmarkDotNet/issues/212)). Now you can use native dependencies as well as custom files.
* Copying custom settings from app.config (see [#108](https://github.com/PerfDotNet/BenchmarkDotNet/issues/108)). It means we support assembly binding redirects as well as custom connection strings etc.
* AsciiDocExporter (see [#169](https://github.com/PerfDotNet/BenchmarkDotNet/pull/169))
* Framework setting in Job has been removed (see [#194](https://github.com/PerfDotNet/BenchmarkDotNet/issues/194))
* Minor bugfixes and improvements

_Milestone: [v0.9.8](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.9.8)_

_Date: July 07, 2016_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.8
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.9.8

## 0.9.7

* .NET Core RC2 support (see [#187](https://github.com/PerfDotNet/BenchmarkDotNet/pull/187))
* Bugfixes

_Milestone: [v0.9.7](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.9.7)_

_Date: May 29, 2016_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.7
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.7-beta
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.9.7

## 0.9.6

* Added Percentiles (see [#164](https://github.com/PerfDotNet/BenchmarkDotNet/pull/164))
* Added support for Json export (see [#84](https://github.com/PerfDotNet/BenchmarkDotNet/issues/84))
* Bugfixes

_Milestone: [v0.9.6](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.9.6)_

_Date: May 11, 2016_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.6
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.6-beta
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.9.6

***

## 0.9.5

* Added validators, JitOptimizationsValidator detects all non-optimzied dlls that were referenced [#134](https://github.com/PerfDotNet/BenchmarkDotNet/issues/134)
* **Strong naming** [#101](https://github.com/PerfDotNet/BenchmarkDotNet/issues/101)
* Add `IOrderProvider` [#107](https://github.com/PerfDotNet/BenchmarkDotNet/issues/107)
* **Putting all the generated artifacts in a separate folder: ./BenchmarkDotNet.Artifacts/results** and ./BenchmarkDotNet.Artifacts/bin [#94](https://github.com/PerfDotNet/BenchmarkDotNet/issues/94)
* Printing dotnet cli version for .NET Core and Dnx451, informing user when not installed. Closed [#128](https://github.com/PerfDotNet/BenchmarkDotNet/issues/128)
* Supporting assembly redirects [#67](https://github.com/PerfDotNet/BenchmarkDotNet/issues/67)
* Changed used msbuild version: 12 for .NET 4.5 (VS 2013), 14 for .NET 4.6 (VS 2015). Closed [#132](https://github.com/PerfDotNet/BenchmarkDotNet/issues/132) and [#137](https://github.com/PerfDotNet/BenchmarkDotNet/issues/137)
* Switched to new ‘dotnet’ target framework monikers (dotnet5.4 instead of dnxcore50), [why](https://github.com/aspnet/Announcements/issues/98)
* dnx452, dnx46, net462 support added
* Executing single Benchmark for multiple Runtimes also with Diagnoser attached (see [#117](https://github.com/PerfDotNet/BenchmarkDotNet/pull/117))
* Misc minor changes

_Milestone: [v0.9.5](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.9.5)_

_Date: May 02, 2016_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.5
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.5-beta

***

## 0.9.4

* Improved messages about error in benchmarks, see [#104](https://github.com/PerfDotNet/BenchmarkDotNet/issues/104)
* Natural sort order, see [#92](https://github.com/PerfDotNet/BenchmarkDotNet/issues/92), [#95](https://github.com/PerfDotNet/BenchmarkDotNet/issues/95), [#97](https://github.com/PerfDotNet/BenchmarkDotNet/issues/97)
* Improved `double`/`float`/`decimal`/`enum` support for Params, see [#96](https://github.com/PerfDotNet/BenchmarkDotNet/issues/96), [#105](https://github.com/PerfDotNet/BenchmarkDotNet/issues/105), [#116](https://github.com/PerfDotNet/BenchmarkDotNet/issues/116)
* Now environment info includes information about `HardwareTimerKind` and `JitModules`
* Added `DryConfig`
* Improved export performance, closed [#119](https://github.com/PerfDotNet/BenchmarkDotNet/issues/119), merged [#124](https://github.com/PerfDotNet/BenchmarkDotNet/pull/124)
* Better cmd-line discoverability (see [#78](https://github.com/PerfDotNet/BenchmarkDotNet/issues/78)), e.g. run `Benchmark.exe --help` and some useful information will be printed
* Supporting all kinds of references for generated project (exact version, custom paths, GAC, sub-folders, dependent assemblies not copied), closed [#41](https://github.com/PerfDotNet/BenchmarkDotNet/issues/41), [#49](https://github.com/PerfDotNet/BenchmarkDotNet/issues/49), [#72](https://github.com/PerfDotNet/BenchmarkDotNet/issues/72), [#123](https://github.com/PerfDotNet/BenchmarkDotNet/issues/123), merged [#125](https://github.com/PerfDotNet/BenchmarkDotNet/pull/125)
* Friendliness to LinqPad restored, closed [#66](https://github.com/PerfDotNet/BenchmarkDotNet/issues/66), merged [#125](https://github.com/PerfDotNet/BenchmarkDotNet/pull/125)

_Milestone: [v0.9.4](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.9.4)_

_Date: March 24, 2016_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.4
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.4-beta

***

## 0.9.3

* CoreCLR support (Closed [#52](https://github.com/PerfDotNet/BenchmarkDotNet/issues/52), Merged [#113](https://github.com/PerfDotNet/BenchmarkDotNet/issues/113))

_Milestone: [v0.9.3](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.9.3)_

_Date: March 13, 2016_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.3
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.3-beta

***

## 0.9.2
* Dnx451 support (Closed [#51](https://github.com/PerfDotNet/BenchmarkDotNet/issues/51), Merged [#87](https://github.com/PerfDotNet/BenchmarkDotNet/issues/87))

_Milestone: [v0.9.2](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.9.2)_

_Date: March 5, 2016_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.2

***

## 0.9.1
* Fixed: [#70](https://github.com/PerfDotNet/BenchmarkDotNet/issues/70), [#90](https://github.com/PerfDotNet/BenchmarkDotNet/issues/90)

_Date: February 10, 2016_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.1

***

## 0.9.0
* New API
* Autodetermination of amount iteration for warmup/target idle/main iterations, duration of iteration, amount of CLR launches.

_Date: February 9, 2016_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.9.0

***

## 0.8.2
* Changes in the Summary table
  * Summary table now supports ResultExtenders that can add new column to the table
  * Now we use [StandardError](https://en.wikipedia.org/wiki/Standard_error) (aka `Error`) as the main accuracy metric
  * Columns `op/s`, `StdDev` are disabled by default (you can add it via ResultExtenders)
* Statistic improvements, now you have detailed statistic in the console log like follows:
```
Mean = 118.5298 us, StdError = 1.2863 us (N = 30, StdDev = 7.0454 us)
Min = 109.1602 us, Median = 117.1794 us, Max = 132.5764 us
IQR = 10.1244 us, LowerFence = 98.0834 us, UpperFence = 138.5810 us
ConfidenceInterval = [116.0086 us; 121.0510 us] (CI 95%)
```
* Added the `Baseline` feature, see [#64](https://github.com/PerfDotNet/BenchmarkDotNet/issues/64)
* Export improvements, now you have files `<BenchmarkName>-report-github.md`, `<BenchmarkName>-report-stackoverflow.md` for easy publishing results on GitHub and StackOverflow.
* Basic plotting. Added new `BenchmarkRPlotExporter` that creates `BuildPlots.R` in the bin directory. It is an R script that generates boxplot and barplot for your benchmarks (you should have installed R with defined `R_HOME` environment variable)
* Updated environment info
  * Added Stopwatch `Frequency` and `Resolution`
  * Split common benchmark properties (like `Mode`, `Platform`, `Runtime`) in several lines (3 properties per line)
* Log improvements: add total time, statistics, list of exported files
* Bug fixes

_Date: January 19, 2016_

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.8.2