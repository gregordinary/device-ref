# RK3328 and RK3228H video and GPU reference

This document covers the video decoders and the GPU of the RK3328 and RK3228H under mainline
Linux. It states which driver serves each block, and the formats and sizes that the driver
accepts. It holds for every board on the SoC.

No decode or GPU workload has been measured on this SoC. The measurements here show only that
the drivers bind, on one RK3228H board, an [EAIDK-310](eaidk-310/hardware-reference.md).

## Media blocks

| Block | Base | Mainline driver | What it serves |
|---|---|---|---|
| `vdec` | `0xff360000` | `rkvdec` | HEVC, H.264 and VP9 decode |
| `vpu` | `0xff350000` | `hantro` | MPEG-2, VP8 and H.264 decode |
| `h265e` | None in the tree | None | HEVC encode. The tree has only its IOMMU |
| `gpu` | `0xff300000` | `lima` | OpenGL ES 2.0. The hardware has no Vulkan |

The SoC tree itself enables both decoders [source][DTSI]. Both bind on an RK3228H, and so does
`lima` [measured, 2026-12-28, 7.4.0][LOG].

## Video decoders

Both decoders are stateless V4L2 devices, so a program needs request-API support to use them.
The largest frame each driver accepts is [source][RKVDEC][HANTRO]:

| Codec | Driver | Largest frame | Output formats |
|---|---|---|---|
| HEVC | `rkvdec` | 4096x2304 | `NV12`, `NV15` |
| H.264 | `rkvdec` | 4096x2560 | `NV12`, `NV15`, `NV16`, `NV20` |
| VP9 | `rkvdec` | 4096x2304 | `NV12` |
| H.264 | `hantro` | 1920x1088 | `NV12` |
| MPEG-2 | `hantro` | 1920x1088 | `NV12` |
| VP8 | `hantro` | 3840x2160 | `NV12` |

These are the drivers' limits, and no frame rate follows from them. `NV15` and `NV20` are packed
10-bit formats. The VP9 decoder outputs 8-bit video only.

H.264 has two decoders on this SoC. Mainline turns off the second one on the RK3399, because
`rkvdec` is faster there, and leaves it on here [source][HANTRO]. A program that takes the first
H.264 device it finds can get `hantro`, and is then limited to 1920x1088.

The `rkvdec` variant for this SoC turns off the block's memory quality-of-service setting
[source][RKVDEC]. A decoder shares memory bandwidth with the display, and
[a 4K60 mode takes most of it](display-reference.md#the-bandwidth-cost-of-4k).

### Encode

Mainline has no video encoder for this SoC. The `hantro` variant declares no encoder, and no
driver exists for the HEVC encoder [source][HANTRO][LINUX].

## GPU

The GPU is a Mali-450 with one geometry processor and two pixel processors. `lima` reports an
8 KiB and a 64 KiB L2 cache [measured, 2026-12-28, 7.4.0][LOG].

Mainline's operating points are [source][DTSI]:

| Frequency | Voltage |
|---|---|
| 200 MHz | 1.075 V |
| 300 MHz | 1.075 V |
| 400 MHz | 1.075 V |
| 500 MHz | 1.150 V |

## Kernel configuration

| Option | Purpose |
|---|---|
| `CONFIG_VIDEO_ROCKCHIP_VDEC` | `rkvdec` |
| `CONFIG_VIDEO_HANTRO`, `CONFIG_VIDEO_HANTRO_ROCKCHIP` | `hantro` |
| `CONFIG_DRM_LIMA` | The GPU |

## Sources

Citation keys:

- `[DTSI]`: Linux `arch/arm64/boot/dts/rockchip/rk3328.dtsi` at tag `v7.4`.
- `[RKVDEC]`: Linux `drivers/media/platform/rockchip/rkvdec/rkvdec.c` at tag `v7.4`
  (`rk3328_rkvdec_variant`, `rkvdec_coded_fmts`).
- `[HANTRO]`: Linux `drivers/media/platform/verisilicon/rockchip_vpu_hw.c` at tag `v7.4`
  (`rk3328_vpu_variant`, `rockchip_vdpu2_dec_fmts`, `rk3399_vpu_variant`).
- `[LINUX]`: Linux at tag `v7.4`, `drivers/media/platform`.
- `[LOG]`: serial console captures of the reference EAIDK-310 under Linux 7.4.0, 2026-12-28,
  kept outside this repository.
