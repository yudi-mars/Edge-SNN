# Edge Intelligence with Spiking Neural Networks

Browse the papers by survey section. Each title links to the paper. Code links point to public implementations.

## Contents

- [Introduction](#1-introduction)
  - [Studies compared in Table 1](#studies-compared-in-table-1)
- [Fundamentals of Spiking Neural Networks](#2-fundamentals-of-spiking-neural-networks)
- [Spiking Neural Networks for Sensing Applications](#3-spiking-neural-networks-for-sensing-applications)
  - [Visual Sensing](#31-visual-sensing)
  - [Acoustic Sensing](#32-acoustic-sensing)
  - [Inertial Sensing](#33-inertial-sensing)
  - [Tactile Sensing](#34-tactile-sensing)
  - [Wireless Sensing](#35-wireless-sensing)
  - [Physiological Sensing](#36-physiological-sensing)
  - [Multimodal Sensing](#37-multimodal-sensing)
- [Spiking Neural Networks in Edge Computing](#4-spiking-neural-networks-in-edge-computing)
  - [Efficient Inference and Model Optimization](#41-efficient-inference-and-model-optimization)
  - [Hardware Deployment and System Optimization](#42-hardware-deployment-and-system-optimization)
  - [On-Device and Collaborative Learning](#43-on-device-and-collaborative-learning)
- [Security and Privacy in Spiking Neural Network Systems](#5-security-and-privacy-in-spiking-neural-network-systems)
  - [Adversarial Attacks and Robustness](#51-adversarial-attacks-and-robustness)
  - [Model and Hardware Security](#52-model-and-hardware-security)
  - [Privacy-Preserving Learning and Inference](#53-privacy-preserving-learning-and-inference)
- [Open Challenges and Future Directions](#6-open-challenges-and-future-directions)
  - [Spike Representation and Multimodal Sensing](#61-spike-representation-and-multimodal-sensing)
  - [Sensing–Computing Co-Design](#62-sensingcomputing-co-design)
  - [Cross-Platform SNN Deployment](#63-cross-platform-snn-deployment)
  - [Lifelong Learning and Adaptation of SNNs](#64-lifelong-learning-and-adaptation-of-snns)
  - [Trustworthiness of SNN-Based Edge Systems](#65-trustworthiness-of-snn-based-edge-systems)
  - [End-to-End Benchmarking of SNN-Based Edge Systems](#66-end-to-end-benchmarking-of-snn-based-edge-systems)

## 1 Introduction

- [Edge Computing with Artificial Intelligence: A Machine Learning Perspective](https://doi.org/10.1145/3555802) (**ACM Computing Surveys, 2023**).
- [Deep Learning for IoT Big Data and Streaming Analytics: A Survey](https://doi.org/10.1109/comst.2018.2844341) (**IEEE Communications Surveys & Tutorials, 2018**).
- [Privacy Techniques for Edge Computing Systems](https://doi.org/10.1109/jproc.2019.2918749) (**Proceedings of the IEEE, 2019**).
- [Edge Intelligence: The Confluence of Edge Computing and Artificial Intelligence](https://doi.org/10.1109/jiot.2020.2984887) (**IEEE Internet of Things Journal, 2020**).
- [Bottom-Up and Top-Down Approaches for the Design of Neuromorphic Processing Systems: Tradeoffs and Synergies Between Natural and Artificial Intelligence](https://doi.org/10.1109/jproc.2023.3273520) (**Proceedings of the IEEE, 2023**).
- [Spike-based dynamic computing with asynchronous sensing-computing neuromorphic chip](https://doi.org/10.1038/s41467-024-47811-6) (**Nature Communications, 2024**).
- [Advancing Neuromorphic Computing With Loihi: A Survey of Results and Outlook](https://doi.org/10.1109/jproc.2021.3067593) (**Proceedings of the IEEE, 2021**).
- [Bio-Vision-Inspired Spiking Neural Networks for Object Detection with Event Cameras](https://proceedings.mlr.press/v306/ma26x.html) (**ICML, 2026**).
- [SpikCommander: A High-performance Spiking Transformer with Multi-view Learning for Efficient Speech Command Recognition](https://doi.org/10.1609/aaai.v40i3.37194) (**AAAI, 2026**).
- [Efficient human activity recognition with spatio-temporal spiking neural networks](https://doi.org/10.3389/fnins.2023.1233037) (**Frontiers in Neuroscience, 2023**).
- [SpikeTouch: Optimizing Spike Neural Networks for Tactile Perception](https://doi.org/10.1145/3770658) (**PACM IMWUT, 2025**).
- [Spiking-Aided Neural Architecture for Efficient and Robust WiFi Sensing](https://doi.org/10.1609/aaai.v40i29.39589) (**AAAI, 2026**).
- [SpGesture: Source-Free Domain-adaptive sEMG-based Gesture Recognition with Jaccard Attentive Spiking Neural Network](https://papers.nips.cc/paper_files/paper/2024/hash/409334f42cbb57d07aa152f2d0433ec7-Abstract-Conference.html) (**NeurIPS, 2024**).
- [Spiking Neural Networks with Temporal Attention-Guided Adaptive Fusion for imbalanced Multi-modal Learning](https://doi.org/10.1145/3746027.3755622) (**ACM Multimedia, 2025**).
- [SpikeVLA: Vision-Language-Action Models with Spiking Neural Networks](https://proceedings.mlr.press/v306/song26r.html) (**ICML, 2026**).
- [HardF-SNN: Hardware-Friendly Quantization for Spiking Neural Networks with Efficient Integer-Arithmetic-Only Inference](https://doi.org/10.1609/aaai.v40i3.37174) (**AAAI, 2026**).
- [Spik4lite: Refactoring Neuromorphic Sparsity for Efficient Spiking Neural Networks on Commodity Edge Devices](https://proceedings.mlr.press/v306/she26b.html) (**ICML, 2026**). [Code](https://github.com/yongzhishe/Spik4lite)
- [EC-SNN: Splitting Deep Spiking Neural Networks for Edge Devices](https://ijcai.org/proceedings/2024/596) (**IJCAI, 2024**).
- [MASI: Memory-Adaptive Inference Framework for Spiking Neural Networks on Edge Devices](https://doi.org/10.1145/3774904.3792136) (**ACM Web Conference, 2026**).
- [NeuroRT: An Efficient Neuromorphic Processor via Synapse Compression and Dynamic Neuron Pruning](https://doi.org/10.1109/tcad.2026.3715051) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2026**).
- [Robust Selective Activation with Randomized Temporal K-Winner-Take-All in Spiking Neural Networks for Continual Learning](https://iclr.cc/virtual/2026/poster/10006915) (**ICLR, 2026**).
- [FedSNN: Training Slimmable Neural Network With Federated Learning in Edge Computing](https://doi.org/10.1109/tnet.2024.3487582) (**IEEE Transactions on Networking, 2025**).
- [Neuromorphic computing paradigms enhance robustness through spiking neural networks](https://doi.org/10.1038/s41467-025-65197-x) (**Nature Communications, 2025**). [Code](https://github.com/DingJianhao/SNNEnhancingRobustness)
- [Sneaky Spikes: Uncovering Stealthy Backdoor Attacks in Spiking Neural Networks with Neuromorphic Data](https://www.ndss-symposium.org/ndss-paper/sneaky-spikes-uncovering-stealthy-backdoor-attacks-in-spiking-neural-networks-with-neuromorphic-data/) (**NDSS Symposium, 2024**).

### Studies compared in Table 1

- [Opportunities for neuromorphic computing algorithms and applications](https://doi.org/10.1038/s43588-021-00184-y) (**Nature Computational Science, 2022**).
- [Spiking Neural Networks and Their Applications: A Review](https://doi.org/10.3390/brainsci12070863) (**Brain Sciences, 2022**).
- [Exploring Neuromorphic Computing Based on Spiking Neural Networks: Algorithms to Hardware](https://doi.org/10.1145/3571155) (**ACM Computing Surveys, 2023**).
- [Brain-Inspired Computing: A Systematic Survey and Future Trends](https://doi.org/10.1109/JPROC.2024.3429360) (**Proceedings of the IEEE, 2024**).
- [Neuromorphic computing at scale](https://doi.org/10.1038/s41586-024-08253-8) (**Nature, 2025**).
- [Event-Based Vision at the Edge: A Review](https://doi.org/10.3390/brainsci16040422) (**Brain Sciences, 2026**).
- [Neuromorphic architectures for edge-oriented spiking neural networks: A review](https://doi.org/10.1016/j.sysarc.2026.103869) (**Journal of Systems Architecture, 2026**).
- [Event-based object detection from spiking neural networks to IoT edge deployment: a systematic review](https://doi.org/10.1007/s43926-026-00473-w) (**Discover Internet of Things, 2026**).

## 2 Fundamentals of Spiking Neural Networks

- [Networks of spiking neurons: The third generation of neural network models](https://doi.org/10.1016/s0893-6080(97)00011-7) (**Neural Networks, 1997**).
- [Computing with the Leaky Integrate-and-Fire Neuron: Logarithmic Computation and Multiplication](https://doi.org/10.1162/neco.1997.9.2.305) (**Neural Computation, 1997**).
- [CLIF: Complementary Leaky Integrate-and-Fire Neuron for Spiking Neural Networks](https://proceedings.mlr.press/v235/huang24n.html) (**ICML, 2024**). [Code](https://github.com/HuuYuLong/Complementary-LIF)
- [Incorporating the Refractory Period into Spiking Neural Networks through Spike-Triggered Threshold Dynamics](https://doi.org/10.1145/3746027.3755030) (**ACM Multimedia, 2025**).
- [Certified Adversarial Robustness for Rate Encoded Spiking Neural Networks](https://iclr.cc/virtual/2024/poster/19423) (**ICLR, 2024**). [Code](https://github.com/BhaskarMukhoty/CertifiedSNN)
- [One-Spike SNN: Single-Spike Phase Coding With Base Manipulation for ANN-to-SNN Conversion Loss Minimization](https://doi.org/10.1109/tetc.2024.3386893) (**IEEE Transactions on Emerging Topics in Computing, 2025**).
- [TTFSFormer: A TTFS-based Lossless Conversion of Spiking Transformer](https://proceedings.mlr.press/v267/zhao25n.html) (**ICML, 2025**). [Code](https://github.com/ForestOnTheLand/TTFSFormer)
- [Efficiently Training Time-to-First-Spike Spiking Neural Networks from Scratch](https://proceedings.mlr.press/v306/che26a.html) (**ICML, 2026**). [Code](https://github.com/CheKaiWei/ETTFS)
- [UCF-Crime-DVS: A Novel Event-Based Dataset for Video Anomaly Detection with Spiking Neural Networks](https://doi.org/10.1609/aaai.v39i6.32705) (**AAAI, 2025**).
- [Deep Directly-Trained Spiking Neural Networks for Object Detection](https://openaccess.thecvf.com/content/ICCV2023/html/Su_Deep_Directly-Trained_Spiking_Neural_Networks_for_Object_Detection_ICCV_2023_paper.html) (**ICCV, 2023**). [Code](https://github.com/BICLab/EMS-YOLO)
- [SpikingYOLOX: Improved YOLOX Object Detection with Fast Fourier Convolution and Spiking Neural Networks](https://doi.org/10.1609/aaai.v39i2.32137) (**AAAI, 2025**).
- [LIF Recurrent Memory Enables Long-Horizon Spiking Computation](https://proceedings.mlr.press/v306/liu26do.html) (**ICML, 2026**).
- [RSNN: Recurrent Spiking Neural Networks for Dynamic Spatial-Temporal Information Processing](https://doi.org/10.1145/3664647.3680573) (**ACM Multimedia, 2024**).
- [Deep Residual Learning in Spiking Neural Networks](https://papers.nips.cc/paper_files/paper/2021/hash/afe434653a898da20044041262b3ac74-Abstract.html) (**NeurIPS, 2021**).
- [Advancing Spiking Neural Networks Toward Deep Residual Learning](https://doi.org/10.1109/tnnls.2024.3355393) (**IEEE Transactions on Neural Networks and Learning Systems, 2025**).
- [Spiking Heterogeneous Graph Attention Networks](https://doi.org/10.1609/aaai.v40i24.39068) (**AAAI, 2026**).
- [Signal-SGN: A Spiking Graph Convolutional Network for Skeleton Action Recognition via Learning Temporal-Frequency Dynamics](https://doi.org/10.1145/3746027.3755246) (**ACM Multimedia, 2025**).
- [SpikeTrack: A Spike-driven Framework for Efficient Visual Tracking](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_SpikeTrack_A_Spike-driven_Framework_for_Efficient_Visual_Tracking_CVPR_2026_paper.html) (**CVPR, 2026**).
- [Rethinking Attention in Spiking Transformers: Overcoming Density Bias with Set Similarity](https://proceedings.mlr.press/v306/lim26a.html) (**ICML, 2026**).
- [Fusing Event-based Camera and Radar for SLAM Using Spiking Neural Networks with Continual STDP Learning](https://doi.org/10.1109/icra48891.2023.10160681) (**ICRA, 2023**).
- [Acquisition of visual features through probabilistic spike-timing-dependent plasticity](https://doi.org/10.1109/ijcnn.2016.7727213) (**IJCNN, 2016**).
- [Exploring Loss Functions for Time-based Training Strategy in Spiking Neural Networks](https://papers.nips.cc/paper_files/paper/2023/hash/cde874a797a8300da693d5e412b7fdc0-Abstract-Conference.html) (**NeurIPS, 2023**).
- [Towards Memory- and Time-Efficient Backpropagation for Training Spiking Neural Networks](https://openaccess.thecvf.com/content/ICCV2023/html/Meng_Towards_Memory-_and_Time-Efficient_Backpropagation_for_Training_Spiking_Neural_Networks_ICCV_2023_paper.html) (**ICCV, 2023**).
- [Optimization Method for Surrogate Function in Spiking Neural Networks Based on Membrane Potential Distribution](https://doi.org/10.1609/aaai.v40i30.39769) (**AAAI, 2026**).
- [A²SG: Adaptive and Asymmetric Surrogate Gradients for Training Deep Spiking Neural Networks](https://proceedings.mlr.press/v306/kang26g.html) (**ICML, 2026**). [Preprint](https://arxiv.org/abs/2606.11236)
- [Learnable Surrogate Gradient for Direct Training Spiking Neural Networks](https://doi.org/10.24963/ijcai.2023/335) (**IJCAI, 2023**).
- [Distribution-Aware Multi-Granularity Phase Coding: Towards Lower Conversion Error for Spike-Driven Large Language Models](https://iclr.cc/virtual/2026/poster/10007555) (**ICLR, 2026**).
- [Temporal Weighted Encoding: Towards Maximal-Capacity Spike Coding for ANN–SNN Conversion](https://proceedings.mlr.press/v306/gu26d.html) (**ICML, 2026**).
- [LAS: Loss-less ANN-SNN Conversion for Fully Spike-Driven Large Language Models](https://doi.org/10.1609/aaai.v40i3.37151) (**AAAI, 2026**).
- [Training Spiking Neural Networks Using Lessons From Deep Learning](https://doi.org/10.1109/jproc.2023.3308088) (**Proceedings of the IEEE, 2023**).
- [TrueNorth: Design and Tool Flow of a 65 mW 1 Million Neuron Programmable Neurosynaptic Chip](https://doi.org/10.1109/tcad.2015.2474396) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2015**).

## 3 Spiking Neural Networks for Sensing Applications

### 3.1 Visual Sensing

- [Spike2Former: Efficient Spiking Transformer for High-performance Image Segmentation](https://doi.org/10.1609/aaai.v39i2.32126) (**AAAI, 2025**).
- [SDTrack: A Baseline for Event-based Tracking via Spiking Neural Networks](https://openaccess.thecvf.com/content/CVPR2026/html/Shan_SDTrack_A_Baseline_for_Event-based_Tracking_via_Spiking_Neural_Networks_CVPR_2026_paper.html) (**CVPR, 2026**).
- [SpikeVideoFormer: An Efficient Spike-Driven Video Transformer with Hamming Attention and O(T) Complexity](https://proceedings.mlr.press/v267/zou25b.html) (**ICML, 2025**).
- [SAFformer: Improving Spiking Transformer via Active Predictive Filtering](https://doi.org/10.24963/ijcai.2026/212) (**IJCAI, 2026**).
- [Lifetime estimation of events from Dynamic Vision Sensors](https://doi.org/10.1109/icra.2015.7139876) (**ICRA, 2015**).
- [SpikingResformer: Bridging ResNet and Vision Transformer in Spiking Neural Networks](https://openaccess.thecvf.com/content/CVPR2024/html/Shi_SpikingResformer_Bridging_ResNet_and_Vision_Transformer_in_Spiking_Neural_Networks_CVPR_2024_paper.html) (**CVPR, 2024**).
- [QKFormer: Hierarchical Spiking Transformer using Q-K Attention](https://papers.nips.cc/paper_files/paper/2024/hash/179f5dcdeedc149443ebd3ba70811dbd-Abstract-Conference.html) (**NeurIPS, 2024**). [Code](https://github.com/zhouchenlin2096/QKFormer)
- [SpikeTrack: A Spike-driven Framework for Efficient Visual Tracking](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_SpikeTrack_A_Spike-driven_Framework_for_Efficient_Visual_Tracking_CVPR_2026_paper.html) (**CVPR, 2026**).
- [Spiking Transformer: Introducing Accurate Addition-Only Spiking Self-Attention for Transformer](https://openaccess.thecvf.com/content/CVPR2025/html/Guo_Spiking_Transformer_Introducing_Accurate_Addition-Only_Spiking_Self-Attention_for_Transformer_CVPR_2025_paper.html) (**CVPR, 2025**).
- [Temporal-Coded Deep Spiking Neural Network with Easy Training and Robust Performance](https://doi.org/10.1609/aaai.v35i12.17329) (**AAAI, 2021**).
- [Advancing Spiking Neural Networks Toward Deep Residual Learning](https://doi.org/10.1109/tnnls.2024.3355393) (**IEEE Transactions on Neural Networks and Learning Systems, 2025**).
- [Deep Directly-Trained Spiking Neural Networks for Object Detection](https://openaccess.thecvf.com/content/ICCV2023/html/Su_Deep_Directly-Trained_Spiking_Neural_Networks_for_Object_Detection_ICCV_2023_paper.html) (**ICCV, 2023**). [Code](https://github.com/BICLab/EMS-YOLO)
- [Integer-Valued Training and Spike-driven Inference Spiking Neural Network for High-performance and Energy-efficient Object Detection](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/4704_ECCV_2024_paper.php) (**ECCV, 2024**). [Code](https://github.com/BICLab/SpikeYOLO)
- [Multi-scale full spike pattern for semantic segmentation](https://doi.org/10.1016/j.neunet.2024.106330) (**Neural Networks, 2024**).
- [Spikformer: When Spiking Neural Network Meets Transformer](https://iclr.cc/virtual/2023/poster/12139) (**ICLR, 2023**). [Code](https://github.com/ZK-Zhou/spikformer)
- [Scaling Spike-Driven Transformer With Efficient Spike Firing Approximation Training](https://doi.org/10.1109/tpami.2025.3530246) (**IEEE Transactions on Pattern Analysis and Machine Intelligence, 2025**).
- [PSSD-Transformer: Powerful Sparse Spike-Driven Transformer for Image Semantic Segmentation](https://doi.org/10.1145/3664647.3680870) (**ACM Multimedia, 2024**).
- [ReSpike: residual frames-based hybrid spiking neural networks for efficient action recognition](https://doi.org/10.1088/2634-4386/adb070) (**Neuromorphic Computing and Engineering, 2025**).
- [SFOD: Spiking Fusion Object Detector](https://openaccess.thecvf.com/content/CVPR2024/html/Fan_SFOD_Spiking_Fusion_Object_Detector_CVPR_2024_paper.html) (**CVPR, 2024**). [Code](https://github.com/yimeng-fan/SFOD)
- [EAS-SNN: End-to-End Adaptive Sampling and Representation for Event-based Detection with Recurrent Spiking Neural Networks](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/7766_ECCV_2024_paper.php) (**ECCV, 2024**).
- [CREST: An Efficient Conjointly-trained Spike-driven Framework for Event-based Object Detection Exploiting Spatiotemporal Dynamics](https://doi.org/10.1609/aaai.v39i6.32649) (**AAAI, 2025**). [Code](https://github.com/shen-aoyu/CREST)
- [Spike-driven Discrete Aggregation for Event-based Object Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Spike-driven_Discrete_Aggregation_for_Event-based_Object_Detection_CVPR_2026_paper.html) (**CVPR, 2026**).
- [Bio-Vision-Inspired Spiking Neural Networks for Object Detection with Event Cameras](https://proceedings.mlr.press/v306/ma26x.html) (**ICML, 2026**).
- [Hybrid Spiking Vision Transformer for Object Detection with Event Cameras](https://proceedings.mlr.press/v267/xu25e.html) (**ICML, 2025**).
- [Efficient Event-Based Object Detection: A Hybrid Neural Network with Spatial and Temporal Attention](https://openaccess.thecvf.com/content/CVPR2025/html/Ahmed_Efficient_Event-Based_Object_Detection_A_Hybrid_Neural_Network_with_Spatial_CVPR_2025_paper.html) (**CVPR, 2025**).
- [Spiking Transformers for Event-Based Single Object Tracking](https://openaccess.thecvf.com/content/CVPR2022/html/Zhang_Spiking_Transformers_for_Event-Based_Single_Object_Tracking_CVPR_2022_paper.html) (**CVPR, 2022**).
- [Efficient Spiking Neural Network for RGB–Event Fusion-Based Object Detection](https://doi.org/10.3390/electronics14061105) (**Electronics, 2025**).
- [Fully Spiking Neural Networks for Unified Frame-Event Object Tracking](https://papers.nips.cc/paper_files/paper/2025/hash/af752cfbdcc6fd3e4cd0eea9f1ad0fab-Abstract-Conference.html) (**NeurIPS, 2025**). [Code](https://github.com/Noctis-A/SpikeFET)
- [SSTFormer: Bridging Spiking Neural Network and Memory Support Transformer for Frame-Event Based-Recognition](https://doi.org/10.1109/tcds.2025.3568833) (**IEEE Transactions on Cognitive and Developmental Systems, 2025**).
- [LASTracker: A lightweight RGB-E tracking framework with ANN-SNN adaptive switching](https://doi.org/10.1016/j.patcog.2026.113623) (**Pattern Recognition, 2026**).
- [DSF-Net: Dynamic Sparse Fusion of Event-RGB via Spike-Triggered Attention for High-Speed Detection](https://doi.org/10.1145/3746027.3755846) (**ACM Multimedia, 2025**).

### 3.2 Acoustic Sensing

- [Global-Local Convolution with Spiking Neural Networks for Energy-efficient Keyword Spotting](https://doi.org/10.21437/interspeech.2024-642) (**Interspeech, 2024**).
- [ED-sKWS: Early-Decision Spiking Neural Networks for Rapid, and Energy-Efficient Keyword Spotting](https://doi.org/10.21437/interspeech.2024-1609) (**Interspeech, 2024**).
- [SIDC-KWS: Efficient Spiking Inception-Dilated Conformer with Self-Attention for Keyword Spotting](https://doi.org/10.21437/interspeech.2025-1607) (**Interspeech, 2025**).
- [SpikCommander: A High-performance Spiking Transformer with Multi-view Learning for Efficient Speech Command Recognition](https://doi.org/10.1609/aaai.v40i3.37194) (**AAAI, 2026**).
- [Learning Delays in Spiking Neural Networks using Dilated Convolutions with Learnable Spacings](https://iclr.cc/virtual/2024/poster/19447) (**ICLR, 2024**). [Code](https://github.com/Thvnvtos/SNN-delays)
- [Advancing spatio-temporal processing through adaptation in spiking neural networks](https://doi.org/10.1038/s41467-025-60878-z) (**Nature Communications, 2025**).
- [The Heidelberg Spiking Data Sets for the Systematic Evaluation of Spiking Neural Networks](https://doi.org/10.1109/tnnls.2020.3044364) (**IEEE Transactions on Neural Networks and Learning Systems, 2022**).
- [Complex Dynamic Neurons Improved Spiking Transformer Network for Efficient Automatic Speech Recognition](https://doi.org/10.1609/aaai.v37i1.25081) (**AAAI, 2023**).
- [IML-Spikeformer: Input-Aware Multilevel Spiking Transformer for Speech Processing](https://doi.org/10.1109/tnnls.2025.3615971) (**IEEE Transactions on Neural Networks and Learning Systems, 2026**).
- [SATRN: Spiking Audio Tagging Robust Network](https://doi.org/10.3390/electronics14040761) (**Electronics, 2025**).
- [Enhanced Multiple Sound Event Detection and Classification Using Physical Signal Properties in Recurrent Spiking Neural Networks](https://doi.org/10.1109/access.2025.3563346) (**IEEE Access, 2025**).
- [A Lightweight Convolutional Spiking Neural Network for Fires Detection Based on Acoustics](https://doi.org/10.3390/electronics13152948) (**Electronics, 2024**).
- [Spiking Neural Networks for Energy-Efficient Acoustic Emission-Based Monitoring](https://doi.org/10.1109/ojim.2024.3485618) (**IEEE Open Journal of Instrumentation and Measurement, 2024**).
- [Spike-based Neuromorphic Model for Sound Source Localization](https://papers.nips.cc/paper_files/paper/2024/hash/ce953d71deeb33d9ffa2c879b518d273-Abstract-Conference.html) (**NeurIPS, 2024**).
- [Low-power Spiking Neural Network audio source localisation using a Hilbert Transform audio event encoding scheme](https://doi.org/10.1038/s44172-025-00359-9) (**Communications Engineering, 2025**).

### 3.3 Inertial Sensing

- [Efficient human activity recognition with spatio-temporal spiking neural networks](https://doi.org/10.3389/fnins.2023.1233037) (**Frontiers in Neuroscience, 2023**).
- [Lightweight spiking neural networks for human activity recognition on resource-constrained edge wearable devices](https://doi.org/10.1038/s41598-026-70892-w) (**Scientific Reports, 2026**).
- [Evaluating Spiking Neural Network on Neuromorphic Platform For Human Activity Recognition](https://doi.org/10.1145/3594738.3611369) (**ACM ISWC, 2023**).
- [Evaluation of Encoding Schemes on Ubiquitous Sensor Signal for Spiking Neural Network](https://doi.org/10.1109/jsen.2024.3453927) (**IEEE Sensors Journal, 2024**).
- [A Compact Spiking Neural Network for Real-Time Swimming Style Recognition on Low-Power FPGA](https://doi.org/10.1007/978-3-032-29365-7_9) (**International Symposium on Applied Reconfigurable Computing, 2026**).
- [SpikePR: Position Regression With Deep Spiking Neural Network](https://doi.org/10.1109/jsen.2024.3520666) (**IEEE Sensors Journal, 2025**).
- [Spike-IMU: An Accurate and Low-power Spiking Neural Network for Pedestrian Velocity Estimation](https://doi.org/10.1109/icra57385.2026.11696650) (**ICRA, 2026**).

### 3.4 Tactile Sensing

- [G2T-SNN: Fusing Topological Graph and Gaussian Prior Spiking Neural Networks for Tactile Object Recognition](https://doi.org/10.1109/jsen.2024.3397884) (**IEEE Sensors Journal, 2024**).
- [GGT-SNN: Graph learning and Gaussian prior integrated spiking graph neural network for event-driven tactile object recognition](https://doi.org/10.1016/j.ins.2024.120998) (**Information Sciences, 2024**).
- [Partitioned Convolutional Spiking Neural Network for Tactile Object Recognition](https://doi.org/10.1007/s11063-025-11822-1) (**Neural Processing Letters, 2026**).
- [SpikeTouch: Optimizing Spike Neural Networks for Tactile Perception](https://doi.org/10.1145/3770658) (**PACM IMWUT, 2025**).
- [Simultaneous Velocity and Texture Classification from a Neuromorphic Tactile Sensor Using Spiking Neural Networks](https://doi.org/10.3390/electronics13112159) (**Electronics, 2024**).
- [Bio-Inspired spiking tactile sensing system for robust texture recognition across varying scanning speeds in passive touch](https://doi.org/10.1007/s00422-025-01012-6) (**Biological Cybernetics, 2025**).
- [Boost event-driven tactile learning with location spiking neurons](https://doi.org/10.3389/fnins.2023.1127537) (**Frontiers in Neuroscience, 2023**).
- [Touch and slippage detection in robotic hands with spiking neural networks](https://doi.org/10.1016/j.engappai.2024.108953) (**Engineering Applications of Artificial Intelligence, 2024**).
- [Neuromorphic visuotactile slip perception for robotic manipulation](https://doi.org/10.1016/j.robot.2025.105191) (**Robotics and Autonomous Systems, 2026**).
- [Type II mechanoreceptors and cuneate spiking neuronal network enable touch localization on a large-area e-skin](https://doi.org/10.1038/s42256-025-01076-w) (**Nature Machine Intelligence, 2025**).
- [Bioinspired spiking architecture enables energy constrained touch encoding](https://doi.org/10.1038/s41467-026-68858-7) (**Nature Communications, 2026**).
- [Spike‐Based Neuromorphic Hardware for Dynamic Tactile Perception with a Self‐Powered Mechanoreceptor Array](https://doi.org/10.1002/advs.202402175) (**Advanced Science, 2024**).

### 3.5 Wireless Sensing

- [BRAIN-INSPIRED SPIKING NEURAL NETWORKS FOR WI-FI BASED HUMAN ACTIVITY RECOGNITION](https://doi.org/10.5455/jjcit.71-1629096728) (**Jordanian Journal of Computers and Information Technology, 2021**).
- [Wi-Spike: A Low-power WiFi Human Multi-action Recognition Model with Spiking Neural Networks](https://arxiv.org/abs/2603.14475) (**arXiv preprint, 2026**).
- [Neuromorphic computing with hybrid CNN–Stochastic Reservoir for time series WiFi based human activity recognition](https://doi.org/10.1016/j.compeleceng.2023.108917) (**Computers and Electrical Engineering, 2023**).
- [Spiking-Aided Neural Architecture for Efficient and Robust WiFi Sensing](https://doi.org/10.1609/aaai.v40i29.39589) (**AAAI, 2026**).
- [GKR-Spike: A Cross-Attention Enhanced Hybrid SNN via Gaussian Kernel Density Estimation and Key-Residual Frames for AIoT](https://doi.org/10.3390/electronics15204725) (**Electronics, 2026**).
- [Radar-Based Hand Gesture Recognition Using Spiking Neural Networks](https://doi.org/10.3390/electronics10121405) (**Electronics, 2021**).
- [Improving the Accuracy of Spiking Neural Networks for Radar Gesture Recognition Through Preprocessing](https://doi.org/10.1109/tnnls.2021.3109958) (**IEEE Transactions on Neural Networks and Learning Systems, 2023**).
- [On the Use of Spiking Neural Networks for Ultralow-Power Radar Gesture Recognition](https://doi.org/10.1109/lmwc.2021.3125959) (**IEEE Microwave and Wireless Components Letters, 2022**).
- [Frequency Matching in Spiking Neural Networks for mmWave Sensing](https://proceedings.mlr.press/v306/liao26e.html) (**ICML, 2026**). [Code](https://github.com/yudi-mars/Soul)
- [Power-efficient gesture sensing for edge devices: mimicking fourier transforms with spiking neural networks](https://link.springer.com/article/10.1007/s10489-022-04258-w) (**Applied Intelligence, 2023**).
- [RT-SCNNs: real-time spiking convolutional neural networks for a novel hand gesture recognition using time-domain mm-wave radar data](https://doi.org/10.1017/s1759078723001575) (**International Journal of Microwave and Wireless Technologies, 2024**).
- [An Efficient Radar-Based Gesture Recognition Method Using Enhanced GMM and Hybrid SNN](https://doi.org/10.1109/jsen.2025.3543875) (**IEEE Sensors Journal, 2025**).
- [Spatiotemporal radar gesture recognition with hybrid spiking neural networks: balancing accuracy and efficiency](https://doi.org/10.1088/2634-4386/ae4648) (**Neuromorphic Computing and Engineering, 2026**).
- [NeuroRadar: A Neuromorphic Radar Sensor for Low-Power IoT Systems](https://doi.org/10.1145/3625687.3625788) (**ACM SenSys, 2023**). [CACM version](https://doi.org/10.1145/3745033)
- [High-Resolution Range Profile Target Recognition with Neuromorphic ADCs and Spiking Neural Networks](https://doi.org/10.1109/radarconf2458775.2024.10549488) (**IEEE Radar Conference, 2024**).
- [Range and angle estimation with spiking neural resonators for FMCW radar](https://doi.org/10.1088/2634-4386/adcf46) (**Neuromorphic Computing and Engineering, 2025**).
- [Energy-Efficient Neuromorphic RF Localization Using Analog Spiking Neurons](https://doi.org/10.1109/tcasai.2025.3571021) (**IEEE Transactions on Circuits and Systems for Artificial Intelligence, 2025**).
- [Neuromorphic Localization and Communication Using 5G Waveforms](https://doi.org/10.1109/ieeeconf67917.2025.11443779) (**59th Asilomar Conference on Signals, Systems, and Computers, 2025**).
- [Exploring the Potential of Spiking Neural Networks in UWB NLOS Identification](https://doi.org/10.1109/jiot.2026.3701553) (**IEEE Internet of Things Journal, 2026**).
- [Learned Spike Encoding of the Channel Response for Low-Power Environment Sensing](https://doi.org/10.1109/percomworkshops59983.2024.10502414) (**PerCom Workshops, 2024**).
- [Sparse Spike Encoding of Channel Responses for Energy Efficient Human Activity Recognition](https://doi.org/10.1109/icc59461.2026.11587852) (**IEEE ICC, 2026**).
- [Spiking-Based UAV RF Identification](https://doi.org/10.1109/lsens.2026.3725657) (**IEEE Sensors Letters, 2026**).
- [A Spiking Few-Shot Learning Framework for Drone RF Signal Recognition](https://doi.org/10.1109/tvt.2026.3696747) (**IEEE Transactions on Vehicular Technology, 2026**).
- [An Event-Based Time-Incremented SNN Architecture Supporting Energy-Efficient Device Classification](https://doi.org/10.3390/electronics14183712) (**Electronics, 2025**).

### 3.6 Physiological Sensing

- [An electronic neuromorphic system for real-time detection of high frequency oscillations (HFO) in intracranial EEG](https://doi.org/10.1038/s41467-021-23342-2) (**Nature Communications, 2021**).
- [Robust compression and detection of epileptiform patterns in ECoG using a real-time spiking neural network hardware framework](https://doi.org/10.1038/s41467-024-47495-y) (**Nature Communications, 2024**).
- [Wearable Epilepsy Seizure Detection on FPGA With Spiking Neural Networks](https://doi.org/10.1109/tbcas.2025.3575327) (**IEEE Transactions on Biomedical Circuits and Systems, 2025**).
- [PicoSleepNet: An Ultra Lightweight Sleep Stage Classification by Spike Neural Network Using Single-Channel EEG Signal](https://doi.org/10.1109/jbhi.2025.3602502) (**IEEE Journal of Biomedical and Health Informatics, 2026**).
- [A multisynaptic spiking neuron for simultaneously encoding spatiotemporal dynamics](https://doi.org/10.1038/s41467-025-62251-6) (**Nature Communications, 2025**).
- [EESCN: A novel spiking neural network method for EEG-based emotion recognition](https://doi.org/10.1016/j.cmpb.2023.107927) (**Computer Methods and Programs in Biomedicine, 2024**).
- [Fractal Spiking Neural Network Scheme for EEG-Based Emotion Recognition](https://doi.org/10.1109/jtehm.2023.3320132) (**IEEE Journal of Translational Engineering in Health and Medicine, 2024**).
- [S²M-Former: Spiking Symmetric Mixing Branchformer for Brain Auditory Attention Detection](https://papers.nips.cc/paper_files/paper/2025/hash/b8330f5b70b3c53172417deac6f057b1-Abstract-Conference.html) (**NeurIPS, 2025**). [Code](https://github.com/JackieWang9811/S2M-Former)
- [A lightweight spiking neural network for EEG-based motor imagery classification](https://doi.org/10.1016/j.neunet.2025.107741) (**Neural Networks, 2025**).
- [Physiology-Guided Spiking Neural Networks for EEG Motor-Imagery Recognition](https://doi.org/10.3390/s26227259) (**Sensors, 2026**).
- [A Scalable, Causal, and Energy Efficient Framework for Neural Decoding with Spiking Neural Networks](https://papers.nips.cc/paper_files/paper/2025/hash/47387bb0aeb97785f608c11f2f4bb091-Abstract-Conference.html) (**NeurIPS, 2025**).
- [Pretraining with Re-parametrized Self-Attention: Unlocking Generalizationin SNN-Based Neural Decoding Across Time, Brains, and Tasks](https://iclr.cc/virtual/2026/poster/10008768) (**ICLR, 2026**).
- [An asynchronous wireless network for capturing event-driven data from large populations of autonomous sensors](https://doi.org/10.1038/s41928-024-01134-y) (**Nature Electronics, 2024**).
- [A neuromorphic approach to early arrhythmia detection](https://doi.org/10.1038/s41598-025-23248-9) (**Scientific Reports, 2025**).
- [QCSNN: A Memory-Efficient Spiking Neural Network for On-Device ECG-Based Arrhythmia Detection](https://doi.org/10.1109/coins65080.2025.11125744) (**COINS, 2025**).
- [A Cascaded Quantized Spiking Neural Network for Real-Time ECG Arrhythmia Detection on Edge Hardware](https://doi.org/10.3390/s26123723) (**Sensors, 2026**).
- [A Neuromorphic Processing System With Spike-Driven SNN Processor for Wearable ECG Classification](https://doi.org/10.1109/tbcas.2022.3189364) (**IEEE Transactions on Biomedical Circuits and Systems, 2022**).
- [A neuromorphic physiological signal processing system based on VO2 memristor for next-generation human-machine interface](https://doi.org/10.1038/s41467-023-39430-4) (**Nature Communications, 2023**).
- [BioPI: An Energy Efficient and Low-Latency Neuromorphic Pipelined System With Joint Design Optimizations of Sensor-Algorithm-Processor for Wearable Healthcare](https://doi.org/10.1109/tcasai.2024.3502573) (**IEEE Transactions on Circuits and Systems for Artificial Intelligence, 2025**).
- [Neuromorphic Cardiac Sensing: A Bio-Inspired Spiking Neural Network with Sensory-Adaptive Encoding for Energy-Efficient Arrhythmia Detection from ECG and PPG Signals](https://doi.org/10.3390/biomimetics11080543) (**Biomimetics, 2026**).
- [Energy-Efficient PPG-Based Respiratory Rate Estimation Using Spiking Neural Networks](https://doi.org/10.3390/s24123980) (**Sensors, 2024**).
- [Neuromorphic Edge Computing for Biomedical Applications: Gesture Classification Using EMG Signals](https://doi.org/10.1109/jsen.2022.3194678) (**IEEE Sensors Journal, 2022**).
- [Neuromorphic Recurrent Spiking Neural Networks for EMG Gesture Classification and Low Power Implementation on Loihi](https://doi.org/10.1109/iscas46773.2023.10181510) (**IEEE ISCAS, 2023**).
- [Hardware-Based Spiking Neural Network for Real-Time Hand Gesture Recognition Using MYO Armband EMG Sensor](https://doi.org/10.1109/tce.2026.3658531) (**IEEE Transactions on Consumer Electronics, 2026**).
- [Event-Driven Implementation of a Physical Reservoir Computing Framework for Superficial EMG-Based Gesture Recognition](https://doi.org/10.1109/tai.2025.3592899) (**IEEE Transactions on Artificial Intelligence, 2026**).
- [SpGesture: Source-Free Domain-adaptive sEMG-based Gesture Recognition with Jaccard Attentive Spiking Neural Network](https://papers.nips.cc/paper_files/paper/2024/hash/409334f42cbb57d07aa152f2d0433ec7-Abstract-Conference.html) (**NeurIPS, 2024**).
- [Spiking neural network decoders of finger forces from high-density intramuscular microelectrode arrays](https://doi.org/10.1038/s41467-026-74243-1) (**Nature Communications, 2026**).
- [Event-Driven Neuromorphic Gaze Decoding via e-Skin Electrooculography](https://doi.org/10.1021/acsnano.5c19720) (**ACS Nano, 2026**).
- [Neuromorphic Energy Efficient Stress Detection System using Spiking Neural Network](https://doi.org/10.1109/iscas58744.2024.10558058) (**IEEE ISCAS, 2024**).

### 3.7 Multimodal Sensing

- [Event-Based Multimodal Spiking Neural Network with Attention Mechanism](https://doi.org/10.1109/icassp43922.2022.9746865) (**ICASSP, 2022**).
- [Human-Inspired Computing for Robust and Efficient Audio-Visual Speech Recognition](https://doi.org/10.1109/tc.2025.3582069) (**IEEE Transactions on Computers, 2025**).
- [Multi-modal spiking tensor regression network for audio-visual zero-shot learning](https://doi.org/10.1016/j.neucom.2025.129636) (**Neurocomputing, 2025**).
- [eXCube2: Explainable Brain-Inspired Spiking Neural Network Framework for Emotion Recognition from Audio, Visual and Multimodal Audio–Visual Data](https://doi.org/10.3390/biomimetics11030208) (**Biomimetics, 2026**).
- [Event-Driven Visual-Tactile Sensing and Learning for Robots](https://www.roboticsproceedings.org/rss16/p020.html) (**Robotics: Science and Systems, 2020**). [Preprint](https://arxiv.org/abs/2009.07083)
- [VT-SGN:Spiking Graph Neural Network for Neuromorphic Visual-Tactile Fusion](https://doi.org/10.1109/toh.2024.3449411) (**IEEE Transactions on Haptics, 2025**).
- [Hand-Gesture Recognition Based on EMG and Event-Based Camera Sensor Fusion: A Benchmark in Neuromorphic Computing](https://doi.org/10.3389/fnins.2020.00637) (**Frontiers in Neuroscience, 2020**).
- [Emotion recognition based on multimodal physiological signals using spiking feed-forward neural networks](https://doi.org/10.1016/j.bspc.2023.105921) (**Biomedical Signal Processing and Control, 2024**).
- [Spike-hammer: An efficient spike-driven hybrid architecture for multi-modal emotion recognition with physiological signals](https://doi.org/10.1016/j.neunet.2026.109022) (**Neural Networks, 2026**).
- [StressNet: Neuromorphic multimodal stress recognition from wearable physiological signals](https://doi.org/10.1038/s41598-026-71273-z) (**Scientific Reports, 2026**).
- [Event-Enhanced Multi-Modal Spiking Neural Network for Dynamic Obstacle Avoidance](https://doi.org/10.1145/3581783.3612147) (**ACM Multimedia, 2023**).
- [Fusing Event-based Camera and Radar for SLAM Using Spiking Neural Networks with Continual STDP Learning](https://doi.org/10.1109/icra48891.2023.10160681) (**ICRA, 2023**).
- [NeuroVIO: A Hybrid Neural Network Framework for Visual–Inertial Odometry Estimation](https://doi.org/10.1109/joe.2026.3708049) (**IEEE Journal of Oceanic Engineering, 2026**).
- [Transformer-Based Spiking Neural Networks for Multimodal Audiovisual Classification](https://doi.org/10.1109/tcds.2023.3327081) (**IEEE Transactions on Cognitive and Developmental Systems, 2024**).
- [Multimodal Spiking Neural Network With Generalized Distributive Law for Biosignal and Sensory Fusion](https://doi.org/10.1109/tbme.2026.3653109) (**IEEE Transactions on Biomedical Engineering, 2026**).
- [SCAF-Net: A spiking cross-modal attention fusion network for multimodal emotion recognition](https://doi.org/10.1016/j.bspc.2026.109684) (**Biomedical Signal Processing and Control, 2026**).
- [Spiking Neural Networks with Temporal Attention-Guided Adaptive Fusion for imbalanced Multi-modal Learning](https://doi.org/10.1145/3746027.3755622) (**ACM Multimedia, 2025**).
- [SMM Transformer: Leveraging Spiking Neural Networks for Multimodal Tasks](https://proceedings.mlr.press/v306/liang26i.html) (**ICML, 2026**).

## 4 Spiking Neural Networks in Edge Computing

### 4.1 Efficient Inference and Model Optimization

#### 4.1.1 Lightweight Architecture Design

- [From Lightweight CNNs to SpikeNets: Benchmarking Accuracy-Energy Tradeoffs with Pruned Spiking SqueezeNet](https://openaccess.thecvf.com/content/WACV2026/html/Bin_Kabir_From_Lightweight_CNNs_to_SpikeNets_Benchmarking_Accuracy-Energy_Tradeoffs_with_Pruned_WACV_2026_paper.html) (**WACV, 2026**).
- [LMUFormer: Low Complexity Yet Powerful Spiking Model With Legendre Memory Units](https://iclr.cc/virtual/2024/poster/17828) (**ICLR, 2024**). [Code](https://github.com/zeyuliu1037/LMUFormer)
- [One-step Spiking Transformer with a Linear Complexity](https://doi.org/10.24963/ijcai.2024/348) (**IJCAI, 2024**).
- [Efficient Transformer Attention for SNNs via Hadamard Simplification](https://proceedings.mlr.press/v306/jiang26an.html) (**ICML, 2026**).
- [Neural Architecture Search for Spiking Neural Networks](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/599_ECCV_2022_paper.php) (**ECCV, 2022**). [Code](https://github.com/Intelligent-Computing-Lab-Panda/Neural-Architecture-Search-for-Spiking-Neural-Networks)
- [AutoSNN: Towards Energy-Efficient Spiking Neural Networks](https://proceedings.mlr.press/v162/na22a.html) (**ICML, 2022**).
- [Differentiable hierarchical and surrogate gradient search for spiking neural networks](https://papers.nips.cc/paper_files/paper/2022/hash/9e8c2895db691eaab85af37bddee75aa-Abstract-Conference.html) (**NeurIPS, 2022**). [Code](https://github.com/Huawei-BIC/SpikeDHS)
- [ESL-SNNs: An Evolutionary Structure Learning Strategy for Spiking Neural Networks](https://doi.org/10.1609/aaai.v37i1.25079) (**AAAI, 2023**).
- [LitE-SNN: Designing Lightweight and Efficient Spiking Neural Network through Spatial-Temporal Compressive Network Search and Joint Optimization](https://doi.org/10.24963/ijcai.2024/343) (**IJCAI, 2024**).
- [Efficient spiking neural network design via neural architecture search](https://doi.org/10.1016/j.neunet.2024.106172) (**Neural Networks, 2024**).
- [Neural Architecture Search of Time-to-First-Spike-Coded Spiking Neural Networks for Efficient Eye-based Emotion Recognition](https://doi.org/10.1145/3767308.3835971) (**ACM Multimedia, 2026**).

#### 4.1.2 Structural and Activity Sparsification

- [Towards Energy Efficient Spiking Neural Networks: An Unstructured Pruning Framework](https://iclr.cc/virtual/2024/poster/18207) (**ICLR, 2024**).
- [Sparse Spiking Neural Network: Exploiting Heterogeneity in Timescales for Pruning Recurrent SNN](https://iclr.cc/virtual/2024/poster/19606) (**ICLR, 2024**).
- [Improving the Sparse Structure Learning of Spiking Neural Networks from the View of Compression Efficiency](https://iclr.cc/virtual/2025/poster/28809) (**ICLR, 2025**).
- [Towards efficient deep spiking neural networks construction with spiking activity based pruning](https://proceedings.mlr.press/v235/li24bz.html) (**ICML, 2024**).
- [QP-SNN: Quantized and Pruned Spiking Neural Networks](https://iclr.cc/virtual/2025/poster/29921) (**ICLR, 2025**).
- [EC-SNN: Splitting Deep Spiking Neural Networks for Edge Devices](https://ijcai.org/proceedings/2024/596) (**IJCAI, 2024**).
- [Activity Pruning for Efficient Spiking Neural Networks](https://papers.nips.cc/paper_files/paper/2025/hash/fa12d67b5939c37ea8a4659c31a08d2c-Abstract-Conference.html) (**NeurIPS, 2025**). [Code](https://github.com/putshua/Activity-Pruning-SNN)
- [Towards Efficient Spiking Transformer: a Token Sparsification Framework for Training and Inference Acceleration](https://proceedings.mlr.press/v235/zhuge24b.html) (**ICML, 2024**).
- [UniSparse: Combining Weight Pruning and Spike Sparsification in Spiking Neural Networks](https://proceedings.mlr.press/v306/shi26a.html) (**ICML, 2026**).

#### 4.1.3 Numerical Precision Reduction

- [Q-SNNs: Quantized Spiking Neural Networks](https://doi.org/10.1145/3664647.3681186) (**ACM Multimedia, 2024**).
- [ReverB-SNN: Reversing Bit of the Weight and Activation for Spiking Neural Networks](https://proceedings.mlr.press/v267/guo25t.html) (**ICML, 2025**).
- [QP-SNN: Quantized and Pruned Spiking Neural Networks](https://iclr.cc/virtual/2025/poster/29921) (**ICLR, 2025**).
- [S²NN: Sub-bit Spiking Neural Networks](https://papers.nips.cc/paper_files/paper/2025/hash/40cba0984b4a2fa3b9f3e1231572e128-Abstract-Conference.html) (**NeurIPS, 2025**).
- [HardF-SNN: Hardware-Friendly Quantization for Spiking Neural Networks with Efficient Integer-Arithmetic-Only Inference](https://doi.org/10.1609/aaai.v40i3.37174) (**AAAI, 2026**).
- [Are Conventional SNNs Really Efficient? A Perspective from Network Quantization](https://openaccess.thecvf.com/content/CVPR2024/html/Shen_Are_Conventional_SNNs_Really_Efficient_A_Perspective_from_Network_Quantization_CVPR_2024_paper.html) (**CVPR, 2024**).

#### 4.1.4 Temporal and Dynamic Inference Optimization

- [Towards Ultra Low Latency Spiking Neural Networks for Vision and Sequential Tasks Using Temporal Pruning](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/6421_ECCV_2022_paper.php) (**ECCV, 2022**).
- [Shrinking Your TimeStep: Towards Low-Latency Neuromorphic Object Recognition with Spiking Neural Networks](https://doi.org/10.1609/aaai.v38i10.29066) (**AAAI, 2024**).
- [A Closer Look at Knowledge Distillation in Spiking Neural Network Training](https://doi.org/10.1609/aaai.v40i3.37175) (**AAAI, 2026**).
- [Efficient ANN-Guided Distillation: Aligning Rate-based Features of Spiking Neural Networks through Hybrid Block-wise Replacement](https://openaccess.thecvf.com/content/CVPR2025/html/Yang_Efficient_ANN-Guided_Distillation_Aligning_Rate-based_Features_of_Spiking_Neural_Networks_CVPR_2025_paper.html) (**CVPR, 2025**).
- [Constructing Deep Spiking Neural Networks From Artificial Neural Networks With Knowledge Distillation](https://openaccess.thecvf.com/content/CVPR2023/html/Xu_Constructing_Deep_Spiking_Neural_Networks_From_Artificial_Neural_Networks_With_CVPR_2023_paper.html) (**CVPR, 2023**).
- [Resolving the Timestep Scaling Paradox in Spiking Neural Networks with a Timestep-Scalable Neuron Model](https://proceedings.mlr.press/v306/ye26k.html) (**ICML, 2026**).
- [Optimal ANN-SNN Conversion for High-accuracy and Ultra-low-latency Spiking Neural Networks](https://iclr.cc/virtual/2022/poster/5899) (**ICLR, 2022**). [Code](https://github.com/putshua/ANN_SNN_QCFS)
- [Converting High-Performance and Low-Latency SNNs Through Explicit Modeling of Residual Error in ANNs](https://doi.org/10.1109/tnnls.2025.3567567) (**IEEE Transactions on Neural Networks and Learning Systems, 2025**).
- [Inference-Scale Complexity in ANN-SNN Conversion for High-Performance and Low-Power Applications](https://openaccess.thecvf.com/content/CVPR2025/html/Bu_Inference-Scale_Complexity_in_ANN-SNN_Conversion_for_High-Performance_and_Low-Power_Applications_CVPR_2025_paper.html) (**CVPR, 2025**).
- [Efficient ANN-SNN Conversion with Error Compensation Learning](https://proceedings.mlr.press/v267/liu25bl.html) (**ICML, 2025**).
- [Generalized Threshold Optimization with Harmony Multi-Threshold Neurons for Accurate ANN-to-SNN Conversion](https://doi.org/10.1609/aaai.v40i3.37206) (**AAAI, 2026**).
- [Faster and Stronger: When ANN-SNN Conversion Meets Parallel Spiking Calculation](https://proceedings.mlr.press/v267/hao25c.html) (**ICML, 2025**). [Code](https://github.com/hzc1208/Parallel_Conversion)
- [SEENN: Towards Temporal Spiking Early Exit Neural Networks](https://papers.nips.cc/paper_files/paper/2023/hash/c801e68207da477bbc44182b9fac1129-Abstract-Conference.html) (**NeurIPS, 2023**).
- [Optimizing event-driven spiking neural network with regularization and cutoff](https://doi.org/10.3389/fnins.2025.1522788) (**Frontiers in Neuroscience, 2025**).
- [Knowing When to Stop: Delay-Adaptive Spiking Neural Network Classifiers With Reliability Guarantees](https://doi.org/10.1109/jstsp.2024.3431996) (**IEEE Journal of Selected Topics in Signal Processing, 2025**).
- [MASI: Memory-Adaptive Inference Framework for Spiking Neural Networks on Edge Devices](https://doi.org/10.1145/3774904.3792136) (**ACM Web Conference, 2026**).
- [MI-TRQR: Mutual Information-Based Temporal Redundancy Quantification and Reduction for Energy-Efficient Spiking Neural Networks](https://papers.nips.cc/paper_files/paper/2025/hash/dfb89b72be941eeeaeb5ee53bd3e7fc1-Abstract-Conference.html) (**NeurIPS, 2025**). [Code](https://github.com/dfxue/MI-TRQR)
- [STEG-AIW: Spatio-Temporal Gating and Adaptive-Timestep Inference for Efficient Spiking Neural Networks](https://openaccess.thecvf.com/content/WACV2026/html/Saju_STEG-AIW_Spatio-Temporal_Gating_and_Adaptive-Timestep_Inference_for_Efficient_Spiking_Neural_WACV_2026_paper.html) (**WACV, 2026**).

### 4.2 Hardware Deployment and System Optimization

#### 4.2.1 Hardware Architectures and Acceleration

- [Exploring Optimized Spiking Neural Network Architectures for Classification Tasks on Embedded Platforms](https://doi.org/10.3390/s21093240) (**Sensors, 2021**).
- [Energy efficient and low-latency spiking neural networks on embedded microcontrollers through spiking activity tuning](https://doi.org/10.1007/s00521-024-10191-5) (**Neural Computing and Applications, 2024**).
- [A Fair Energy Comparison of Spiking and Artificial Neural Networks on a General-Purpose Microcontroller](https://doi.org/10.1142/s0129065727500092) (**International Journal of Neural Systems, 2026**).
- [RV-SCNN: A RISC-V Processor With Customized Instruction Set for SNN and CNN Inference Acceleration on Edge Platforms](https://doi.org/10.1109/tcad.2024.3472293) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2025**).
- [Spike-RISC: Algorithm/ISA Co-Optimization for Efficient SNNs on RISC-V](https://doi.org/10.1109/access.2025.3577946) (**IEEE Access, 2025**).
- [Spiker: an FPGA-optimized Hardware accelerator for Spiking Neural Networks](https://doi.org/10.1109/isvlsi54635.2022.00016) (**ISVLSI, 2022**).
- [Spiker+: A Framework for the Generation of Efficient Spiking Neural Networks FPGA Accelerators for Inference at the Edge](https://doi.org/10.1109/tetc.2024.3511676) (**IEEE Transactions on Emerging Topics in Computing, 2025**).
- [A reconfigurable FPGA-based spiking neural network accelerator](https://doi.org/10.1016/j.mejo.2024.106377) (**Microelectronics Journal, 2024**).
- [SYNtzulu: A Tiny RISC-V-Controlled SNN Processor for Real-Time Sensor Data Analysis on Low-Power FPGAs](https://doi.org/10.1109/tcsi.2024.3450966) (**IEEE Transactions on Circuits and Systems I: Regular Papers, 2025**).
- [Advancing Neuromorphic Architecture Toward Emerging Spiking Neural Network on FPGA](https://doi.org/10.1109/tcad.2025.3547275) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2025**).
- [SpiNNaker: A 1-W 18-Core System-on-Chip for Massively-Parallel Neural Network Simulation](https://doi.org/10.1109/JSSC.2013.2259038) (**IEEE Journal of Solid-State Circuits, 2013**).
- [Loihi: A Neuromorphic Manycore Processor with On-Chip Learning](https://doi.org/10.1109/mm.2018.112130359) (**IEEE Micro, 2018**).
- [Darwin3: a large-scale neuromorphic chip with a novel ISA and on-chip learning](https://doi.org/10.1093/nsr/nwae102) (**National Science Review, 2024**).
- [Towards artificial general intelligence with hybrid Tianjic chip architecture](https://doi.org/10.1038/s41586-019-1424-8) (**Nature, 2019**).
- [A multisynaptic spiking neuron for simultaneously encoding spatiotemporal dynamics](https://doi.org/10.1038/s41467-025-62251-6) (**Nature Communications, 2025**).
- [DYNAP-SE2: a scalable multi-core dynamic neuromorphic asynchronous spiking neural network processor](https://doi.org/10.1088/2634-4386/ad1cd7) (**Neuromorphic Computing and Engineering, 2024**).
- [The BrainScaleS-2 Accelerated Neuromorphic System With Hybrid Plasticity](https://doi.org/10.3389/fnins.2022.795876) (**Frontiers in Neuroscience, 2022**).
- [MorphIC: A 65-nm 738k-Synapse/mm² Quad-Core Binary-Weight Digital Neuromorphic Processor With Stochastic Spike-Driven Online Learning](https://doi.org/10.1109/tbcas.2019.2928793) (**IEEE Transactions on Biomedical Circuits and Systems, 2019**).
- [μBrain: An Event-Driven and Fully Synthesizable Architecture for Spiking Neural Networks](https://doi.org/10.3389/fnins.2021.664208) (**Frontiers in Neuroscience, 2021**).
- [SNPU: An Energy-Efficient Spike Domain Deep-Neural-Network Processor With Two-Step Spike Encoding and Shift-and-Accumulation Unit](https://doi.org/10.1109/jssc.2023.3270442) (**IEEE Journal of Solid-State Circuits, 2023**).
- [SYNtzulA: Open Hardware for Near-Sensor SNN Inference](https://doi.org/10.1109/tcad.2025.3645186) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2026**).
- [Spike-based dynamic computing with asynchronous sensing-computing neuromorphic chip](https://doi.org/10.1038/s41467-024-47811-6) (**Nature Communications, 2024**).
- [A Bio-Inspired Spiking Vision Chip Based on SPAD Imaging and Direct Spike Computing for Versatile Edge Vision](https://doi.org/10.1109/jssc.2023.3340018) (**IEEE Journal of Solid-State Circuits, 2024**).
- [A 10 000-Inference/s Bio-Inspired Spiking Vision Chip Based on an End-to-End SNN Embedding Image Signal Enhancement](https://doi.org/10.1109/jssc.2025.3583310) (**IEEE Journal of Solid-State Circuits, 2026**).
- [MONETA: A Processing-In-Memory-Based Hardware Platform for the Hybrid Convolutional Spiking Neural Network With Online Learning](https://doi.org/10.3389/fnins.2022.775457) (**Frontiers in Neuroscience, 2022**).
- [A neuromorphic spiking neural network using time-to-first-spike coding scheme and analog computing in low-leakage 8T SRAM](https://doi.org/10.1109/TVLSI.2024.3368849) (**IEEE Transactions on Very Large Scale Integration (VLSI) Systems, 2024**).
- [Energy-efficient SNN Architecture using 3nm FinFET Multiport SRAM-based CIM with Online Learning](https://doi.org/10.1145/3649329.3656514) (**Proceedings of the 61st ACM/IEEE Design Automation Conference, 2024**).
- [SRAM-Based Compute-in-Memory Accelerator for Linear-decay Spiking Neural Networks](https://doi.org/10.1109/iscas66217.2026.11562209) (**IEEE ISCAS, 2026**).
- [Tempo-CIM: A RRAM compute-in-memory neuromorphic accelerator with area-efficient LIF neuron and split-train-merged-inference algorithm for edge AI applications](https://doi.org/10.1109/JETCAS.2023.3321107) (**IEEE Journal on Emerging and Selected Topics in Circuits and Systems, 2023**).
- [Mosaic: in-memory computing and routing for small-world spike-based neuromorphic systems](https://doi.org/10.1038/s41467-023-44365-x) (**Nature Communications, 2024**).
- [Multi-level, forming and filament free, bulk switching trilayer RRAM for neuromorphic computing at the edge](https://doi.org/10.1038/s41467-024-46682-1) (**Nature Communications, 2024**).
- [SpikeSim: An End-to-End Compute-in-Memory Hardware Evaluation Tool for Benchmarking Spiking Neural Networks](https://doi.org/10.1109/TCAD.2023.3274918) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2023**).

#### 4.2.2 Computation and Memory Optimization

- [Are SNNs Truly Energy-efficient? — A Hardware Perspective](https://doi.org/10.1109/icassp48485.2024.10448269) (**ICASSP, 2024**).
- [SpikeSim: An End-to-End Compute-in-Memory Hardware Evaluation Tool for Benchmarking Spiking Neural Networks](https://doi.org/10.1109/TCAD.2023.3274918) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2023**).
- [SNE: an Energy-Proportional Digital Accelerator for Sparse Event-Based Convolutions](https://doi.org/10.23919/date54114.2022.9774552) (**DATE, 2022**).
- [An Event-driven Spiking Neural Network Accelerator with On-chip Sparse Weight](https://doi.org/10.1109/iscas48785.2022.9937521) (**IEEE ISCAS, 2022**).
- [ESSA: Design of a Programmable Efficient Sparse Spiking Neural Network Accelerator](https://doi.org/10.1109/tvlsi.2022.3183126) (**IEEE Transactions on Very Large Scale Integration (VLSI) Systems, 2022**).
- [A Convolutional Spiking Neural Network Accelerator with the Sparsity-Aware Memory and Compressed Weights](https://doi.org/10.1109/asap61560.2024.00041) (**ASAP, 2024**).
- [LoAS: Fully Temporal-Parallel Dataflow for Dual-Sparse Spiking Neural Networks](https://doi.org/10.1109/micro61859.2024.00084) (**MICRO, 2024**).
- [NeuroRT: An Efficient Neuromorphic Processor via Synapse Compression and Dynamic Neuron Pruning](https://doi.org/10.1109/tcad.2026.3715051) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2026**).
- [SpinalFlow: An Architecture and Dataflow Tailored for Spiking Neural Networks](https://doi.org/10.1109/isca45697.2020.00038) (**ISCA, 2020**).
- [Reconfigurable Dataflow Optimization for Spatiotemporal Spiking Neural Computation on Systolic Array Accelerators](https://doi.org/10.1109/iccd50377.2020.00027) (**ICCD, 2020**).
- [SATO: Spiking Neural Network Acceleration via Temporal-Oriented Dataflow and Architecture](https://doi.org/10.1145/3489517.3530592) (**Design Automation Conference (DAC), 2022**).
- [SaARSP: An Architecture for Systolic-Array Acceleration of Recurrent Spiking Neural Networks](https://doi.org/10.1145/3510854) (**ACM Journal on Emerging Technologies in Computing Systems, 2022**).
- [FireFly v2: Advancing Hardware Support for High-Performance Spiking Neural Network With a Spatiotemporal FPGA Accelerator](https://doi.org/10.1109/tcad.2024.3380550) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2024**).
- [SpikeFlow: A hardware–software co-designed systolic array for spiking neural networks](https://doi.org/10.1016/j.sysarc.2025.103604) (**Journal of Systems Architecture, 2025**).
- [A power-efficient spiking convolutional neural network accelerator based on temporal parallelism and streaming dataflow](https://doi.org/10.1016/j.mejo.2025.106616) (**Microelectronics Journal, 2025**).
- [Efficient spiking convolutional neural networks accelerator with multi-structure compatibility](https://doi.org/10.3389/fnins.2025.1662886) (**Frontiers in Neuroscience, 2025**).
- [A configurable streaming spiking neural network accelerator with decoupled pixel–level and output–channel parallelism for automatic modulation classification](https://doi.org/10.3389/fnins.2026.1875437) (**Frontiers in Neuroscience, 2026**).
- [SpikingJelly: An open-source machine learning infrastructure platform for spike-based intelligence](https://doi.org/10.1126/sciadv.adi1480) (**Science Advances, 2023**). [Code](https://github.com/fangwei123456/spikingjelly)
- [Efficient execution of spiking CNNs on SNN-oriented SIMD-enhanced CPUs](https://doi.org/10.1016/j.sysarc.2026.103840) (**Journal of Systems Architecture, 2026**).
- [CyNAPSE: A Low-power Reconfigurable Neural Inference Accelerator for Spiking Neural Networks](https://doi.org/10.1007/s11265-020-01546-x) (**Journal of Signal Processing Systems, 2020**).
- [GustavSNN: Unleashing the Power of Gustavson's Algorithm on SNN Acceleration with Column-Parallel Tick-Batch Dataflow](https://doi.org/10.1109/hpca68181.2026.11408587) (**HPCA, 2026**).
- [Path-Based Multicast Routing for Network-on-Chip of the Neuromorphic Processor](https://doi.org/10.1007/s11390-022-1232-8) (**Journal of Computer Science and Technology, 2023**).
- [Hardware/Software Co-design for spike communication optimization: Leveraging neuron-level communication patterns](https://doi.org/10.1016/j.sysarc.2025.103553) (**Journal of Systems Architecture, 2025**).
- [UniSpike: Accelerating Spiking Neural Networks on Neuromorphic Systems via Eliminating Address Redundancy](https://doi.org/10.1145/3770743.3804206) (**Proceedings of the 63rd ACM/IEEE Design Automation Conference, 2026**).
- [Skydiver: A Spiking Neural Network Accelerator Exploiting Spatio-Temporal Workload Balance](https://doi.org/10.1109/tcad.2022.3158834) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2022**).
- [Bishop: Sparsified Bundling Spiking Transformers on Heterogeneous Cores with Error-constrained Pruning](https://doi.org/10.1145/3695053.3731063) (**Proceedings of the 52nd Annual International Symposium on Computer Architecture, 2025**).
- [DepAsync: An Asynchronous SNN Accelerator Based on Core-Dependency](https://doi.org/10.1109/TC.2025.3625156) (**IEEE Transactions on Computers, 2026**).

#### 4.2.3 Model Mapping and System Integration

- [Topology-Aware Mapping of Spiking Neural Network to Neuromorphic Processor](https://doi.org/10.3390/electronics11182867) (**Electronics, 2022**).
- [Hierarchical Mapping of Large-Scale Spiking Convolutional Neural Networks Onto Resource-Constrained Neuromorphic Processor](https://doi.org/10.1109/tcad.2023.3344070) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2024**).
- [SNNcut: An Efficient Partitioning Method for Large-Scale Spiking Neural Networks Using Spike-Sharing](https://doi.org/10.1109/tcad.2025.3648616) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2026**).
- [Mapping Spiking Neural Networks to Neuromorphic Hardware](https://doi.org/10.1109/tvlsi.2019.2951493) (**IEEE Transactions on Very Large Scale Integration (VLSI) Systems, 2020**).
- [Optimal Mapping of Spiking Neural Network to Neuromorphic Hardware for Edge-AI](https://doi.org/10.3390/s22197248) (**Sensors, 2022**).
- [EdgeMap: An Optimized Mapping Toolchain for Spiking Neural Network in Edge Computing](https://doi.org/10.3390/s23146548) (**Sensors, 2023**).
- [SENMap: Multi-objective dataflow mapping & synthesis for hybrid scalable neuromorphic systems](https://doi.org/10.1109/ijcnn64981.2025.11227766) (**IJCNN, 2025**).
- [StaDyn: A static-dynamic integrated evaluation framework for rapid SNN mapping](https://doi.org/10.1016/j.neucom.2026.134302) (**Neurocomputing, 2026**).
- [Programming Spiking Neural Networks on Intel's Loihi](https://doi.org/10.1109/mc.2018.157113521) (**Computer, 2018**).
- [NxTF: An API and Compiler for Deep Spiking Neural Networks on Intel Loihi](https://doi.org/10.1145/3501770) (**ACM Journal on Emerging Technologies in Computing Systems, 2022**).
- [Spiker+: A Framework for the Generation of Efficient Spiking Neural Networks FPGA Accelerators for Inference at the Edge](https://doi.org/10.1109/tetc.2024.3511676) (**IEEE Transactions on Emerging Topics in Computing, 2025**).
- [ReSNNance: an HDL generation framework for spiking neural networks](https://doi.org/10.3389/fnins.2026.1958451) (**Frontiers in Neuroscience, 2026**).
- [Neuromorphic intermediate representation: A unified instruction set for interoperable brain-inspired computing](https://doi.org/10.1038/s41467-024-52259-9) (**Nature Communications, 2024**).
- [The more the merrier: running multiple neuromorphic components on-chip for robotic control](https://doi.org/10.1088/2634-4386/ae4a47) (**Neuromorphic Computing and Engineering, 2026**).
- [A system hierarchy for brain-inspired computing](https://doi.org/10.1038/s41586-020-2782-y) (**Nature, 2020**).
- [A RISC-V based heterogeneous neuromorphic system with dynamic reconfigurable computing for edge AI](https://doi.org/10.1016/j.mejo.2025.107007) (**Microelectronics Journal, 2026**).
- [Integrated algorithm and hardware design for hybrid neuromorphic systems](https://doi.org/10.1038/s44335-025-00036-2) (**npj Unconventional Computing, 2025**).
- [Neuromorphic computing chip with spatiotemporal elasticity for multi-intelligent-tasking robots](https://doi.org/10.1126/scirobotics.abk2948) (**Science Robotics, 2022**).
- [Nengo and Low-Power AI Hardware for Robust, Embedded Neurorobotics](https://doi.org/10.3389/fnbot.2020.568359) (**Frontiers in Neurorobotics, 2020**).
- [Fully neuromorphic vision and control for autonomous drone flight](https://doi.org/10.1126/scirobotics.adi0591) (**Science Robotics, 2024**).
- [The neurobench framework for benchmarking neuromorphic computing algorithms and systems](https://doi.org/10.1038/s41467-025-56739-4) (**Nature Communications, 2025**).
- [Real-time frame- and event-based object detection with spiking neural networks on edge neuromorphic hardware: Design, deployment and benchmark](https://doi.org/10.1016/j.neucom.2026.133820) (**Neurocomputing, 2026**).

### 4.3 On-Device and Collaborative Learning

#### 4.3.1 Resource-Efficient Training

- [Efficient training of spiking neural networks with temporally-truncated local backpropagation through time](https://doi.org/10.3389/fnins.2023.1047008) (**Frontiers in Neuroscience, 2023**).
- [Towards Memory- and Time-Efficient Backpropagation for Training Spiking Neural Networks](https://openaccess.thecvf.com/content/ICCV2023/html/Meng_Towards_Memory-_and_Time-Efficient_Backpropagation_for_Training_Spiking_Neural_Networks_ICCV_2023_paper.html) (**ICCV, 2023**).
- [Spatiotemporal Decoupled Learning for Spiking Neural Networks](https://doi.org/10.1109/tnnls.2026.3671461) (**IEEE Transactions on Neural Networks and Learning Systems, 2026**).
- [Event-based backpropagation can compute exact gradients for spiking neural networks](https://doi.org/10.1038/s41598-021-91786-z) (**Scientific Reports, 2021**).
- [SparseProp: Efficient Event-Based Simulation and Training of Sparse Recurrent Spiking Neural Networks](https://papers.nips.cc/paper_files/paper/2023/hash/0b443d358a391166d1fbf551fb53de02-Abstract-Conference.html) (**NeurIPS, 2023**).
- [Online Spatio-Temporal Learning in Deep Neural Networks](https://doi.org/10.1109/tnnls.2022.3153985) (**IEEE Transactions on Neural Networks and Learning Systems, 2023**).
- [Online Training Through Time for Spiking Neural Networks](https://papers.nips.cc/paper_files/paper/2022/hash/82846e19e6d42ebfd4ace4361def29ae-Abstract-Conference.html) (**NeurIPS, 2022**). [Code](https://github.com/pkuxmq/OTTT-SNN)
- [Accurate online training of dynamical spiking neural networks through Forward Propagation Through Time](https://doi.org/10.1038/s42256-023-00650-4) (**Nature Machine Intelligence, 2023**).
- [Model-agnostic linear-memory online learning in spiking neural networks](https://doi.org/10.1038/s41467-026-68453-w) (**Nature Communications, 2026**). [Code](https://github.com/chaobrain/braintrace-snn-experiments)
- [SuperSpike: Supervised Learning in Multilayer Spiking Neural Networks](https://doi.org/10.1162/neco_a_01086) (**Neural Computation, 2018**).
- [A solution to the learning dilemma for recurrent networks of spiking neurons](https://doi.org/10.1038/s41467-020-17236-y) (**Nature Communications, 2020**).
- [S-TLLR: STDP-inspired Temporal Local Learning Rule for Spiking Neural Networks](https://openreview.net/forum?id=CNaiJRcX84) (**Transactions on Machine Learning Research, 2025**). [Preprint](https://arxiv.org/abs/2306.15220) [Code](https://github.com/mapolinario94/S-TLLR)
- [Synaptic Plasticity Dynamics for Deep Continuous Local Learning (DECOLLE)](https://doi.org/10.3389/fnins.2020.00424) (**Frontiers in Neuroscience, 2020**).
- [Efficient spiking neural network training and inference with reduced precision memory and computing](https://doi.org/10.1049/iet-cdt.2019.0115) (**IET Computers & Digital Techniques, 2019**).
- [H2Learn: High-Efficiency Learning Accelerator for High-Accuracy Spiking Neural Networks](https://doi.org/10.1109/tcad.2021.3138347) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2022**).
- [SATA: Sparsity-Aware Training Accelerator for Spiking Neural Networks](https://doi.org/10.1109/tcad.2022.3213211) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2023**).
- [SPAT: FPGA-based Sparsity-Optimized Spiking Neural Network Training Accelerator with Temporal Parallel Dataflow](https://doi.org/10.1109/iscas58744.2024.10558351) (**IEEE ISCAS, 2024**).
- [E-prop on SpiNNaker 2: Exploring online learning in spiking RNNs on neuromorphic hardware](https://doi.org/10.3389/fnins.2022.1018006) (**Frontiers in Neuroscience, 2022**).
- [The backpropagation algorithm implemented on spiking neuromorphic hardware](https://doi.org/10.1038/s41467-024-53827-9) (**Nature Communications, 2024**).

#### 4.3.2 On-Device Adaptation and Continual Learning

- [ASP: Learning to Forget With Adaptive Synaptic Plasticity in Spiking Neural Networks](https://doi.org/10.1109/jetcas.2017.2769684) (**IEEE Journal on Emerging and Selected Topics in Circuits and Systems, 2018**).
- [Spiking neural predictive coding for continually learning from data streams](https://doi.org/10.1016/j.neucom.2023.126292) (**Neurocomputing, 2023**).
- [Adaptive Synaptic Scaling in Spiking Networks for Continual Learning and Enhanced Robustness](https://doi.org/10.1109/tnnls.2024.3373599) (**IEEE Transactions on Neural Networks and Learning Systems, 2025**).
- [Context gating in spiking neural networks: Achieving lifelong learning through integration of local and global plasticity](https://doi.org/10.1016/j.knosys.2025.112999) (**Knowledge-Based Systems, 2025**).
- [Bayesian continual learning via spiking neural networks](https://doi.org/10.3389/fncom.2022.1037976) (**Frontiers in Computational Neuroscience, 2022**).
- [Astrocyte-gated multi-timescale plasticity for online continual learning in deep spiking neural networks](https://doi.org/10.3389/fnins.2025.1768235) (**Frontiers in Neuroscience, 2026**).
- [Continuous learning of spiking networks trained with local rules](https://doi.org/10.1016/j.neunet.2022.09.003) (**Neural Networks, 2022**).
- [Compressed Latent Replays for Lightweight Continual Learning on Spiking Neural Networks](https://doi.org/10.1109/isvlsi61997.2024.00052) (**ISVLSI, 2024**).
- [Enhancing Efficient Continual Learning with Dynamic Structure Development of Spiking Neural Networks](https://doi.org/10.24963/ijcai.2023/334) (**IJCAI, 2023**).
- [Similarity-based context aware continual learning for spiking neural networks](https://doi.org/10.1016/j.neunet.2024.107037) (**Neural Networks, 2025**).
- [PS-SNN: pattern separation learning for expandable spiking neural networks in class-incremental learning](https://doi.org/10.1038/s41598-026-42970-6) (**Scientific Reports, 2026**).
- [SAFA-SNN: Sparsity-Aware On-Device Few-Shot Class-Incremental Learning with Fast-Adaptive Structure of Spiking Neural Network](https://iclr.cc/virtual/2026/poster/10011088) (**ICLR, 2026**).
- [Meta-learning spiking neural networks with surrogate gradient descent](https://doi.org/10.1088/2634-4386/ac8828) (**Neuromorphic Computing and Engineering, 2022**).
- [Online Few-Shot Gesture Learning on a Neuromorphic Processor](https://doi.org/10.1109/jetcas.2020.3032058) (**IEEE Journal on Emerging and Selected Topics in Circuits and Systems, 2020**).
- [Rapid learning with phase-change memory-based in-memory computing through learning-to-learn](https://doi.org/10.1038/s41467-025-56345-4) (**Nature Communications, 2025**).
- [In-Hardware Learning of Multilayer Spiking Neural Networks on a Neuromorphic Processor](https://doi.org/10.1109/dac18074.2021.9586323) (**DAC, 2021**).
- [CLANE: Continual Learning of Actions on Neuromorphic Hardware from Event Cameras](https://link.springer.com/chapter/10.1007/978-3-032-38410-2_8) (**International Conference on Artificial Neural Networks, 2026**). [Preprint](https://arxiv.org/abs/2605.28387)

#### 4.3.3 Federated and Distributed Learning

- [Federated Neuromorphic Learning of Spiking Neural Networks for Low-Power Edge Intelligence](https://doi.org/10.1109/icassp40776.2020.9053861) (**ICASSP, 2020**).
- [Federated Learning With Spiking Neural Networks](https://doi.org/10.1109/tsp.2021.3121632) (**IEEE Transactions on Signal Processing, 2021**).
- [Lead federated neuromorphic learning for wireless edge artificial intelligence](https://doi.org/10.1038/s41467-022-32020-w) (**Nature Communications, 2022**).
- [Efficient Federated Learning With Spike Neural Networks for Traffic Sign Recognition](https://doi.org/10.1109/tvt.2022.3178808) (**IEEE Transactions on Vehicular Technology, 2022**).
- [Federated learning for spiking neural networks by hint-layer knowledge distillation](https://doi.org/10.1016/j.asoc.2024.111901) (**Applied Soft Computing, 2024**).
- [BKT-DSNN: Communication efficient spiking neural network federated learning based on dynamic model assignment](https://doi.org/10.1016/j.neucom.2026.133111) (**Neurocomputing, 2026**).
- [The Robustness of Spiking Neural Networks in Communication and its Application towards Network Efficiency in Federated Learning](https://doi.org/10.1109/ipccc59868.2024.10850123) (**IPCCC, 2024**).
- [Sparsified Federated Learning With Spiking Neural Networks: Resistance Against Byzantine Attacks While Lowering Communication Traffics](https://doi.org/10.1109/vtc2025-spring65109.2025.11174863) (**IEEE VTC-Spring, 2025**).
- [Efficient asynchronous federated neuromorphic learning of spiking neural networks](https://doi.org/10.1016/j.neucom.2023.126686) (**Neurocomputing, 2023**).
- [Exploiting Label Skewness for Spiking Neural Networks in Federated Learning](https://doi.org/10.24963/ijcai.2025/767) (**IJCAI, 2025**).
- [Federated Learning with Spiking Neural Networks in Heterogeneous Systems](https://doi.org/10.1109/isvlsi59464.2023.10238618) (**ISVLSI, 2023**).
- [An energy-efficient spike-driven wireless federated learning framework for non-IID data](https://doi.org/10.1016/j.comnet.2026.112447) (**Computer Networks, 2026**).
- [HFedSNN: Efficient Hierarchical Federated Learning using Spiking Neural Networks](https://doi.org/10.1145/3616390.3618288) (**Proceedings of the Int'l ACM Symposium on Mobility Management and Wireless Access, 2023**).
- [Distributed neuromorphic computing with temporal co-optimization of spiking dynamics](https://doi.org/10.1016/j.future.2026.108805) (**Future Generation Computer Systems, 2027**).
- [ECC-SNN: Cost-Effective Edge-Cloud Collaboration for Spiking Neural Networks](https://doi.org/10.24963/ijcai.2025/768) (**IJCAI, 2025**).
- [An effective scheduling method for SNN–LM collaborative inference in resource-constrained edge environment](https://doi.org/10.1016/j.sysarc.2026.104059) (**Journal of Systems Architecture, 2026**).
- [Federated training of spiking neural networks on edge hardware for audio processing](https://doi.org/10.3389/fnins.2026.1827009) (**Frontiers in Neuroscience, 2026**).
- [A highly energy-efficient multi-core neuromorphic architecture for training deep spiking neural networks](https://doi.org/10.1038/s41467-026-70586-x) (**Nature Communications, 2026**).

## 5 Security and Privacy in Spiking Neural Network Systems

### 5.1 Adversarial Attacks and Robustness

- [A Comprehensive Analysis on Adversarial Robustness of Spiking Neural Networks](https://doi.org/10.1109/ijcnn.2019.8851732) (**IJCNN, 2019**).
- [Inherent Adversarial Robustness of Deep Spiking Neural Networks: Effects of Discrete Input Encoding and Non-Linear Activations](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/6748_ECCV_2020_paper.php) (**ECCV, 2020**).
- [Exploring Adversarial Attack in Spiking Neural Networks With Spike-Compatible Gradient](https://doi.org/10.1109/tnnls.2021.3106961) (**IEEE Transactions on Neural Networks and Learning Systems, 2023**).
- [SNN-RAT: Robustness-enhanced Spiking Neural Network through Regularized Adversarial Training](https://papers.nips.cc/paper_files/paper/2022/hash/9cf904c86cc5f9ac95646c07d2cfa241-Abstract-Conference.html) (**NeurIPS, 2022**).
- [Attacking the spike: On the security of spiking neural networks to adversarial examples](https://doi.org/10.1016/j.neucom.2025.131506) (**Neurocomputing, 2025**).
- [Towards Reliable Evaluation of Adversarial Robustness for Spiking Neural Networks](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Towards_Reliable_Evaluation_of_Adversarial_Robustness_for_Spiking_Neural_Networks_CVPR_2026_paper.html) (**CVPR, 2026**). [Code](https://github.com/craree/ASSG-SNNs-Robustness-Evaluation)
- [Adversarial attacks on spiking convolutional neural networks for event-based vision](https://doi.org/10.3389/fnins.2022.1068193) (**Frontiers in Neuroscience, 2022**).
- [Exploring Vulnerabilities in Spiking Neural Networks: Direct Adversarial Attacks on Raw Event Data](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/9164_ECCV_2024_paper.php) (**ECCV, 2024**).
- [Raw event-based adversarial attacks for Spiking Neural Networks with configurable latencies](https://doi.org/10.1016/j.neunet.2025.108026) (**Neural Networks, 2026**).
- [Threaten Spiking Neural Networks through Combining Rate and Temporal Information](https://iclr.cc/virtual/2024/poster/17437) (**ICLR, 2024**). [Code](https://github.com/hzc1208/HART_Attack)
- [Time Is All It Takes: Spike-Retiming Attacks on Event-Driven Spiking Neural Networks](https://iclr.cc/virtual/2026/poster/10008650) (**ICLR, 2026**).
- [Enhancing Adversarial Robustness in SNNs with Sparse Gradients](https://proceedings.mlr.press/v235/liu24f.html) (**ICML, 2024**).
- [Robust Stable Spiking Neural Networks](https://proceedings.mlr.press/v235/ding24e.html) (**ICML, 2024**).
- [Adversarially Robust Spiking Neural Networks Through Conversion](https://openreview.net/forum?id=I8FMYa2BdP) (**Transactions on Machine Learning Research, 2024**). [Preprint](https://arxiv.org/abs/2311.09266)
- [Adversarially Robust Spiking Neural Networks with Sparse Connectivity](https://proceedings.mlr.press/v280/schmolli25a.html) (**Conference on Parsimony and Learning, 2025**). [Preprint](https://arxiv.org/abs/2505.15833)
- [Random heterogeneous spiking neural network for adversarial defense](https://doi.org/10.1016/j.isci.2025.112660) (**iScience, 2025**).
- [Robust Spiking Neural Networks Against Adversarial Attacks](https://iclr.cc/virtual/2026/poster/10007241) (**ICLR, 2026**).
- [A robust defense for spiking neural networks against adversarial examples via input filtering](https://doi.org/10.1016/j.sysarc.2024.103209) (**Journal of Systems Architecture, 2024**).

### 5.2 Model and Hardware Security

- [Sneaky Spikes: Uncovering Stealthy Backdoor Attacks in Spiking Neural Networks with Neuromorphic Data](https://www.ndss-symposium.org/ndss-paper/sneaky-spikes-uncovering-stealthy-backdoor-attacks-in-spiking-neural-networks-with-neuromorphic-data/) (**NDSS Symposium, 2024**).
- [Data poisoning-based backdoor attacks against supervised learning rules of Spiking Neural Networks](https://doi.org/10.1016/j.sysarc.2026.103731) (**Journal of Systems Architecture, 2026**).
- [Time-Distributed Backdoor Attacks on Federated Spiking Learning](https://link.springer.com/chapter/10.1007/978-3-032-07884-1_1) (**European Symposium on Research in Computer Security, 2025**). [Preprint](https://arxiv.org/abs/2402.02886)
- [Spikewhisper: Temporal Spike Backdoor Attacks on Federated Neuromorphic Learning over Low-Power Devices](https://link.springer.com/chapter/10.1007/978-981-96-7005-5_17) (**International Conference on Neural Information Processing, 2024**). [Preprint](https://arxiv.org/abs/2403.18607)
- [Unsupervised Backdoor Detection and Mitigation for Spiking Neural Networks](https://doi.org/10.1109/raid67961.2025.00025) (**RAID, 2025**).
- [HS-FP and SS-FP: Fine-Pruning-Based Backdoor Elimination for Spiking Neural Networks on Neuromorphic Event Data](https://doi.org/10.3390/electronics15050937) (**Electronics, 2026**).
- [Fast and Effective Backdoor Removal in Federated Spiking Neural Networks via Temporal Synaptic Sanitization](https://doi.org/10.3390/electronics15132904) (**Electronics, 2026**).
- [Watermarking Neuromorphic Brains: Intellectual Property Protection in Spiking Neural Networks](https://doi.org/10.1109/icons62911.2024.00050) (**ICONS, 2024**).
- [MeMark: Membrane-Space Watermarking for Spiking Neural Networks](https://arxiv.org/abs/2608.25738) (**arXiv preprint, 2026**).
- [SNNGX: Securing Spiking Neural Networks with Genetic XOR Encryption on RRAM-based Neuromorphic Accelerator](https://doi.org/10.1145/3676536.3676727) (**Proceedings of the 43rd IEEE/ACM International Conference on Computer-Aided Design, 2024**).
- [SCANN: Side Channel Analysis of Spiking Neural Networks](https://doi.org/10.3390/cryptography7020017) (**Cryptography, 2023**).
- [Side-Channel Analysis of Integrate-and-Fire Neurons Within Spiking Neural Networks](https://doi.org/10.1109/tcsi.2024.3470135) (**IEEE Transactions on Circuits and Systems I: Regular Papers, 2025**).
- [Invited Paper: Side Channel Vulnerability Analysis of Flexible Neuromorphic Circuits](https://doi.org/10.1109/ICCAD66269.2025.11240706) (**IEEE/ACM International Conference on Computer Aided Design, 2025**).
- [LeakSEAL: Power Side-Channel Leakage Analysis and Mitigation for Secure Edge AI Learning](https://doi.org/10.1145/3787109.3816388) (**Great Lakes Symposium on VLSI, 2026**).
- [Fault Injection Attacks in Spiking Neural Networks and Countermeasures](https://doi.org/10.3389/fnano.2021.801999) (**Frontiers in Nanotechnology, 2022**).
- [Input-Triggered Hardware Trojan Attack on Spiking Neural Networks](https://doi.org/10.1109/host64725.2025.11050044) (**HOST, 2025**).

### 5.3 Privacy-Preserving Learning and Inference

- [Are Neuromorphic Architectures Inherently Privacy-preserving? An Exploratory Study](https://doi.org/10.56553/popets-2025-0060) (**Proceedings on Privacy Enhancing Technologies, 2025**).
- [On the Privacy Risks of Spiking Neural Networks: A Membership Inference Analysis](https://proceedings.mlr.press/v286/guan25a.html) (**Conference on Uncertainty in Artificial Intelligence, 2025**). [Preprint](https://arxiv.org/abs/2502.13191)
- [PrivateSNN: Privacy-Preserving Spiking Neural Networks](https://doi.org/10.1609/aaai.v36i1.20005) (**AAAI, 2022**).
- [Encrypted Spiking Neural Networks Based on Adaptive Differential Privacy Mechanism](https://doi.org/10.3390/e27040333) (**Entropy, 2025**).
- [Relevance-based adaptive differential private spiking neural networks](https://doi.org/10.1016/j.eswa.2025.129934) (**Expert Systems with Applications, 2026**).
- [Towards Privacy-Preserving Federated Neuromorphic Learning via Spiking Neuron Models](https://doi.org/10.3390/electronics12183984) (**Electronics, 2023**).
- [PriSparK: Privacy-Preserving and Communication-Efficient Federated Spiking Neural Learning via Event-Sparse Adaptive Aggregation](https://doi.org/10.3390/electronics15153311) (**Electronics, 2026**).
- [On The Sensitivity of Firing Rate-Based Federated Spiking Neural Networks to Differential Privacy](https://doi.org/10.1109/icassp55912.2026.11462841) (**ICASSP, 2026**).
- [A Homomorphic Encryption Framework for Privacy-Preserving Spiking Neural Networks](https://doi.org/10.3390/info14100537) (**Information, 2023**).
- [SpyKing—Privacy-preserving framework for Spiking Neural Networks](https://doi.org/10.3389/fnins.2025.1551143) (**Frontiers in Neuroscience, 2025**).
- [PrivSpike: A Privacy-Preserving Inference Framework for Deep Spiking Neural Networks Using Homomorphic Encryption](https://link.springer.com/chapter/10.1007/978-3-032-32575-4_7) (**International Conference on Applied Cryptography and Network Security, 2026**). [Preprint](https://arxiv.org/abs/2510.03995)

## 6 Open Challenges and Future Directions

### 6.1 Spike Representation and Multimodal Sensing

- [Event-Based Vision: A Survey](https://doi.org/10.1109/tpami.2020.3008413) (**IEEE Transactions on Pattern Analysis and Machine Intelligence, 2022**).
- [Multisensory Neuromorphic Devices: From Physics to Integration](https://doi.org/10.1007/s40820-025-01940-9) (**Nano-Micro Letters, 2026**).

### 6.2 Sensing–Computing Co-Design

- [Are SNNs Truly Energy-efficient? — A Hardware Perspective](https://doi.org/10.1109/icassp48485.2024.10448269) (**ICASSP, 2024**).
- [SpikeSim: An End-to-End Compute-in-Memory Hardware Evaluation Tool for Benchmarking Spiking Neural Networks](https://doi.org/10.1109/TCAD.2023.3274918) (**IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems, 2023**).
- [Spike-based dynamic computing with asynchronous sensing-computing neuromorphic chip](https://doi.org/10.1038/s41467-024-47811-6) (**Nature Communications, 2024**).

### 6.3 Cross-Platform SNN Deployment

- [Neuromorphic intermediate representation: A unified instruction set for interoperable brain-inspired computing](https://doi.org/10.1038/s41467-024-52259-9) (**Nature Communications, 2024**).

### 6.4 Lifelong Learning and Adaptation of SNNs

- [A survey and perspective on neuromorphic continual learning systems](https://doi.org/10.3389/fnins.2023.1149410) (**Frontiers in Neuroscience, 2023**).
- [Compressed Latent Replays for Lightweight Continual Learning on Spiking Neural Networks](https://doi.org/10.1109/isvlsi61997.2024.00052) (**ISVLSI, 2024**).
- [Exploiting Label Skewness for Spiking Neural Networks in Federated Learning](https://doi.org/10.24963/ijcai.2025/767) (**IJCAI, 2025**).

### 6.5 Trustworthiness of SNN-Based Edge Systems

- [Sneaky Spikes: Uncovering Stealthy Backdoor Attacks in Spiking Neural Networks with Neuromorphic Data](https://www.ndss-symposium.org/ndss-paper/sneaky-spikes-uncovering-stealthy-backdoor-attacks-in-spiking-neural-networks-with-neuromorphic-data/) (**NDSS Symposium, 2024**).
- [Time Is All It Takes: Spike-Retiming Attacks on Event-Driven Spiking Neural Networks](https://iclr.cc/virtual/2026/poster/10008650) (**ICLR, 2026**).
- [Are Neuromorphic Architectures Inherently Privacy-preserving? An Exploratory Study](https://doi.org/10.56553/popets-2025-0060) (**Proceedings on Privacy Enhancing Technologies, 2025**).
- [On the Privacy Risks of Spiking Neural Networks: A Membership Inference Analysis](https://proceedings.mlr.press/v286/guan25a.html) (**Conference on Uncertainty in Artificial Intelligence, 2025**). [Preprint](https://arxiv.org/abs/2502.13191)

### 6.6 End-to-End Benchmarking of SNN-Based Edge Systems

- [Are SNNs Truly Energy-efficient? — A Hardware Perspective](https://doi.org/10.1109/icassp48485.2024.10448269) (**ICASSP, 2024**).
- [The neurobench framework for benchmarking neuromorphic computing algorithms and systems](https://doi.org/10.1038/s41467-025-56739-4) (**Nature Communications, 2025**).
