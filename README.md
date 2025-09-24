# [TMRL 2025] Sparse-to-Sparse Training of Diffusion models

Check out our paper on [TMLR](https://openreview.net/forum?id=iRupdoPLJa) and [arXiv](https://arxiv.org/abs/2504.21380).

This repo provides sparse-to-sparse training extensions for [Latent Diffusion](https://github.com/CompVis/latent-diffusion/) and [ChiroDiff](https://github.com/dasayan05/chirodiff/).

## How to Use 

### Latent Diffusion

⚠️ Work in progress...

### ChiroDiff

1. Follow the data preprocessing and installation instructions from [ChiroDiff](https://github.com/dasayan05/chirodiff/).  

   **Note:** the original `requirements.txt` in ChiroDiff is outdated. Please use the adapted version provided in `sparse_to_sparse_diffusion/chirodiff/requirements.txt`.

2. Add the `sparse_to_sparse_diffusion/sparse_training` directory to the project.

3. Replace the following file with the version in this repo:
   - `chirodiff/main.py` → `sparse_to_sparse_diffusion/chirodiff/main.py`

4. For **training**, we provide an updated version of the config files with the addition of the sparsity parameters (see `sparse_to_sparse_diffusion/chirodiff/config_QD.py`). 
   
   You may also override these parameters through the command line as:

<pre> (myenv) $ python main.py fit \
    --sparse True \
    --density 0.50 \
    --prune magnitude \
    --growth random \
    --fix False \
    --update_frequency 500 \
    --prunerate 0.5
 </pre>

## BibTeX

⚠️ Work in progress...

## Acknowledgements

This project builds on existing repos in sparse training and diffusion models. We gratefully acknowledge the following repositories:

- [Random Pruning](https://github.com/VITA-Group/Random_Pruning) – for the sparse training implementation used in this work
- [Latent Diffusion](https://github.com/CompVis/latent-diffusion) 
- [ChiroDiff](https://github.com/dasayan05/chirodiff)

