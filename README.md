# Awesome AI Earth Science（AI 地球科学）

> 精选 **AI for Earth Science / AI Weather & Climate** 论文、代码、数据集与工具库。仅收录可核验的 arXiv / 官方仓库链接；严禁编造标题、作者、年份或 URL。

**仓库：** [lihuirui/awesome-ai-earth-science](https://github.com/lihuirui/awesome-ai-earth-science) · **最近更新：** 2026-12-26（Asia/Shanghai）

**收录原则：** 优先开源与可复现；条目格式对齐 [awesome-time-series-foundation-models](https://github.com/lihuirui/awesome-time-series-foundation-models)。

## Table of Contents

- [Surveys / 综述](#surveys--综述)
- [Reanalysis / Simulation — Deterministic](#reanalysis--simulation--deterministic)
  - [GNN](#gnn)
  - [CNN](#cnn)
  - [Neural Operator](#neural-operator)
  - [Transformer](#transformer)
  - [Other DNN](#other-dnn)
- [Probabilistic / Generative](#probabilistic--generative)
- [Radar Nowcasting / 雷达临近](#radar-nowcasting--雷达临近)
- [Satellite / 卫星](#satellite--卫星)
- [Station / 站点](#station--站点)
- [Multi-source / 多源与同化](#multi-source--多源与同化)
- [Earth Observation Foundation Models / 地球观测基础模型](#earth-observation-foundation-models--地球观测基础模型)
- [Datasets & Benchmarks / 数据集与基准](#datasets--benchmarks--数据集与基准)
- [Toolkits & Platforms / 工具与平台](#toolkits--platforms--工具与平台)
- [Related Awesome Lists / 相关列表](#related-awesome-lists--相关列表)
- [Maintenance](#maintenance)

---

## Surveys / 综述

- **Foundation Models for Weather and Climate** — 参见各模型论文引言与 [WeatherBench 2](https://github.com/google-research/weatherbench2) 相关综述章节（持续补充独立 survey 条目）。
- **Large Models for Time Series and Spatio-Temporal Data: A Survey and Outlook** — Jin et al. (2023) [[Paper](https://arxiv.org/abs/2310.10196)]
- **Comparing Data-Driven and Numerical Weather Prediction Forecasts of Extreme Weather** — Messori et al. (2026) [[Paper](https://arxiv.org/abs/2611.23863)]
- **Geospatial foundation models and deep learning for climate resilience: a review of transfer, uncertainty and decision readiness** — Farajpoor et al. (2026) [[Paper](https://arxiv.org/abs/2611.30198)]
- **A Comparison of Uncertainty in AI and Dynamical Climate Ensembles** — Landsberg et al. (2026) [[Paper](https://arxiv.org/abs/2611.31064)]
- **Evaluation of Machine-Learning Weather Models in Reproducing Mesoscale Tornado-Favorable Convective Environments** — Luo et al. (2026) [[Paper](https://arxiv.org/abs/2611.31564)]
- **From FAIR to AWARE: Data Readiness for Agentic AI in the Earth Sciences** — Kuznetsov et al. (2026) [[Paper](https://arxiv.org/abs/2611.25209)]
- **Machine Learning for Climate Downscaling in CORDEX: Opportunities and Challenges** — Rampal et al. (2026) [[Paper](https://arxiv.org/abs/2611.40450)]
- **Benchmarking AIMIP models over the satellite era: Reproducing the training record does not imply physical consistency** — Baxter et al. (2026) [[Paper](https://arxiv.org/abs/2611.38495)]
- **Causal collapse in autoregressive AI emulators of the coupled Earth system** — Barnes et al. (2026) [[Paper](https://arxiv.org/abs/2612.03601)]
- **ENSO Simulation in a Coupled AI Climate Emulator** — Tello et al. (2026) [[Paper](https://arxiv.org/abs/2612.02784)]
- **Observation-space verification of AI weather models in JEDI** — Gas et al. (2026) [[Paper](https://arxiv.org/abs/2612.02723)]
- **Ocean boundary forecasts enhance hybrid dynamical-AI seasonal prediction** — Nie et al. (2026) [[Paper](https://arxiv.org/abs/2612.06156)]
- **A stage-by-stage checklist for responsible AI in weather and climate modelling** — Mozaffari et al. (2026) [[Paper](https://arxiv.org/abs/2612.01953)]
- **A Deep Learning Weather Prediction Model That Learns Transferable Dynamics from Reanalysis: Evidence From an Out-of-Distribution Aquaplanet Test** — Yik et al. (2026) [[Paper](https://arxiv.org/abs/2612.08463)]
- **The verifying reference decides which weather ensemble looks calibrated for warm extremes** — Torghabeh et al. (2026) [[Paper](https://arxiv.org/abs/2612.07002)]
- **Statistical and generative calibration of AI ensemble precipitation forecasts at subseasonal leads over the United States** — Torghabeh et al. (2026) [[Paper](https://arxiv.org/abs/2612.06736)]
- **High ENSO Self-Predictability in CM4-Trained SamudrACE Does Not Translate into Better Forecast Skill** — Shi et al. (2026) [[Paper](https://arxiv.org/abs/2612.09865)]
- **Can we intervene in a Deep Learning Weather Prediction Model? --- Opportunities and Perspectives** — Bommer et al. (2026) [[Paper](https://arxiv.org/abs/2612.16160)]
- **Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives** — Xu et al. (2026) [[Paper](https://arxiv.org/abs/2612.23292)] [[Code](https://github.com/HydroPML/HazardX)]
- **Sudden Stratospheric Warming Dynamics, Predictability, and Downward Coupling in a Global Ensemble AI Weather Model** — Xiong et al. (2026) [[Paper](https://arxiv.org/abs/2612.19357)]
- **The Evolution of Multisource Remote Sensing Change Analysis: From Change Detection to Change Understanding** — Zheng et al. (2026) [[Paper](https://arxiv.org/abs/2612.20919)]
- **Improving AI forecasts through bias correction: Application to heatwaves** — Xie et al. (2026) [[Paper](https://arxiv.org/abs/2612.27690)]
- **What Does Topography Tell a Flood Map Downscaling Model? An Empirical Study of Topographic Guidance** — Luo et al. (2026) [[Paper](https://arxiv.org/abs/2612.27768)]
- **Operationalizing a Geospatial Foundation Model: Principles, Framework, Readiness Profile, Failure Modes, and Future Directions** — Shinde et al. (2026) [[Paper](https://arxiv.org/abs/2612.28957)]
- **Representational Similarity Across AI Weather Models** — Tempest et al. (2026) [[Paper](https://arxiv.org/abs/2612.30599)]
- **An Evaluation of Hot and Dry Compound Extremes in AI Climate Models** — Dwyer et al. (2026) [[Paper](https://arxiv.org/abs/2612.31133)]
- **Grey Swan Tropical Cyclone Risk in an AI Climate Emulator** — Zhuo et al. (2026) [[Paper](https://arxiv.org/abs/2612.31813)]
- **A Critical Review of Quantum Machine Learning for Remote Sensing: Where Quantum Components Fit and What the Evidence Shows** — Hossain et al. (2026) [[Paper](https://arxiv.org/abs/2612.32658)]
- **Can LLM Agents Add Forecast Skill by Editing Network Weights? Lessons from a Thunderstorm-Nowcasting Experiment** — Metzl et al. (2026) [[Paper](https://arxiv.org/abs/2612.35333)]
- **Anchor Collapse: Overfit Regressors Make Generative Downscaling Overconfident** — Wu et al. (2026) [[Paper](https://arxiv.org/abs/2612.36719)]
- **How Much of the Satellite-Poverty Temporal Gap Is Survey Noise? Measuring and Respecting the Label-Noise Ceiling** — Biswas et al. (2026) [[Paper](https://arxiv.org/abs/2612.40961)] [[Code](https://github.com/shammo-biswas/survey-noise-ceiling)]

---

## Reanalysis / Simulation — Deterministic

再分析 / 数值模拟驱动的确定性预报与气候仿真器。

### GNN

- **Keisler 2022** (2022) [[Paper](https://arxiv.org/abs/2202.07575)] — _Forecasting Global Weather with Graph Neural Networks_
- **GraphCast** (2022) [[Paper](https://arxiv.org/abs/2212.12794)] [[Code](https://github.com/google-deepmind/weathernext)] — _GraphCast: Learning skillful medium-range global weather forecasting_
- **SeaCast** (2024) [[Paper](https://arxiv.org/abs/2410.11807)] — _Regional Ocean Forecasting with Hierarchical Graph Neural Networks_
- **GraphRiverCast** (2026) [[Paper](https://arxiv.org/abs/2602.22293)] — _Learning global river system hydrodynamics with a topology-informed foundation model_
- **AOG-Net / 自适应海洋图与双向 Mamba 海温预报** (2026) [[Paper](https://arxiv.org/abs/2612.02988)] [[Code](https://github.com/DEI-OUC/AOG-Net)] — _AOG-Net: Adaptive Ocean Graph Learning and Bidirectional Mamba Network for Sea Surface Temperature Forecasting_
- **Varda-single-1.0 / 瑞士复杂地形 1 km 拉伸网格图 Transformer 预报** (2026) [[Paper](https://arxiv.org/abs/2610.01835)] — _Varda-single-1.0: deterministic data-driven weather forecasting at 1 km resolution over Switzerland's complex topography_
- **FastNet v2.0 / 图 Transformer 全球确定性机器学习天气预报** (2026) [[Paper](https://arxiv.org/abs/2612.26768)] — _Technical overview and architecture of the FastNet Machine Learning weather prediction model, version 2.0 (global deterministic)_
- **HydroGCN / 浅水模型的图神经网络代理用于洪泛区水深预测** (2026) [[Paper](https://arxiv.org/abs/2612.19099)] — _HydroGCN: A Graph Neural Network surrogate of a shallow-water model for floodplain water-depth prediction -- application to the Lower Severn floodplain, UK_

### CNN

- **GAN-UNet**
- **ARCNNv1**
- **DLESyM** (2024) [[Paper](https://arxiv.org/abs/2409.16247)] — _A Deep Learning Earth System Model for Efficient Simulation of the Observed Climate_
- **DamBreakNet / 溃坝洪水过程线条件的卷积神经网络洪水制图** (2026) [[Paper](https://arxiv.org/abs/2612.27671)] [[Code](https://github.com/marcusnobrega-eng/DamBreakNet-releases)] — _DamBreakNet: A Hydrograph-Conditioned Convolutional Neural Network for Dam-Break Flood Mapping_
- **Huayu-Urban / 物理模型监督的城市内涝 CNN–Mamba 代理** (2026) [[Paper](https://arxiv.org/abs/2612.35553)] — _Sewer-agnostic AI-enabled urban flood prediction under climate change_

### Neural Operator

- **FourCastNet** (2022) [[Paper](https://arxiv.org/abs/2202.11214)] [[Code](https://github.com/NVlabs/FourCastNet)] — _FourCastNet: A Global Data-driven High-resolution Weather Model using Adaptive Fourier Neural Operators_
- **ACE** (2023) [[Paper](https://arxiv.org/abs/2310.02074)] [[Code](https://github.com/ai2cm/ace)] — _ACE: A fast, skillful learned global atmospheric model for climate prediction_
- **NeuralGCM** (2023) [[Paper](https://arxiv.org/abs/2311.07222)] [[Code](https://github.com/neuralgcm/neuralgcm)] — _Neural General Circulation Models for Weather and Climate_
- **ACE2** (2024) [[Paper](https://arxiv.org/abs/2411.11268)] [[Code](https://github.com/ai2cm/ace)] — _ACE2: Accurately learning subseasonal to decadal atmospheric variability and forced responses_
- **LUCIE-3D** (2025) [[Paper](https://arxiv.org/abs/2509.02061)] — _LUCIE-3D: A three-dimensional climate emulator for forced responses_
- **ACE2-SOM** (2024) [[Paper](https://arxiv.org/abs/2412.04418)] [[Code](https://github.com/ai2cm/ace)] — _ACE2-SOM: Coupling an ML atmospheric emulator to a slab ocean and learning the sensitivity of climate to changed CO$_2$_
- **LCG-SFNO** (2026) [[Paper](https://arxiv.org/abs/2611.03411)] — _Low-Rank Clebsch--Gordan Coupling for Equivariant Spherical Forecasting_
- **DIAGNO** (2026) [[Paper](https://arxiv.org/abs/2611.16356)] [[Code](https://github.com/jingwei-sjtu/DIAGNO)] — _DIAGNO: Diagonal Spherical Neural Operators for Heterogeneous Earth Dynamics Modeling_
- **FourKoopNet / Koopman 演化的可复用天气动力表征** (2026) [[Paper](https://arxiv.org/abs/2612.17825)] — _FourKoopNet: Learning Reusable Representations of Weather Dynamics with Koopman Evolution_

### Transformer

- **Pangu-Weather** (2022) [[Paper](https://arxiv.org/abs/2211.02556)] [[Code](https://github.com/198808xc/Pangu-Weather)] — _Pangu-Weather: A 3D High-Resolution Model for Fast and Accurate Global Weather Forecast_
- **FengWu** (2023) [[Paper](https://arxiv.org/abs/2304.02948)] [[Code](https://github.com/OpenEarthLab/FengWu)] — _FengWu: Pushing the Skillful Global Medium-range Weather Forecast beyond 10 Days Lead_
- **FuXi** (2023) [[Paper](https://arxiv.org/abs/2306.12873)] [[Code](https://github.com/tpys/fuxi-weather)] — _FuXi: A cascade machine learning forecasting system for 15-day global weather forecast_
- **ClimaX** (2023) [[Paper](https://arxiv.org/abs/2301.10343)] [[Code](https://github.com/microsoft/ClimaX)] — _ClimaX: A foundation model for weather and climate_
- **Aurora** (2024) [[Paper](https://arxiv.org/abs/2405.13063)] [[Code](https://github.com/microsoft/aurora)] — _A Foundation Model for the Earth System_
- **AIFS** (2024) [[Paper](https://arxiv.org/abs/2406.01465)] — _AIFS -- ECMWF&#39;s data-driven forecasting system_
- **3D-Geoformer**
- **Prithvi-WxC** (2024) [[Paper](https://arxiv.org/abs/2409.13598)] [[Code](https://github.com/NASA-IMPACT/Prithvi-WxC)] — _Prithvi WxC: Foundation Model for Weather and Climate_
- **FengWu-W2S** (2024) [[Paper](https://arxiv.org/abs/2411.10191)] [[Code](https://github.com/OpenEarthLab/FengWu)] — _FengWu-W2S: A deep learning model for seamless weather-to-subseasonal forecast of global atmosphere_
- **WeatherGFT / FGT** (2024) [[Paper](https://arxiv.org/abs/2405.13796)] — _Generalizing Weather Forecast to Fine-grained Temporal Scales via Physics-AI Hybrid Modeling_
- **HighFM** (2026) [[Paper](https://arxiv.org/abs/2604.04306)] — _HighFM: Towards a Foundation Model for Learning Representations from High-Frequency Earth Observation Data_
- **STRATA** (2026) [[Paper](https://arxiv.org/abs/2606.31248)] [[Code](https://github.com/NVlabs/STRATA)] — _Scaling Storm-Resolving Atmospheric AI Simulation to the Entire Planet_
- **Prithvi-WxCv2 / 跨区域零样本千米级天气模拟器** (2026) [[Paper](https://arxiv.org/abs/2612.06594)] — _Km-scale weather forecasts in regions with little to no data_
- **TG-PFT / 地形引导渐进聚焦 Transformer 洪水图降尺度** (2026) [[Paper](https://arxiv.org/abs/2612.06336)] [[Code](https://github.com/WilliamLUO0/TG-PFT)] — _TG-PFT: A Topography-Guided Progressive Focused Transformer for Flood Map Downscaling_
- **ARGO / 区域—全球联合的区域灵活天气预报** (2026) [[Paper](https://arxiv.org/abs/2612.28822)] — _ARGO: A Regional-Global Joint Method for Region-Flexible Weather Forecasting_

### Other DNN

- **Samudra / Samudra2** (2024) [[Paper](https://arxiv.org/abs/2412.03795)] [[Code](https://github.com/m2lines/Samudra)] — _Samudra: An AI Global Ocean Emulator for Climate_
- **CliMA**
- **WenHai**
- **XiHe** (2024) [[Paper](https://arxiv.org/abs/2402.02995)] — _XiHe: A Data-Driven Model for Global Ocean Eddy-Resolving Forecasting_
- **ResoNet** (2023) [[Paper](https://arxiv.org/abs/2312.10429)] — _ResoNet: Robust and Explainable ENSO Forecasts with Hybrid Convolution and Transformer Networks_
- **AIFL** (2026) [[Paper](https://arxiv.org/abs/2602.16579)] — _AIFL: A Global Daily Streamflow Forecasting Model Using a Deterministic LSTM Pre-trained on ERA5-Land and Fine-tuned on IFS_
- **SamudrACE** (2025) [[Paper](https://arxiv.org/abs/2509.12490)] [[Code](https://github.com/ai2cm/ace)] — _SamudrACE: Fast and Accurate Coupled Climate Modeling with 3D Ocean and Atmosphere Emulators_
- **CTEFNet** (2025) [[Paper](https://arxiv.org/abs/2503.19502)] — _Towards Long-Range ENSO Prediction with an Explainable Deep Learning Model_
- **DualST**
- **FengWu-GHR** (2024) [[Paper](https://arxiv.org/abs/2402.00059)] [[Code](https://github.com/OpenEarthLab/FengWu)] — _FengWu-GHR: Learning the Kilometer-scale Medium-range Global Weather Forecasting_
- **AI-TRANS**
- **NeuralPOM** (2026) [[Paper](https://arxiv.org/abs/2611.02460)] [[Code](https://github.com/ChiyodaMomo01/NeuralPOM)] — _New Wine in an Old Bottle -- NeuralPOM: A Hybrid Ocean Forecast Model with Differentiable Dynamics and Staged Learning_
- **One2N** (2026) [[Paper](https://arxiv.org/abs/2611.12249)] — _One2N: Recursive refinement breaks the resolution barrier for Earth-system AI_
- **Rescene-ESM** (2026) [[Paper](https://arxiv.org/abs/2611.11066)] — _Rescene-ESM: an Earth system model built around a frozen AI weather model_
- **PROLA** (2026) [[Paper](https://arxiv.org/abs/2611.11318)] — _PROLA: Principal-Orthogonal Low-rank Adaptation for Predictive Spatiotemporal Weather Downscaling_
- **ProtoCast** (2026) [[Paper](https://arxiv.org/abs/2611.25848)] — _Interpretable Prototype-Conditioned Adaptation for Weather Forecasting_
- **LatENSO v1.0 / 学习型热带太平洋潜状态 ENSO 预报** (2026) [[Paper](https://arxiv.org/abs/2611.34296)] — _LatENSO v1.0: a learned latent state of the tropical Pacific for seasonal ENSO operators and forecasting_
- **Approximate Adjoint / 混合模型在线学习近似伴随** (2026) [[Paper](https://arxiv.org/abs/2611.26095)] — _Approximate Adjoint Models for Memory and Compute-Efficient Online Learning of Hybrid Models_
- **SH Test-Time Calibration / 球谐测试时校准** (2026) [[Paper](https://arxiv.org/abs/2611.39581)] — _Enhancing Medium-range Global Weather Forecasting with Spherical Harmonic Test-Time Calibration_
- **GC-EdCastX / 物理引导全球海洋中尺度涡预报** (2026) [[Paper](https://arxiv.org/abs/2612.07085)] — _Forecasting Global Ocean Eddies with Physics-Informed Deep Learning_
- **Physics-Guided Weight Editing / LLM 智能体物理引导权重编辑修正 AI 天气模式动力偏差** (2026) [[Paper](https://arxiv.org/abs/2612.11187)] — _Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs_
- **Canada Wildfire Burn Probability / 基于观测的加拿大次年野火燃烧概率预测** (2026) [[Paper](https://arxiv.org/abs/2612.25373)] — _Predicting Next-Year Wildfire Burn Probability Across Canada from Real-world Observations_
- **Hurricane Coastal Flood Emulator / 广义分层采样的飓风海岸洪水社区尺度深度学习仿真** (2026) [[Paper](https://arxiv.org/abs/2612.23256)] — _Deep learning for community-scale emulation of hurricane-driven coastal flooding with generalized stratified sampling_
- **ClimFlow / 图引导状态空间模型学习气候遥相关** (2026) [[Paper](https://arxiv.org/abs/2612.24319)] — _From Prediction to Discovery: Learning Climate Teleconnections with Graph-Guided State Space Models_
- **DeepRisk / 连接气候模式输出与资产级基础设施风险的端到端 AI 框架** (2026) [[Paper](https://arxiv.org/abs/2612.26174)] — _DeepRisk: An end-to-end AI framework linking climate model output to asset-level infrastructure risk_
- **SamudrACE2 / 面向 CMIP 的全球耦合气候模式仿真器** (2026) [[Paper](https://arxiv.org/abs/2612.27511)] — _Toward CMIP-ready Global Coupled Climate Model Emulation with SamudrACE2_
- **JCM-NN / 通过可微大气环流模式在线训练的神经网络对流模拟器** (2026) [[Paper](https://arxiv.org/abs/2612.31711)] — _JCM-NN: Online Training of a Neural Network Convection Emulator Through the Dynamics and Physics of a Differentiable General Circulation Model_
- **Tianxing-RHRES / 融合多尺度大气信息的 0.1° 区域高影响天气 AI 预报** (2026) [[Paper](https://arxiv.org/abs/2612.38912)] — _Multiscale atmospheric information improves high-resolution AI prediction of regional high-impact weather_
- **DAGL / 方向感知全局—局部建模的大气时间超分辨率** (2026) [[Paper](https://arxiv.org/abs/2612.36570)] — _DAGL: Direction-Aware Global-Local Modeling for Atmospheric Temporal Super-Resolution_
- **GUST / 图引导的天气与气候基础模型持续适应** (2026) [[Paper](https://arxiv.org/abs/2612.36999)] — _GUST: Graph-Guided Continual Adaptation of Weather and Climate Foundation Models_

---

## Probabilistic / Generative

集合 / VAE / 扩散等概率与生成式方法。

- **GenCast** (2023) [[Paper](https://arxiv.org/abs/2312.15796)] [[Code](https://github.com/google-deepmind/weathernext)] — _GenCast: Diffusion-based ensemble forecasting for medium-range weather_
- **CorrDiff** (2023) [[Paper](https://arxiv.org/abs/2309.15214)] — _Residual Corrective Diffusion Modeling for Km-scale Atmospheric Downscaling_
- **FuXi-ENS** (2024) [[Paper](https://arxiv.org/abs/2405.05925)] [[Code](https://github.com/tpys/fuxi-weather)] — _FuXi-ENS: A machine learning model for medium-range ensemble weather forecasting_
- **FuXi-S2S** (2023) [[Paper](https://arxiv.org/abs/2312.09926)] [[Code](https://github.com/tpys/fuxi-weather)] — _FuXi-S2S: A machine learning model that outperforms conventional global subseasonal forecast models_
- **FuXi-Extreme** (2023) [[Paper](https://arxiv.org/abs/2310.19822)] [[Code](https://github.com/tpys/fuxi-weather)] — _FuXi-Extreme: Improving extreme rainfall and wind forecasts with diffusion model_
- **OmniCast** (2025) [[Paper](https://arxiv.org/abs/2510.18707)] — _OmniCast: A Masked Latent Diffusion Model for Weather Forecasting Across Time Scales_
- **LaDCast** (2025) [[Paper](https://arxiv.org/abs/2506.09193)] — _LaDCast: A Latent Diffusion Model for Medium-Range Ensemble Weather Forecasting_
- **cBottle** (2025) [[Paper](https://arxiv.org/abs/2505.06474)] [[Code](https://github.com/NVlabs/cBottle)] — _Climate in a Bottle: Towards a Generative Foundation Model for the Kilometer-Scale Global Atmosphere_
- **Marchuk** (2026) [[Paper](https://arxiv.org/abs/2603.24428)] — _Marchuk: Efficient Global Weather Forecasting from Mid-Range to Sub-Seasonal Scales via Flow Matching_
- **AIFS-TC / AIFS ENS** (2026) [[Paper](https://arxiv.org/abs/2608.09959)] — _AIFS-TC: A simple correction competitive with the operational frontier for tropical cyclone intensity forecasting_
- **Feng-Shun / 风顺**
- **WeatherNext 2 / FGN** (2025) [[Paper](https://arxiv.org/abs/2506.10772)] [[Code](https://github.com/google-deepmind/weathernext)] — _Skillful joint probabilistic weather forecasting from marginals_
- **FengWu-Ensemble** [[Code](https://github.com/OpenEarthLab/FengWu)]
- **FourCastNet-3 / FCN3** (2025) [[Paper](https://arxiv.org/abs/2507.12144)] [[Code](https://github.com/NVlabs/FourCastNet)] — _FourCastNet 3: A geometric approach to probabilistic machine-learning weather forecasting at scale_
- **Aurora 1.5** [[Code](https://github.com/microsoft/aurora)]
- **Sonny-ENS** (2026) [[Paper](https://arxiv.org/abs/2611.01614)] — _Sonny-ENS: demystifying machine-learning ensemble weather forecasting_
- **Hybrid ML-Analog Downscaling / 混合机器学习-类比降尺度** (2026) [[Paper](https://arxiv.org/abs/2611.15284)] — _A hybrid machine learning-analog framework for downscaling unprecedented climate extremes_
- **Guided Temperature Diffusion / 观测引导的全球温度扩散模拟** (2026) [[Paper](https://arxiv.org/abs/2611.10882)] — _Guiding future global temperature distributions with simulations and observations_
- **TyphoonWorld** (2026) [[Paper](https://arxiv.org/abs/2611.18740)] — _TyphoonWorld: A Residual Token World Model for Probabilistic Forecasting of Typhoon Imagery_
- **WeatherCraft** (2026) [[Paper](https://arxiv.org/abs/2611.25570)] [[Code](https://github.com/Jinhan-Li/WeatherCraft)] — _Reinforcement-Aligned Probabilistic Weather Forecasting with Discrete Tokens_
- **PC-RF** (2026) [[Paper](https://arxiv.org/abs/2611.22283)] — _Towards Physics-Constrained Rectified Flow for Climate Downscaling: What Projections Can Certify?_
- **Inference-Time Temporal Consistency / 生成式区域气候降尺度推理时序一致性** (2026) [[Paper](https://arxiv.org/abs/2611.27641)] — _Beyond Resolution: Inference-Time Parameterized Temporal Consistency in Generative Regional Climate Downscaling_
- **ACE2.5-ERA5** (2026) [[Paper](https://arxiv.org/abs/2611.28315)] — _Stochastic climate emulation at reduced cost with ACE2.5-ERA5_
- **MUNDO / 多分辨率生成式时间降尺度** (2026) [[Paper](https://arxiv.org/abs/2611.30868)] — _MUNDO: a multiresolution generative framework for temporal downscaling_
- **VistaCast / 一步生成式集合 S2S 预报** (2026) [[Paper](https://arxiv.org/abs/2611.41660)] — _VistaCast: Global Subseasonal-to-Seasonal Weather Forecasting with One-Step Generative Ensemble_
- **MERRA-Flow / 条件流匹配千米级降尺度** (2026) [[Paper](https://arxiv.org/abs/2611.34971)] [[Code](https://github.com/afahadabdullah/MERRA21C-ML)] — _MERRA-Flow: Conditional Flow Matching for Multivariate Kilometer-Scale Downscaling of GEOS-FP_
- **Rescene-S2S / 多时钟生成式次季节预报** (2026) [[Paper](https://arxiv.org/abs/2612.05767)] — _Enhancing global subseasonal forecasts with the multi-clock generative model Rescene-S2S_
- **Hyan / 状态自适应隐层扰动集合预报** (2026) [[Paper](https://arxiv.org/abs/2612.05152)] — _Hyan: State-Adaptive Hidden Perturbations for Efficient Ensemble Weather Forecasting_
- **Genevra / 流匹配气候变率生成仿真** (2026) [[Paper](https://arxiv.org/abs/2612.02227)] — _Generative emulation of past and near-future climate variability_
- **Gray-swan Steering / 作用量最小化引导扩散仿真器生成灰天鹅极端** (2026) [[Paper](https://arxiv.org/abs/2612.09432)] — _Test-time steering of AI models to out-of-distribution gray-swan extremes_
- **Diffusion + SDA 降水 / 扩散先验结合得分数据同化的千米级逐小时降水** (2026) [[Paper](https://arxiv.org/abs/2612.14729)] — _Towards Global 1km, 1hr Precipitation Data with Diffusion-Based Data_
- **AlphaCast / 基于扩散的概率天气预报系统** (2026) [[Paper](https://arxiv.org/abs/2612.23267)] — _AlphaCast: A Diffusion-Based Probabilistic Weather Forecasting System_
- **AnaMorph / 类比初始化潜空间输运的跨区域概率降尺度** (2026) [[Paper](https://arxiv.org/abs/2612.23252)] — _AnaMorph: Efficient Analog-Initialized Latent Transport for Probabilistic Downscaling across Regional Domains_
- **DownViT / 基于 CRPS 的噪声注入 Vision Transformer 概率降水降尺度** (2026) [[Paper](https://arxiv.org/abs/2612.29482)] — _DownViT: A CRPS-Based Alternative to Generative Models for Climate Precipitation Downscaling_
- **ALP-FINEv1.0 / 瑞士偏差订正气候预估的千米级超分辨率** (2026) [[Paper](https://arxiv.org/abs/2612.31163)] — _ALP-FINEv1.0: Investigating kilometre-scale super-resolution for bias-corrected climate projections over Switzerland_
- **Nilas / 数据驱动天气集合驱动的生成式海冰预报** (2026) [[Paper](https://arxiv.org/abs/2612.37961)] — _Generative sea ice forecasting with data-driven weather ensembles_
- **Uncertainty-aware AQ Downscaling / 不确定性感知深度学习的空气质量浓度降尺度** (2026) [[Paper](https://arxiv.org/abs/2612.36653)] — _Uncertainty-aware deep learning for downscaling air quality concentrations_

---

## Radar Nowcasting / 雷达临近

- **NowcastNet**
- **DGMR** (2021) [[Paper](https://arxiv.org/abs/2104.00954)] [[Code](https://github.com/openclimatefix/skillful_nowcasting)] — _Skillful Precipitation Nowcasting using Deep Generative Models of Radar_
- **StormCast** (2024) [[Paper](https://arxiv.org/abs/2408.10958)] — _Kilometer-Scale Convection Allowing Model Emulation using Generative Diffusion Modeling_
- **ForeSay** (2026) [[Paper](https://arxiv.org/abs/2611.20815)] — _ForeSay: Tell the Future in Words, Branch the Details in Noise for Precipitation Nowcasting_
- **AlignPre** (2026) [[Paper](https://arxiv.org/abs/2611.34101)] — _AlignPre: Skill-Aligned Post-Training for Latent-Free Generative Precipitation Nowcasting_
- **DistillCast / 自蒸馏在线偏好优化降水临近** (2026) [[Paper](https://arxiv.org/abs/2612.05292)] — _DistillCast: On-Policy Preference Optimization via Self-Distillation for Precipitation Nowcasting_
- **IMALCast / 强度感知多模态对齐强降水临近预报** (2026) [[Paper](https://arxiv.org/abs/2612.10714)] — _IMALCast: Intensity-Aware Multimodal Alignment Learning for Heavy-Rainfall Nowcasting_
- **Nowsemble / 自相关噪声的多模态降水集合临近预报** (2026) [[Paper](https://arxiv.org/abs/2612.22169)] — _Nowsemble: Multimodal precipitation ensemble nowcasting with autocorrelated noise_
- **SGDG-MRE / 卫星引导的双粒度雷达专家混合多模态降水临近预报** (2026) [[Paper](https://arxiv.org/abs/2612.40933)] — _SGDG-MRE: Satellite-Guided Dual-Granularity Mixture of Radar Experts for Multi-Modal Precipitation Nowcasting_
- **Product Error Networks / 美国本土雷达降水误差的概率偏差订正** (2026) [[Paper](https://arxiv.org/abs/2612.40160)] — _Product Error Networks: A Deep Learning Framework for Probabilistic Bias Correction of Radar Rainfall Errors across CONUS_

---

## Satellite / 卫星

- **Global MetNet** (2025) [[Paper](https://arxiv.org/abs/2510.13050)] [[Code](https://github.com/openclimatefix/metnet)] — _An Operational Deep Learning System for Satellite-Based High-Resolution Global Nowcasting_
- **StormScope** (2026) [[Paper](https://arxiv.org/abs/2601.17268)] — _Skillful Thunderstorm Forecasts Learned Directly from Observations_
- **DDMS** (2024) [[Paper](https://arxiv.org/abs/2404.10512)] — _Four-hour thunderstorm nowcasting using a deep diffusion model of satellite data_
- **Observation-conditioned IMERG / 卫星条件降水生成** (2024) [[Paper](https://arxiv.org/abs/2412.02723)] — _DYffCast: Regional Precipitation Nowcasting Using IMERG Satellite Data. A case study over South America_
- **RainFlow** (2026) [[Paper](https://arxiv.org/abs/2611.09663)] — _RainFlow: Flow Matching for Infrared-Only Quantitative Precipitation Estimation_
- **PARDIG** (2026) [[Paper](https://arxiv.org/abs/2611.13941)] — _PARDIG: Global Precipitation Estimates Learned from Sparse Satellite Observations_
- **Multispectral SWR Nowcasting / 多光谱地表短波辐射临近预报** (2026) [[Paper](https://arxiv.org/abs/2611.12999)] — _Direct Multispectral Satellite Nowcasting of Gridded Surface Solar Radiation_
- **HybridCT** (2026) [[Paper](https://arxiv.org/abs/2611.16255)] — _HybridCT: ML Accelerated Tomography for Climate Relevant 3D Cloud Observations_
- **GPROF V08** (2026) [[Paper](https://arxiv.org/abs/2611.19978)] [[Code](https://github.com/simonpf/gprof_nn)] — _GPROF V08: Improving Satellite Precipitation Estimates Across a Heterogeneous Constellation of Passive-Microwave Sensors_
- **AIFS-TCSAT / 间歇卫星观测因果订正台风强度** (2026) [[Paper](https://arxiv.org/abs/2611.36626)] — _AIFS-TCSAT: Causal Forecast Corrections from Intermittent Satellite Observations_
- **IRRADIA / 高光谱红外辐射传输神经仿真** (2026) [[Paper](https://arxiv.org/abs/2612.05495)] — _IRRADIA: an Attention-based Neural emulation of Infrared Radiative Transfer Model for hyperspectral sensors_
- **Arctic Sea Ice GenAI Record / 生成式 AI 增强分辨率北极海冰长序列** (2026) [[Paper](https://arxiv.org/abs/2612.04572)] — _A multidecadal resolution-enhanced Arctic Sea Ice record from Generative AI_
- **DaYu-3DCloudRet / 双静止卫星条件扩散三维云特性反演** (2026) [[Paper](https://arxiv.org/abs/2612.11057)] — _DaYu-3DCloudRet: Retrieval of 3D Cloud Properties From Dual-Geostationary Satellite Observations Using a Conditional Diffusion Model_
- **PyroSTEF / 多光谱卫星观测与环境上下文时空融合的野火蔓延预报** (2026) [[Paper](https://arxiv.org/abs/2612.21543)] [[Code](https://github.com/mazid-rafee/pyrostef)] — _PyroSTEF: Spatiotemporal Fusion of Multispectral Satellite Observations and Environmental Context for Wildfire Progression Forecasting_
- **GC-3DEddy / 卫星驱动的海洋中尺度涡高分辨率三维重建与预报** (2026) [[Paper](https://arxiv.org/abs/2612.19122)] — _Satellite-based high-resolution 3D reconstruction and forecasting of oceanic mesoscale eddies with a large autoregressive model_
- **CloudWeaver / 单幅卫星图像的生成式三维云重建** (2026) [[Paper](https://arxiv.org/abs/2612.29328)] — _CloudWeaver: Generative 3D Cloud Reconstruction from a Single Satellite Image_
- **FireWatch / 基于地球观测的野火稠密时空生存预测** (2026) [[Paper](https://arxiv.org/abs/2612.31316)] — _FireWatch: Dense Spatiotemporal Survival Prediction of Wildfires_
- **Within-Day Wildfire Ignition / 预报驱动的野火点燃风险日内演变与强度框架** (2026) [[Paper](https://arxiv.org/abs/2612.36067)] — _Within-Day Movement of Wildfire Ignition Risk: A Forecast-Driven Detection and Intensity Framework_
- **Mamba-oil / 物理先验的紧凑状态空间网络 SAR 溢油分割** (2026) [[Paper](https://arxiv.org/abs/2612.41051)] — _Mamba-oil: A Compact State-Space Network with Physical Priors for Oil Spill Segmentation in SAR Imagery_
- **Glacier Facies U-Net / 自定义损失 U-Net 的 SAR 冰川相分割** (2026) [[Paper](https://arxiv.org/abs/2612.41081)] — _SAR Pixel Transformation using Custom-Loss U-Net for Glacier Facies Segmentation_
- **InstructCD / 统一指令跟随的遥感变化检测** (2026) [[Paper](https://arxiv.org/abs/2612.40454)] — _InstructCD: A Unified Instruction-Following Frameworkfor Remote Sensing Change Detection_
- **TRACE / 零调参开放词汇遥感变化检测的自适应多轨验证** (2026) [[Paper](https://arxiv.org/abs/2612.36376)] — _TRACE: Adaptive Multi-Track Verification for Zero-Tuning Open-Vocabulary Remote Sensing Change Detection_

---

## Station / 站点

- **STGLDWeather** [[Code](https://github.com/ZhiPengWuBD/STGLD)]
- **Vernier / 站点监督百米级地面天气降尺度** (2026) [[Paper](https://arxiv.org/abs/2611.39922)] — _Vernier: Learning to Resolve Subkilometer Surface Weather from Observations_
- **Wind Gust Tabular FM / 表格基础模型阵风临近** (2026) [[Paper](https://arxiv.org/abs/2612.02711)] — _Integrating Surface Observations and Numerical Weather Prediction Guidance for Wind Gust Nowcasting Using a Tabular Foundation Model_
- **HIAC / 历史新息感知的网格到站点天气订正** (2026) [[Paper](https://arxiv.org/abs/2612.16952)] — _HIAC: Historical Innovation-Aware Correction for Grid-to-Station Weather Forecasting_
- **DBW-ELM / 动态自助加权极限学习机集成的月降雨预报** (2026) [[Paper](https://arxiv.org/abs/2612.27266)] — _Monthly Rainfall Forecasting Using Dynamic Bootstrap-Weighted Ensemble of Extreme Learning Machines with Mean Generating Function and Principal Component Analysis_
- **CGP / 物理启发的欧洲站点月尺度 NO$_2$ 时空图预报** (2026) [[Paper](https://arxiv.org/abs/2612.34496)] [[Code](https://github.com/Khushwantpil/CHRONOS_GNN_PINNS_BHARATGEN)] — _CGP: Physics Inspired Spatiotemporal Graph Forecasting of Monthly $NO_2$ across European Monitoring Stations_
- **Global TFT Gap Filling / 全局时间融合 Transformer 填补风速与辐照度长缺口** (2026) [[Paper](https://arxiv.org/abs/2612.34764)] — _Filling Long Gaps in Wind and Irradiance Records with a Global Temporal Fusion Transformer_

---

## Multi-source / 多源与同化

观测驱动、端到端与同化耦合系统。

- **MetNet / MetNet-2 / MetNet-3** (2023) [[Paper](https://arxiv.org/abs/2306.06079)] [[Code](https://github.com/openclimatefix/metnet)] — _Deep Learning for Day Forecasts from Sparse Observations_
- **Aardvark Weather** (2024) [[Paper](https://arxiv.org/abs/2404.00411)] — _Aardvark weather: end-to-end data-driven weather forecasting_
- **FengWu-4DVar** (2023) [[Paper](https://arxiv.org/abs/2312.12455)] [[Code](https://github.com/OpenEarthLab/FengWu)] — _FengWu-4DVar: Coupling the Data-driven Weather Forecasting Model with 4D Variational Assimilation_
- **FuXi-Weather** (2024) [[Paper](https://arxiv.org/abs/2408.05472)] [[Code](https://github.com/tpys/fuxi-weather)] — _FuXi Weather: A data-to-forecast machine learning system for global weather_
- **FengLei / 风雷**
- **VeinCast** (2026) [[Paper](https://arxiv.org/abs/2608.09286)] — _VeinCast: Physics-Guided Dynamic Field Graphs with Graph-Conditioned Fusion for Global Medium-Range Weather Forecasting_
- **UniCM** [[Code](https://github.com/tsinghua-fib-lab/UniCM-Global-Climate-Modes)]
- **AI-GAMFS** (2024) [[Paper](https://arxiv.org/abs/2412.02498)] — _Advancing global aerosol forecasting with artificial intelligence_
- **LangYa / 琅琊** (2024) [[Paper](https://arxiv.org/abs/2412.18097)] — _LangYa: Revolutionizing Cross-Spatiotemporal Ocean Forecasting_
- **FuXi-TC** (2025) [[Paper](https://arxiv.org/abs/2508.16168)] [[Code](https://github.com/tpys/fuxi-weather)] — _FuXi-TC: A generative framework integrating deep learning and physics-based models for improved tropical cyclone forecasts_
- **FuXi-SHTM** (2025) [[Paper](https://arxiv.org/abs/2504.20852)] [[Code](https://github.com/tpys/fuxi-weather)] — _Machine Learning (ML)-Physics Fusion Model Outperforms Both Physics-Only and ML-Only Models in Typhoon Predictions_
- **3DTCR** (2026) [[Paper](https://arxiv.org/abs/2603.13049)] — _3DTCR: Vortex-following generative reconstruction improves tropical cyclone intensity prediction from global AI weather forecasts_
- **FuXi-CNOPs** (2026) [[Paper](https://arxiv.org/abs/2603.26165)] [[Code](https://github.com/tpys/fuxi-weather)] — _Error Growth Dynamic and Predictability of Tropical Cyclone in Machine Learning Weather Prediction Model_
- **DaYu-TC** (2026) [[Paper](https://arxiv.org/abs/2611.15266)] — _DaYu-TC: a global-regional nested AI system for tropical cyclone forecasting_
- **Aardvark Probabilistic** (2026) [[Paper](https://arxiv.org/abs/2608.30795)] — _Uncertainty-Aware End-to-End AI Weather Forecasting: Disentangling Observation and Model Contributions_
- **RainPro-8** (2025) [[Paper](https://arxiv.org/abs/2505.10271)] — _RainPro-8: An Efficient Deep Learning Model to Estimate Rainfall Probabilities Over 8 Hours_
- **Earth-2 Medium Range / Atlas**
- **玑衡 / Jiheng**
- **WeatherDreamer** (2026) [[Paper](https://arxiv.org/abs/2611.18393)] — _WeatherDreamer: Learning a World Model from Multimodal Earth Observations_
- **AuroraChem** (2026) [[Paper](https://arxiv.org/abs/2611.24020)] — _Enabling joint chemical and meteorological data assimilation with an atmospheric foundation model_
- **Arctic E2E / 北极海冰与上层海洋端到端预报** (2026) [[Paper](https://arxiv.org/abs/2611.35016)] — _Arctic E2E: An End-to-End Framework for Forecasting Arctic Sea Ice and Upper-Ocean States from Heterogeneous Observations_
- **OCELOT FSOI / 观测驱动神经天气模型的梯度观测影响验证** (2026) [[Paper](https://arxiv.org/abs/2612.07864)] [[Code](https://github.com/NOAA-EMC/ocelot)] — _Validating Gradient-Based Observation Impact in an Observation-Driven Neural Weather Model_
- **AE-B / 自编码器流依赖背景误差协方差** (2026) [[Paper](https://arxiv.org/abs/2612.06548)] — _Autoencoder-based Background Error Covariance Model_
- **StCF / 状态校正加性台风强度预报** (2026) [[Paper](https://arxiv.org/abs/2612.06773)] — _How Anchoring Shapes Attribution in Additive Tropical-Cyclone Intensity Forecasting_
- **HealDA v2 / 观测直接同化并超越 ERA5 初始化的 AI 同化** (2026) [[Paper](https://arxiv.org/abs/2612.15734)] — _HealDA v2: Scaling AI data assimilation until it outperforms its own training target_
- **DeepAM / 风暴中心角动量场学习的台风强度预报** (2026) [[Paper](https://arxiv.org/abs/2612.16346)] [[Code](https://github.com/USTC-AI4EEE/DeepAM)] — _DeepAM: Tropical Cyclone Intensity Forecasting via Storm-Centered Angular-Momentum Field Learning_
- **RD-GNN / 观测驱动的中国城市天气与空气污染联合预报** (2026) [[Paper](https://arxiv.org/abs/2612.16758)] — _Observation-driven joint forecasts of urban weather and air pollution across China_
- **PlaSTiC / 可微大气环流模式自动生成伴随的全球 4D-Var 同化** (2026) [[Paper](https://arxiv.org/abs/2612.18269)] — _Automatic adjoints from a differentiable general circulation model enable global 4D-Var assimilation_
- **CCMT-WB / 水分平衡约束的上下文条件多模态 Transformer 多深度土壤湿度估计** (2026) [[Paper](https://arxiv.org/abs/2612.18136)] — _Context-Conditioned Multimodal Transformer With Water-Balance Dynamics for Multi-Depth Soil Moisture Estimation on a 10-m Grid_
- **HITStorm / 数据驱动嵌套模式预报热带气旋强度快速变化与内核演变** (2026) [[Paper](https://arxiv.org/abs/2612.26315)] — _Forecasting rapid intensity changes and inner-core evolution in tropical cyclones_
- **Latent-Space Diffusion DA / 条件去噪扩散的潜空间数据同化与偏差订正** (2026) [[Paper](https://arxiv.org/abs/2612.19106)] — _Latent-Space Data Assimilation and Bias Correction via a Conditional Denoising Diffusion Probabilistic Model_
- **SALAMA-EU / 机器学习雷暴指导与对流可分辨集合价值量化** (2026) [[Paper](https://arxiv.org/abs/2612.31047)] — _Machine-learning-based thunderstorm guidance from NWP: Quantification of the benefit of convection-permitting simulations_
- **Diffusion DA / 扩散生成模式加速大气资料同化的背景误差协方差估计** (2026) [[Paper](https://arxiv.org/abs/2612.38227)] — _Diffusion-based Generative Modeling for Accelerating Atmospheric Data Assimilation_

---

## Earth Observation Foundation Models / 地球观测基础模型

- **SatMAE** (2022) [[Paper](https://arxiv.org/abs/2207.08051)] — _SatMAE: Pre-training Transformers for Temporal and Multi-Spectral Satellite Imagery_
- **Prithvi-EO-1** (2023) [[Paper](https://arxiv.org/abs/2310.18660)] [[Code](https://github.com/NASA-IMPACT/Prithvi-EO-2.0)] — _Foundation Models for Generalist Geospatial Artificial Intelligence_
- **Prithvi-EO-2.0** (2024) [[Paper](https://arxiv.org/abs/2412.02732)] [[Code](https://github.com/NASA-IMPACT/Prithvi-EO-2.0)] — _Prithvi-EO-2.0: A Versatile Multi-Temporal Foundation Model for Earth Observation Applications_
- **AnySat** (2024) [[Paper](https://arxiv.org/abs/2412.14123)] — _AnySat: One Earth Observation Model for Many Resolutions, Scales, and Modalities_
- **Clay** [[Code](https://github.com/Clay-foundation/model)]
- **SkySense** (2023) [[Paper](https://arxiv.org/abs/2312.10115)] — _SkySense: A Multi-Modal Remote Sensing Foundation Model Towards Universal Interpretation for Earth Observation Imagery_
- **RingMo-Sense**
- **AlphaEarth Foundations** (2025) [[Paper](https://arxiv.org/abs/2507.22291)] — _AlphaEarth Foundations: An embedding field model for accurate and efficient global mapping from sparse label data_
- **TerraMind** (2025) [[Paper](https://arxiv.org/abs/2504.11171)] — _TerraMind: Large-Scale Generative Multimodality for Earth Observation_
- **SwinRDM** (2023) [[Paper](https://arxiv.org/abs/2306.03110)] — _SwinRDM: Integrate SwinRNN with Diffusion Model towards High-Resolution and High-Quality Weather Forecasting_
- **GeoSAE** (2026) [[Paper](https://arxiv.org/abs/2611.11398)] [[Code](https://github.com/EarthyScience/geosae)] — _Decomposing Earth Embeddings with Sparse Autoencoders_
- **HaiRuo** (2026) [[Paper](https://arxiv.org/abs/2611.14136)] [[Code](https://github.com/xkqin/HaiRuo)] — _HaiRuo: Forecasting Ocean Eddies as Fields and Objects with a Satellite-Altimetry Foundation Model_
- **DARWIN** (2026) [[Paper](https://arxiv.org/abs/2611.22496)] — _DARWIN: a Geospatial Foundation Model for Marine Intelligence_
- **SARVIA** (2026) [[Paper](https://arxiv.org/abs/2611.22273)] [[Code](https://github.com/zcablii/SARVIA)] — _SARVIA: Fast-Adapting the Strong SAR Foundation Models That Are Already in Your MLLMs_
- **EAGLE / 任意模态证据感知生成潜变量** (2026) [[Paper](https://arxiv.org/abs/2611.39279)] — _EAGLE: Evidence-Aware Generative LatEnts for Any-Modal Earth Observation_
- **EO-JEPA / 地表长时程潜空间世界模型** (2026) [[Paper](https://arxiv.org/abs/2611.41220)] — _EO-JEPA: Learning Long-Horizon Dynamics of Earth Observation_
- **HeteroMix / 元数据条件混合专家 EO 基础模型** (2026) [[Paper](https://arxiv.org/abs/2612.03257)] [[Code](https://github.com/jinsun1999/HeteroMix)] — _HeteroMix: A Metadata-Conditioned Mixture-of-Experts Foundation Model for Heterogeneous Earth Observation_
- **Pale Blue Dot on a Dime / 算力高效遥感基础模型预训练** (2026) [[Paper](https://arxiv.org/abs/2612.03025)] — _Pale Blue Dot on a Dime: Compute-Efficient Foundation Model Pretraining for Remote Sensing_
- **AlphaEarth Tree Eval / AlphaEarth 嵌入树种（属）分类评测** (2026) [[Paper](https://arxiv.org/abs/2612.07850)] — _Evaluating AlphaEarth Foundations for Tree Genus or Species Classification: Site Effects and Label Transfer_
- **COIN / TabPFN 上下文学习免训练遥感制图** (2026) [[Paper](https://arxiv.org/abs/2612.06662)] — _COIN: Training-Free Remote-Sensing Mapping From a Few Labeled Regions via TabPFN In-Context Learning_
- **TerraMoisture / TerraMind 卫星基础模型嵌入估计全球根区土壤湿度** (2026) [[Paper](https://arxiv.org/abs/2612.14734)] [[Code](https://github.com/prajzwal08/terramoisture)] — _TerraMoisture: satellite foundation-model embeddings reveal global root-zone soil moisture dynamics across space and time_
- **EO-DINO / 无标签自蒸馏的光学与雷达地球观测基础模型** (2026) [[Paper](https://arxiv.org/abs/2612.18500)] — _EO-DINO: Self-Distillation with No Labels for Earth Observation_
- **TerraWorld / 稀疏到连续地球观测的条件生成式基础模型** (2026) [[Paper](https://arxiv.org/abs/2612.20684)] — _TerraWorld: A Conditional Generative Foundation Model for Sparse-to-Continuous Earth Observation_
- **RingMo-World / 动态遥感感知、理解、预测与生成的世界模型框架** (2026) [[Paper](https://arxiv.org/abs/2612.20098)] [[Code](https://github.com/AICyberTeam/RingMo-World)] — _RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation_
- **RingMo-Embedding / 结构化时空表征学习的地球观测嵌入** (2026) [[Paper](https://arxiv.org/abs/2612.25836)] — _RingMo-Embedding: Structured Spatiotemporal Representation Learning for Earth Observation_
- **SAEarth / 稀疏表征与大语言模型智能体解释地球嵌入** (2026) [[Paper](https://arxiv.org/abs/2612.27330)] [[Code](https://github.com/ruaruaxu/saearth)] — _SAEarth: Interpreting Earth Embeddings with Sparse Representations and LLM Agents_
- **TerriFi / 可局部更新的地球领地场位置编码** (2026) [[Paper](https://arxiv.org/abs/2612.27792)] — _TerriFi: Territory Fields of the Earth_
- **AOM / 跨光谱与尺度的通用光学地球观测基础模型** (2026) [[Paper](https://arxiv.org/abs/2612.28858)] — _Towards a Universal Optical Foundation Model for Earth Observation_
- **NewOrder / 地球观测基础模型的输出敏感渐进结构化剪枝** (2026) [[Paper](https://arxiv.org/abs/2612.28965)] [[Code](https://github.com/famous-blue-raincoat/Efficient_EOFM)] — _Faster, lighter, better: compressed earth observation foundation models_
- **HierGeo / 地点感知的地球观测图文检索** (2026) [[Paper](https://arxiv.org/abs/2612.29418)] — _HierGeo: Place-Aware Image-Text Retrieval for Earth Observation_
- **IGLOO / 面向地理空间基础模型的轻量图像引导分割头** (2026) [[Paper](https://arxiv.org/abs/2612.32332)] [[Code](https://github.com/giu-guarino/IGLOO)] — _What from Tokens, Where from Pixels: A Lightweight Image-Guided Segmentation Head for Geospatial Foundation Models_
- **Mixture of Earths / 按下游任务选择层以融合地理空间基础模型** (2026) [[Paper](https://arxiv.org/abs/2612.41252)] — _Mixture of Earths: A Layer-Selection Framework for Fusing Geospatial Foundation Models_
- **OcMAE / 面向海洋生物地球化学预测的掩码自编码器** (2026) [[Paper](https://arxiv.org/abs/2612.39547)] — _OcMAE: Ocean Masked Autoencoders for Biogeochemistry Prediction_

---

## Datasets & Benchmarks / 数据集与基准

- **ERA5** — ECMWF 再分析（常用 AI 天气训练数据） [[CDS](https://cds.climate.copernicus.eu/)]
- **WeatherBench 2** — 新一代数据驱动全球天气预报基准 [[Code](https://github.com/google-research/weatherbench2)]
- **ClimateBench** — 气候模型仿真基准（见论文与社区仓库，条目随更新补充）
- **DailyWildfireCAN** — 加拿大次日野火蔓延预测数据集与基准 [[Paper](https://arxiv.org/abs/2611.14207)] [[Code](https://github.com/hagerradi/DailyWildFireCAN)]
- **Hydro-Dataset** — 北欧水文多模态开源管线与基础模型基准 [[Paper](https://arxiv.org/abs/2611.10992)]
- **HydroTuring** — 检验水文模型质量、能量与动量守恒的物理探针基准 [[Paper](https://arxiv.org/abs/2611.11563)] [[Code](https://github.com/Flood-Lab/HydroTuring)]
- **EarthVerse** — 面向动态地球系统与自然灾害的科学智能体基准，含 405 项可复现任务、199 个已记录事件与 19 类灾害 [[Paper](https://arxiv.org/abs/2608.23525)] [[Code](https://github.com/CuiZHIQ/Earth-Verse)]
- **SyntheIce** — 面向冰盖内部层重建的合成雷达图（radargram）标注基准 [[Paper](https://arxiv.org/abs/2611.14728)] [[Code](https://github.com/iharp-institute/SyntheIce-Dataset)]
- **SeasonRainBench** — 全球季节性降水（seasonal precipitation）预报基准 [[Paper](https://arxiv.org/abs/2611.22281)]
- **ESM-Bench** — 评测 AI 编码智能体（coding agents）是否理解地球系统模式（ESM）物理与代码的基准，含 Noah-MP / CLM5 / MOM6 等 6 个仓库的 60 个开发者提交任务 [[Paper](https://arxiv.org/abs/2611.28477)]
- **GFM Label-Error Benchmark / 标签误差下的地理空间基础模型基准** — 在四类经校准的空间结构化标签误差下评测 9 个编码器、6 种解码头与 10 个数据集的微调协议 [[Paper](https://arxiv.org/abs/2611.30215)]
- **ExtremePhysBench** — 评测 AI 天气模型在热浪、寒潮、强降水与登陆台风等 820 个极端事件中是否捕捉风、温、湿物理结构的基准 [[Paper](https://arxiv.org/abs/2611.35005)]
- **SciOVS** — 面向科学应用的地球观测开放词汇分割（Open-Vocabulary Segmentation）基准 [[Paper](https://arxiv.org/abs/2612.03538)]
- **ICE-T** — 整合多次机载外场试验的冰晶嵌入（ice crystal embeddings）与热力学协调数据集 [[Paper](https://arxiv.org/abs/2612.04939)]
- **StormDesk** — 在 1,433 个台风预报时次上评测零样本大语言模型（LLM）智能体相对工具与基线带来多少可用科学知识的受控评测协议 [[Paper](https://arxiv.org/abs/2612.07644)] [[Code](https://github.com/USTC-AI4EEE/StormDesk)]
- **NIMBUS** — 面向最长 6 小时降水临近预报的公开多模态基准，用于受控分析模态组合、输入上下文、融合与模型设计 [[Paper](https://arxiv.org/abs/2612.10303)]
- **GloSAR-CDC** — 全球尺度双时相 SAR 变化检测与变化描述（change captioning）联合基准，含 10,898 对 Sentinel-1 影像与 54,490 条英文变化描述 [[Paper](https://arxiv.org/abs/2612.11056)] [[Code](https://github.com/hitjiao/GloSAR-CDC)]
- **ExtremeOceanBench** — 在海洋热浪、低氧等 18 类极端事件（10,133 个时空事件对象）下评测全球海洋预报模型的基准 [[Paper](https://arxiv.org/abs/2612.26048)] [[Code](https://github.com/ziyuejiang80/ExtremeOceanBench)]
- **RedTideBench** — 西佛罗里达陆架短凯伦藻（Karenia brevis）赤潮的多源周尺度预报基准，评估学习模型相对持续性与气候态的预报技能 [[Paper](https://arxiv.org/abs/2612.19231)]
- **BloomField** — 结合可信稀疏站点与有偏卫星产品的全湖叶绿素-a（chlorophyll-a）场重建基准 [[Paper](https://arxiv.org/abs/2612.21754)]
- **EarthArena** — 基于 36 篇同行评审论文构建 129 个可执行任务，评测智能体在真实长时程地球观测科学任务中的表现 [[Paper](https://arxiv.org/abs/2612.22462)]
- **EarthDataBench** — 40 个由论文导出的可执行长时程任务，覆盖 7 个地球科学主题，评测大语言模型智能体能否产出达到专家参考质量的地球科学数据产品 [[Paper](https://arxiv.org/abs/2612.29183)]
- **ARVA** — 评估地球观测基础模型在农业部署中的地理稳健性，按源区标签、混合标签与目标区标签三种情形比较探针 [[Paper](https://arxiv.org/abs/2612.35743)] [[Code](https://github.com/akshithio/arva)]
- **EO MLLM Merging Benchmark** — 多模态大语言模型合并用于综合地球观测的基准 [[Paper](https://arxiv.org/abs/2612.36568)]
- **GEOID-Land** — 泛欧洲季节稳健土地覆盖制图数据集与基准 [[Paper](https://arxiv.org/abs/2612.38809)]
- **VegBench** — 用专家野外调查评估地理空间模型的生态分辨率，从粗类到细植被类型 [[Paper](https://arxiv.org/abs/2612.40122)]
- **OpenMapTrust** — 用地观测证据核验开放矢量地图主张的基准 [[Paper](https://arxiv.org/abs/2612.40468)]

---

## Toolkits & Platforms / 工具与平台

- **Earth2Studio** — NVIDIA AI 天气/气候工作流框架 [[Code](https://github.com/NVIDIA/earth2studio)]
- **PhysicsNeMo** — NVIDIA Physics-ML 训练与微调框架（含 CorrDiff 等组件） [[Code](https://github.com/NVIDIA/physicsnemo)]
- **WeatherNext** — Google DeepMind 天气模型开源代码集合（含 GraphCast / GenCast 等演进） [[Code](https://github.com/google-deepmind/weathernext)]
- **NeuralGCM** — Google 可微动力学 + ML 物理参数化 [[Code](https://github.com/neuralgcm/neuralgcm)]
- **ai-models (ECMWF Lab)** — 用 ECMWF 数据运行 AI 天气预报模型 [[Code](https://github.com/ecmwf-lab/ai-models)]
- **ACE (Ai2)** — Ai2 Climate Emulator 系列 [[Code](https://github.com/ai2cm/ace)]
- **Microsoft Aurora** — 地球系统预报模型实现 [[Code](https://github.com/microsoft/aurora)]
- **TorchGeo** — 地理空间数据集与预训练模型工具库 [[Code](https://github.com/torchgeo/torchgeo)]
- **PhysXAI** (2026) [[Paper](https://arxiv.org/abs/2611.15053)] — _PhysXAI: A Theoretical Framework for Diagnosing Physical Hallucinations in Weather Foundation Models_
- **AI-NWP FP16 Inference / 半精度推理** (2026) [[Paper](https://arxiv.org/abs/2611.09573)] [[Code](https://github.com/sieste/ai-nwp-fp16)] — _Half-precision inference of AI weather prediction models: negligible loss of skill at a fraction of the cost_
- **Climate-Adaptive Weather FM / 天气基础模型在线气候适配** (2026) [[Paper](https://arxiv.org/abs/2611.27605)] — _Adapting AI Weather Foundation Models to a Changing Climate_
- **Hydrostatic Adjustment & Limiters / 免训练静力调整实现多年稳定滚动** (2026) [[Paper](https://arxiv.org/abs/2611.38793)] — _Training-free hydrostatic adjustment and limiters allow stable multi-year rollouts of AI weather models_
- **CLM-JAX v3.2.46 / 可微 GPU 陆面模式** (2026) [[Paper](https://arxiv.org/abs/2611.34574)] — _CLM-JAX v3.2.46: a differentiable, GPU-accelerated land surface model numerically indistinguishable from the Community Land Model 5.0_
- **DIRA / 地球制图的智能体反馈循环** (2026) [[Paper](https://arxiv.org/abs/2612.19155)] [[Code](https://github.com/microsoft/DIRA)] — _DIRA: An Agentic Feedback Loop for Earth Mapping_
- **Feather v1.0 / 可复现地球系统模式评估与可追溯 AI 辅助解读框架** (2026) [[Paper](https://arxiv.org/abs/2612.33615)] [[Code](https://github.com/CliDyn/feather)] — _Feather v1.0: A light-weight modular framework for reproducible Earth system model evaluation and traceable AI-assisted interpretation applied to the EERIE ensemble_
- **aviary / 地理空间数据机器学习推理的模块化框架** (2026) [[Paper](https://arxiv.org/abs/2612.35014)] [[Code](https://github.com/geospaitial-lab/aviary)] — _aviary: A Modular Framework for ML Inference on Geospatial Data_
- **GeoTENET / 区分计划错误与执行错误的地理空间智能体推理** (2026) [[Paper](https://arxiv.org/abs/2612.39907)] — _GeoTENET: When Plans Meet Evidence in Geospatial Agentic Reasoning_
- **REGISTRAR / 智能体时代的多模态遥感图像配准** (2026) [[Paper](https://arxiv.org/abs/2612.40364)] — _REGISTRAR: Multimodal Remote Sensing Image Registration in the Agentic Era_

---

## Related Awesome Lists / 相关列表

- [awesome-time-series-foundation-models](https://github.com/lihuirui/awesome-time-series-foundation-models)
- [awesome-scientific-time-series-foundation-models-survey](https://github.com/lihuirui/awesome-scientific-time-series-foundation-models-survey)
- [awesome-multimodal-time-series-survey](https://github.com/lihuirui/awesome-multimodal-time-series-survey)

---

## Maintenance

- 欢迎 PR：请附可核验的 Paper / Code 链接；勿提交无法打开的 URL。
- 本仓库由例程每约 3 天增量检索一次（arXiv / GitHub），有实质更新时再推送。
- 详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## License

[CC0 1.0](LICENSE)（列表内容；各论文与代码遵循其原许可）
