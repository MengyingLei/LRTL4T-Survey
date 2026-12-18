# LRTL4T-Survey

Papers and resources on Low-Rank Tensor Learning (LRTL) for Transportation (traffic state and mobility) data. 

## About

This repository accompanies *Low-rank tensor learning for spatiotemporal traffic and mobility data: A survey*, published in *Artificial Intelligence for Transportation*, volumes 3–4 (2025), article 100035.
[Journal article](https://doi.org/10.1016/j.ait.2025.100035) · [Survey PDF](https://mengyinglei.github.io/papers/LRTL4T_Survey.pdf) · [BibTeX](#cite-us)

<p align="center">
  <img src="./image/framework.png" width="100%">
  <br>
  <em>Overview of transportation contexts and low-rank tensor learning methods.</em>
</p>

The goals of this repository are to:
- Organize existing LRTL methods for spatiotemporal traffic data in a consistent taxonomy;
- Provide links to papers, preprints, code, and datasets.

<!-- If you work on related topics, feel free to suggest additional references or corrections. -->

## :bookmark_tabs: Table of Contents
- [Deterministic LRTL](#deterministic-lrtl)
    - [Tensor Decomposition](#tensor-decomposition)
    - [Rank-Surrogate Regularization](#rank-surrogate-regularization)
- [Bayesian Probabilistic LRTL](#bayesian-probabilistic-lrtl)
    - [Bayesian Probabilistic Factorization](#bayesian-probabilistic-factorization)
- [LRTL for Transportation Tasks](#lrtl-for-transportation-tasks)
    - [Imputation](#imputation)
    - [Extrapolation](#extrapolation)
    - [Prediction](#prediction)
    - [Other Tasks](#other-tasks)
- [Spatiotemporal Constraints](#spatial-constraints)
    - [Spatial Constraints](#spatial-constraints)
    - [Temporal Constraints](#temporal-constraints)
- [Datasets](#datasets)

| Browse by | What you can find |
| --- | --- |
| [Deterministic LRTL](#deterministic-lrtl) | [Tensor decompositions](#tensor-decomposition) and [Rank-surrogate regularization](#rank-surrogate-regularization). |
| [Probabilistic LRTL](#probabilistic-lrtl) | [Bayesian factorization](#bayesian-probabilistic-factorization). |
| [Transportation tasks](#lrtl-for-transportation-tasks) | [Imputation](#imputation), [Extrapolation](#extrapolation), [Prediction](#prediction), and [pattern discovery, anomaly detection, and regression](#other-tasks). |
| [Spatiotemporal constraints](#spatiotemporal-constraints) | [Spatial constraints](#spatial-constraints) and [Temporal constraints](#temporal-constraints). |
| [Datasets](#datasets) | Example tensor dimensions, benchmark files, and data providers. |

A study can appear under its method, task, and constraints. Journal entries use the year of the published volume when available. To suggest a paper, dataset, or correction, [open an issue](https://github.com/MengyingLei/LRTL4T-Survey/issues).

### Notation used in the tables

| Notation | Meaning |
| --- | --- |
| CP, TT, TR, TD | CANDECOMP/PARAFAC, tensor train, tensor ring, triple decomposition |
| NN, TNN, Schatten-p | Nuclear norm, truncated nuclear norm, Schatten-p penalty |
| TF, MF, SVD, DPD | Tensor factorization, matrix factorization, singular value decomposition, dimension-preserved decomposition |
| CP-B, TR-B | Bayesian CP, Bayesian tensor ring |
| GP, AR, MAP | Gaussian process, autoregression, maximum a posteriori estimation |
| 𝓡, 𝓟 | A deterministic regularizer and a Bayesian prior, respectively |
| Lap, var, cov | Graph Laplacian, variation or smoothness, covariance/kernel structure |

## Deterministic LRTL
<p align="center">
<img src="./image/TechniquesLRTL.png" style="width: 80%">
</p>

### Tensor Decomposition
#### CP
| Paper | Venue | Year | Code |
| -------- | :--------: | -------- | :--------: |
| [Accurate Recovery of Internet Traffic Data Under Variable Rate Measurements](https://doi.org/10.1109/TNET.2018.2819504) | IEEE/ACM Transactions on Networking | 2018 | |
| [A Fused CP Factorization Method for Incomplete Tensors](https://doi.org/10.1109/TNNLS.2018.2851612) | IEEE TNNLS | 2019 | |
| [Revealing heterogeneous spatiotemporal traffic flow patterns of urban road network via tensor decomposition-based clustering approach](https://doi.org/10.1016/j.physa.2019.03.053) | Physica A: Statistical Mechanics and its Applications | 2019 | |
| [Urban road traffic condition forecasting based on sparse ride-hailing service data](https://doi.org/10.1049/iet-its.2019.0338) | IET Intelligent Transport Systems | 2020 | |
| [Learning Spatiotemporal Latent Factors of Traffic via Regularized Tensor Factorization: Imputing Missing Values and Forecasting](https://doi.org/10.1109/TKDE.2019.2954868) | IEEE TKDE | 2021 | |
| [Embedding Traffic Network Characteristics Using Tensor for Improved Traffic Prediction](https://doi.org/10.1109/TITS.2020.2984175) | IEEE TITS | 2021 | |
| [Spatial—Temporal Traffic Flow Data Restoration and Prediction Method Based on the Tensor Decomposition](https://doi.org/10.3390/app11199220) | Applied Sciences | 2021 | |
| [Spatiotemporal Tensor Completion for Improved Urban Traffic Imputation](https://doi.org/10.1109/TITS.2021.3062999) | IEEE TITS | 2022 | |
| [Traffic forecasting with missing data via low rank dynamic mode decomposition of tensor](https://doi.org/10.1049/itr2.12200) | IET Intelligent Transport Systems | 2022 | |
| [A Customized Data Fusion Tensor Approach for Interval-Wise Missing Network Volume Imputation](https://doi.org/10.1109/TITS.2023.3289193) | IEEE TITS | 2023 | |
| [Generalized Least Squares Kernelized Tensor Factorization](https://doi.org/10.1016/j.patcog.2026.114342) | Pattern Recognition | 2026 | [GitHub](https://github.com/MengyingLei/GLSKF) |
| [Differentiable Gaussian tensor factorization for large-scale spatiotemporal traffic data imputation](https://doi.org/10.1016/j.physa.2026.131813) | Physica A: Statistical Mechanics and its Applications | 2026 | |

#### Tucker
| Paper | Venue | Year | Code |
| -------- | :--------: | -------- | :--------: |
| [A tensor-based method for missing traffic data completion](https://doi.org/10.1016/j.trc.2012.12.007) | Transportation Research Part C | 2013 | |
| [Spatial-temporal traffic speed patterns discovery and incomplete data recovery via SVD-combined tensor decomposition](https://doi.org/10.1016/j.trc.2017.10.023) | Transportation Research Part C | 2018 | |
| [Tensor Decomposition for Spatial—Temporal Traffic Flow Prediction with Sparse Data](https://doi.org/10.3390/s20216046) | Sensors | 2020 | |
| [Urban Traffic Data Imputation With Detrending and Tensor Decomposition](https://doi.org/10.1109/ACCESS.2020.2964299) | IEEE Access | 2020 | |
| [A Fast Spatial-temporal Information Compression algorithm for online real-time forecasting of traffic flow with complex nonlinear patterns](https://doi.org/10.1016/j.chaos.2024.114852) | Chaos, Solitons & Fractals | 2024 | |
| [Spatial–temporal regularized tensor decomposition method for traffic speed data imputation](https://doi.org/10.1007/s41060-023-00412-w) | International Journal of Data Science and Analytics | 2024 | |
| [TuckerAPP: A novel spatiotemporal Tucker decomposition approach for traffic imputation](https://doi.org/10.1016/j.sigpro.2025.110383) | Signal Processing | 2026 | [GitHub](https://github.com/GongWenwuu/STRTD) |

#### Others
| Paper | Venue | Year | Code |
| -------- | :--------: | -------- | :--------: |
| [Short-Term Traffic Prediction Based on Dynamic Tensor Completion](https://doi.org/10.1109/TITS.2015.2513411) | IEEE TITS | 2016 | |
| [Graph Spectral Regularized Tensor Completion for Traffic Data Imputation](https://doi.org/10.1109/TITS.2021.3098637) | IEEE TITS | 2022 | |
| [Spatiotemporal traffic data imputation by synergizing low tensor ring rank and nonlocal subspace regularization](https://doi.org/10.1049/itr2.12383) | IET Intelligent Transport Systems | 2023 | |
| [A tensor train approach for internet traffic data completion](https://doi.org/10.1007/s10479-021-04147-4) |  Annals of Operations Research | 2024 |
| [Network traffic recovery from link-load measurements using tensor triple decomposition strategy for third-order traffic tensors](https://doi.org/10.1016/j.cam.2024.115901) | Journal of Computational and Applied Mathematics | 2024 | |
| [NT-DPTC: A non-negative temporal dimension preserved tensor completion model for missing traffic data imputation](https://doi.org/10.1016/j.ins.2023.119797) | Information Sciences | 2024 | |
| [A 3D Convolution-Incorporated Dimension Preserved Decomposition Model for Traffic Data Prediction](https://doi.org/10.1109/TITS.2024.3486963) | IEEE TITS | 2025 | |
| [Robust Tensor Ring Decomposition for Urban Traffic Data Imputation](https://doi.org/10.1109/TITS.2025.3555449) | IEEE TITS | 2025 | |
| [Spatiotemporal Factorized Graph Neural Networks for Joint Large-Scale Traffic Prediction and Online Pattern Recognition](https://doi.org/10.1109/TITS.2025.3585197) | IEEE TITS | 2025 | |
| [Kernel Regression via Tensor Trains with Hadamard Overparametrization and Imputation of Dynamic Graph Edge Flows](https://doi.org/10.1109/ICASSP55912.2026.11464933) | IEEE ICASSP | 2026 | |
| [Traffic Data Imputation via Bilateral Tensor Ring Decomposition and Temporal Smoothing](https://doi.org/10.1109/ACCESS.2026.3714494) | IEEE Access | 2026 | [GitHub](https://github.com/demonrth/BTR-TS) |

### Rank-Surrogate Regularization
#### Nuclear Norm (NN)
| Paper | Venue | Year | Code |
| -------- | :--------: | -------- | :--------: |
| [Tensor based missing traffic data completion with spatial–temporal correlation](https://doi.org/10.1016/j.physa.2015.09.105) | Physica A: Statistical Mechanics and its Applications | 2016 | |
| [Scalable low-rank tensor learning for spatiotemporal traffic data imputation](https://doi.org/10.1016/j.trc.2021.103226) | Transportation Research Part C | 2021 | [GitHub](https://github.com/xinychen/transdim) |
| [GLOSS: Tensor-based anomaly detection in spatiotemporal urban traffic data](https://doi.org/10.1016/j.sigpro.2021.108370) | Signal Processing | 2022 | |
| [A Novel Spatiotemporal Data Low-Rank Imputation Approach for Traffic Sensor Network](https://doi.org/10.1109/JIOT.2022.3172447) | IEEE Internet of Things Journal | 2022 | |
| [A Learnable Group-Tube Transform Induced Tensor Nuclear Norm and Its Application for Tensor Completion](https://doi.org/10.1137/22M1531907) | SIAM Journal on Imaging Sciences | 2023 | |
| [Internet traffic tensor completion with tensor nuclear norm](https://doi.org/10.1007/s10589-023-00545-5) |  Computational Optimization and Applications | 2024 | |
| [Low-Rank Tensor and Hybrid Smoothness Regularization-Based Approach for Traffic Data Imputation With Multimodal Missing](https://doi.org/10.1109/TITS.2024.3440011) | IEEE TITS | 2024 | |
| [Laplacian Convolutional Representation for Traffic Time Series Imputation](https://doi.org/10.1109/TKDE.2024.3419698) | IEEE TKDE | 2024 | [GitHub](https://github.com/xinychen/LCR) |
| [MNT-TNN: spatiotemporal traffic data imputation via compact multimode nonlinear transform-based tensor nuclear norm](https://doi.org/10.1016/j.trc.2025.105348) | Transportation Research Part C | 2025 | [GitHub](https://github.com/Luoauoa/MNT-TNN) |
| [A Flexible Approach Based on Hybrid Global Low-Rankness and Smoothness Regularization With Nonlocal Structure for Traffic Data Imputation](https://doi.org/10.1109/TITS.2025.3541448) | IEEE TITS | 2025 | |
| [Dual-domain low-rank tensor completion for traffic data recovery](https://doi.org/10.1016/j.apm.2025.116404) | Applied Mathematical Modelling | 2026 | |
| [STELLAR: Spatio-Temporal Tensor Completion via Low-Rankness and Smoothness of Difference Features for Traffic Data Imputation](https://doi.org/10.1109/TITS.2026.3706346) | IEEE TITS | 2026 | [GitHub](https://github.com/IAmEzreal/STELLAR) |

#### Truncated Nuclear Norm (TNN)
| Paper | Venue | Year | Code |
| -------- | :--------: | -------- | :--------: |
| [A nonconvex low-rank tensor completion model for spatiotemporal traffic data imputation](https://doi.org/10.1016/j.trc.2020.102673) | Transportation Research Part C | 2020 | [GitHub](https://github.com/xinychen/transdim) |
| [Low-Rank Autoregressive Tensor Completion for Spatiotemporal Traffic Data Imputation](https://doi.org/10.1109/TITS.2021.3113608) | IEEE TITS | 2022 | [GitHub](https://github.com/xinychen/transdim) |
| [Spatio-Temporal Constraint-Based Low Rank Matrix Completion Approaches for Road Traffic Networks](https://doi.org/10.1109/TITS.2021.3124613) | IEEE TITS | 2022 | |
| [Low-Rank Tensor Completion With 3-D Spatiotemporal Transform for Traffic Data Imputation](https://doi.org/10.1109/TITS.2024.3422214) | IEEE TITS | 2024 | |
| [Nonnegative low-rank tensor completion method for spatiotemporal traffic data](https://doi.org/10.1007/s11042-023-15511-w) | Multimedia Tools and Applications | 2024 | |
| [Convolutional Low-Rank Tensor Representation for Structural Missing Traffic Data Imputation](https://doi.org/10.1109/TITS.2024.3430039) | IEEE TITS | 2024 | |
| [Mode-wise low-rank autoregressive tensor completion for traffic data imputation](https://doi.org/10.1016/j.apm.2026.117098) | Applied Mathematical Modelling | 2026 | [GitHub](https://github.com/zhgithub1234/MLATC) |

#### Schatten-p
| Paper | Venue | Year | Code |
| -------- | :--------: | -------- | :--------: |
| [Urban network-wide traffic speed estimation with massive ride-sourcing GPS traces](https://doi.org/10.1016/j.trc.2020.01.023) | Transportation Research Part C | 2020 | |
| [Truncated tensor Schatten p-norm based approach for spatiotemporal traffic data imputation with complicated missing patterns](https://doi.org/10.1016/j.trc.2022.103737) | Transportation Research Part C | 2022 | [GitHub](https://github.com/tongnie/tensorlib) |
| [Spatio-Temporal Traffic Data Tensor Restoration Method Based on Direction Weighting and P-Shrinkage Norm](https://doi.org/10.1155/2022/3304677) | Mathematical Problems in Engineering | 2022 | |
| [Classification of the Traffic Status Subcategory with ETC Gantry Data: An Improved Support Tensor Machine Approach](https://doi.org/10.1155/2023/2765937) | Journal of Advanced Transportation | 2023 | |
| [Correlating sparse sensing for large-scale traffic speed estimation: A Laplacian-enhanced low-rank tensor kriging approach](https://doi.org/10.1016/j.trc.2023.104190) | Transportation Research Part C | 2023 | [GitHub](https://github.com/tongnie/tensor4kriging) |
| [A Flexible and Robust Tensor Completion Approach for Traffic Data Recovery With Low-Rankness](https://doi.org/10.1109/TITS.2023.3319033) | IEEE TITS | 2024 | [GitHub](https://github.com/LiyangHu97/RSCPN) |

#### Others
| Paper | Venue | Year | Code |
| -------- | :--------: | -------- | :--------: |
| [Accurate Recovery of Internet Traffic Data: A Sequential Tensor Completion Approach](https://doi.org/10.1109/TNET.2018.2797094) | IEEE/ACM Transactions on Networking | 2018 | |
| [HRST-LR: A Hessian Regularization Spatio-Temporal Low Rank Algorithm for Traffic Data Imputation](https://doi.org/10.1109/TITS.2023.3279321) | IEEE TITS | 2023 | |
| [Spatiotemporal traffic data completion with truncated minimax-concave penalty](https://doi.org/10.1016/j.trc.2024.104657) | Transportation Research Part C | 2024 | |
| [Composite Nonconvex Low-Rank Tensor Completion With Joint Structural Regression for Traffic Sensor Networks Data Recovery](https://doi.org/10.1109/TCSS.2024.3406629) | IEEE Transactions on Computational Social Systems | 2024 | |
| [Tensor Train Factorization with Spatio-temporal Smoothness for Streaming Low-rank Tensor Completion](https://doi.org/10.1007/s11464-021-0443-6) | Frontiers of Mathematics | 2024 | |
| [Low-Rank and Deep Plug-and-Play Priors for Missing Traffic Data Imputation](https://doi.org/10.1109/TITS.2024.3493864) | IEEE TITS | 2025 | |
| [Vehicle State Recovery: A Tailored Laplace Function-Based Tensor Completion Approach](https://doi.org/10.1109/TIV.2024.3471810) | IEEE Transactions on Intelligent Vehicles | 2025 | |
| [Missing Traffic Data Imputation based on Tensor Completion and Graph Network Fusion](https://doi.org/10.1177/03611981251330889) | Transportation Research Record | 2025 | |
| [Robust Tensor Completion via Gradient Tensor Nuclear L1-L2 Norm for Traffic Data Recovery](https://arxiv.org/abs/2506.22732) | IEEE TITS | 2026 | [GitHub](https://github.com/HaoShu2000/RTC-GTNLN) |

## Bayesian Probabilistic LRTL
### Bayesian Probabilistic Factorization
<p align="center">
<img src="./image/BayesianFactorization.png" style="width: 100%">
</p>

#### CP-B
| Paper | Venue | Year | Code |
| -------- | :--------: | -------- | :--------: |
| [Missing traffic data imputation and pattern discovery with a Bayesian augmented tensor factorization model](https://doi.org/10.1016/j.trc.2019.03.003) | Transportation Research Part C | 2019 | [GitHub](https://github.com/xinychen/transdim) |
| [A Bayesian tensor decomposition approach for spatiotemporal traffic data imputation](https://doi.org/10.1016/j.trc.2018.11.003) | Transportation Research Part C | 2019 | [GitHub](https://github.com/xinychen/transdim) |
| [Simultaneous Incomplete Traffic Data Imputation and Similarity Pattern Discovery with Bayesian Nonparametric Tensor Decomposition](https://doi.org/10.1155/2020/8810753) | Journal of advanced transportation | 2020 | |
| [Nonrecurrent traffic congestion detection with a coupled scalable Bayesian robust tensor factorization model](https://doi.org/10.1016/j.neucom.2020.10.091) | Neurocomputing | 2021 | |
| [Bayesian Temporal Factorization for Multidimensional Time Series Prediction](https://doi.org/10.1109/TPAMI.2021.3066551) | IEEE TPAMI | 2021 | [GitHub](https://github.com/xinychen/transdim) |
| [Short term prediction of wireless traffic based on tensor decomposition and recurrent neural network](https://doi.org/10.1007/s42452-021-04761-8) | SN Applied Sciences | 2021 | |
| [Deep spatial-temporal bi-directional residual optimisation based on tensor decomposition for traffic data imputation on urban road network](https://doi.org/10.1007/s10489-021-03060-4) | Applied Intelligence | 2022 | |
| [A Bayesian robust CP decomposition approach for missing traffic data imputation](https://doi.org/10.1007/s11042-022-13069-7) |  Multimedia Tools and Applications | 2022 | |
| [Bayesian Kernelized Matrix Factorization for Spatiotemporal Traffic Data Imputation and Kriging](https://doi.org/10.1109/TITS.2022.3161792) | IEEE TITS | 2022 | [GitHub](https://github.com/MengyingLei/stBKLM) |
| [Bayesian Complementary Kernelized Learning for Multidimensional Spatiotemporal Data](https://arxiv.org/abs/2208.09978) | arXiv | 2022 | [GitHub](https://github.com/MengyingLei/stBKLM) |
| [Multi-residual tensor completion for spatiotemporal data imputation](https://doi.org/10.1016/j.iot.2024.101114) | Internet of Things | 2024 | |
| [Scalable Spatiotemporally Varying Coefficient Modeling with Bayesian Kernelized Tensor Regression](https://doi.org/10.1214/24-BA1428) | Bayesian Analysis | 2025 | [GitHub](https://github.com/MengyingLei/stBKLM) · [R (CRAN)](https://cran.r-project.org/package=BKTR) · [Python (PyPI)](https://pypi.org/project/pyBKTR/) |
| [Bayesian Robust Tensor Decomposition Based on MCMC Algorithm for Traffic Data Completion](https://doi.org/10.1049/sil2/4762771) | IET Signal Processing | 2025 | |
| [Collaborative Bayesian Tensor Factorization-Based Reliable Traffic Speed Data Prediction in T-CPS](https://doi.org/10.1109/TITS.2025.3564318) | IEEE TITS | 2025 | |

#### Others
| Paper | Venue | Year | Code |
| -------- | :--------: | -------- | :--------: |
| [A BPCA based missing value imputing method for traffic flow volume data](https://doi.org/10.1109/IVS.2008.4621153) | IEEE Symposium on Intelligent Vehicle | 2008 | |
| [Traffic Estimation and Prediction via Online Variational Bayesian Subspace Filtering](https://doi.org/10.1109/TITS.2020.3048959) | IEEE TITS | 2022 | |
| [A Low-Rank Bayesian Temporal Matrix Factorization for the Transfer Time Prediction Between Metro and Bus Systems](https://doi.org/10.1109/TITS.2023.3349211) | IEEE TITS | 2024 | |
| [Sparse Bayesian Tensor Completion for Data Recovery in Intelligent IoT Systems](https://doi.org/10.1109/JIOT.2024.3378202) | IEEE Internet of Things Journal | 2024 | |
| [A Bayesian tensor ring decomposition model with automatic rank determination for spatiotemporal traffic data imputation](https://doi.org/10.1016/j.apm.2024.115654) | Applied Mathematical Modelling | 2025 | |

## LRTL for Transportation Tasks
<p align="center">
<img src="./image/Tasks.png" style="width: 100%">
</p>

### Imputation
<p align="center">
<img src="./image/imputation.png" style="width: 100%">
</p>

| Paper | Venue | Year | Technique | Code |
| -------- | :--------: | -------- | :--------: | :--------: |
| [A tensor-based method for missing traffic data completion](https://doi.org/10.1016/j.trc.2012.12.007) | Transportation Research Part C | 2013 | Tucker | | 
| [Tensor based missing traffic data completion with spatial–temporal correlation](https://doi.org/10.1016/j.physa.2015.09.105) | Physica A: Statistical Mechanics and its Applications | 2016 | NN | |
| [A Fused CP Factorization Method for Incomplete Tensors](https://doi.org/10.1109/TNNLS.2018.2851612) | IEEE TNNLS | 2018 | CP | |
| [Spatial-temporal traffic speed patterns discovery and incomplete data recovery via SVD-combined tensor decomposition](https://doi.org/10.1016/j.trc.2017.10.023) | Transportation Research Part C | 2018 | Tucker | |
| [Accurate Recovery of Internet Traffic Data Under Variable Rate Measurements](https://doi.org/10.1109/TNET.2018.2819504) | IEEE/ACM Transactions on Networking | 2018 | CP | |
| [Learning Spatiotemporal Latent Factors of Traffic via Regularized Tensor Factorization: Imputing Missing Values and Forecasting](https://doi.org/10.1109/TKDE.2019.2954868) | IEEE TKDE | 2019 | CP | |
| [Missing traffic data imputation and pattern discovery with a Bayesian augmented tensor factorization model](https://doi.org/10.1016/j.trc.2019.03.003) | Transportation Research Part C | 2019 | CP-B | [GitHub](https://github.com/xinychen/transdim) |
| [A Bayesian tensor decomposition approach for spatiotemporal traffic data imputation](https://doi.org/10.1016/j.trc.2018.11.003) | Transportation Research Part C | 2019 | CP-B | [GitHub](https://github.com/xinychen/transdim) |
| [Urban road traffic condition forecasting based on sparse ride-hailing service data](https://doi.org/10.1049/iet-its.2019.0338) | IET Intelligent Transport Systems | 2020 | CP | |
| [Tensor Decomposition for Spatial—Temporal Traffic Flow Prediction with Sparse Data](https://doi.org/10.3390/s20216046) | Sensors | 2020 | Tucker | |
| [Urban Traffic Data Imputation With Detrending and Tensor Decomposition](https://doi.org/10.1109/ACCESS.2020.2964299) | IEEE Access | 2020 | Tucker | |
| [A nonconvex low-rank tensor completion model for spatiotemporal traffic data imputation](https://doi.org/10.1016/j.trc.2020.102673) | Transportation Research Part C | 2020 | TNN | [GitHub](https://github.com/xinychen/transdim) |
| [Simultaneous Incomplete Traffic Data Imputation and Similarity Pattern Discovery with Bayesian Nonparametric Tensor Decomposition](https://doi.org/10.1155/2020/8810753) | Journal of advanced transportation | 2020 | CP-B | |
| [Spatial—Temporal Traffic Flow Data Restoration and Prediction Method Based on the Tensor Decomposition](https://doi.org/10.3390/app11199220) | Applied Sciences | 2021 | CP | |
| [Spatiotemporal Tensor Completion for Improved Urban Traffic Imputation](https://doi.org/10.1109/TITS.2021.3062999) | IEEE TITS | 2021 | CP | |
| [Graph Spectral Regularized Tensor Completion for Traffic Data Imputation](https://doi.org/10.1109/TITS.2021.3098637) | IEEE TITS | 2021 | SVD | |
| [Spatio-Temporal Constraint-Based Low Rank Matrix Completion Approaches for Road Traffic Networks](https://doi.org/10.1109/TITS.2021.3124613) | IEEE TITS | 2021 | TNN | |
| [Scalable low-rank tensor learning for spatiotemporal traffic data imputation](https://doi.org/10.1016/j.trc.2021.103226) | Transportation Research Part C | 2021 | NN | [GitHub](https://github.com/xinychen/transdim) |
| [Bayesian Temporal Factorization for Multidimensional Time Series Prediction](https://doi.org/10.1109/TPAMI.2021.3066551) | IEEE TPAMI | 2021 | CP-B | [GitHub](https://github.com/xinychen/transdim) |
| [Low-Rank Autoregressive Tensor Completion for Spatiotemporal Traffic Data Imputation](https://doi.org/10.1109/TITS.2021.3113608) | IEEE TITS | 2021 | TNN | [GitHub](https://github.com/xinychen/transdim) |
| [Truncated tensor Schatten p-norm based approach for spatiotemporal traffic data imputation with complicated missing patterns](https://doi.org/10.1016/j.trc.2022.103737) | Transportation Research Part C | 2022 | Schatten-p | [GitHub](https://github.com/tongnie/tensorlib) |
| [Deep spatial-temporal bi-directional residual optimisation based on tensor decomposition for traffic data imputation on urban road network](https://doi.org/10.1007/s10489-021-03060-4) | Applied Intelligence | 2022 | CP-B | |
| [A Bayesian robust CP decomposition approach for missing traffic data imputation](https://doi.org/10.1007/s11042-022-13069-7) |  Multimedia Tools and Applications | 2022 | CP-B | |
| [Bayesian Kernelized Matrix Factorization for Spatiotemporal Traffic Data Imputation and Kriging](https://doi.org/10.1109/TITS.2022.3161792) | IEEE TITS | 2022 | CP-B | [GitHub](https://github.com/MengyingLei/stBKLM) |
| [Bayesian Complementary Kernelized Learning for Multidimensional Spatiotemporal Data](https://arxiv.org/abs/2208.09978) | arXiv | 2022 | CP-B | [GitHub](https://github.com/MengyingLei/stBKLM) |
| [A Data Fusion CANDECOMP-PARAFAC Method for Interval-wise Missing Network Volume Imputation](https://doi.org/10.1109/TITS.2023.3289193) | IEEE TITS | 2023 | CP | |
| [Toward urban traffic scenarios and more: a spatio-temporal analysis empowered low-rank tensor completion method for data imputation](https://doi.org/10.1080/13658816.2023.2234434) | International Journal of Geographical Information Science | 2023 | TNN | [Code](https://figshare.com/articles/online_resource/ST-LRTC_Code_Data_zip/20289078) |
| [Correlating sparse sensing for large-scale traffic speed estimation: A Laplacian-enhanced low-rank tensor kriging approach](https://doi.org/10.1016/j.trc.2023.104190) | Transportation Research Part C | 2023 | Schatten-p | [GitHub](https://github.com/tongnie/tensor4kriging) |
| [A Learnable Group-Tube Transform Induced Tensor Nuclear Norm and Its Application for Tensor Completion](https://doi.org/10.1137/22M1531907) | SIAM Journal on Imaging Sciences | 2023 | NN | |
| [Generalized Least Squares Kernelized Tensor Factorization](https://arxiv.org/abs/2412.07041) | arXiv | 2024 | CP | [GitHub](https://github.com/MengyingLei/GLSKF) |
| [Spatial–temporal regularized tensor decomposition method for traffic speed data imputation](https://doi.org/10.1007/s41060-023-00412-w) | International Journal of Data Science and Analytics | 2024 | Tucker | |
| [A tensor train approach for internet traffic data completion](https://doi.org/10.1007/s10479-021-04147-4) |  Annals of Operations Research | 2024 | TT | |
| [Network traffic recovery from link-load measurements using tensor triple decomposition strategy for third-order traffic tensors](https://doi.org/10.1016/j.cam.2024.115901) | Journal of Computational and Applied Mathematics | 2024 | TD | |
| [Multi-residual tensor completion for spatiotemporal data imputation](https://doi.org/10.1016/j.iot.2024.101114) | Internet of Things | 2024 | CP-B | |
| [Robust Tensor Ring Decomposition for Urban Traffic Data Imputation](https://doi.org/10.1109/TITS.2025.3555449) | IEEE TITS | 2025 | TR | |
| [Bayesian Robust Tensor Decomposition Based on MCMC Algorithm for Traffic Data Completion](https://doi.org/10.1049/sil2/4762771) | IET Signal Processing | 2025 | CP-B | |
| [A Bayesian tensor ring decomposition model with automatic rank determination for spatiotemporal traffic data imputation](https://doi.org/10.1016/j.apm.2024.115654) | Applied Mathematical Modelling | 2025 | TR-B | |

### Extrapolation
<p align="center">
<img src="./image/extrapolation.png" style="width: 100%">
</p>

| Paper | Venue | Year | Technique | Code |
| -------- | :--------: | -------- | :--------: | :--------: |
| [Low-Rank Autoregressive Tensor Completion for Spatiotemporal Traffic Data Imputation](https://doi.org/10.1109/TITS.2021.3113608) | IEEE TITS | 2021 | TNN | [GitHub](https://github.com/xinychen/transdim) |
| [Bayesian Kernelized Matrix Factorization for Spatiotemporal Traffic Data Imputation and Kriging](https://doi.org/10.1109/TITS.2022.3161792) | IEEE TITS | 2022 | CP-B | [GitHub](https://github.com/MengyingLei/stBKLM) |
| [Correlating sparse sensing for large-scale traffic speed estimation: A Laplacian-enhanced low-rank tensor kriging approach](https://doi.org/10.1016/j.trc.2023.104190) | Transportation Research Part C | 2023 | Schatten-p | [GitHub](https://github.com/tongnie/tensor4kriging) |

### Prediction
<p align="center">
<img src="./image/prediction.png" style="width: 100%">
</p>

| Paper | Venue | Year | Technique | Code |
| -------- | :--------: | -------- | :--------: | :--------: |
| [Short-Term Traffic Prediction Based on Dynamic Tensor Completion](https://doi.org/10.1109/TITS.2015.2513411) | IEEE TITS | 2016 | TF | |
| [Learning Spatiotemporal Latent Factors of Traffic via Regularized Tensor Factorization: Imputing Missing Values and Forecasting](https://doi.org/10.1109/TKDE.2019.2954868) | IEEE TKDE | 2019 | CP | |
| [Embedding Traffic Network Characteristics Using Tensor for Improved Traffic Prediction](https://doi.org/10.1109/TITS.2020.2984175) | IEEE TITS | 2020 | CP | |
| [Tensor Decomposition for Spatial—Temporal Traffic Flow Prediction with Sparse Data](https://doi.org/10.3390/s20216046) | Sensors | 2020 | Tucker | |
| [Spatial—Temporal Traffic Flow Data Restoration and Prediction Method Based on the Tensor Decomposition](https://doi.org/10.3390/app11199220) | Applied Sciences | 2021 | CP | |
| [Bayesian Temporal Factorization for Multidimensional Time Series Prediction](https://doi.org/10.1109/TPAMI.2021.3066551) | IEEE TPAMI | 2021 | CP-B | [GitHub](https://github.com/xinychen/transdim) |
| [Short term prediction of wireless traffic based on tensor decomposition and recurrent neural network](https://doi.org/10.1007/s42452-021-04761-8) | SN Applied Sciences | 2021 | CP-B | |
| [Traffic forecasting with missing data via low rank dynamic mode decomposition of tensor](https://doi.org/10.1049/itr2.12200) | IET Intelligent Transport Systems | 2022 | CP | |
| [A Fast Spatial-temporal Information Compression algorithm for online real-time forecasting of traffic flow with complex nonlinear patterns](https://doi.org/10.1016/j.chaos.2024.114852) | Chaos, Solitons & Fractals | 2024 | Tucker | |
| [A 3D Convolution-Incorporated Dimension Preserved Decomposition Model for Traffic Data Prediction](https://doi.org/10.1109/TITS.2024.3486963) | IEEE TITS | 2024 | DPD | |

### Other Tasks
| Paper | Venue | Year | Technique | Code |
| -------- | :--------: | -------- | :--------: | :--------: |
| [Revealing heterogeneous spatiotemporal traffic flow patterns of urban road network via tensor decomposition-based clustering approach](https://doi.org/10.1016/j.physa.2019.03.053) | Physica A: Statistical Mechanics and its Applications | 2019 | CP | |
| [Simultaneous Incomplete Traffic Data Imputation and Similarity Pattern Discovery with Bayesian Nonparametric Tensor Decomposition](https://doi.org/10.1155/2020/8810753) | Journal of advanced transportation | 2020 | CP-B | |
| [Nonrecurrent traffic congestion detection with a coupled scalable Bayesian robust tensor factorization model](https://doi.org/10.1016/j.neucom.2020.10.091) | Neurocomputing | 2021 | CP-B | |
| [GLOSS: Tensor-based anomaly detection in spatiotemporal urban traffic data](https://doi.org/10.1016/j.sigpro.2021.108370) | Signal Processing | 2022 | NN | |
| [Scalable Spatiotemporally Varying Coefficient Modeling with Bayesian Kernelized Tensor Regression](https://doi.org/10.1214/24-BA1428) | Bayesian Analysis | 2024 | CP-B | [GitHub](https://github.com/MengyingLei/stBKLM) [CRAN](https://cran.r-project.org/package=BKTR) |


## Spatiotemporal Constraints
### Spatial Constraints
<p align="center">
<img src="./image/spatial_constraint.png" style="width: 100%">
</p>

| Paper | Venue | Year | Constraint | Code |
| -------- | :--------: | -------- | :--------: | :--------: |
| [A Fused CP Factorization Method for Incomplete Tensors](https://doi.org/10.1109/TNNLS.2018.2851612) | IEEE TNNLS | 2018 | 𝓡<sub>Lap</sub> |
| [Revealing heterogeneous spatiotemporal traffic flow patterns of urban road network via tensor decomposition-based clustering approach](https://doi.org/10.1016/j.physa.2019.03.053) | Physica A: Statistical Mechanics and its Applications | 2019 | 𝓡<sub>Lap</sub> | |
| [Urban road traffic condition forecasting based on sparse ride-hailing service data](https://doi.org/10.1049/iet-its.2019.0338) | IET Intelligent Transport Systems | 2020 | 𝓡<sub>Lap</sub> |
| [Toward urban traffic scenarios and more: a spatio-temporal analysis empowered low-rank tensor completion method for data imputation](https://doi.org/10.1080/13658816.2023.2234434) | International Journal of Geographical Information Science | 2023 | 𝓡<sub>Lap</sub> | [Code](https://figshare.com/articles/online_resource/ST-LRTC_Code_Data_zip/20289078) |
| [Correlating sparse sensing for large-scale traffic speed estimation: A Laplacian-enhanced low-rank tensor kriging approach](https://doi.org/10.1016/j.trc.2023.104190) | Transportation Research Part C | 2023 | 𝓡<sub>Lap</sub> | [GitHub](https://github.com/tongnie/tensor4kriging) |
| [Spatial–temporal regularized tensor decomposition method for traffic speed data imputation](https://doi.org/10.1007/s41060-023-00412-w) | International Journal of Data Science and Analytics | 2024 | 𝓡<sub>Lap</sub> |
| [Low-Rank Tensor Completion With 3-D Spatiotemporal Transform for Traffic Data Imputation](https://doi.org/10.1109/TITS.2024.3422214) | IEEE TITS | 2024 | 𝓡<sub>Lap</sub> |
| [Internet traffic tensor completion with tensor nuclear norm](https://doi.org/10.1007/s10589-023-00545-5) |  Computational Optimization and Applications | 2024 | 𝓡<sub>Lap</sub> |
| [Laplacian Convolutional Representation for Traffic Time Series Imputation](https://doi.org/10.1109/TKDE.2024.3419698) | IEEE TKDE | 2024 | 𝓡<sub>Lap</sub> | [GitHub](https://github.com/xinychen/LCR) |
| [TuckerAPP: A novel spatiotemporal Tucker decomposition approach for traffic imputation](https://doi.org/10.1016/j.sigpro.2025.110383) | Signal Processing | 2025 | 𝓡<sub>Lap</sub> | [GitHub](https://github.com/GongWenwuu/STRTD) |
| [Robust Tensor Ring Decomposition for Urban Traffic Data Imputation](https://doi.org/10.1109/TITS.2025.3555449) | IEEE TITS | 2025 | 𝓡<sub>Lap</sub> |
| [A Fused CP Factorization Method for Incomplete Tensors](https://doi.org/10.1109/TNNLS.2018.2851612) | IEEE TNNLS | 2018 | 𝓡<sub>var</sub> |
| [Low-Rank Tensor and Hybrid Smoothness Regularization-Based Approach for Traffic Data Imputation With Multimodal Missing](https://doi.org/10.1109/TITS.2024.3440011) | IEEE TITS | 2024 | 𝓡<sub>var</sub> |
| [Tensor Train Factorization with Spatio-temporal Smoothness for Streaming Low-rank Tensor Completion](https://doi.org/10.1007/s11464-021-0443-6) | Frontiers of Mathematics | 2024 | 𝓡<sub>var</sub> |
| [A Flexible Approach Based on Hybrid Global Low-Rankness and Smoothness Regularization With Nonlocal Structure for Traffic Data Imputation](https://doi.org/10.1109/TITS.2025.3541448) | IEEE TITS | 2025 | 𝓡<sub>var</sub> |
| [Generalized Least Squares Kernelized Tensor Factorization](https://arxiv.org/abs/2412.07041) | arXiv | 2024 | 𝓡<sub>cov</sub> | [GitHub](https://github.com/MengyingLei/GLSKF) |
| [Bayesian Kernelized Matrix Factorization for Spatiotemporal Traffic Data Imputation and Kriging](https://doi.org/10.1109/TITS.2022.3161792) | IEEE TITS | 2022 | 𝓟<sub>cov</sub> | [GitHub](https://github.com/MengyingLei/stBKLM) |
| [Bayesian Complementary Kernelized Learning for Multidimensional Spatiotemporal Data](https://arxiv.org/abs/2208.09978) | arXiv | 2022 | 𝓟<sub>cov</sub> | [GitHub](https://github.com/MengyingLei/stBKLM) |
| [Scalable Spatiotemporally Varying Coefficient Modeling with Bayesian Kernelized Tensor Regression](https://doi.org/10.1214/24-BA1428) | Bayesian Analysis | 2024 | 𝓟<sub>cov</sub> | [GitHub](https://github.com/MengyingLei/stBKLM) [CRAN](https://cran.r-project.org/package=BKTR) |

### Temporal Constraints
<p align="center">
<img src="./image/temporal_constraint.png" style="width: 100%">
</p>

| Paper | Venue | Year | Constraint | Code |
| -------- | :--------: | -------- | :--------: | :--------: |
| [Urban road traffic condition forecasting based on sparse ride-hailing service data](https://doi.org/10.1049/iet-its.2019.0338) | IET Intelligent Transport Systems | 2020 | 𝓡<sub>Lap</sub> |
| [Spatial—Temporal Traffic Flow Data Restoration and Prediction Method Based on the Tensor Decomposition](https://doi.org/10.3390/app11199220) | Applied Sciences | 2021 | 𝓡<sub>Lap</sub> |
| [Robust Tensor Ring Decomposition for Urban Traffic Data Imputation](https://doi.org/10.1109/TITS.2025.3555449) | IEEE TITS | 2025 | 𝓡<sub>Lap</sub> |
| [A tensor train approach for internet traffic data completion](https://doi.org/10.1007/s10479-021-04147-4) |  Annals of Operations Research | 2024 | 𝓡<sub>var</sub> |
| [Spatial–temporal regularized tensor decomposition method for traffic speed data imputation](https://doi.org/10.1007/s41060-023-00412-w) | International Journal of Data Science and Analytics | 2024 | 𝓡<sub>var</sub> |
| [Low-Rank Tensor Completion With 3-D Spatiotemporal Transform for Traffic Data Imputation](https://doi.org/10.1109/TITS.2024.3422214) | IEEE TITS | 2024 | 𝓡<sub>var</sub> |
| [Low-Rank Tensor and Hybrid Smoothness Regularization-Based Approach for Traffic Data Imputation With Multimodal Missing](https://doi.org/10.1109/TITS.2024.3440011) | IEEE TITS | 2024 | 𝓡<sub>var</sub> |
| [Tensor Train Factorization with Spatio-temporal Smoothness for Streaming Low-rank Tensor Completion](https://doi.org/10.1007/s11464-021-0443-6) | Frontiers of Mathematics | 2024 | 𝓡<sub>var</sub> |
| [TuckerAPP: A novel spatiotemporal Tucker decomposition approach for traffic imputation](https://doi.org/10.1016/j.sigpro.2025.110383) | Signal Processing | 2025 | 𝓡<sub>var</sub> | [GitHub](https://github.com/GongWenwuu/STRTD) |
| [A Flexible Approach Based on Hybrid Global Low-Rankness and Smoothness Regularization With Nonlocal Structure for Traffic Data Imputation](https://doi.org/10.1109/TITS.2025.3541448) | IEEE TITS | 2025 | 𝓡<sub>var</sub> |
| [Dual-domain low-rank tensor completion for traffic data recovery](https://doi.org/10.1016/j.apm.2025.116404) | Applied Mathematical Modelling | 2025 | 𝓡<sub>var</sub> |
| [Short-Term Traffic Prediction Based on Dynamic Tensor Completion](https://doi.org/10.1109/TITS.2015.2513411) | IEEE TITS | 2016 | 𝓡<sub>AR</sub> |
| [Learning Spatiotemporal Latent Factors of Traffic via Regularized Tensor Factorization: Imputing Missing Values and Forecasting](https://doi.org/10.1109/TKDE.2019.2954868) | IEEE TKDE | 2019 | 𝓡<sub>AR</sub> |
| [Low-Rank Autoregressive Tensor Completion for Spatiotemporal Traffic Data Imputation](https://doi.org/10.1109/TITS.2021.3113608) | IEEE TITS | 2021 | 𝓡<sub>AR</sub> | [GitHub](https://github.com/xinychen/transdim) |
| [Bayesian Temporal Factorization for Multidimensional Time Series Prediction](https://doi.org/10.1109/TPAMI.2021.3066551) | IEEE TPAMI | 2021 | 𝓟<sub>AR</sub> | [GitHub](https://github.com/xinychen/transdim) |
| [Forecasting Urban Traffic States with Sparse Data Using Hankel Temporal Matrix Factorization](https://doi.org/10.1287/ijoc.2022.0197) | INFORMS Journal on Computing | 2024 | 𝓡<sub>Han</sub> | [GitHub](https://github.com/INFORMSJoC/2022.0197) |
| [Generalized Least Squares Kernelized Tensor Factorization](https://arxiv.org/abs/2412.07041) | arXiv | 2024 | 𝓡<sub>cov</sub> | [GitHub](https://github.com/MengyingLei/GLSKF) |
| [Bayesian Kernelized Matrix Factorization for Spatiotemporal Traffic Data Imputation and Kriging](https://doi.org/10.1109/TITS.2022.3161792) | IEEE TITS | 2022 | 𝓟<sub>cov</sub> | [GitHub](https://github.com/MengyingLei/stBKLM) |
| [Bayesian Complementary Kernelized Learning for Multidimensional Spatiotemporal Data](https://arxiv.org/abs/2208.09978) | arXiv | 2022 | 𝓟<sub>cov</sub> | [GitHub](https://github.com/MengyingLei/stBKLM) |
| [Scalable Spatiotemporally Varying Coefficient Modeling with Bayesian Kernelized Tensor Regression](https://doi.org/10.1214/24-BA1428) | Bayesian Analysis | 2024 | 𝓟<sub>cov</sub> | [GitHub](https://github.com/MengyingLei/stBKLM) [CRAN](https://cran.r-project.org/package=BKTR) |

## Datasets

Dimensions describe the study-specific examples summarized in Table 11 of the survey. A data portal may cover additional locations and dates.

| Type | Dataset | Example tensor | Data or study |
| -------- | -------- | -------- | -------- |
| Traffic speed | Guangzhou urban | `location` 214 × `day` 61 × `time of day` 144 | [Zenodo](https://doi.org/10.5281/zenodo.1205229) |
| Traffic speed | Madrid highway | `location` 331 × `day` 120 × `time of day` 96 | [Madrid open data](https://datos.madrid.es/en/dataset/208627-0-transporte-ptomedida-historico) · [Study](https://doi.org/10.1109/ACCESS.2020.2964299) |
| Traffic speed | Seattle freeway | `location` 323 × `time of day` 288 × `day` 30 | [Seattle Loop Data](https://github.com/zhiyongc/Seattle-Loop-Data) · [30-day study](https://doi.org/10.1016/j.patcog.2026.114342) |
| Traffic speed | PeMS | `location` 11160 × `time of day` 288 × `day` 56 | [PeMS-8W speed data](https://doi.org/10.5281/zenodo.3939792) |
| Traffic speed | London | `location` 35912 × `time of day` 24 × `day` 30 | [Study](https://doi.org/10.1016/j.trc.2021.103226) · [Preprocessing notebook](https://github.com/xinychen/transdim/blob/master/datasets/London-data-set/data-analysis.ipynb) |
| Traffic speed | Shenzhen | `location` 2545 × `time of day` 288 × `day` 7 | [Study](https://doi.org/10.1109/TITS.2025.3555449) |
| Traffic flow/volume | PeMS District 8 | `location` 170 × `time of day` 288 × `day` 62 | [Caltrans](https://dot.ca.gov/programs/traffic-operations/mpr/pems-source) · [Flow benchmark study](https://doi.org/10.3390/s24248106) |
| Traffic flow/volume | Portland highway | `location` 1156 × `time of day` 96 × `day` 31 | [Benchmark files](https://github.com/xinychen/transdim/tree/master/datasets/Portland-data-set) · [Study](https://doi.org/10.1109/TITS.2021.3113608) |
| Traffic flow/volume | Hangzhou metro | `location` 80 × `time of day` 108 × `day` 25 | [Benchmark files](https://github.com/xinychen/transdim/tree/master/datasets/Hangzhou-data-set) |
| Traffic flow/volume | Guangzhou metro | `station` 148 × `day` 14 × `time of day` 96 | [Study](https://doi.org/10.1155/2020/8810753) |
| Travel demand (OD pairs) | Xuhui, Shanghai | `OD pair` 289 × `time of day` 64 × `day` 14 | [Study](https://doi.org/10.1016/j.trc.2022.103737) |
| Occupancy | Birmingham | `location` 30 × `time of day` 18 × `day` 77 | [UCI repository](https://doi.org/10.24432/C51K5Z) |
| Travel demand | New York City taxi | `origin zone` 69 × `destination zone` 69 × `time slot` 3653 | [NYC TLC trip records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |
| Travel demand | Montréal BIXI | `station` 587 × `day` 196 × `covariate` 19 | [BIXI trip history](https://bixi.com/en/open-data) · [Study design tensor](https://doi.org/10.1214/24-BA1428) |
| Trajectory | Chengdu (DiDi) | `time interval` 588 × `link` 114 | [Study](https://doi.org/10.1016/j.trc.2020.01.023), [GitHub mirror](https://github.com/Whale2021/Dataset/tree/main/didi) |
| Trajectory | T-Drive, Beijing | 10,357 taxis; ~15 million GPS points | [Dataset](https://www.microsoft.com/en-us/research/publication/t-drive-trajectory-data-sample/) |
| Trajectory | Porto, Portugal | 442 taxis; 1,710,671 trips | [Dataset](https://archive.ics.uci.edu/dataset/339/) |
| Trajectory | GeoLife | 182 users; 17,621 trajectories | [Dataset](https://www.microsoft.com/en-us/download/details.aspx?id=52367) |
| Trajectory | NGSIM, USA | 4 study sites; 10 Hz | [Dataset](https://data.transportation.gov/Automobiles/Next-Generation-Simulation-NGSIM-Vehicle-Trajector/8ect-6jqj/about_data) |
| Trajectory | highD, Germany | 110,500 vehicles; 25 Hz | [Dataset](https://levelxdata.com/highd-dataset/) |
| Trajectory | pNEUMA, Athens | >500,000 vehicle trajectories | [Dataset](https://open-traffic.epfl.ch/) |
| Trajectory | inD, Germany | ~13,500 road users | [Dataset](https://levelxdata.com/ind-dataset/) |
| Trajectory | rounD, Germany | ~13,740 road users | [Dataset](https://levelxdata.com/round-dataset/) |

For Montréal BIXI, the third dimension contains covariates used to model daily station demand.

## Cite Us

```bibtex
@article{lei2025lrtl4t,
  title     = {Low-rank tensor learning for spatiotemporal traffic and mobility data: A survey},
  author    = {Lei, Mengying and Sun, Lijun},
  journal   = {Artificial Intelligence for Transportation},
  volume    = {3--4},
  pages     = {100035},
  year      = {2025},
  doi       = {10.1016/j.ait.2025.100035},
  publisher = {Elsevier}
}
```