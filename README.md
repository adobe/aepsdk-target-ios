# AEPTarget

[![SPM](https://img.shields.io/github/v/release/adobe/aepsdk-target-ios?label=SPM&logo=apple&logoColor=white&color=orange&sort=semver)](https://github.com/adobe/aepsdk-target-ios/releases)
[![CircleCI](https://img.shields.io/circleci/project/github/adobe/aepsdk-target-ios/main.svg?logo=circleci&label=Build)](https://circleci.com/gh/adobe/workflows/aepsdk-target-ios)
<!--[![Code Coverage](https://img.shields.io/codecov/c/github/adobe/aepsdk-target-ios/main.svg?logo=codecov&label=Coverage)](https://codecov.io/gh/adobe/aepsdk-target-ios/branch/main)-->

## About this project

The `AEPTarget` helps test, personalize, and optimize mobile app experiences based on user behavior and mobile context. You can deliver interactions that engage and convert through iterative testing and rules-based and AI-powered personalization.  

## Requirements
- Xcode 15.3 (or newer)
- Swift 5.10 (or newer)

## Installation

AEPTarget is distributed through Swift Package Manager and as an XCFramework.

### [Swift Package Manager](https://github.com/apple/swift-package-manager)

To add the AEPTarget Package to your application, from the Xcode menu select:

`File > Swift Packages > Add Package Dependency...`

Enter the URL for the AEPTarget package repository: `https://github.com/adobe/aepsdk-target-ios.git`.

When prompted, specify the Version rule using a specific version range or an exact version.

Alternatively, if your project has a `Package.swift` file, you can add AEPTarget directly to your dependencies:

```
dependencies: [
    .package(url: "https://github.com/adobe/aepsdk-target-ios.git", .upToNextMajor(from: "5.0.0")),
],
targets: [
    .target(name: "YourTarget",
            dependencies: ["AEPTarget"],
	    path: "your/path")
]
```

### Binaries

Run the following command, from the project root directory, to generate the `AEPTarget.xcframework` in the `build` directory. It downloads the released core XCFrameworks into `.deps` first (`make setup-deps`).

```
make archive
```

## Development

The project uses Swift Package Manager only. AEPTarget supports iOS only.

| Path | Purpose |
| --- | --- |
| `Package.swift` | The shipped `AEPTarget` library |
| `TestApps/AEPTargetSPMTests/AEPTargetSPMTests.xcodeproj` | Unit, functional and integration tests. Uses this checkout as a local package and resolves AEPCore, AEPAnalytics, AEPTestUtils and SwiftyJSON by URL |
| `TestApps/AEPTargetTestApps.xcodeproj` | Sample apps (`AEPTargetDemoApp`, `AEPTargetDemoObjCApp`) |
| `AEPTarget.xcodeproj` | Framework target used only to build the release XCFramework |

To try local changes of another AEP package, drag its folder into the open project in Xcode (local package override). Do not commit that change.

#### Open the projects

~~~
make open-tests   # test project
make open-app     # sample apps
make open         # framework project (downloads the core XCFrameworks into .deps first)
~~~

#### Command line integration

| Command | What it does |
| --- | --- |
| `make test` | Unit, functional and integration tests on iOS |
| `make unit-test-ios`, `make functional-test-ios`, `make integration-test-ios` | One test suite |
| `make build-sample-apps` | Builds every sample app |
| `make archive` | Builds `AEPTarget.xcframework` against the released core XCFrameworks (`make setup-deps`) |
| `make test-SPM-integration` | Builds a package that depends on this checkout |
| `make build-swift6`, `make test-swift6-consumer` | Swift 6 language mode build and Swift 6 consumer |
| `make build-min-toolchain` | Builds the package with the active toolchain (CI runs it on Xcode 15.4) |
| `make check-test-setup` | Checks that tests stay out of `Package.swift` and the framework project matches it |
| `make lint` | Runs SwiftLint (`brew install swiftlint`) |

### Kept until aepsdk-commons is fixed
The GitHub `release.yml` workflow calls the shared [aepsdk-commons](https://github.com/adobe/aepsdk-commons) release workflow, which still runs CocoaPods steps in its released versions. Until those steps become optional, this repository keeps a stub `Gemfile` (for `bundle install`) and the no-op `make ci-pod-install` and `make test-podspec` targets. CocoaPods is not used anywhere else.

## Documentation

Additional documentation for API usage can be found under the [Documentation](Documentation) directory.


## Contributing

Contributions are welcomed! Read the [Contributing Guide](./.github/CONTRIBUTING.md) for more information.

## Licensing

This project is licensed under the Apache V2 License. See [LICENSE](LICENSE) for more information.
