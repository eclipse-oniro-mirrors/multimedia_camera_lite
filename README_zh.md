# 媒体子系统CAMERA\_LITE组件<a name="ZH-CN_TOPIC_0000001126988397"></a>

-   [简介](#section11660541593)
-   [目录](#section56984451495)
-   [使用说明](#section1648194512427)
-   [约束](#section161941989596)
-   [相关仓](#section105062051111614)

## 简介<a name="section11660541593"></a>

Camera\_Lite组件面向mini与small系统提供相机能力，包括相机的创建、删除、配置、预览、录制、抓拍，支持单相机多路流并发管理（最多5路），支持H264/H265（HEVC）/JPEG硬件编码、编码数据回调及编码参数配置。组件在媒体子系统中的位置见下图（蓝色虚线框）。

在上述能力基础上，组件各部分职责说明如下：

- **组件定位**：`@ohos/camera_lite`，归属`multimedia`子系统，`bundle.json`声明适配mini与small两类系统；组件依赖`hilog_lite`、`permission_lite`、`surface_lite`，第三方依赖`bounds_checking_function`。
- **对外接口层**：`interfaces/kits`提供`CameraKit`、`Camera`、`CameraConfig`、`FrameConfig`四类核心对象，以及设备、状态、帧回调头文件，统一位于`OHOS::Media`命名空间。
- **双通路实现**：`frameworks`提供`binder`与`passthrough`两种客户端，前者跨进程调用、后者同进程直连，由编译开关`enable_media_passthrough_mode`选择；开启时定义`ENABLE_PASSTHROUGH_MODE`，并编入`services/impl`的相机设备与服务实现。
- **服务实现层**：`services/impl`实现相机设备管理与相机服务（含流启停、编码回调），`services/server`负责服务注册与进程入口；跨进程时客户端经samgr与IPC访问服务端。
- **HAL适配**：通过`MEDIA_INTERFACE_V1_0`宏同时兼容新版`HalCameraManager`对象接口与旧版`hdi_camera`的C接口；相机能力集（分辨率、格式范围、AF/AE模式）在运行时向HAL查询，不写死在代码中。
- **板级适配**：`frameworks/BUILD.gn`按`board_name`分支配置依赖与链接参数，覆盖`hispark_taurus`、`hispark_aries`、`hispark_aiflylite`、`hispark_aifly`；aries与AiFly系列额外依赖`hdi_camera`、`hdi_virtual_camera`，AiFly系列再链接`-lcodec`、`-ldisplay_layer`。
- **测试入口**：`test/unittest/camera_lite_test.cpp`提供单元用例，覆盖预览、配置、抓拍等基础链路验证。

**图 1**  媒体子系统架构（蓝色虚线框是camera\_lite）<a name="fig4655174610594"></a>  
![](figures/媒体子系统架构（蓝色虚线框是camera_lite）.png "媒体子系统架构（蓝色虚线框是camera_lite）")

## 目录<a name="section56984451495"></a>

```
/foundation/multimedia/camera_lite
├── frameworks          # 客户端框架
│   ├── binder          # IPC 代理客户端，跨进程调用相机服务
│   └── passthrough     # 直通客户端，同进程直接调用相机服务
├── interfaces
│   └── kits            # 对外接口（CameraKit、CameraAbility、FrameConfig 等）
├── services
│   ├── impl            # 相机设备管理、流启停与编码回调实现
│   └── server          # 相机服务端，注册到 samgr 并处理 IPC 请求
└── test
    └── unittest        # 单元测试
```

## 使用说明<a name="section1648194512427"></a>

单仓的编译构建，在根目录下进行单仓的构建和编译

```
# 开发板选择
hb set  
# 单仓构建和编译
hb build camera_lite 
```

## 约束<a name="section161941989596"></a>

C++11版本或以上

## 相关仓<a name="section105062051111614"></a>

[媒体子系统](https://gitcode.com/openharmony/docs/blob/master/zh-cn/readme/媒体子系统.md)

[camera\_sample\_lite](https://gitcode.com/openharmony/applications_sample_camera)

[media\_utils\_lite](https://gitcode.com/openharmony/multimedia_utils_lite)

[audio\_lite](https://gitcode.com/openharmony/multimedia_audio_lite)

[media\_lite](https://gitcode.com/openharmony/multimedia_media_lite)
