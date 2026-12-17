# Clearer Images from 3D Reconstruction

**U-Net Refinement and a Tri-plane NeRF**

Song Li and Hongyi Li · COMS 4995 Deep Learning for Computer Vision (DPCV) Final Project

We train an ordinary NeRF on the Lego scene from the NeRF synthetic dataset, then test whether two approaches can make its renders clearer:

1. a residual U-Net that refines the NeRF's RGB renders (optionally also using the NeRF's depth and opacity as extra inputs), and
2. a tri-plane NeRF as a second NeRF architecture, whose renders are also refined by the best U-Net.

Everything is scored by PSNR (and SSIM) on 200 held-out test views.

## Contents

| File | Description |
| --- | --- |
| [`presentation.mp4`](presentation.mp4) | Recorded video presentation of the project |
| [`slides.pptx`](slides.pptx) | Presentation slides |
| [report_final_submission.pdf](report_final_submission.pdf) | Final written report |
| [DPCV_NeRF_Refinement_Final_submission.ipynb](DPCV_NeRF_Refinement_Final_submission.ipynb) | Code, experiments and results (Jupyter / Google Colab notebook) |

## Running the notebook

Open `DPCV_NeRF_Refinement_Final_submission.ipynb` in Google Colab (GPU runtime recommended) and run all cells. The Lego scene is downloaded automatically from the NeRF authors' example archive, or you can point `LEGO_DIR` at a local copy of `nerf_synthetic/lego`.
