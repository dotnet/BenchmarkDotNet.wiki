## 0.10.14

In the [v0.10.14](https://github.com/dotnet/BenchmarkDotNet/issues?q=milestone:v0.10.14) scope,
8 issues were resolved and 11 pull requests where merged.
This release includes 47 commits by 8 contributors.

### Resolved issues (8)

* [#256](https://github.com/dotnet/BenchmarkDotNet/issues/256) Per-method parameterization (assignee: [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [#429](https://github.com/dotnet/BenchmarkDotNet/issues/429) Detect multimodal distributions (assignee: [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [#496](https://github.com/dotnet/BenchmarkDotNet/issues/496) Integration with TravisCI (assignee: [@jongalloway](https://github.com/jongalloway))
* [#684](https://github.com/dotnet/BenchmarkDotNet/issues/684) Horology.ClockTests.ChronometerTest fails on Travis CI (macOS) (assignee: [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [#689](https://github.com/dotnet/BenchmarkDotNet/issues/689) DisassemblyDiagnoser for Mono does not work on Windows and Linux (assignee: [@morgan-kn](https://github.com/morgan-kn))
* [#691](https://github.com/dotnet/BenchmarkDotNet/issues/691) Cannot run F# benchmarks when benchmark returns F# generic (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#697](https://github.com/dotnet/BenchmarkDotNet/issues/697) Copy custom setting from app.config in multitarget projects (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#706](https://github.com/dotnet/BenchmarkDotNet/issues/706) Support private builds of .NET Runtime (assignee: [@adamsitnik](https://github.com/adamsitnik))

### Merged pull requests (11)

* [#577](https://github.com/dotnet/BenchmarkDotNet/pull/577) Arguments (by [@adamsitnik](https://github.com/adamsitnik))
* [#647](https://github.com/dotnet/BenchmarkDotNet/pull/647) Histograms and multimodal distribution detection, fixes #429 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [#674](https://github.com/dotnet/BenchmarkDotNet/pull/674) Cleanup suggested by VS2017 Code Analysis (plus one typo) (by [@shoelzer](https://github.com/shoelzer))
* [#675](https://github.com/dotnet/BenchmarkDotNet/pull/675) Fix IDE0034: 'default' expression can be simplified (by [@shoelzer](https://github.com/shoelzer))
* [#676](https://github.com/dotnet/BenchmarkDotNet/pull/676) Correct NodeTime text which links to NodaTime api (by [@MishaHusiuk](https://github.com/MishaHusiuk))
* [#681](https://github.com/dotnet/BenchmarkDotNet/pull/681) Fix typo (Perdictor -> Predictor) (by [@dmitry-ra](https://github.com/dmitry-ra))
* [#682](https://github.com/dotnet/BenchmarkDotNet/pull/682) Fix typo (Perdictor -> Predictor) (by [@dmitry-ra](https://github.com/dmitry-ra))
* [#683](https://github.com/dotnet/BenchmarkDotNet/pull/683) Integration with TravisCI (by [@Ky7m](https://github.com/Ky7m))
* [#694](https://github.com/dotnet/BenchmarkDotNet/pull/694) Fix 689 (by [@morgan-kn](https://github.com/morgan-kn))
* [#695](https://github.com/dotnet/BenchmarkDotNet/pull/695) Rename Program to UniqueProgramName to avoid conflicts, fixes #691 (by [@adamsitnik](https://github.com/adamsitnik))
* [#696](https://github.com/dotnet/BenchmarkDotNet/pull/696) Build system: Update dotnet SDK and dotnet runtime. Enable FastTests netcoreapp1.1 on non-Windows. (by [@Ky7m](https://github.com/Ky7m))

### Commits (47)

* [41aeea](https://github.com/dotnet/BenchmarkDotNet/commit/41aeea864dc474089cc12e365b9f90aaaf30bcd7) Histograms and multimodal distribution detection, fixes #429 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [960e58](https://github.com/dotnet/BenchmarkDotNet/commit/960e58ae4574d28eba7e077d12bcae5da5617433) Handle measurements with zero operations (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [19cddd](https://github.com/dotnet/BenchmarkDotNet/commit/19cdddef766eaf575a4bbbcd4902dfbd05841c99) Fix typo in BaselineScaledColumn.cs (by [@dfederm](https://github.com/dfederm))
* [a99594](https://github.com/dotnet/BenchmarkDotNet/commit/a99594845336557f684d77a2ecfb6e38398d25df) Merge pull request #673 from dfederm/dfederm/fix-typo (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [5b3425](https://github.com/dotnet/BenchmarkDotNet/commit/5b34257e3a9f86c113a3fcb9561ffc00c33009b0) Cleanup suggested by VS2017 Code Analysis (plus one typo) (#674) (by [@shoelzer](https://github.com/shoelzer))
* [16b611](https://github.com/dotnet/BenchmarkDotNet/commit/16b6118bcda1acb92966957f90400d3a2c53e0a1) Fix IDE0034: 'default' expression can be simplified (by [@shoelzer](https://github.com/shoelzer))
* [048b32](https://github.com/dotnet/BenchmarkDotNet/commit/048b32a7f79c744614e497806fc761e7744f2e4f) Merge pull request #675 from shoelzer/master (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [9d5f71](https://github.com/dotnet/BenchmarkDotNet/commit/9d5f718dd9e4ddaebc7b2d0a5ce55201a237bcca) Correct NodeTime text which links to NodaTime lib (by [@MishaHusiuk](https://github.com/MishaHusiuk))
* [c450c7](https://github.com/dotnet/BenchmarkDotNet/commit/c450c7cb24bfd26299ca515d84b63cb75d260113) Merge pull request #676 from MishaHusiuk/patch-1 (by [@adamsitnik](https://github.com/adamsitnik))
* [9fad52](https://github.com/dotnet/BenchmarkDotNet/commit/9fad526013e8e920abdb78d6eca80967d291144c) Fix typo (Perdictor -> Predictor) (by [@dmitry-ra](https://github.com/dmitry-ra))
* [3d906f](https://github.com/dotnet/BenchmarkDotNet/commit/3d906fcc7fcddbfa2868bd840dd1f1082993817a) Fix typo (Perdictor -> Predictor) (by [@dmitry-ra](https://github.com/dmitry-ra))
* [d1a48e](https://github.com/dotnet/BenchmarkDotNet/commit/d1a48e7387992a91cb12b4a059cea55714d31bc4) Merge pull request #681 from dmitry-ra/master (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [4ccd35](https://github.com/dotnet/BenchmarkDotNet/commit/4ccd352ef4863e4836d87fe40037d0432ef51b11) Merge pull request #682 from dmitry-ra/patch-1 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [f743a1](https://github.com/dotnet/BenchmarkDotNet/commit/f743a17cafa3a28899ae01f962c01b69a0d8c540) CakeBuild 0.24.0 -> 0.26.1 (by [@Ky7m](https://github.com/Ky7m))
* [c5eb40](https://github.com/dotnet/BenchmarkDotNet/commit/c5eb4054be58b67c7fd1b932da9f3a60af349028) Remove postProjects from solution file. (by [@Ky7m](https://github.com/Ky7m))
* [e60387](https://github.com/dotnet/BenchmarkDotNet/commit/e60387eeceffbd9b3cb89fadba5185f16b8dce65) Pass correct configuration to test settings (by [@Ky7m](https://github.com/Ky7m))
* [224ab8](https://github.com/dotnet/BenchmarkDotNet/commit/224ab8edaed6c510a2b812fac36bc1b3a51fd230) Disable public sign option for F# project (by [@Ky7m](https://github.com/Ky7m))
* [ee98f3](https://github.com/dotnet/BenchmarkDotNet/commit/ee98f30366a14c31b0cb794c8382e4c7b950d7e1) Limit Max CPU count for msbuild workers (by [@Ky7m](https://github.com/Ky7m))
* [17031d](https://github.com/dotnet/BenchmarkDotNet/commit/17031d42b5bc716e1d4c472027334da5d0bb157e) Fix readme file (by [@Ky7m](https://github.com/Ky7m))
* [6fbae8](https://github.com/dotnet/BenchmarkDotNet/commit/6fbae80e5f300ee1d6fd24f1847ebaea369a6484) One more update to readme file (by [@Ky7m](https://github.com/Ky7m))
* [cb90f2](https://github.com/dotnet/BenchmarkDotNet/commit/cb90f264df1b1251b071487e9e2e703b767cbeda) disable Travis failing test #684 to unblock #683 (by [@adamsitnik](https://github.com/adamsitnik))
* [782ca7](https://github.com/dotnet/BenchmarkDotNet/commit/782ca71b701fcbaf558d948da0fec5fae44cd79d) Merge pull request #683 from Ky7m/Integration-with-TravisCI (by [@adamsitnik](https://github.com/adamsitnik))
* [eebf92](https://github.com/dotnet/BenchmarkDotNet/commit/eebf923782161fe908d8aa48d5b5ea4764f32456) Merge branch 'master' into multimodal (by [@adamsitnik](https://github.com/adamsitnik))
* [10511b](https://github.com/dotnet/BenchmarkDotNet/commit/10511b74d525d6705e901c8fb6b2307e95f2cf17) Merge pull request #647 from dotnet/multimodal (by [@adamsitnik](https://github.com/adamsitnik))
* [57bc17](https://github.com/dotnet/BenchmarkDotNet/commit/57bc17826f153a34032d256253fc77677fdc3d02) Fix bug in ClockTests.ChronometerTest, fixes #684 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [7c4b14](https://github.com/dotnet/BenchmarkDotNet/commit/7c4b14e4d68ad6dd595fa194be938245411d0e4f) Arguments (#577), fixes #256 (by [@adamsitnik](https://github.com/adamsitnik))
* [40771c](https://github.com/dotnet/BenchmarkDotNet/commit/40771c7ea54b1a2d8eda5492b953e3843eb2cac4) Update dotnet SDK (2.1.4 -> 2.1.101) and dotnet runtime (1.1.6 -> 1.1.7). (by [@Ky7m](https://github.com/Ky7m))
* [88a9db](https://github.com/dotnet/BenchmarkDotNet/commit/88a9db59c473b75935240dd98fa5788d7816fab5) Merge pull request #696 from Ky7m/build-runtime-update (by [@adamsitnik](https://github.com/adamsitnik))
* [4ac6ad](https://github.com/dotnet/BenchmarkDotNet/commit/4ac6ad6fec08ef8cf5a7edf6008f964a24b7e9a7) we need different name than typical "Program" to avoid problems with referenc... (by [@adamsitnik](https://github.com/adamsitnik))
* [1178d6](https://github.com/dotnet/BenchmarkDotNet/commit/1178d6bb00746ba79681175bb9ca00f86086a499) Update build badges (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [24ed1f](https://github.com/dotnet/BenchmarkDotNet/commit/24ed1f45a8c69a6c1d0d6fa4e4c086acee4fc6ed) ProcessHelper: handle null Data values in OutputDataReceived, fix #689 (by [@morgan-kn](https://github.com/morgan-kn))
* [7a3d2b](https://github.com/dotnet/BenchmarkDotNet/commit/7a3d2b523d18f00dbc0ebd5e1e4590458ca0f2c2) MonoDisassembler improvements (by [@morgan-kn](https://github.com/morgan-kn))
* [f1a0f5](https://github.com/dotnet/BenchmarkDotNet/commit/f1a0f5ba7acc35069d42f2a75bf976608f055b7d) Merge pull request #694 from morgan-kn/Fix689 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [428905](https://github.com/dotnet/BenchmarkDotNet/commit/428905890bd88e341c83e8a8b68ba1d0841c1e01) .NET Core apps are .dlls (not .exes), fixes #697 (by [@adamsitnik](https://github.com/adamsitnik))
* [befbc8](https://github.com/dotnet/BenchmarkDotNet/commit/befbc8fb292689c6cca192fa5f6a125cde151bec) Add FAQ notes about #692 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [b4504b](https://github.com/dotnet/BenchmarkDotNet/commit/b4504b925096dfe0887f6a5bf5a8aef6b439116e) Support private builds of .NET Runtime, fixes #706 (by [@adamsitnik](https://github.com/adamsitnik))
* [c93e1e](https://github.com/dotnet/BenchmarkDotNet/commit/c93e1e0502b620d00881713123659ded30ca9b32) Introduce separate logic for Windows10 brand strings (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [685766](https://github.com/dotnet/BenchmarkDotNet/commit/68576625d19bfbd3c02ab7a7c194536b01a370b2) Shortify Windows 10 brand strings in the summary (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [9bdd0c](https://github.com/dotnet/BenchmarkDotNet/commit/9bdd0cc6052d1f108ec371540685775fcd19d347) Shortify cpu info in summary (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [2288ad](https://github.com/dotnet/BenchmarkDotNet/commit/2288ad2756f109a127953ab8b72d37e9b4a42cce) Prettify macOS brand string (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [8a0b48](https://github.com/dotnet/BenchmarkDotNet/commit/8a0b484804e237f5b20af3e6e8bbe24ff9cb88a0) Handle tailed nop instructions in mono disasm output (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [d80834](https://github.com/dotnet/BenchmarkDotNet/commit/d808343a137ff82e8f0a2dea4813c9c43895621d) Advanced DryJob attributes (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [9a37ad](https://github.com/dotnet/BenchmarkDotNet/commit/9a37ad2c2ec7235a36539b101d5419c736a3298f) Handle invalid mono disasm outputs (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [21d6d7](https://github.com/dotnet/BenchmarkDotNet/commit/21d6d785b18418e52c884da2a3341e8e37588ba9) Add IntroDisasm (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [5e37b5](https://github.com/dotnet/BenchmarkDotNet/commit/5e37b515b26d5c95032df6acc13dd7e52ecc0d11) Add "Disassembly Diagnoser for Mono on Windows" in docs (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [c2c4e8](https://github.com/dotnet/BenchmarkDotNet/commit/c2c4e8cc5ff71c8974b528d692096c6de0f0eba4) set COMPLUS_Version env var for private Clr builds even if no env vars were d... (by [@adamsitnik](https://github.com/adamsitnik))
* [88b088](https://github.com/dotnet/BenchmarkDotNet/commit/88b088a6a1a6079a60e0f8847068939d2927559d) Set library version: 0.10.14 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))

### Contributors (8)

* Adam Sitnik ([@adamsitnik](https://github.com/adamsitnik))
* Andrey Akinshin ([@AndreyAkinshin](https://github.com/AndreyAkinshin))
* David Federman ([@dfederm](https://github.com/dfederm))
* Dmitry Razumikhin ([@dmitry-ra](https://github.com/dmitry-ra))
* Igor Fesenko ([@Ky7m](https://github.com/Ky7m))
* Irina Ananyeva ([@morgan-kn](https://github.com/morgan-kn))
* MishaHusiuk ([@MishaHusiuk](https://github.com/MishaHusiuk))
* Steve Hoelzer ([@shoelzer](https://github.com/shoelzer))

Thank you very much!

_Date: April 09, 2018_

_Milestone: [v0.10.14](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.14)_
([List of commits](https://github.com/dotnet/BenchmarkDotNet/compare/v0.10.13...v0.10.14))

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.14
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.14
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.14
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.14

## 0.10.13

In the [v0.10.13](https://github.com/dotnet/BenchmarkDotNet/issues?q=milestone:v0.10.13) scope, 
15 issues were resolved and 9 pull requests where merged.
This release includes 50 commits by 8 contributors.

Overview post: [BenchmarkDotNet v0.10.13](http://aakinshin.net/blog/post/bdn-v0_10_13/)

### Resolved issues (15)

* [#541](https://github.com/dotnet/BenchmarkDotNet/issues/541) Mono Support for DisassemblyDiagnoser (assignee: [@morgan-kn](https://github.com/morgan-kn))
* [#614](https://github.com/dotnet/BenchmarkDotNet/issues/614) Build fails with "'Microsoft.NETCore.App', version '1.1.2' was not found" probably due to 1.1.4 runtime not being available
* [#626](https://github.com/dotnet/BenchmarkDotNet/issues/626) Support Visual Basic project files (.vbroj) targeting .NET Core (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#630](https://github.com/dotnet/BenchmarkDotNet/issues/630) Bug: Statistics.DivMean - NullReferenceException (assignee: [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [#631](https://github.com/dotnet/BenchmarkDotNet/issues/631) Bug: Generic benchmark class fails for DisassemblyDiagnoser with "Sequence contains no matching element" (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#632](https://github.com/dotnet/BenchmarkDotNet/issues/632) ParamsSource no longer sorted in results (assignee: [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [#634](https://github.com/dotnet/BenchmarkDotNet/issues/634) Extend SummaryOrderPolicy (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#636](https://github.com/dotnet/BenchmarkDotNet/issues/636) Unable to run Runner.exe --method MethodName (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#640](https://github.com/dotnet/BenchmarkDotNet/issues/640) Disassembler fails with generic instance (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#643](https://github.com/dotnet/BenchmarkDotNet/issues/643) Feature 'private protected' is not available in C# 7.0. Please use language version 7.2 or greater. (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#644](https://github.com/dotnet/BenchmarkDotNet/issues/644) BenchmarkDotNet.Mathematics.RankHelper again. (assignee: [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [#648](https://github.com/dotnet/BenchmarkDotNet/issues/648) BenchmarkDotNet requires dotnet cli toolchain to be installed (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#651](https://github.com/dotnet/BenchmarkDotNet/issues/651) Support ANY CoreFX and CoreCLR builds (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#652](https://github.com/dotnet/BenchmarkDotNet/issues/652) BenchmarkSwitcher should support generic types with parameterless public ctors (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#653](https://github.com/dotnet/BenchmarkDotNet/issues/653) Proper way to run BenchmarkDotNet on macOS/Linux (assignee: [@adamsitnik](https://github.com/adamsitnik))

### Merged pull requests (9)

* [#624](https://github.com/dotnet/BenchmarkDotNet/pull/624) Upgrade build tools (by [@Ky7m](https://github.com/Ky7m))
* [#625](https://github.com/dotnet/BenchmarkDotNet/pull/625) Fix xunit warnings connected to usage of Assert.Equal() to check for Null (by [@Ky7m](https://github.com/Ky7m))
* [#633](https://github.com/dotnet/BenchmarkDotNet/pull/633) HostEnvironmentInfo: remove LogicalCoreCount (by [@morgan-kn](https://github.com/morgan-kn))
* [#637](https://github.com/dotnet/BenchmarkDotNet/pull/637) Mono Support for DisassemblyDiagnoser #541 (by [@morgan-kn](https://github.com/morgan-kn))
* [#639](https://github.com/dotnet/BenchmarkDotNet/pull/639) Portability.Cpu tests improvements (by [@morgan-kn](https://github.com/morgan-kn))
* [#642](https://github.com/dotnet/BenchmarkDotNet/pull/642) sync DataContracts to CopiedDataContracts (by [@morgan-kn](https://github.com/morgan-kn))
* [#645](https://github.com/dotnet/BenchmarkDotNet/pull/645) Fixing --help display for options (by [@ENikS](https://github.com/ENikS))
* [#646](https://github.com/dotnet/BenchmarkDotNet/pull/646) Allow sorting by the Method name in DefaultOrderProvider and OrderProviderAttribute (by [@ENikS](https://github.com/ENikS))
* [#666](https://github.com/dotnet/BenchmarkDotNet/pull/666) Plots...Examples...Added A config example in F# (by [@ScottHutchinson](https://github.com/ScottHutchinson))

### Commits (50)

* [a26e82](https://github.com/dotnet/BenchmarkDotNet/commit/a26e82671a8d5b2150a48f9b48327ccb0a0dda8f) Upgrade build tools: (by [@Ky7m](https://github.com/Ky7m))
* [1643cb](https://github.com/dotnet/BenchmarkDotNet/commit/1643cbc27d269089f1ef8b14296e0674d6e2e3c9) Merge pull request #624 from Ky7m/upgrade-build-tools (by [@adamsitnik](https://github.com/adamsitnik))
* [abae51](https://github.com/dotnet/BenchmarkDotNet/commit/abae518a04f113adbe51a4b01c402fca11c839c4) Fix xunit warnings connected to usage of Assert.Equal() to check for null val... (by [@Ky7m](https://github.com/Ky7m))
* [fb68bc](https://github.com/dotnet/BenchmarkDotNet/commit/fb68bc7aef9624d6131062fbb4793291d5e2236a) support Visual Basic .NET Core projects, fixes #626 (by [@adamsitnik](https://github.com/adamsitnik))
* [067a33](https://github.com/dotnet/BenchmarkDotNet/commit/067a33df2498343df56608cccd58e7caef78b74a) Remove redundant properties in common.props (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [80deb9](https://github.com/dotnet/BenchmarkDotNet/commit/80deb95e26f1ff1fc3149cf6165cb3a37326f01c) BuildNumber fix in common.props (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [87b458](https://github.com/dotnet/BenchmarkDotNet/commit/87b45810afc262333afaa5e456a2eaaa282a0e7b) Add CONTRIBUTING.md (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [8bcf42](https://github.com/dotnet/BenchmarkDotNet/commit/8bcf422f18c64b1f583fcc0cdf1dc80db78860b4) Add CODE_OF_CONDUCT.md (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [d3867d](https://github.com/dotnet/BenchmarkDotNet/commit/d3867daa99af931980b24370dd29cd865fca2505) HostEnvironmentInfo: remove LogicalCoreCount (#633) (by [@morgan-kn](https://github.com/morgan-kn))
* [06e66a](https://github.com/dotnet/BenchmarkDotNet/commit/06e66aba6eac5045f063028baff5ca150b4804e5) Specify PLACE_SIMPLE_EMBEDDED_STATEMENT_ON_SAME_LINE in DotSettings (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [d8ac43](https://github.com/dotnet/BenchmarkDotNet/commit/d8ac43e5da1420c6a941091c04abc39c4816aa04) Mono Support for DisassemblyDiagnoser #541 (by [@morgan-kn](https://github.com/morgan-kn))
* [4356da](https://github.com/dotnet/BenchmarkDotNet/commit/4356daafc64ea9bba84ee7b3cf6462875afc5c2b) Merge pull request #637 from morgan-kn/MonoSupportForDisassemblyDiagnoser (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [7572f4](https://github.com/dotnet/BenchmarkDotNet/commit/7572f4dd18e80e8f5c24884a771a9fdef022f171) Fix paths to images in docs (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [f076df](https://github.com/dotnet/BenchmarkDotNet/commit/f076df788e6f71dcc45cf83b04c6005a6e404fa8) Portability.Cpu tests improvements (by morgan_kn)
* [da6499](https://github.com/dotnet/BenchmarkDotNet/commit/da649942000a740e8e7156d1b31e1134ba03ea78) Merge pull request #639 from morgan-kn/TestsImprovment (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [5dd1a5](https://github.com/dotnet/BenchmarkDotNet/commit/5dd1a5309c0f0a8883203289f42690c562b705a4) Disassembly Diagnoser: support for generic types, fixes #640 fixes #631 (by [@adamsitnik](https://github.com/adamsitnik))
* [3c0e71](https://github.com/dotnet/BenchmarkDotNet/commit/3c0e719360336014d0a0ed40d93f69436917421b) diassembly diangoser: different methods can have same metadata id, add type i... (by [@adamsitnik](https://github.com/adamsitnik))
* [294801](https://github.com/dotnet/BenchmarkDotNet/commit/29480198d002ff62723802f62034e2d92326802a) test fix ;) (by [@adamsitnik](https://github.com/adamsitnik))
* [9e66bb](https://github.com/dotnet/BenchmarkDotNet/commit/9e66bbcdf44e1d1ac7aa0e18abbb7c7798f3bc68) sync DataContracts to CopiedDataContracts (by Irina Ananyeva)
* [690f34](https://github.com/dotnet/BenchmarkDotNet/commit/690f3436a190a49c2ff593758d44eea22a80e20f) Merge pull request #642 from morgan-kn/sync (by [@adamsitnik](https://github.com/adamsitnik))
* [e1e3e2](https://github.com/dotnet/BenchmarkDotNet/commit/e1e3e2ab7a07f2f10e43ecd20b6deb1b8efcc24c) don't use type.Fullname for file names, it's too long for generics (by [@adamsitnik](https://github.com/adamsitnik))
* [43d7c2](https://github.com/dotnet/BenchmarkDotNet/commit/43d7c26ea8926c12c0926ca8c3b89110715a5c2b) we restore before build, so build does need to restore too (it's new default ... (by [@adamsitnik](https://github.com/adamsitnik))
* [9d4c33](https://github.com/dotnet/BenchmarkDotNet/commit/9d4c339e882d21a8d2dcdc516f55543d2b5b6570) trying harder to trick the JIT (#640, #631) (by [@adamsitnik](https://github.com/adamsitnik))
* [f8f70f](https://github.com/dotnet/BenchmarkDotNet/commit/f8f70f7eb08c9c1babc5780d72eebc26ea223bf8) Natural ordering for logical groups, fixes #632 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [a2ec34](https://github.com/dotnet/BenchmarkDotNet/commit/a2ec340927a54b379b231e5298ff75944fe150d9) copy LanguageVersion to the output .csproj, fixes #643 (by [@adamsitnik](https://github.com/adamsitnik))
* [31e6dd](https://github.com/dotnet/BenchmarkDotNet/commit/31e6dd65aa95e9f05c39425218e56808496be231) Fixing --help display for options (#645), fixes #636 (by [@ENikS](https://github.com/ENikS))
* [45ace9](https://github.com/dotnet/BenchmarkDotNet/commit/45ace978c9ce5a74afce4ae37e04e271b3110b04) Allow sorting by the Method name in DefaultOrderProvider and OrderProviderAtt... (by [@ENikS](https://github.com/ENikS))
* [8811f2](https://github.com/dotnet/BenchmarkDotNet/commit/8811f295e895ad88fd6b7ea0221c6a0b81902b9d) Fix typo in docs/guide/Contributing/Disassembler.md (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [7da7b9](https://github.com/dotnet/BenchmarkDotNet/commit/7da7b9e703c653f90db93b6bc53a7c354a31dc67) allow the users to customize Artifacts Path, #377 (by [@adamsitnik](https://github.com/adamsitnik))
* [7554bf](https://github.com/dotnet/BenchmarkDotNet/commit/7554bf70ce23080ced3162856639a93a0119f554) validate CustomDotNetCliPath, fixes #648 (by [@adamsitnik](https://github.com/adamsitnik))
* [683964](https://github.com/dotnet/BenchmarkDotNet/commit/683964f5a9c61b38996f81b92f3f555fe57b8adb) Support ANY CoreFX and CoreCLR builds, fixes #651 (by [@adamsitnik](https://github.com/adamsitnik))
* [695386](https://github.com/dotnet/BenchmarkDotNet/commit/695386b6d749f036d4519c78081ba0051c3d2063) support also only custom CoreFX scenario (default runtime), part of #651 (by [@adamsitnik](https://github.com/adamsitnik))
* [eb4dcf](https://github.com/dotnet/BenchmarkDotNet/commit/eb4dcf0345b72680c67ae16c65ed3be7e2e21686) allow the users to copy some files after the publish, part of #651 (by [@adamsitnik](https://github.com/adamsitnik))
* [b076a3](https://github.com/dotnet/BenchmarkDotNet/commit/b076a3d8f51505af3dac14484f0001bd858abd7d) Add Newtonsoft.Json in the README (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [b4eef5](https://github.com/dotnet/BenchmarkDotNet/commit/b4eef5abea970f3858b0048ec0c8be79517f9d6c) better generics support, fixes #652 (by [@adamsitnik](https://github.com/adamsitnik))
* [77fd46](https://github.com/dotnet/BenchmarkDotNet/commit/77fd461f5dc34f7a0a102f3adbe8bb02b8a02e57) Handle null values in Statistics.DivMean and Statistics.DivVariance, fixes #630 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [e547f8](https://github.com/dotnet/BenchmarkDotNet/commit/e547f80056267fc064a5b9d0e6421cf44618402b) Fix NRE in RankColumn, fixes #644 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [28aa94](https://github.com/dotnet/BenchmarkDotNet/commit/28aa946a9a277b6c2b1166af0397134b02bedf2d) allow the users to choose .NET 4.7.1 (by [@adamsitnik](https://github.com/adamsitnik))
* [503570](https://github.com/dotnet/BenchmarkDotNet/commit/503570e85753ec106f10b7ff6878a34636f20c74) Fixed image link (by [@svick](https://github.com/svick))
* [93cc85](https://github.com/dotnet/BenchmarkDotNet/commit/93cc85d268a9762c3f6218548a1893665c09197e) Merge pull request #655 from svick/patch-1 (by [@adamsitnik](https://github.com/adamsitnik))
* [d33cde](https://github.com/dotnet/BenchmarkDotNet/commit/d33cdee359368cea6abb23cd0b266fd738955dc4) Fixed code block formatting (by [@svick](https://github.com/svick))
* [cb7c09](https://github.com/dotnet/BenchmarkDotNet/commit/cb7c0952d2b825cca69fe7daae620f026b3e75b9) Merge pull request #657 from svick/patch-1 (by [@adamsitnik](https://github.com/adamsitnik))
* [650b4a](https://github.com/dotnet/BenchmarkDotNet/commit/650b4a8b1bc87194f30427b458e54cba2616197a) host Mono process should be able to build .NET Core child process, fixes #653 (by [@adamsitnik](https://github.com/adamsitnik))
* [d1dcab](https://github.com/dotnet/BenchmarkDotNet/commit/d1dcabde23fc3b04e1ee7f98b990d2a20a67f194) List formatting for FAQ (by [@svick](https://github.com/svick))
* [fe52e3](https://github.com/dotnet/BenchmarkDotNet/commit/fe52e37b0ee5dcc2d28ee6bb2b8a9b0896c16752) Merge pull request #663 from svick/faq-formatting (by [@adamsitnik](https://github.com/adamsitnik))
* [7792cb](https://github.com/dotnet/BenchmarkDotNet/commit/7792cb98c7d8b249233523887e6b323fb7f99a2b) Example in F#: with corrected code formatting (by [@ScottHutchinson](https://github.com/ScottHutchinson))
* [e6b225](https://github.com/dotnet/BenchmarkDotNet/commit/e6b225615b6d3469434125bfbc75273ab41387c0) Merge pull request #666 from ScottHutchinson/patch-2 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [f90207](https://github.com/dotnet/BenchmarkDotNet/commit/f902072d81637061e956f5694aa2b6d61cd6860e) Allow restore and build command override (#670) (by [@Matthew-Bonner](https://github.com/Matthew-Bonner))
* [4443cd](https://github.com/dotnet/BenchmarkDotNet/commit/4443cdec188cceaacfa6b4a3bfd0a7adc40045f8) Update example in README (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [de0b68](https://github.com/dotnet/BenchmarkDotNet/commit/de0b682ef1804d58cb8a29d7611e29bd882c405d) Set library version: 0.10.13 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))

### Contributors (8)

* Adam Sitnik ([@adamsitnik](https://github.com/adamsitnik))
* Andrey Akinshin ([@AndreyAkinshin](https://github.com/AndreyAkinshin))
* Eugene Sadovoi ([@ENikS](https://github.com/ENikS))
* Igor Fesenko ([@Ky7m](https://github.com/Ky7m))
* Irina Ananyeva ([@morgan-kn](https://github.com/morgan-kn))
* Matthew Bonner ([@Matthew-Bonner](https://github.com/Matthew-Bonner))
* Petr Onderka ([@svick](https://github.com/svick))
* Scott Hutchinson ([@ScottHutchinson](https://github.com/ScottHutchinson))

Thank you very much!

_Date: March 02, 2018_

_Milestone: [v0.10.13](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.13)_
([List of commits](https://github.com/dotnet/BenchmarkDotNet/compare/v0.10.12...v0.10.13))

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.13
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.13
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.13
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.13

## 0.10.12

In the [v0.10.12](https://github.com/dotnet/BenchmarkDotNet/issues?q=milestone:v0.10.12) scope, 
14 issues were resolved and 10 pull requests where merged.
This release includes 42 commits by 9 contributors.

Overview post: [BenchmarkDotNet v0.10.12](http://aakinshin.net/blog/post/bdn-v0_10_12/)

### Highlights

* **Improved DisassemblyDiagnoser:**
  BenchmarkDotNet contains an embedded disassembler so that it can print assembly code for all benchmarks;
  it's not easy, but the disassembler evolves in every release.
* **Improved MemoryDiagnoser:**
  it has a better precision level, and it takes less time to evaluate memory allocations in a benchmark.
* **New TailCallDiagnoser:**
  now you get notifications when JIT applies the tail call optimizations to your methods.
* **Better environment info:**
  when your share performance results, it's very important to share information about your environment.
  The library generates the environment summary for you by default.
  Now it contains information about the amount of physical CPU, physical cores, and logic cores.
  If you run a benchmark on a virtual machine, you will get the name of the hypervisor
  (e.g., Hyper-V, VMware, or VirtualBox).
* **Better summary table:**
  one of the greatest features of BenchmarkDotNet is the summary table.
  It shows all important information about results in a compact and understandable form.
  Now it has better customization options: you can display relative performance of different environments
  (e.g., compare .NET Framework and .NET Core) and group benchmarks by categories.

### Resolved issues (14)

* [#273](https://github.com/dotnet/BenchmarkDotNet/issues/273) Create a tail call diagnoser
* [#543](https://github.com/dotnet/BenchmarkDotNet/issues/543) Run Disassembly Diagnoser without extra run (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#546](https://github.com/dotnet/BenchmarkDotNet/issues/546) Synthesizing labels for jump targets (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#574](https://github.com/dotnet/BenchmarkDotNet/issues/574) Display VM hypervisor in summary section (assignee: [@lukasz-pyrzyk](https://github.com/lukasz-pyrzyk))
* [#582](https://github.com/dotnet/BenchmarkDotNet/issues/582) Print amount of logical and physical core (assignee: [@morgan-kn](https://github.com/morgan-kn))
* [#599](https://github.com/dotnet/BenchmarkDotNet/issues/599) Proper HTML escaping of BenchmarkAttribute Description 
* [#606](https://github.com/dotnet/BenchmarkDotNet/issues/606) Improve Memory Diagnoser (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#608](https://github.com/dotnet/BenchmarkDotNet/issues/608) Properly escaping generated markdown (assignee: [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [#612](https://github.com/dotnet/BenchmarkDotNet/issues/612) Disassembler DisassembleMethod fails with "Object reference not set to an instance of an object.", (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#617](https://github.com/dotnet/BenchmarkDotNet/issues/617) Allow baseline per category (assignee: [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [#618](https://github.com/dotnet/BenchmarkDotNet/issues/618) Enable ApprovalTests in .NET Core 2.0 tests (assignee: [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [#621](https://github.com/dotnet/BenchmarkDotNet/issues/621) Try to search for missing references if build fails (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#622](https://github.com/dotnet/BenchmarkDotNet/issues/622) Support of new GC settings (assignee: [@adamsitnik](https://github.com/adamsitnik))
* [#623](https://github.com/dotnet/BenchmarkDotNet/issues/623) RPlotExporter uses wrong path to csv measurements (assignee: [@AndreyAkinshin](https://github.com/AndreyAkinshin))

### Merged pull requests (10)

* [#573](https://github.com/dotnet/BenchmarkDotNet/pull/573) Сreate a tail call diagnoser (by [@GeorgePlotnikov](https://github.com/GeorgePlotnikov))
* [#576](https://github.com/dotnet/BenchmarkDotNet/pull/576) Display VM name in summary section, fixes #574 (by [@lukasz-pyrzyk](https://github.com/lukasz-pyrzyk))
* [#595](https://github.com/dotnet/BenchmarkDotNet/pull/595) Migrate all project to new project system. (by [@mfilippov](https://github.com/mfilippov))
* [#598](https://github.com/dotnet/BenchmarkDotNet/pull/598) Added info about the new TailCallDiagnoser (by [@GeorgePlotnikov](https://github.com/GeorgePlotnikov))
* [#603](https://github.com/dotnet/BenchmarkDotNet/pull/603) Fix HTML Encoding for Html Exporter (by [@Chrisgozd](https://github.com/Chrisgozd))
* [#605](https://github.com/dotnet/BenchmarkDotNet/pull/605) Grammar (by [@onionhammer](https://github.com/onionhammer))
* [#607](https://github.com/dotnet/BenchmarkDotNet/pull/607) Print amount of logical and physical core #582 (by [@morgan-kn](https://github.com/morgan-kn))
* [#615](https://github.com/dotnet/BenchmarkDotNet/pull/615) Quick fix Disassembler.Program.GetMethod when more than one method found just return null (by [@nietras](https://github.com/nietras))
* [#619](https://github.com/dotnet/BenchmarkDotNet/pull/619) Logical group support, fixes #617 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [#620](https://github.com/dotnet/BenchmarkDotNet/pull/620) New README.md (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))

### Commits (42)

* [6f587d](https://github.com/dotnet/BenchmarkDotNet/commit/6f587d99897ed67c94277c4c0d34f838e586ff92) Migrate all project to new project system. (by [@mfilippov](https://github.com/mfilippov))
* [47ba57](https://github.com/dotnet/BenchmarkDotNet/commit/47ba57d9e196a81710eb002eb3af4fb6401b7e78) added info about the new TailCallDiagnoser (by [@GeorgePlotnikov](https://github.com/GeorgePlotnikov))
* [c1a4b2](https://github.com/dotnet/BenchmarkDotNet/commit/c1a4b20b11165e696f198e0e68a0a5c2b991b65e) Сreate a tail call diagnoser (#573) (by [@GeorgePlotnikov](https://github.com/GeorgePlotnikov))
* [ebe3e2](https://github.com/dotnet/BenchmarkDotNet/commit/ebe3e2f90f2a974fdf1ec3524f8aa79674beccc5) Merge pull request #598 from GeorgePlotnikov/patch-1 (by [@adamsitnik](https://github.com/adamsitnik))
* [6249f0](https://github.com/dotnet/BenchmarkDotNet/commit/6249f0a4ee37904fac418cd8715af9d8f667c01d) some polishing of the JIT diagnosers (by [@adamsitnik](https://github.com/adamsitnik))
* [119231](https://github.com/dotnet/BenchmarkDotNet/commit/119231c8ebf94673dcfdbd5bacc1cdfde4a294c4) Fix HTML Encoding for Html Exporter (#603), fixes #599 (by [@Chrisgozd](https://github.com/Chrisgozd))
* [fe3f30](https://github.com/dotnet/BenchmarkDotNet/commit/fe3f3046c26ef0a63e55c7f97651b5ee815e22ee) Disassembly Prettifier, fixes #546 (by [@adamsitnik](https://github.com/adamsitnik))
* [3eb63f](https://github.com/dotnet/BenchmarkDotNet/commit/3eb63ff8c6b4a571423bc2b2d2cf086e1c2f993f) Merge pull request #595 from mfilippov/new-fs-vb-proj (by [@adamsitnik](https://github.com/adamsitnik))
* [16d03f](https://github.com/dotnet/BenchmarkDotNet/commit/16d03f65cd6198fd0003c7608a986b823c638538) make our F# samples work for .NET Core 2.0 (by [@adamsitnik](https://github.com/adamsitnik))
* [d06de7](https://github.com/dotnet/BenchmarkDotNet/commit/d06de7af52d60a5d92b3665e9d20b0be3dfc29e7) bring back our old Visual Basic and F# integration tests (by [@adamsitnik](https://github.com/adamsitnik))
* [63249b](https://github.com/dotnet/BenchmarkDotNet/commit/63249b50ec6dfeb6719ba9edb911404e16bf7f02) "Kaby Lake R" and "Coffee Lake" support in ProcessorBrandStringHelper (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [a8a09e](https://github.com/dotnet/BenchmarkDotNet/commit/a8a09ebbc86c51167cf90f18c1658d52afcf1b70) disassembly prettifier: highlighting references to labels, jumping to next on... (by [@adamsitnik](https://github.com/adamsitnik))
* [e6d747](https://github.com/dotnet/BenchmarkDotNet/commit/e6d747efd2d19380d8da388cceb3471b5e894dbd) Grammar (by [@onionhammer](https://github.com/onionhammer))
* [fef4aa](https://github.com/dotnet/BenchmarkDotNet/commit/fef4aa67b3c3bf6aac8f2281ee8fbd763660cba4) Merge pull request #605 from onionhammer/patch-1 (by [@adamsitnik](https://github.com/adamsitnik))
* [ffacd7](https://github.com/dotnet/BenchmarkDotNet/commit/ffacd74b63f364e88aa8afa597fbbc84d6a564c2) don't require extra run for DisassemblyDiagnoser, fixes #543, #542 (by [@adamsitnik](https://github.com/adamsitnik))
* [bcac26](https://github.com/dotnet/BenchmarkDotNet/commit/bcac26452dbed7ba310ecef8a4ec0814cd22591d) revert last commit change (run global setup regardless of Jitting) (by [@adamsitnik](https://github.com/adamsitnik))
* [3e87d8](https://github.com/dotnet/BenchmarkDotNet/commit/3e87d8699b27751ef05e8303f6ccb1f6d9c74b44) don't perform an extra run to get GC stats for .NET Core, part of #550 (by [@adamsitnik](https://github.com/adamsitnik))
* [f87dbc](https://github.com/dotnet/BenchmarkDotNet/commit/f87dbc5357e7f15d7913e2136ac73c8d1af8cfd1) obtain GC stats in separate iteration run, no overhead, support for iteration... (by [@adamsitnik](https://github.com/adamsitnik))
* [e5fe0f](https://github.com/dotnet/BenchmarkDotNet/commit/e5fe0f87dc0043a10648faf01fc29805624c5c3a) update to C# 7.1 so we can use all the latest features (by [@adamsitnik](https://github.com/adamsitnik))
* [bc50b2](https://github.com/dotnet/BenchmarkDotNet/commit/bc50b2e851aabe15c47656897ef5024279e4e31c) build benchmarks in Parallel, part of #550 (by [@adamsitnik](https://github.com/adamsitnik))
* [e59590](https://github.com/dotnet/BenchmarkDotNet/commit/e595902a377085cb2f44fca6fcab3efae82cda06) Display VM name in summary section, fixes #574 (#576) (by [@lukasz-pyrzyk](https://github.com/lukasz-pyrzyk))
* [8908f8](https://github.com/dotnet/BenchmarkDotNet/commit/8908f8798f0914ce6abe925a0c14e063ace6964d) fix GetMethod (by [@nietras](https://github.com/nietras))
* [4ca82d](https://github.com/dotnet/BenchmarkDotNet/commit/4ca82db5857cda64732743bb5e47199f4300fcf5) Merge pull request #615 from nietras/disassembler-more-than-one-method-fix (by [@adamsitnik](https://github.com/adamsitnik))
* [387ae5](https://github.com/dotnet/BenchmarkDotNet/commit/387ae54f1fedffb78f5955c7935034ecde3cc856) be more defensive when trying to read source code with disassembler, part of ... (by [@adamsitnik](https://github.com/adamsitnik))
* [703815](https://github.com/dotnet/BenchmarkDotNet/commit/7038155d914e5679696b17d18524e8066256d14e) docs: how to contribute to disassembler (by [@adamsitnik](https://github.com/adamsitnik))
* [242671](https://github.com/dotnet/BenchmarkDotNet/commit/242671b88d188827f0cc83a6da1dfef4986f2e03) Enable ApprovalTests in .NET Core 2.0 tests, fixes #618 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [c4d21b](https://github.com/dotnet/BenchmarkDotNet/commit/c4d21bf7e7a022c6cffcc59ddd35415a83b93243) Print amount of logical and physical core #582 (#607) (by [@morgan-kn](https://github.com/morgan-kn))
* [e33e84](https://github.com/dotnet/BenchmarkDotNet/commit/e33e848e1679fc5ceb88ec27dc9ecad1041b0a34) Add HtmlReady dialect for MarkdownExporter, fixes #608 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [cf167b](https://github.com/dotnet/BenchmarkDotNet/commit/cf167b9f092abc157677081bbf2955ee50ad6934) Enable html escaping for GitHub markdown dialect, fixes #608 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [8bb28b](https://github.com/dotnet/BenchmarkDotNet/commit/8bb28b30a0a2913ce8a92af8c60e27884cd7a90c) Logical group support, fixes #617 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [ae87c6](https://github.com/dotnet/BenchmarkDotNet/commit/ae87c6d54670f21707069c7d4b432ba886212312) Merge pull request #619 from dotnet/logical-groups (by [@adamsitnik](https://github.com/adamsitnik))
* [14e90b](https://github.com/dotnet/BenchmarkDotNet/commit/14e90bfce8c1430b6235dd6c6e7e94d7136b0d67) parallel build post fix: don't write the compilation errors to NullLogger, re... (by [@adamsitnik](https://github.com/adamsitnik))
* [db4ae8](https://github.com/dotnet/BenchmarkDotNet/commit/db4ae81451251aaf5cce62b4bf059de9642e54f1) Try to search for missing references if build fails, fixes #621 (by [@adamsitnik](https://github.com/adamsitnik))
* [0eba0f](https://github.com/dotnet/BenchmarkDotNet/commit/0eba0f548400531c7992f0b12d7d1766e213ba9b) Support of new GC settings, fixes #622 (by [@adamsitnik](https://github.com/adamsitnik))
* [e31b2d](https://github.com/dotnet/BenchmarkDotNet/commit/e31b2d410def2b7f3941ff44059d0ffdce0dc2ab) Revert Samples/Program.cs (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [7f126b](https://github.com/dotnet/BenchmarkDotNet/commit/7f126ba124137155b146340f29117e0872be6d3e) Add logs in RPlotExporter (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [f8a447](https://github.com/dotnet/BenchmarkDotNet/commit/f8a4477120bcc8034fe5611db4de823b798cfe3a) Fix path to csv in RPlotExporter, fixes #623 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [273f50](https://github.com/dotnet/BenchmarkDotNet/commit/273f5083babb4d7fd19843cbf2a9401a68568e6c) New plots in RPlotExporter (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [f293f0](https://github.com/dotnet/BenchmarkDotNet/commit/f293f0d5cb6ac42457a22a7637af4bd979f2e131) New README.md (#620) (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [5e3366](https://github.com/dotnet/BenchmarkDotNet/commit/5e3366729a9cd0a3064d90732610c3957d7f3efb) Update copyright year in docs (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [ab7458](https://github.com/dotnet/BenchmarkDotNet/commit/ab74588dd79961887879d83bca0db590966bdc40) Update index in docs (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))
* [4616d4](https://github.com/dotnet/BenchmarkDotNet/commit/4616d48e55cc06ab777b1a5b14d95672df2a22f5) Set library version: 0.10.12 (by [@AndreyAkinshin](https://github.com/AndreyAkinshin))

### Contributors (9)

* Adam Sitnik ([@adamsitnik](https://github.com/adamsitnik))
* Andrey Akinshin ([@AndreyAkinshin](https://github.com/AndreyAkinshin))
* Christopher Gozdziewski ([@Chrisgozd](https://github.com/Chrisgozd))
* Erik O'Leary ([@onionhammer](https://github.com/onionhammer))
* George Plotnikov ([@GeorgePlotnikov](https://github.com/GeorgePlotnikov))
* Irina Ananyeva ([@morgan-kn](https://github.com/morgan-kn))
* Łukasz Pyrzyk ([@lukasz-pyrzyk](https://github.com/lukasz-pyrzyk))
* Mikhail Filippov ([@mfilippov](https://github.com/mfilippov))
* nietras ([@nietras](https://github.com/nietras))

Thank you very much!

_Date: January 15, 2018_

_Milestone: [v0.10.12](https://github.com/PerfDotNet/BenchmarkDotNet/issues?q=milestone%3Av0.10.12)_
([List of commits](https://github.com/dotnet/BenchmarkDotNet/compare/v0.10.11...v0.10.12))

_NuGet Packages:_
* https://www.nuget.org/packages/BenchmarkDotNet/0.10.12
* https://www.nuget.org/packages/BenchmarkDotNet.Core/0.10.12
* https://www.nuget.org/packages/BenchmarkDotNet.Toolchains.Roslyn/0.10.12
* https://www.nuget.org/packages/BenchmarkDotNet.Diagnostics.Windows/0.10.12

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