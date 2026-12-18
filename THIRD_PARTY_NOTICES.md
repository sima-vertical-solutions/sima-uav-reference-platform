# Third-party components

The releases in this repository include models and software from other authors. Each is under
its own license, listed below. The `LICENSE` file of this repository does not cover them. The
lists describe release 0.5.4; each later release states its own changes in its release notes.

## Models

The pipelines run these pre-trained models, compiled for the SiMa Modalix MLA. They are in
`install/share/` inside the release archive.

| Model | File | Used by | Source | License | Changes by SiMa.ai |
|---|---|---|---|---|---|
| SuperPoint | `superpoint_mpk.tar.gz` | visual odometry | Magic Leap, [SuperPointPretrainedNetwork](https://github.com/magicleap/SuperPointPretrainedNetwork) (`superpoint_v1.pth`) | Magic Leap noncommercial research license | compiled for the MLA |
| LightGlue | `lightglue_isaac_qat_mpk.tar.gz` | visual odometry | ETH Zurich CVG, [LightGlue](https://github.com/cvg/LightGlue), weights for SuperPoint features | Apache-2.0 | fine-tuned on synthetic images rendered in NVIDIA Isaac Sim, with quantization-aware training; compiled for the MLA |
| Depth Anything V2 Small | `depth_anything_v2_vits_mpk.tar.gz` | obstacle avoidance | [Depth-Anything-V2](https://github.com/DepthAnything/Depth-Anything-V2) | Apache-2.0 | compiled for the MLA |
| YOLOv8m-seg | `yolo_v8m_seg_mpk.tar.gz` | perception | [Ultralytics](https://github.com/ultralytics/ultralytics) | AGPL-3.0 | compiled for the MLA |
| DINO ResNet-50 | `dino_r50_mpk.tar.gz` | target pursuit (re-identification) | Meta, [DINO](https://github.com/facebookresearch/dino) | Apache-2.0 | compiled for the MLA |

What the model licenses mean for you:

- **SuperPoint:** the Magic Leap license allows noncommercial research by academic and
  non-profit organizations only. It grants no right to sublicense or redistribute and does not
  allow commercial use.
- **LightGlue:** its fine-tuning images were rendered in NVIDIA Isaac Sim from NVIDIA's demo city
  assets. No asset or image ships in the release.
- **YOLOv8m-seg:** distributing the model, or a product that includes it, requires releasing that
  product's source code under AGPL-3.0, unless you hold an Ultralytics Enterprise License.
- **Apache-2.0 models:** keep the license and a notice of the changes with the model when you
  redistribute it.

The models are in the release so that you can evaluate the pipelines. Before you use one in a
product, check that its license allows that use, and retrain or replace it for your own scenes
and cameras.

## Python packages

Bundled in `install/lib/python3.13/site-packages/`.

| Package | Version | Source | License |
|---|---|---|---|
| gtsam | 4.3.0 | [borglab/gtsam](https://github.com/borglab/gtsam) | BSD-2-Clause. Its wheel bundles Boost serialization and timer (BSL-1.0), oneTBB (Apache-2.0), METIS (Apache-2.0) and Cephes, each under its own license. |
| pymavlink | 2.4.49 | [ArduPilot/pymavlink](https://github.com/ArduPilot/pymavlink) | LGPL-3.0; the text is in `pymavlink-2.4.49.dist-info/licenses/COPYING` |
| pymultiastar | 0.0.10 | [PyPI](https://pypi.org/project/pymultiastar/) | MIT; the text is in `pymultiastar-0.0.10.dist-info/licenses/LICENSE` |

## ROS 2 packages

Built from their upstream sources and installed under `install/`.

| Package | Version | Source | License |
|---|---|---|---|
| foxglove_bridge | 3.2.4 | [foxglove/foxglove-sdk](https://github.com/foxglove/foxglove-sdk) | MIT |
| rosx_introspection | 2.1.0 | [facontidavide/rosx_introspection](https://github.com/facontidavide/rosx_introspection) | MIT |
| serial | 1.2.1 | [wjwwood/serial](https://github.com/wjwwood/serial) | MIT |
| ti_mmwave_rospkg, ti_mmwave_rospkg_msgs | 1.0.0 | [radar-lab/ti_mmwave_rospkg](https://github.com/radar-lab/ti_mmwave_rospkg) | BSD, as their `package.xml` declares |

## Board setup files

| Component | Where in the release | Source | License |
|---|---|---|---|
| Realtek RTL8852CU USB Wi-Fi driver, v1.19.22-103, as source | `provisioning/wifi/Assets/wifi_file.zip` | [morrownr/rtl8852cu-20251113](https://github.com/morrownr/rtl8852cu-20251113) | GPL-2.0; the text is in the archive's `LICENSE` |
| Linux kernel modules for the LTE modem (`cdc_mbim`, `cdc_ncm`, `cdc-wdm`, `option`, `qmi_wwan`, `usbnet`, `usb_wwan`, `wwan`), built for the board's 6.18.3 kernel | `provisioning/lte/Assets/wwan_kernel_object.zip` | the Linux kernel, v6.18.3 | GPL-2.0 (`cdc_ncm`: dual BSD/GPL) |

## Simulator

The simulator scenes in `sim/` load NVIDIA Isaac Sim asset packs (people, vegetation, materials and the
Rivermark city) from the simulator machine, directly or through the scenes sima-sim builds (the
airfield and the industrial site). None of them ships in the release. They are under
NVIDIA's own terms.

## Not in the release archive

The board's own software is installed separately and is under its own licenses: eLxr, NEAT
(installed with `sima-cli`), ROS 2, and from 0.5.4 RTAB-Map with rtabmap_ros (BSD-3-Clause),
which `provision.sh` installs with `sima-cli` for the SLAM stack.
