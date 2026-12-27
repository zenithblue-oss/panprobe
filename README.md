<p align="center"><img src="docs/panprobe-logo-512.png" width="128" alt="PanProbe logo"></p>

<h1 align="center">PanProbe</h1>

<p align="center">
  Test the open <a href="https://github.com/zenithblue-oss/panvk-kbase-android">Mesa PanVK driver</a> on your Android phone or tablet with a Mali GPU.<br>
  49 Vulkan tests, with the driver built in.
</p>

<p align="center"><a href="https://ko-fi.com/zenithblue"><img src="https://img.shields.io/badge/Ko--fi-Support%20this%20project-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Support this project on Ko-fi"></a></p>

<p align="center">
  <a href="https://github.com/zenithblue-oss/panprobe/releases/latest"><img src="https://img.shields.io/github/v/release/zenithblue-oss/panprobe?style=flat-square&label=PanProbe&logo=android&logoColor=white" alt="Latest PanProbe release"></a>
  <a href="https://t.me/+E-NhUATmkqE5ODg1"><img src="https://img.shields.io/badge/Telegram-Join%20testers-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Join the Telegram testers group"></a>
</p>

<table>
<tr>
<td align="center" width="33%"><img src="https://raw.githubusercontent.com/zenithblue-oss/panvk-kbase-android/main/docs/releases/1.4.0/panprobe-results.png" width="260" alt="Results: 49 of 49 pass"><br><sub>Results: 49 of 49 pass</sub></td>
<td align="center" width="33%"><img src="https://raw.githubusercontent.com/zenithblue-oss/panvk-kbase-android/main/docs/releases/1.4.0/panprobe-list.png" width="260" alt="Test list"><br><sub>Test list</sub></td>
<td align="center" width="33%"><img src="https://raw.githubusercontent.com/zenithblue-oss/panvk-kbase-android/main/docs/releases/1.4.0/panprobe-driver.png" width="260" alt="Driver tab"><br><sub>Driver tab</sub></td>
</tr>
</table>

Lenovo TB336FU, Mali-G57 (v9), test builds of 1.4.0.

## Features

- **49 tests** for Vulkan features, for what Direct3D 9 to 12 games need (up to feature level 12_1), and for speed.
- **Quick run:** all tests in a short time.
- **Choose the driver:** the built-in one, the system driver or an imported `.so`.
- **Driver information:** the version that the driver reports itself, its Vulkan features and extensions.
- **Performance tests** also report CPU and GPU time, temperature and clocks.
- **Share the result** as a log ZIP or a link.

## Tested GPUs

Version 1.4.0 has driver [Mesa PanVK 27.0.0](https://github.com/zenithblue-oss/panvk-kbase-android/releases/tag/panvk-kbase-v27.0.0) (`git-521d5e60aa`) built in. All 49 tests pass on these GPUs:

| Mali generation | GPU | Driver build |
|---|---|---|
| v9 | Mali-G57 | the one in this release |
| v10 | Mali-G610, [tested by a user](https://github.com/zenithblue-oss/panvk-kbase-android/issues/84) | the one in this release |
| v7, v12, v13, v14 | Mali-G52, Immortalis-G720, Immortalis-G925, Mali-G1-Ultra | `git-34a57998b5`, the same code apart from default settings |
| v10, v11 | Mali-G710, Mali-G615 | earlier 27.0.0 builds |

The driver also supports v6, but this version is not tested there. Details are in the [test results](https://github.com/zenithblue-oss/panvk-kbase-android/blob/main/docs/releases/panprobe-1.4.0-details.md#tested).

## Install and use

1. Download the APK from the [latest release](https://github.com/zenithblue-oss/panprobe/releases/latest). You need Android 10 or newer, arm64, and a Mali GPU.
2. Open the app and tap **Run all**.
3. Is your GPU not in the list above, or did a test fail? Send the result to the [Telegram group](https://t.me/+E-NhUATmkqE5ODg1) or open an [issue](https://github.com/zenithblue-oss/panprobe/issues).

After **Run all** or **Quick run**, the app uploads the results by itself to help driver development: device information and driver logs, no personal data. Tap **What is sent?** in the app to see the list, or switch off **Auto-upload after Run all** before you start.

To play Windows games with this driver, use [PanPlay](https://github.com/zenithblue-oss/panplay).

**[Known issues](https://github.com/zenithblue-oss/panvk-kbase-android/blob/main/docs/releases/panprobe-1.4.0-details.md#known-issues)** · **[Changelog](https://github.com/zenithblue-oss/panvk-kbase-android/blob/main/CHANGELOG.md)**

## Source and build

> [!NOTE]
> The code in this repository is version 1.2.7. The current code is in [`apps/panvk-test`](https://github.com/zenithblue-oss/panvk-kbase-android/tree/main/apps/panvk-test) of the driver repository.

How to build it is in the [development guide](https://github.com/zenithblue-oss/panvk-kbase-android/blob/main/docs/DEVELOPMENT.md#2-build-panprobe--panplay-apks).

## License

MIT ([`LICENSE`](LICENSE)). The Vulkan headers keep their Khronos license. See [`NOTICE.md`](NOTICE.md).
