Welcome to the PaperReading2627-M. wiki!

# A Guide to Misinformation Detection Data and Evaluation (KDD'25 Best Paper)

2026-7-7

分享者：闵少杰

## Motivation

Do misinformation datasets introduced by literatures really help advance the progress of misinformation detection? Or do they contains some defects or label leakages that make them unreliable, which may further make detectors trained on such datasets unable to be transferred to real-world settings?

## 主要内容

Authors studied more than 70 existing datasets and investigated more than 40 datasets in depth. The results reveal that "Keywords, Temporal, and Feasibility defects" are common in existing datasets. Extreme cases are that, in some datasets, timestamps only can make decent misinformation detection without any other contents.

## Takeaways

For researchers, this paper demonstrates the rigour of the experiments and the validity of proposed methods should be reinforced. It also motivates us to the a further step before early rejection of strong methods due to unrealistically high baseline settings caused by spurious correlations or other evaluation issues.


# Personalized Federated Fine-Tuning for LLMs via Data-Driven Heterogeneous Model Architectures (www26)

2026-07-14

分享者：黄帆

## motivation
Existing federated LLM fine-tuning methods usually use the same model architecture for all clients. This limits personalization under highly non-IID data, because clients from different domains or tasks may require different model capacities and expert combinations. The paper therefore aims to provide data-driven, architecture-level personalization without sharing raw client data.

## Main Content
- The paper proposes FedAMoLE, a personalized federated fine-tuning framework based on LoRA experts.
- Each client freezes the LLM backbone and fine-tunes lightweight LoRA experts.
- Every client receives a shared expert for general knowledge and a client-specific subset of domain experts.
- The HMoLE module allows clients to use different numbers of LoRA experts while keeping their parameters aggregatable.
- The RSEA strategy computes client–expert similarity from embeddings and lets each expert select the most relevant clients.

## Takeways
The framework is conceptually similar to our toxicity-detection pipeline: both use LoRA-based local fine-tuning, measure similarity between clients or client representations.However, FedAMoLE packages this basic idea into a more elaborate architecture. Instead of directly selecting similar client models, it introduces shared experts, domain experts, token-level routing, heterogeneous expert counts, reverse expert-to-client selection.

# Before It’s Too Late: A State Space Model for the Early Prediction  of Misinformation and Disinformation Engagement(WWW25)

2026-07-21

分享者：罗雅萧

## Motivation

Misinformation on social media often spread rapidly and can create long-term societal impacts, yet existing approaches mainly focus on detecting whether a claim is true or false rather than predicting how information will evolve over time. Moreover, social media engagement data is inherently irregular, as likes, comments, and shares occur at unpredictable time intervals, making it difficult for traditional sequence models to capture the underlying propagation dynamics.

## Main Content

This paper proposes IC-Mamba (Interval-Censored Mamba), a state space model designed for irregularly sampled social media engagement dynamics. IC-Mamba introduces interval-aware representations to explicitly model the time gaps between engagement events, combines relative and absolute temporal encodings to capture both short-term bursts and long-term diffusion patterns, and incorporates time-dependent state transitions to model continuous-time propagation dynamics. Furthermore, the authors design a two-tier architecture that captures both post-level engagement evolution and opinion-level diffusion across multiple related posts, enabling early prediction of viral content and long-term narrative spread.

## Takeaways

Misinformation detection should move beyond simply identifying whether information is false and instead focus on understanding how information spreads and predicting its future impact.