# Sound Particles 1.13.0 · PICO Vibe Lab

本仓库为 PICO Vibe Lab 提供独立 Android Gradle 工程。Unity 源码及许可记录在 [Sound Particles 源码仓库](https://github.com/Mr-banananana/sound-particles-pico4)。对应版本的原始源码快照随发布材料保留。

| 项目 | 值 |
| --- | --- |
| Unity | 6000.0.65f1 |
| Gradle | 8.13 |
| Android Gradle Plugin | 8.10.0 |
| JDK、NDK、CMake | 17、27.2.12479018、3.22.1 |
| 目标架构 | arm64-v8a |
| 包名 | `org.pico.soundparticles` |
| Android API | 最低 29，编译与目标 35 |

`unityLibrary/src/main/jniLibs/arm64-v8a/libil2cpp.so` 已完成预编译。发布构建只需调用 `:launcher:assembleRelease`。Android SDK 路径通过 `ANDROID_HOME` 设置。由 Unity 导出模板生成的工具链路径保留，Vibe Lab 构建环境负责解析。APK 签名遵循平台发布流程。

[PICO Unity 提交要求](https://developer.picoxr.com/zh/document/distribute/pico-vibelab-requirements/#7bfed0c3)

## 在 PICO 4 上体验 1.13.0

允许麦克风并完成系统透视设置。按右摇杆进入「我的声音」，选择一个空位，按右扳机并跟随提示录入两次同一段家电提示音。成功后按 B 返回。程序在设备上比对声音特征。按 X 进入跟做模式，按 Y 调整字幕，按 B 回看近期事件。方向为估计值，弧纹不表示实际距离。
