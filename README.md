# Disentangled Deepfake Source Verification: Unified Formulation and Hyperbolic Embedding Framework

Code, evaluation protocols, and pretrained-model links for
"Disentangled Deepfake Source Verification: Unified Formulation and Hyperbolic Embedding Framework".

## Pilot Cross-Task Probing Experiments

## Datasets

Datasets used in this work.

| Name            | Factor   | Description                                              | Link |
|-----------------|----------|----------------------------------------------------------|------|
| 1. SpoofCeleb   | Speaker  | 2.5M+ utterances, 1,251 speakers, 23 TTS systems         | [Website](https://huggingface.co/datasets/jungjee/spoofceleb) |
| 2. MLAAD v8     | Language | 82 TTS models, 33 architectures, 38 languages            | [Website](https://deepfake-total.com/sourcetracing) |

## Proposed Evaluation Protocols

Evaluation protocols proposed in this work. Each protocol is balanced with a 1:1 ratio of positive to negative pairs.

| Name            | Source Pair | Factor Pair | #Positive Pairs | #Negative Pairs | Link |
|-----------------|-------------|-------------|-----------------|-----------------|------|
| **Speaker factor (SpoofCeleb)** | |      |                 |                 |      |
| 1. P-I-Spk      | Seen        | Same        | 9,649           | 9,649           | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_Protocals_for_Language/tree/main/pairs_protocal/Source-Speaker_evaluation_protocal) |
| 2. P-II-Spk     | Seen        | Different   | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_Protocals_for_Language/tree/main/pairs_protocal/Source-Speaker_evaluation_protocal) |
| 3. P-III-Spk    | Unseen      | Same        | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_Protocals_for_Language/tree/main/pairs_protocal/Source-Speaker_evaluation_protocal) |
| 4. P-IV-Spk     | Unseen      | Different   | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_Protocals_for_Language/tree/main/pairs_protocal/Source-Speaker_evaluation_protocal) |
| **Language factor (MLAAD)** |  |             |                 |                 |      |
| 5. P-I-Lang     | Seen        | Same        | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_Protocals_for_Language) |
| 6. P-II-Lang    | Seen        | Different   | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_Protocals_for_Language) |
| 7. P-III-Lang   | Unseen      | Same        | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_Protocals_for_Language) |
| 8. P-IV-Lang    | Unseen      | Different   | 10,000          | 10,000          | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/datasets/xxuan-speech/MLAAD_Protocals_for_Language) |

## Pretrained Nuisance Factor Encoders

All nuisance factor encoders are publicly available pretrained models and are kept frozen during training. The speaker encoders share no speakers with SpoofCeleb, and both language encoders cover all 38 languages in MLAAD.

| Name               | Factor   | #Params | Pretraining Data          | Checkpoint                         | Link |
|--------------------|----------|---------|---------------------------|------------------------------------|------|
| **Speaker encoders** |        |         |                           |                                    |      |
| 1. ECAPA-TDNN      | Speaker  | 16.0M   | VoxCeleb2, VoxBlink2      | SASV2 Baseline, Stage 1            | [GitHub](https://github.com/sasv-challenge/SASV2_Baseline) |
| 2. MFA-Conformer   | Speaker  | 22.3M   | VoxCeleb2, VoxBlink2      | SASV2 Baseline, Stage 1            | [GitHub](https://github.com/sasv-challenge/SASV2_Baseline) |
| 3. ReDimNet2       | Speaker  | 12.3M   | VoxCeleb2, VoxBlink2      | v1.0.0, `b6-vb2+vox2_v0-lm.pt`     | [GitHub](https://github.com/PalabraAI/redimnet2/releases/download/v1.0.0/b6-vb2+vox2_v0-lm.pt) |
| **Language encoders** |       |         |                           |                                    |      |
| 4. GeoLID          | Language | 1B      | 157 languages, multi-domain | `geolid_combined_shared_trainable` | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/espnet/geolid_combined_shared_trainable) |
| 5. MMS-LID         | Language | 966M    | MMS (1,400+ languages)    | `mms-lid-256` (256 languages)      | [<img src="https://huggingface.co/front/assets/huggingface_logo.svg" alt="Hugging Face" width="20"/>](https://huggingface.co/facebook/mms-lid-256) |

Encoder links accessed Sep. 21, 2026; protocol links accessed Oct. 5, 2026.

# ✍️ Citation
If you find our work helpful, please use the following citations.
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

