## Features

| Feature | |
| -- | -- |
| Plane Tracking | ✔️ |
| Touch Input | ✔️ |
| Simulated Environments | (✔️) |
| Device Simulator | ✔️ |
| Point Clouds | ✔️ |
| Image Tracking | ✔️ |
| Light Estimation<br>Spherical Harmonics | ✔️ |
| Anchors | ✔️ |
| Meshing | (✔️) |
| Camera Image Rendering | (✔️) |
| Face Tracking | ❌ |
| Object Tracking | ❌ |
| Human Segmentation | ❌ |

#### Supported Configurations

| Unity Version | Input System |      |     | ARFoundation |             | Interaction Mode |                  |
|---------------|--------------|------|-----|--------------|-------------|------------------|------------------|
|               | Old          | Both | [New](https://github.com/needle-mirror/com.unity.inputsystem) | [3.1](https://github.com/needle-mirror/com.unity.xr.arfoundation/tree/3.1.3)          | [4.0](https://github.com/needle-mirror/com.unity.xr.arfoundation/)          | Game View        | [Device Simulator](https://github.com/needle-mirror/com.unity.device-simulator)<sup><a href="#table-sup-1">1</a></sup> |
| [![](https://img.shields.io/badge/%40-2019.3/4-green.svg)](https://unity.com/de/releases/2019-3)      | ✔️           | ✔️   | ✔️  | ✔️           | ✔️          | ✔️               | ✔️               |
| [![](https://img.shields.io/badge/%40-2020.1b-green.svg)](https://unity3d.com/de/beta/2020.1b)      | ✔️           | ✔️   | ✔️  | ✔️           | ✔️          | ✔️               | ✔️               |
| [![](https://img.shields.io/badge/%40-2020.2a-green.svg)](https://unity3d.com/de/beta/2020.2a)       | ✔️           | ✔️   | ✔️  | ✔️           | ✔️          | ✔️               | ✔️               |

| Unity Version | Render Pipeline |           |                 | Platform |                   |               |
|---------------|-----------------|-----------|-----------------|----------|-------------------|---------------|
|               | Built-in        | [URP](https://github.com/needle-mirror/com.unity.render-pipelines.universal)       | HDRP<sup><a href="#table-sup-2">2</a></sup> | Editor   | iOS/Android Build<sup><a href="#table-sup-3">3</a></sup> | Desktop Build<sup><a href="#table-sup-4">4</a></sup>                |
| [![](https://img.shields.io/badge/%40-2019.3/4-green.svg)](https://unity.com/de/releases/2019-3)        | ✔️              | ✔️        | —      | ✔️      |  ✔️                                         | untested     |
| [![](https://img.shields.io/badge/%40-2020.1b-green.svg)](https://unity3d.com/de/beta/2020.1b)       | ✔️              | ✔️        | —      | ✔️      |  ✔️                                         | untested     |
| [![](https://img.shields.io/badge/%40-2020.2a-green.svg)](https://unity3d.com/de/beta/2020.2a)       | ✔️              | ✔️        | —      | ✔️      |  ✔️                                         | untested     |

<sup id="table-sup-1">1</sup> Recommended. Feels very nice to use, and gives correct sizes for UI etc.  
<sup id="table-sup-2">2</sup> HDRP is not supported by Unity on iOS/Android currently.  
<sup id="table-sup-3">3</sup> "Support" here means: ARSimulation does not affect your builds, it is purely for Editor simulation.  
<sup id="table-sup-4">4</sup> We haven't done as extensive testing as with the others yet. Making Desktop builds with ARSimulation is very useful for testing multiplayer scenarios without the need to deploy to multiple mobile devices.