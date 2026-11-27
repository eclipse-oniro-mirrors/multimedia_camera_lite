# CAMERA\_LITE<a name="EN-US_TOPIC_0000001126988397"></a>

-   [Introduction](#section11660541593)
-   [Directory Structure](#section56984451495)
-   [Usage](#section1648194512427)
-   [Constraints](#section161941989596)
-   [Repositories Involved](#section105062051111614)

## Introduction<a name="section11660541593"></a>

Camera\_Lite provides camera capabilities for mini and small systems, including camera creation, deletion, configuration, preview, recording, and photo capture. It supports multi-stream concurrency for a single camera (up to 5 streams), H.264/H.265 (HEVC)/JPEG hardware encoding, encoded stream callbacks, and encoding parameter configuration. The position of this component in the multimedia subsystem is shown in the figure below (dotted blue box).

On top of the capabilities above, the responsibilities of each part are as follows:

- **Component positioning**: `@ohos/camera_lite`, under the `multimedia` subsystem. `bundle.json` declares adaptation to both mini and small systems. The component depends on `hilog_lite`, `permission_lite`, and `surface_lite`, with `bounds_checking_function` as its third-party dependency.
- **External API layer**: `interfaces/kits` provides the four core objects `CameraKit`, `Camera`, `CameraConfig`, and `FrameConfig`, together with the device, state, and frame callback headers, all in the `OHOS::Media` namespace.
- **Two client paths**: `frameworks` provides two clients, `binder` for cross-process calls and `passthrough` for in-process direct calls, selected by the `enable_media_passthrough_mode` build switch. When it is enabled, `ENABLE_PASSTHROUGH_MODE` is defined and the camera device and service implementations under `services/impl` are compiled in.
- **Service layer**: `services/impl` implements camera device management and the camera service, including stream start/stop and encoding callbacks; `services/server` handles service registration and the process entry. In the cross-process case, the client reaches the server through samgr and IPC.
- **HAL adaptation**: the `MEDIA_INTERFACE_V1_0` macro supports both the new `HalCameraManager` object interface and the legacy `hdi_camera` C interface. Camera capabilities such as resolutions, format ranges, and AF/AE modes are queried from the HAL at runtime instead of being hardcoded.
- **Board adaptation**: `frameworks/BUILD.gn` configures dependencies and link flags by `board_name`, covering `hispark_taurus`, `hispark_aries`, `hispark_aiflylite`, and `hispark_aifly`. Aries and the AiFly series additionally depend on `hdi_camera` and `hdi_virtual_camera`, and the AiFly series further links `-lcodec` and `-ldisplay_layer`.
- **Test entry**: `test/unittest/camera_lite_test.cpp` provides unit test cases covering the basic preview, configuration, and photo capture flows.

**Figure  1**  Position of this repository \(in the dotted blue box\) in the multimedia subsystem<a name="fig4655174610594"></a>  
![](figures/position-of-this-repository-(in-the-dotted-blue-box)-in-the-multimedia-subsystem.png "position-of-this-repository-(in-the-dotted-blue-box)-in-the-multimedia-subsystem")

## Directory Structure<a name="section56984451495"></a>

```
/foundation/multimedia/camera_lite
├── frameworks          # Client framework
│   ├── binder          # IPC proxy client that calls the camera service across processes
│   └── passthrough     # Passthrough client that calls the camera service in the same process
├── interfaces
│   └── kits            # External APIs (CameraKit, CameraAbility, FrameConfig, and more)
├── services
│   ├── impl            # Camera device management, stream start/stop, and encoding callbacks
│   └── server          # Camera service registered with samgr, handling IPC requests
└── test
    └── unittest        # Unit tests
```

## Usage<a name="section1648194512427"></a>

Build a single repository in the root directory.

```
# Select the development board.
hb set  
# Build this repository.
hb build camera_lite 
```

## Constraints<a name="section161941989596"></a>

C++ 11 or later

## Repositories Involved<a name="section105062051111614"></a>

[Multimedia subsystem](https://gitcode.com/openharmony/docs/blob/master/en/readme/multimedia.md)

[camera\_sample\_lite](https://gitcode.com/openharmony/applications_sample_camera)

[media\_utils\_lite](https://gitcode.com/openharmony/multimedia_utils_lite)

[audio\_lite](https://gitcode.com/openharmony/multimedia_audio_lite)

[media\_lite](https://gitcode.com/openharmony/multimedia_media_lite)
