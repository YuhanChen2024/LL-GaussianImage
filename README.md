# :fire: LL-GaussianImage: Efficient Image Representation for Zero-shot Low-Light Enhancement with 2D Gaussian Splatting
### :fire: :fire: LL-GaussianImage
- :star: - :point_right: [Arxiv](https://arxiv.org/abs/2601.15772)
- :star: - :point_right: [DATESET LOL](https://daooshee.github.io/BMVC2018website/) :point_right:[DATESET LSRW](https://github.com/JianghaiSCU/R2RNet) :point_right:[DATESET LoLI-Street](https://github.com/tanvirnwu/TriFuse_ACCV_2024) 
- :soon: - <strong>The code will be released soon</strong>
## Abstract
<img src="https://github.com/YuhanChen2024/LL-GaussianImage/blob/main/imgs/1.png" alt="my" width="1000" style="display: block; margin: 0 auto;"/>

<strong>2D Gaussian Splatting (2DGS)</strong> is an emerging explicit scene representation method with significant potential for image compression due to high fidelity and high compression ratios. However, existing low-light enhancement algorithms operate predominantly within the pixel domain. Processing 2DGS-compressed images necessitates a cumbersome decompression-enhancement-recompression pipeline, which compromises efficiency and introduces secondary degradation. To address these limitations, <strong>we propose LL-GaussianImage, the first zero-shot unsupervised framework designed for low-light enhancement directly within the 2DGS compressed representation domain. </strong> Three primary advantages are offered by this framework. First, a semantic-guided Mixture-of-Experts enhancement framework is designed. Dynamic adaptive transformations are applied to the sparse attribute space of 2DGS using rendered images as guidance to enable compression-as-enhancement without full decompression to a pixel grid. Second, a multi-objective collaborative loss function system is established to strictly constrain smoothness and fidelity during enhancement, suppressing artifacts while improving visual quality.  Third, a two-stage optimization process is utilized to achieve reconstruction-as-enhancement. The accuracy of the base representation is ensured through single-scale reconstruction and network robustness is enhanced. High-quality enhancement of low-light images is achieved while high compression ratios are maintained. The feasibility and superiority of the paradigm for direct processing within the compressed representation domain are validated through experimental results.

## Getting Started
### Default Directory Structure
```
|---dataset
|   |---1.jpg
|   |---2.jpg
|   |---....jpg
```
### Installation

1. Clone LL-GaussianImage
```bash
git clone --recursive https://github.com/YuhanChen2024/LL-GaussianImage
cd LL-GaussianImage
# git submodule update --init --recursive
```
2. Create the environment, here we show an example using conda.
```bash
conda create -n LL-GaussianImage python=3.10
conda activate LL-GaussianImage
# Please note that it is required to ensure python == 3.10, torch == 2.1.0, and cuda == 12.1
pip install torchvision==0.16.0 torchaudio==2.1.0
pip install constriction pandas pillow pytorch-msssim PyYAML tqdm ninja
pip install "opencv-contrib-python<4.12"
pip install "numpy<2"
cd gsplat2d
python setup.py build
python setup.py install
cd ..
```
### Test

- :soon: - <strong>The code will be released soon</strong>

## Results on Low-light Image Enhancement
<img src="https://github.com/YuhanChen2024/LL-GaussianImage/blob/main/imgs/2.png" alt="my" width="1000" style="display: block; margin: 0 auto;"/>
<img src="https://github.com/YuhanChen2024/LL-GaussianImage/blob/main/imgs/3.png" alt="my" width="1000" style="display: block; margin: 0 auto;"/>
<img src="https://github.com/YuhanChen2024/LL-GaussianImage/blob/main/imgs/4.png" alt="my" width="1000" style="display: block; margin: 0 auto;"/>

## Citations

If you find this project helpful, please consider citing the following papers:

```
@misc{chen2026llgaussianimageefficientimagerepresentation,
      title={LL-GaussianImage: Efficient Image Representation for Zero-shot Low-Light Enhancement with 2D Gaussian Splatting}, 
      author={Yuhan Chen and Wenxuan Yu and Guofa Li and Yijun Xu and Ying Fang and Yicui Shi and Long Cao and Wenbo Chu and Keqiang Li},
      year={2026},
      eprint={2601.15772},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2601.15772}, 
}
```


