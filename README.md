# Disentangled Deepfake Source Verification:<br>Unified Formulation and Hyperbolic Embedding Framework

<p align="center">
  <img src="https://img.shields.io/badge/Submitted%20to-IEEE%20TASLP-blue" alt="Submitted to IEEE TASLP"/>
  <a href="https://arxiv.org/abs/2612.17114"><img src="https://img.shields.io/badge/arXiv-2612.17114-b31b1b" alt="arXiv"/></a>
  <a href="https://huggingface.co/datasets/xxuan-speech/SpoofCeleb_spk_protocal"><img src="https://img.shields.io/badge/HuggingFace-SpoofCeleb%20Protocols-FFD21E?logo=huggingface&logoColor=black" alt="SpoofCeleb protocols on Hugging Face"/></a>
  <a href="https://huggingface.co/datasets/xxuan-speech/MLAAD_lang_protocal"><img src="https://img.shields.io/badge/HuggingFace-MLAAD%20Protocols-FFD21E?logo=huggingface&logoColor=black" alt="MLAAD protocols on Hugging Face"/></a>
</p>

## 🎯 Task Overview

<p align="center">
  <img src="Fig/fig1_task_overview.png" width="60%" alt="Fig. 1"/>
</p>


🖼️ **Fig. 1.** Illustration of the speech deepfake source verification system (top) and nuisance factor entanglement problem (bottom). (a) Entangled space clusters by nuisance factor, separating same-source utterances. (b) Disentangled space clusters by source generator, enabling correct verification.

## 🔍 Pilot Cross-Task Probing Experiments

<p align="center">
  <img src="Fig/table1_pilot.png" width="85%" alt="Table I"/>
</p>

## 🧩 Proposed Framework

<p align="center">
  <img src="Fig/fig2_main_framework.png" width="100%" alt="Fig. 2"/>
</p>

🏗️ **Fig. 2.** Overview of the proposed hyperbolic embedding framework at the training stage, comprising ① nuisance factor encoders (either speaker or language), ② dual-level disentanglement, ③ Riemannian projector, ④ RAM loss function, ⑤ training objective with progressive curriculum, and ⑥ Riemannian optimizer. The inference stage is much simplified, with no need for frozen nuisance encoders, which ensures low computational complexity.

<p align="center">
  <img src="Fig/fig3_dual_level.png" width="90%" alt="Fig. 3"/>
</p>

🧲 **Fig. 3.** Proposed dual-level disentanglement. (a) Sample-level squared cosine orthogonality: Eq. (9) drives each embedding pair (v_b, ψ_b) toward a right angle (θ = 90°, cos²θ = 0). (b) Batch-level cross-correlation regularization: Eq. (11) suppresses all entries of the cross-correlation matrix, illustrated by reduced color intensity from left to right. Darker purple cells denote stronger entanglement between source and nuisance dimensions.

## 📊 Datasets

Datasets used in this work.

| Name            | Factor   | Description                                              | Link |
|-----------------|----------|----------------------------------------------------------|------|
| 1. SpoofCeleb   | 🗣️ Speaker  | 2.5M+ utterances, 1,251 speakers, 23 TTS systems         | [Website](https://huggingface.co/datasets/jungjee/spoofceleb) |
| 2. MLAAD v8     | 🌐 Language | 82 TTS models, 33 architectures, 38 languages            | [Website](https://deepfake-total.com/sourcetracing) |

## 📋 Proposed Evaluation Protocols

Evaluation protocols proposed in this work. Each protocol is balanced with a 1:1 ratio of positive to negative pairs.

| Name            | Source Pair | Factor Pair | #Positive Pairs | #Negative Pairs | Link |
|-----------------|-------------|-------------|-----------------|-----------------|------|
| 🗣️ **Speaker factor (SpoofCeleb)** | |      |                 |                 |      |
| 1. P-I-Spk      | Seen        | Same        | 9,649           | 9,649           | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/SpoofCeleb_spk_protocal) |
| 2. P-II-Spk     | Seen        | Different   | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/SpoofCeleb_spk_protocal) |
| 3. P-III-Spk    | Unseen      | Same        | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/SpoofCeleb_spk_protocal) |
| 4. P-IV-Spk     | Unseen      | Different   | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/SpoofCeleb_spk_protocal) |
| 🌐 **Language factor (MLAAD)** |  |             |                 |                 |      |
| 5. P-I-Lang     | Seen        | Same        | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_lang_protocal) |
| 6. P-II-Lang    | Seen        | Different   | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_lang_protocal) |
| 7. P-III-Lang   | Unseen      | Same        | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_lang_protocal) |
| 8. P-IV-Lang    | Unseen      | Different   | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_lang_protocal) |

## 🧊 Pretrained Nuisance Factor Encoders

All nuisance factor encoders are publicly available pretrained models and are kept frozen during training. The speaker encoders share no speakers with SpoofCeleb, and both language encoders cover all 38 languages in MLAAD.

| Name               | Factor   | #Params | Pretraining Data          | Checkpoint                         | Link |
|--------------------|----------|---------|---------------------------|------------------------------------|------|
| 🗣️ **Speaker encoders** |        |         |                           |                                    |      |
| 1. ECAPA-TDNN      | Speaker  | 16.0M   | VoxCeleb2, VoxBlink2      | SASV2 Baseline, Stage 1            | [GitHub](https://github.com/sasv-challenge/SASV2_Baseline) |
| 2. MFA-Conformer   | Speaker  | 22.3M   | VoxCeleb2, VoxBlink2      | SASV2 Baseline, Stage 1            | [GitHub](https://github.com/sasv-challenge/SASV2_Baseline) |
| 3. ReDimNet2       | Speaker  | 12.3M   | VoxCeleb2, VoxBlink2      | v1.0.0, `b6-vb2+vox2_v0-lm.pt`     | [GitHub](https://github.com/PalabraAI/redimnet2/releases/download/v1.0.0/b6-vb2+vox2_v0-lm.pt) |
| 🌐 **Language encoders** |       |         |                           |                                    |      |
| 4. GeoLID          | Language | 1B      | 157 languages, multi-domain | `geolid_combined_shared_trainable` | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/espnet/geolid_combined_shared_trainable) |
| 5. MMS-LID         | Language | 966M    | MMS (1,400+ languages)    | `mms-lid-256` (256 languages)      | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/facebook/mms-lid-256) |

Encoder links accessed Sep. 21, 2026; protocol links accessed Oct. 5, 2026.

## 📈 Experimental Analysis

<p align="center">
  <img src="Fig/fig4_lang_rose.png" width="60%" alt="Fig. 4"/>
</p>

🌍 **Fig. 4.** The polar bar chart shows the EER (%) across nine languages and three language families in the proposed evaluation sets defined in Table IV.

<p align="center">
  <img src="Fig/fig5_sensitivity.png" width="100%" alt="Fig. 5"/>
</p>

🎛️ **Fig. 5.** Parameter sensitivity of CurDis-RAM on the unseen-source sets (P-III-Spk, P-IV-Spk, P-III-Lang, and P-IV-Lang), with models selected on dev sets via grid search: (a) Curvature c, (b) Distance scale factor τ, (c) Geodesic distance margin δ, (d) Disentanglement weight γ, and (e) Max curriculum weight β<sub>max</sub>. Stars mark the selected values, which achieve the lowest EER.

<p align="center">
  <img src="Fig/fig6_invariance.png" width="75%" alt="Fig. 6"/>
</p>

🔬 **Fig. 6.** Sliding-window similarity scores under changing speaker (a), language (b), and source (c). Each panel shows spectrogram (top) and scores (4 s window, 0.5 s hop) against a reference utterance from the source of the first segment (bottom), for AAM (dashed) and CurDis-RAM (solid). The sources are MQTTS (A15) in (a), Bark in (b), and MQTTS (A15) followed by VALL-E (A16) and GradTTS with HiFiGAN (A17) in (c).

# ✍️ Citation
🙏 If you find our work helpful, please use the following citations.
```  
@misc{xuan2026disentangleddeepfakesourceverification,
      title={Disentangled Deepfake Source Verification: Unified Formulation and Hyperbolic Embedding Framework}, 
      author={Xi Xuan and Tomi H. Kinnunen},
      year={2026},
      eprint={2612.17114},
      archivePrefix={arXiv},
      primaryClass={eess.AS},
      url={https://arxiv.org/abs/2612.17114}, 
}
```
