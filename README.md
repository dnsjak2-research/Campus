# Campus

**Campus: A Drone-Captured Large-Scale Outdoor Gaussian Splat Reconstruction Dataset**

[Photorealistic Immersive Scene Media Laboratory (PRISM Lab)](https://prism.ksnu.ac.kr/english/), Kunsan National University (KSNU), South Korea

MPEG contribution: m78302, October 2026, Hangzhou

## Dataset Download

The final Campus 3DGS model was reconstructed from 900 selected RGB images. The two configurations below correspond to different sets of evaluation viewpoints for MPEG Gaussian splat coding (GSC), not different training image sets.

<table>
  <thead>
    <tr>
      <th align="center">Configuration</th>
      <th align="center">No. of Viewpoints</th>
      <th align="center">Download</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left">Full</td>
      <td align="left">900</td>
      <td align="left"><a href="https://gofile.me/7LMmg/oVyIQEICK">Full.zip</a></td>
    </tr>
    <tr>
      <td align="left">Subset</td>
      <td align="left">30</td>
      <td align="left"><a href="https://gofile.me/7LMmg/FdSYNdFJY">Subset.zip</a></td>
    </tr>
  </tbody>
</table>

<!-- Before public release: verify external access, archive contents, and approved sharing scope. -->

## Visual Overview

### Acquisition Areas and Drone Flight Paths

![Acquisition areas and drone flight paths](images/campus_acquisition.jpg)

The primary and extended acquisition areas (left) and the drone flight path schematic (right).

### SfM Reconstruction

![Estimated camera poses and sparse 3D points](images/campus_sfm.png)

Top view of the estimated camera poses and sparse 3D points for the final 900-image configuration.

### Rendered View

[![Rendered Campus scene — open interactive viewer](images/campus_render.jpg)](https://dnsjak2-research.github.io/Campus/#navigation)

A rendered view of the final Campus 3DGS model along the pose trace.

### Navigation

Explore the Campus scene interactively using SuperSplat. Click the rendered image above or the link below to open the viewer.

[Explore Campus in SuperSplat](https://dnsjak2-research.github.io/Campus/#navigation)

## Overview

Campus is a drone-captured outdoor dataset centered on the Digital Information Building and its surrounding environment at Kunsan National University. It supports the study of large-scale 3D Gaussian splatting (3DGS) reconstruction and MPEG GSC evaluation.

The dataset was constructed from 18 RGB videos using MASt3R-SLAM and adaptive keyframe selection (AKS), followed by PSNR-based image pruning. The final 900-image configuration was reconstructed using GLOMAP and gsplat.

## Capture Specifications

| Attribute | Specification |
| --- | --- |
| Location | Digital Information Building, KSNU |
| Drone model | DJI Mavic 4 Pro |
| Acquisition resolution | 3840 × 2160 |
| Orbital flight altitudes | 50 m and 70 m |
| Primary acquisition area | 8,667 m² |
| Extended acquisition area | 151,767 m² |
| Source RGB videos | 18 |
| Extracted frames | 58,439 |

The extended acquisition area includes the surrounding environment beyond the primary target.

## Dataset Specifications

| Attribute | Specification |
| --- | --- |
| Selected input images | 900 |
| Resolution | 3829 × 2150 (after COLMAP undistortion) |
| 3D Gaussians | 4,318,404 |
| Uncompressed model size | 1,019,144,822 bytes |
| Pose trace | 619 camera poses at 30 fps |
| GSC evaluation approaches | GSC-VSEI, G-PCC, V-PCC |
| Evaluation configurations | Full (900 views), Subset (30 views) |

## Scene Characteristics

The scene includes building façades, reflective glass windows, rooftop solar panels, trees, vegetation, and surrounding outdoor structures. These features provide a range of geometric and view-dependent appearance characteristics for studying outdoor 3DGS reconstruction and coding.

## License

The dataset is subject to the usage terms specified in Section 7 of MPEG contribution m78302.

The video sequences, derived images, and related intellectual property rights remain with the respective dataset owners. The materials may only be used for academic research and for developing, testing, and promoting technology standards. Kunsan National University has confirmed that educational and research use is permitted.

Acknowledgement and citation of the MPEG contribution below are required in documents reporting use of the materials. The owners make no warranties regarding the materials or their fitness for any purpose.

Dataset owner: Kunsan National University (KSNU), PRISM Lab.

## Citation

If you use the Campus dataset, please acknowledge and cite the following MPEG contribution.

```bibtex
@techreport{choi2026campus,
  author      = {Choi, GyeongHo and Choi, Seung-Sik and Han, Geon Hee and Lee, Seung-Mi and Jeong, Jong-Beom},
  title       = {{[GSC][JEE6.1]} Proposal of Campus Sequence for Large-Scale Scene},
  institution = {ISO/IEC JTC 1/SC 29/WG 7},
  number      = {m78302},
  address     = {Hangzhou},
  month       = oct,
  year        = {2026}
}
```

## Contact

- GyeongHo Choi — cgh3578@kunsan.ac.kr
- Jong-Beom Jeong — jongbeomjeong@kunsan.ac.kr

## Related Links

- [PRISM Lab — Kunsan National University](https://prism.ksnu.ac.kr/english/)
