# SelFoley

**Turning Audio-Conditioned Video-to-Audio Models into Text-Guided Source Selectors**

ICLR 2027

HaeJun Yoo, Danni Shen, Gwangwoong Park, Doeun Jeong, Insung Lee, Taeyoung Jeong, Myoung-Wan Koo, Du-Seong Chang

Sogang University, Republic of Korea

[Listen to examples](https://sel-foley.github.io/) · [Release status](#release-status) · [Citation](#citation)

Given a silent video of a basketball game, can a model generate the whistle without the crowd or the bouncing ball? SelFoley uses a short text description to select which sound to generate. At inference, it needs only the silent video and the description.

## Release status

| Resource | Availability |
| --- | --- |
| Audiovisual examples | [Project page](https://sel-foley.github.io/) |
| Paper | Accepted at ICLR 2027. The arXiv link will be added here. |
| SelFoley v2 checkpoint | Planned as the first public checkpoint. Weights are not available yet. |
| StemFoleyDB-3.3K | Access instructions and split information pending. |

## SelFoley v2

**SelFoley v2 is the default for the upcoming public release.** We expanded and refined the training data and retrained the Clean Source Isolation Operator (CSIO). The model architecture, training objective, optimizer settings, training schedule, and checkpoint selection rule are unchanged. We use the same frozen ControlFoley generator and the same inference settings as in the paper. The default configuration uses neither SyncAdapt nor CLIP-based temporal post-processing.

The ICLR 2027 results were obtained with the original SelFoley (v1), trained on StemFoleyDB-3.3K. They are not results for v2.

## How it works

ControlFoley normally takes an audio reference. We found that changing the content of the reference can change which visible source is heard, even when the timbre input stays fixed. Our Clean Source Isolation Operator (CSIO) learns to predict that content condition from text. The generator stays frozen. SelFoley strengthens visual guidance early in sampling to help place the requested sound in time.

## Citation

```bibtex
@inproceedings{yoo2027selfoley,
  title     = {{SelFoley}: Turning Audio-Conditioned Video-to-Audio Models into Text-Guided Source Selectors},
  author    = {Yoo, HaeJun and Shen, Danni and Park, Gwangwoong and Jeong, Doeun and
               Lee, Insung and Jeong, Taeyoung and Koo, Myoung-Wan and Chang, Du-Seong},
  booktitle = {International Conference on Learning Representations},
  year      = {2027}
}
```

## Acknowledgments

This work was supported by the Institute of Information & Communications Technology Planning & Evaluation (IITP) grant funded by the Korea government (MSIT) (No. RS2025-25441313, Professional AI Talent Development Program for Multimodal AI Agents, 50%), by the Korea Planning & Evaluation Institute of Industrial Technology (KEIT) grant funded by the Korea government (MOTIR) (No. RS-2026-25625718, Development and Demonstration of a Lightweight Manufacturing Foundation Model Specialized for Complex Assembly Processes, 40%), and by the Institute of Information & Communications Technology Planning & Evaluation (IITP) under the Artificial Intelligence Innovation Human Resources Development (IITP-RS-2026-25547954) grant funded by the Korea government (MSIT) (10%).
