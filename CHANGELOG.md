Changelog
=========
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

When considering version compatibility (and thus incrementing the major version), we only consider the configuration file major user experience changes. The host IDE version is not considered a version compatibility factor (since otherwise we'd have to increase the major version pretty often and that would make no sense).

## [1.15.1] - 2026-12-15
### Fixed
- [#338: Unable to preview due to PlatformTarget set to x86](https://github.com/ForNeVeR/AvaloniaRider/issues/338). The previewer is now started using the .NET host matching the startup assembly architecture.
- [#691](https://github.com/ForNeVeR/AvaloniaRider/pull/691): on Windows, the previewer process could sometimes be left running after closing the editor or the IDE, keeping the user's assemblies locked.

## [1.15.0] - 2026-11-13
### Changed
- **(Requirement update!)** Update the minimal supported Rider version to 2026.3.

### Fixed
- [#688: Designer Preview Not Working with AvaloniaRider 1.14.0 on Rider 2026.3](https://github.com/ForNeVeR/AvaloniaRider/issues/688). Thanks to @NothingHere404!

## [1.14.0] - 2026-10-25
### Changed
- **(Requirement update!)** Update the minimal supported Rider version to 2026.3 EAP 7.
- Update dependencies.

## [1.13.0] - 2026-08-02
### Changed
- **(Requirement update!)** Update the minimal supported Rider version to 2026.2.0.1.
- **(Requirement update!)** AvaloniaRider now depends on the JCEF plugin (since it supports the web previewer mode).

## [1.12.0] - 2026-06-06
### Changed
- **(Requirement update!)** Update the minimal supported Rider version to 2026.2 EAP 4.

### Fixed
- [#640](https://github.com/ForNeVeR/AvaloniaRider/issues/640): error report triggered on previewer process termination. Thanks to @gestiran for helping with implementation!

## [1.11.0] - 2026-03-07
### Added
- [#618](https://github.com/ForNeVeR/AvaloniaRider/pull/618): a new option to enable shadow-copying of the whole application for previewer.

  This will allow the previewer to not lock the assembly files on disk when running.

  Thanks to @SKProCH!

### Changed
- **(Requirement update!)** Update the minimal supported Rider version to 2026.1 EAP 7.

## [1.10.0] - 2026-03-06
### Changed
- **(Requirement update!)** Update the minimal supported Rider version to 2026.1 EAP 6.
- [#524](https://github.com/ForNeVeR/AvaloniaRider/issues/524): drop the hacks in previewer process termination.

### Added
- [#396](https://github.com/ForNeVeR/AvaloniaRider/issues/396): add support for the in-previewer Dark/Light theme switching. Thanks to @Zarpyk!

## [1.9.0] - 2026-01-25
### Added
- Previewer will now restart automatically in case of execution errors. Thanks to @SuperJMN!
- [#166](https://github.com/ForNeVeR/AvaloniaRider/issues/166): the project model-related code is now more robust and able to find the related files even if the project model is not built at the time of the initial query. Thanks to @SuperJMN!
- New C# file templates: **Avalonia Converter**, **Avalonia Multi Converter**. Thanks to @bugrakurnaz!

### Changed
- _(Requirement relaxed.)_ Update the minimal supported Rider version to 2025.3.

## [1.8.0] - 2025-11-16
### Changed
- **(Requirement update!)** Update the minimal supported Rider version to 2025.3.0.1.
- Document the plugin settings in the [README.md](README.md). Thanks to @MagicalAstrogy for help!

### Added
- The previewer window now can be detached from the IDE editor. Thanks to @SuperJMN!

## [1.7.0] - 2025-09-09
### Added
- A new button to show rendering exception in case when they happen.

### Changed
- **(Requirement update!)** Update the minimal supported Rider version to 2025.2.
- Filter WASM projects from the project selector; prioritize the Desktop projects. Thanks to @MikeCodesDotNET!

## [1.6.0] - 2025-07-09
### Changed
- **(Requirement update!)** Update the minimal supported Rider version to 2025.2 EAP 5.
- Minor cleanup of code and workarounds for older Rider issues.

### Added
- Live template for Avalonia Routed Event. Thanks to @rabbitism!

### Fixed
- Possible freezes in AvaloniaPreviewerProcess, see [IJPL-193111](https://youtrack.jetbrains.com/issue/IJPL-193111) for more details.

## [1.5.4] - 2025-05-11
### Changed
- **(Requirement update!)** Support only Rider 2025.1.2 and later.
- Update some dependencies.

### Fixed
- [#511](https://github.com/ForNeVeR/AvaloniaRider/issues/511): broken Avalonia previewer executable path calculation on Rider 2025.1.2.

## [1.5.3] - 2025-03-07
### Changed
- **(Requirement update!)** Support only Rider 2025.1 EAP7 and later.
- Minor internal improvements.

## [1.5.2] - 2024-11-15
### Changed
- **(Requirement update!)** Update the supported Rider version range to \[2024.3; 2025.1\].

## [1.5.1] - 2024-09-19
### Fixed
- [#421: Publish Action Triggers Undo Command](https://github.com/ForNeVeR/AvaloniaRider/issues/421).

## [1.5.0] - 2024-09-01
### Changed
- **(Requirement update!)** Update the minimally supported Rider version to 2024.2.
- Expand the supported Rider range to 2024.3 (not yet released).
- Replace a lot of deprecated IDE APIs used by the plugin.
- `directProperty` and `styledProperty` templates: use the modern `nameof` syntax. Thanks to @rabbitism!

### Added
- [#319: Debug previewer for the current file](https://github.com/ForNeVeR/AvaloniaRider/issues/319).

## [1.4.0] - 2024-08-11
### Changed
- **(Requirement update!)** Update the minimally supported Rider version to 2024.2 RC1.
- Fix support for Rider 2024.2.
- The plugin no longer requires JavaFX (and thus JavaFX plugin for Rider), since it now relies on JCEF.

## [1.3.2] - 2024-02-17
### Changed
- **(Requirement update!)** Update the minimally supported Rider version to 2024.1 EAP 5.

### Fixed
- [#326](https://github.com/ForNeVeR/AvaloniaRider/issues/326): Rider EAP 5 compatibility.

## [1.3.1] - 2024-01-26
### Changed
- **(Requirement update!)** Update the supported Rider version to 2024.1 EAP 2.

### Fixed
- Part of [#237](https://github.com/ForNeVeR/AvaloniaRider/issues/237): previewer now should correctly work for Mono if it's detected.

### Added
- Improve the diagnostics of cases when there are no locally runnable projects in the open solution.

## [1.3.0] - 2023-10-26
### Added
- [#263](https://github.com/ForNeVeR/AvaloniaRider/issues/263): better zoom level controls.
### Changed
- Upgrade the minimally supported version of Rider to 2023.3 EAP 4.
- Small compatibility changes for the new version of Rider.

## [1.2.0] - 2023-10-02
### Changed
- Upgrade the minimally supported version of Rider to 2023.3 EAP 1.
- [#270](https://github.com/ForNeVeR/AvaloniaRider/issues/270): do not print error messages during normal previewer termination.

### Added
- New setting to define previewer process working directory (see [#266](https://github.com/ForNeVeR/AvaloniaRider/pull/266) for details).

## [1.1.0] - 2023-07-15
### Changed
- Default templates are no longer generating the `InitializeComponent` method and `AttachDevTools` call. Those are handled by Avalonia source generators in the latest versions.

## [1.0.5] - 2023-06-30
### Fixed
- Correct DPI is now passed to the previewer process from the start.

### Changed
- The plugin is now only compatible with Rider 2023.2 EAP 6 and later.

## [1.0.4] - 2023-05-17
### Changed
- The plugin is now only compatible with Rider 2023.2 EAP 1 and later.

## [1.0.3] - 2023-01-11
### Changed
- Marked as compatible with Rider 2023.1 EAP builds.

## [1.0.2] - 2022-12-28
### Fixed
- [#254](https://github.com/ForNeVeR/AvaloniaRider/issues/254): Error on startup involving `PreviewerUsageLogger`

## [1.0.1] - 2022-12-07
### Changed
- The plugin is now only compatible with Rider 2022.3.1.

### Fixed
- [#245: Restart previewer button causes the log to appear](https://github.com/ForNeVeR/AvaloniaRider/issues/245).
- [#247](https://github.com/ForNeVeR/AvaloniaRider/issues/247): remove a warning in the IDE logs about a previewer toolbar creation.
- All the previewer toolbar actions are now available during IntelliJ indexing.

## [1.0.0] - 2022-11-26
The initial plugin release. The plugin provides the following features for JetBrains Rider 2022.3 EAP7 and later:
- Avalonia Previewer embedded into the IDE editor,
- file templates for Avalonia `.xaml` files,
- live templates for Avalonia properties.

[1.0.0]: https://github.com/ForNeVeR/AvaloniaRider/releases/tag/v1.0.0
[1.0.1]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.0.0...v1.0.1
[1.0.2]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.0.1...v1.0.2
[1.0.3]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.0.2...v1.0.3
[1.0.4]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.0.3...v1.0.4
[1.0.5]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.0.4...v1.0.5
[1.1.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.0.5...v1.1.0
[1.2.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.1.0...v1.2.0
[1.3.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.2.0...v1.3.0
[1.3.1]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.3.0...v1.3.1
[1.3.2]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.3.1...v1.3.2
[1.4.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.3.2...v1.4.0
[1.5.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.4.0...v1.5.0
[1.5.1]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.5.0...v1.5.1
[1.5.2]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.5.1...v1.5.2
[1.5.3]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.5.2...v1.5.3
[1.5.4]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.5.3...v1.5.4
[1.6.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.5.4...v1.6.0
[1.7.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.6.0...v1.7.0
[1.8.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.7.0...v1.8.0
[1.9.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.8.0...v1.9.0
[1.10.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.9.0...v1.10.0
[1.11.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.10.0...v1.11.0
[1.12.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.11.0...v1.12.0
[1.13.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.12.0...v1.13.0
[1.14.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.13.0...v1.14.0
[1.15.0]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.14.0...v1.15.0
[1.15.1]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.15.0...v1.15.1
[Unreleased]: https://github.com/ForNeVeR/AvaloniaRider/compare/v1.15.1...HEAD
