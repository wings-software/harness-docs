# macOS 26 Tahoe
- OS Version: macOS 26.5 (25F71)
- Kernel Version: Darwin 25.5.0
- Image Version: 26.5

## Installed Software

General tool versions come from the [Tahoe base image inventory](macos-26-tahoe-27.2.0-Beta-Readme.md).

### Language and Runtime
- .NET Core SDK: 8.0.101, 8.0.204, 8.0.303, 8.0.421, 9.0.102, 9.0.203, 9.0.314, 10.0.103, 10.0.203, 10.0.300
- Bash 3.2.57(1)-release
- Clang/LLVM 21.0.0
- Clang/LLVM (Homebrew) 18.1.8 - available on `$(brew --prefix llvm@18)/bin/clang`
- GCC 12 (Homebrew GCC 12.5.0) - available by `gcc-12` alias
- GCC 13 (Homebrew GCC 13.4.0) - available by `gcc-13` alias
- GCC 14 (Homebrew GCC 14.3.0) - available by `gcc-14` alias
- GCC 15 (Homebrew GCC 15.2.0_1) - available by `gcc-15` alias
- GNU Fortran 12 (Homebrew GCC 12.5.0) - available by `gfortran-12` alias
- GNU Fortran 13 (Homebrew GCC 13.4.0) - available by `gfortran-13` alias
- GNU Fortran 14 (Homebrew GCC 14.3.0) - available by `gfortran-14` alias
- GNU Fortran 15 (Homebrew GCC 15.2.0_1) - available by `gfortran-15` alias
- Kotlin 2.3.21-release-298
- Mono found

- Node.js 22.22.3
- Perl 5.42.2
- Python3 3.14.5
- Ruby 3.3.11

### Package Management
- Bundler 4.0.11
- Carthage 0.40.0
- CocoaPods 1.16.2
- Composer command
- Homebrew 7.0.11
- NPM 10.9.8
- NuGet command
- Pip3 26.1.1 (python 3.14)
- Pipx 1.12.0
- RubyGems 4.0.11
- Vcpkg 2026 (build from commit b4097dd14b)
- Yarn 1.22.22

### Project Management
- Apache Ant 1.10.17
- Apache Maven 3.9.16
- Gradle 9.5.1

### Utilities
- 7-Zip 17.05
- aria2 1.37.0
- azcopy 10.32.4
- bazel 9.3.1
- bazelisk 1.29.0
- bsdtar 3.5.3 - available by 'tar' alias
- Curl 8.7.1
- Git 2.54.0
- Git LFS 3.7.1
- GitHub CLI 2.92.0
- GNU Tar 1.35 - available by 'gtar' alias
- GNU Wget 1.25.0
- gpg (GnuPG) 2.5.20
- jq 1.8.1
- OpenSSL 4.1.0 23 Oct 2026 (Library: OpenSSL 4.1.0 23 Oct 2026)
- Packer 1.15.3
- pkgconf 2.5.1
- Unxip 3.3
- yq 4.53.2
- zstd 1.5.7
- Ninja 1.13.2

### Tools
- AWS CLI 2.34.49
- AWS SAM CLI 1.160.1
- AWS Session Manager CLI 1.2.814.0
- Azure CLI 2.91.0
- Azure CLI (azure-devops) 1.0.4
- Bicep CLI 0.43.8
- Cmake 4.3.2
- CodeQL Action Bundle 2.25.4
- Fastlane 2.234.0
- SwiftFormat 0.61.1
- Tailscale 1.104.4
- Xcbeautify 3.2.1
- Xcode Command Line Tools 26.5.0.0.1777544298
- Xcodes 1.6.2

### Browsers
- Safari 26.5 (21624.2.5.11.4)
- SafariDriver 26.5 (21624.2.5.11.4)
- Google Chrome 156.0.8078.74
- Google Chrome for Testing 156.0.8078.73
- ChromeDriver 156.0.8078.73
- Microsoft Edge 156.0.4314.50
- Microsoft Edge WebDriver 148.0.3967.70
- Mozilla Firefox 159.0
- geckodriver 0.36.0
- Selenium server 4.44.0

#### Environment variables
| Name            | Value                                   |
| --------------- | --------------------------------------- |
| CHROMEWEBDRIVER | /usr/local/share/chromedriver-mac-arm64 |
| EDGEWEBDRIVER   | /usr/local/share/edge_driver            |
| GECKOWEBDRIVER  | /opt/homebrew/opt/geckodriver/bin       |

### Java
| Version                | Environment Variable |
| ---------------------- | -------------------- |
| 11.0.31+11             | JAVA_HOME_11_arm64   |
| 17.0.19+10             | JAVA_HOME_17_arm64   |
| 21.0.11+10.0 (default) | JAVA_HOME_21_arm64   |
| 25.0.3+9.0             | JAVA_HOME_25_arm64   |

### Cached Tools

#### Ruby
- 3.2.11
- 3.3.11
- 3.4.9
- 4.0.4

#### Python
- 3.11.9
- 3.12.10
- 3.13.13
- 3.14.5

#### Node.js
- 22.23.4
- 24.22.1

#### Go
- 1.22.12
- 1.23.12
- 1.24.13
- 1.25.10

### Rust Tools
- Cargo 1.89.0
- Rust 1.89.0
- Rustdoc 1.89.0
- Rustup 1.29.0

#### Packages
- Clippy 0.1.89
- Rustfmt 1.8.0-stable

### PowerShell Tools
- PowerShell 7.4.15

#### PowerShell Modules
- Az: 12.5.0
- Pester: 5.7.1
- PSScriptAnalyzer: 1.25.0

### Xcode

| Version          | Build    | Path                                  | Symlinks                                                       |
| ---------------- | -------- | ------------------------------------- | -------------------------------------------------------------- |
| 27.3 RC          | 27C47    | /Applications/Xcode_27.3.0_rc.app     | /Applications/Xcode_27.3.app<br>/Applications/Xcode_27.3.0.app |
| 27.3 beta 2      | 27C5035i | /Applications/Xcode_27.3.0_Beta_2.app |                                                                |
| 27.2             | 27B52    | /Applications/Xcode_27.2.0.app        | /Applications/Xcode_27.2.app                                   |
| 27.2 beta        | 27B5019j | /Applications/Xcode_27.2.0_Beta.app   |                                                                |
| 27.0             | 27A266a  | /Applications/Xcode_27.0.0.app        |                                                                |
| 26.6             | 17F113   | /Applications/Xcode_26.6.app          | /Applications/Xcode_26.6.0.app                                 |
| 26.5             | 17F42    | /Applications/Xcode_26.5.app          | /Applications/Xcode_26.5.0.app                                 |
| 26.4.1 (default) | 17E202   | /Applications/Xcode_26.4.1.app        | /Applications/Xcode.app                                        |
| 26.3             | 17C529   | /Applications/Xcode_26.3.app          | /Applications/Xcode_26.3.0.app                                 |

To select Xcode 27.3 RC in a Run step, run the following commands and confirm build `27C47`.

```bash
sudo xcode-select --switch /Applications/Xcode_27.3.app
xcodebuild -version
```

#### Installed SDKs

| SDK                       | SDK Name             | Xcode Version        |
| ------------------------- | -------------------- | -------------------- |
| macOS 26.2                | macosx26.2           | 26.3                 |
| macOS 26.4                | macosx26.4           | 26.4.1               |
| macOS 26.5                | macosx26.5           | 26.5, 26.6           |
| macOS 27.0                | macosx27.0           | 27.0                 |
| macOS 27.2                | macosx27.2           | 27.2, 27.2 beta      |
| macOS 27.3                | macosx27.3           | 27.3 RC, 27.3 beta 2 |
| iOS 26.2                  | iphoneos26.2         | 26.3                 |
| iOS 26.4                  | iphoneos26.4         | 26.4.1               |
| iOS 26.5                  | iphoneos26.5         | 26.5, 26.6           |
| iOS 27.0                  | iphoneos27.0         | 27.0                 |
| iOS 27.2                  | iphoneos27.2         | 27.2, 27.2 beta      |
| iOS 27.3                  | iphoneos27.3         | 27.3 RC, 27.3 beta 2 |
| Simulator - iOS 26.2      | iphonesimulator26.2  | 26.3                 |
| Simulator - iOS 26.4      | iphonesimulator26.4  | 26.4.1               |
| Simulator - iOS 26.5      | iphonesimulator26.5  | 26.5, 26.6           |
| Simulator - iOS 27.0      | iphonesimulator27.0  | 27.0                 |
| Simulator - iOS 27.2      | iphonesimulator27.2  | 27.2, 27.2 beta      |
| Simulator - iOS 27.3      | iphonesimulator27.3  | 27.3 RC, 27.3 beta 2 |
| tvOS 26.2                 | appletvos26.2        | 26.3                 |
| tvOS 26.4                 | appletvos26.4        | 26.4.1               |
| tvOS 26.5                 | appletvos26.5        | 26.5, 26.6           |
| tvOS 27.0                 | appletvos27.0        | 27.0                 |
| tvOS 27.2                 | appletvos27.2        | 27.2, 27.2 beta      |
| tvOS 27.3                 | appletvos27.3        | 27.3 RC, 27.3 beta 2 |
| Simulator - tvOS 26.2     | appletvsimulator26.2 | 26.3                 |
| Simulator - tvOS 26.4     | appletvsimulator26.4 | 26.4.1               |
| Simulator - tvOS 26.5     | appletvsimulator26.5 | 26.5, 26.6           |
| Simulator - tvOS 27.0     | appletvsimulator27.0 | 27.0                 |
| Simulator - tvOS 27.2     | appletvsimulator27.2 | 27.2, 27.2 beta      |
| Simulator - tvOS 27.3     | appletvsimulator27.3 | 27.3 RC, 27.3 beta 2 |
| watchOS 26.2              | watchos26.2          | 26.3                 |
| watchOS 26.4              | watchos26.4          | 26.4.1               |
| watchOS 26.5              | watchos26.5          | 26.5, 26.6           |
| watchOS 27.0              | watchos27.0          | 27.0                 |
| watchOS 27.2              | watchos27.2          | 27.2, 27.2 beta      |
| watchOS 27.3              | watchos27.3          | 27.3 RC, 27.3 beta 2 |
| Simulator - watchOS 26.2  | watchsimulator26.2   | 26.3                 |
| Simulator - watchOS 26.4  | watchsimulator26.4   | 26.4.1               |
| Simulator - watchOS 26.5  | watchsimulator26.5   | 26.5, 26.6           |
| Simulator - watchOS 27.0  | watchsimulator27.0   | 27.0                 |
| Simulator - watchOS 27.2  | watchsimulator27.2   | 27.2, 27.2 beta      |
| Simulator - watchOS 27.3  | watchsimulator27.3   | 27.3 RC, 27.3 beta 2 |
| visionOS 26.2             | xros26.2             | 26.3                 |
| visionOS 26.4             | xros26.4             | 26.4.1               |
| visionOS 26.5             | xros26.5             | 26.5, 26.6           |
| visionOS 27.0             | xros27.0             | 27.0                 |
| visionOS 27.2             | xros27.2             | 27.2, 27.2 beta      |
| visionOS 27.3             | xros27.3             | 27.3 RC, 27.3 beta 2 |
| Simulator - visionOS 26.2 | xrsimulator26.2      | 26.3                 |
| Simulator - visionOS 26.4 | xrsimulator26.4      | 26.4.1               |
| Simulator - visionOS 26.5 | xrsimulator26.5      | 26.5, 26.6           |
| Simulator - visionOS 27.0 | xrsimulator27.0      | 27.0                 |
| Simulator - visionOS 27.2 | xrsimulator27.2      | 27.2, 27.2 beta      |
| Simulator - visionOS 27.3 | xrsimulator27.3      | 27.3 RC, 27.3 beta 2 |
| DriverKit 25.2            | driverkit25.2        | 26.3                 |
| DriverKit 25.4            | driverkit25.4        | 26.4.1               |
| DriverKit 25.5            | driverkit25.5        | 26.5, 26.6           |
| DriverKit 27.0            | driverkit27.0        | 27.0                 |
| DriverKit 27.2            | driverkit27.2        | 27.2, 27.2 beta      |
| DriverKit 27.3            | driverkit27.3        | 27.3 RC, 27.3 beta 2 |

#### Installed Simulators

The table shows the devices recorded on the base Tahoe image. Use `xcrun simctl list runtimes` and `xcrun simctl list devices available` with your selected Xcode to check the runtimes and devices in your VM.

| OS            | Simulators                                                                                                                                                                                                           |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| iOS 26.3      | iPhone 17<br>iPhone 17 Pro<br>iPhone 17 Pro Max<br>iPhone 17e<br>iPhone Air<br>iPad (A16)<br>iPad Air 11-inch (M4)<br>iPad Air 13-inch (M4)<br>iPad mini (A17 Pro)<br>iPad Pro 11-inch (M5)<br>iPad Pro 13-inch (M5) |
| iOS 26.4      | iPhone 17<br>iPhone 17 Pro<br>iPhone 17 Pro Max<br>iPhone 17e<br>iPhone Air<br>iPad (A16)<br>iPad Air 11-inch (M4)<br>iPad Air 13-inch (M4)<br>iPad mini (A17 Pro)<br>iPad Pro 11-inch (M5)<br>iPad Pro 13-inch (M5) |
| iOS 26.5      | iPhone 17<br>iPhone 17 Pro<br>iPhone 17 Pro Max<br>iPhone 17e<br>iPhone Air<br>iPad (A16)<br>iPad Air 11-inch (M4)<br>iPad Air 13-inch (M4)<br>iPad mini (A17 Pro)<br>iPad Pro 11-inch (M5)<br>iPad Pro 13-inch (M5) |
| iOS 27.0      | iPhone 17<br>iPhone 17e<br>iPhone 18 Pro<br>iPhone 18 Pro Max<br>iPhone Air<br>iPad (A16)<br>iPad Air 11-inch (M4)<br>iPad Air 13-inch (M4)<br>iPad mini (A17 Pro)<br>iPad Pro 11-inch (M5)<br>iPad Pro 13-inch (M5) |
| iOS 27.2      | iPhone 17<br>iPhone 17e<br>iPhone 18 Pro<br>iPhone 18 Pro Max<br>iPhone Air<br>iPad (A16)<br>iPad Air 11-inch (M4)<br>iPad Air 13-inch (M4)<br>iPad mini (A17 Pro)<br>iPad Pro 11-inch (M5)<br>iPad Pro 13-inch (M5) |
| tvOS 26.4     | Apple TV<br>Apple TV 4K (3rd generation)<br>Apple TV 4K (3rd generation) (at 1080p)                                                                                                                                  |
| watchOS 26.4  | Apple Watch SE 3 (40mm)<br>Apple Watch SE 3 (44mm)<br>Apple Watch Series 11 (42mm)<br>Apple Watch Series 11 (46mm)<br>Apple Watch Ultra 3 (49mm)                                                                     |
| visionOS 26.4 | Apple Vision Pro                                                                                                                                                                                                     |

### Android
| Package Name               | Version                                                                                                                                                                                                                                                                                                                                                                                             |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Android Command Line Tools | 16.0                                                                                                                                                                                                                                                                                                                                                                                                |
| Android Emulator           | 36.5.11                                                                                                                                                                                                                                                                                                                                                                                             |
| Android SDK Build-tools    | 37.0.0<br>36.0.0 36.1.0<br>35.0.0 35.0.1                                                                                                                                                                                                                                                                                                                                                            |
| Android SDK Platforms      | android-37.0 (rev 1)<br>android-36.1 (rev 1)<br>android-36-ext19 (rev 1)<br>android-36-ext18 (rev 1)<br>android-36 (rev 2)<br>android-35-ext15 (rev 1)<br>android-35-ext14 (rev 1)<br>android-35 (rev 2)<br>android-34-ext8 (rev 1)<br>android-34-ext12 (rev 1)<br>android-34-ext11 (rev 1)<br>android-34-ext10 (rev 1)<br>android-34 (rev 3)<br>android-33-ext5 (rev 1)<br>android-33-ext4 (rev 1) |
| Android SDK Platform-Tools | 37.0.0                                                                                                                                                                                                                                                                                                                                                                                              |
| Android Support Repository | 47.0.0                                                                                                                                                                                                                                                                                                                                                                                              |
| CMake                      | 3.31.5                                                                                                                                                                                                                                                                                                                                                                                              |
| Google Play services       | 49                                                                                                                                                                                                                                                                                                                                                                                                  |
| Google Repository          | 58                                                                                                                                                                                                                                                                                                                                                                                                  |
| NDK                        | 26.3.11579264<br>27.3.13750724 (default)<br>28.2.13676358<br>29.0.14206865                                                                                                                                                                                                                                                                                                                          |

#### Environment variables
| Name                    | Value                                             |
| ----------------------- | ------------------------------------------------- |
| ANDROID_HOME            | /Users/anka/Library/Android/sdk                   |
| ANDROID_NDK             | /Users/anka/Library/Android/sdk/ndk/27.3.13750724 |
| ANDROID_NDK_HOME        | /Users/anka/Library/Android/sdk/ndk/27.3.13750724 |
| ANDROID_NDK_LATEST_HOME | /Users/anka/Library/Android/sdk/ndk/29.0.14206865 |
| ANDROID_NDK_ROOT        | /Users/anka/Library/Android/sdk/ndk/27.3.13750724 |
| ANDROID_SDK_ROOT        | /Users/anka/Library/Android/sdk                   |
