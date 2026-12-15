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


# Personalized Federated Fine-Tuning for LLMs via Data-Driven Heterogeneous Model Architectures (WWW'26)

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

# GraphStorm: all-in-one graph machine learning framework for industry applications（KDD'24）

2026-07-28

分享者：杜浩然

## Motivation

Industrial GML remains difficult because real-world graphs are massive, heterogeneous, feature-rich or featureless, and often must be constructed from tabular data. Existing frameworks either require substantial expertise or cover only part of the workflow, motivating an end-to-end solution that balances usability, flexibility, and scalability.

## Main content

GraphStorm is a no-code/low-code framework covering graph construction, distributed training, inference, and deployment. Built on DistDGL, it provides scalable pipelines, built-in models, CLI and programming interfaces, and techniques for text-rich graphs, featureless or isolated nodes, and large-scale link prediction.

## Takeaways

GraphStorm demonstrates that GML workflows can scale from a single machine to graphs with up to 100 billion edges without code modification. Its main contribution is an integrated, production-oriented framework—not a new GNN algorithm—that makes advanced GML techniques reusable and accessible for industrial applications.

# Minimizing Hitting Time between Disparate Groups with Shortcut Edges (KDD'23)

2026-08-04

分享者：林键源

## Motivation
Structural bias and segregation arise when groups in a network are densely connected internally but only weakly connected to one another,such as polarized communities or separated content clusters in recommender systems.Adding cross-group shortcut edges can expose users to more diverse content,but prior methods often optimize a surrogate—such as hitting-time reduction—rather than directly minimizing the final time needed to reach the other group.Direct optimization is more natural,yet computationally difficult because the average and worst-case hitting-time objectives have different mathematical structures.

## Main Content
This paper adds shortcut edges between two groups to reduce cross-group hitting time.It formulates BMAH for average hitting time and BMMH for the worst-case hitting time.For BMAH,a greedy method gives a bicriteria approximation,while Greedy+ uses sampled absorbing random walks for faster estimation.Since BMMH is not supermodular,it is approximated either through its relation to BMAH or via asymmetric k-center.Experiments show that Greedy+ is competitive with RePBubLik+ and outperforms simpler baselines.

## Takeaways
When mitigating network segregation,it is important to optimize the final cross-group accessibility directly rather than only maximizing its improvement relative to a baseline.The paper also shows a useful algorithmic lesson: average-case and worst-case objectives may require fundamentally different approximation strategies,even when they are defined from the same random-walk process.

# Specious Sites: Tracking the Spread and Sway of Spurious News Stories at Scale (S&P24)

2026-8-11

分享者：闵少杰

## Motivation
Currently, there lacks no automatic method for identifying and tracking narratives from online ecosystems across multiple online platforms.

## 主要内容

The authors crawl 1.9M articles from 1,334 unreliable news websites in 2022 and use fine-tuned MPNet embeddings with incremental DP-Means clustering to identify 52,036 narratives. They then analyze which websites originate and amplify these narratives, finding that website popularity is only weakly related to narrative influence and that small fringe sites can substantially shape later propagation. 

## Takeaways

The key contribution is *automatic narrative tracking* rather than *just another misinformation detector* starting from content exposure, the method reconstructs narratives and their temporal propagation to identify influential sources. It also shows that **popular sources are not necessarily the most influential**, motivating attention to small or fringe sites when studying information propagation.

# ContiGuard: A Framework for Continual Toxicity Detection Against Evolving Evasive Perturbations (WWW'26)

2026-8-18

分享者：黄帆

## Motivation
Existing toxicity detectors struggle with evolving evasive perturbations, while continual learning faces catastrophic forgetting, semantic corruption, and noisy features across different perturbation types.

## Main Content
The paper proposes ContiGuard, a continual toxicity detection framework integrating three strategies: LLM-powered semantic enriching to recover obscured toxic meanings, discriminability-driven feature learning to strengthen critical features and suppress irrelevant ones, and historical capability replay to preserve previously learned detection capabilities. Experiments on DynEscape and NoisyHate demonstrate its effectiveness against evolving perturbations.

## Takeaways
Static toxicity detection is insufficient against evolving evasion strategies, highlighting the importance of continual adaptation and long-term robustness. The study also suggests that preserving historical detection capabilities is essential for sustainable content moderation.

# IO-X: Detecting and Attributing Content-Duplicating Influence Operations on X (WWW26)

2026-09-01

分享者：罗雅萧

## Motivation

Existing influence-operation detection relies heavily on platform-released datasets, which are often retrospective, incomplete, and opaque, while restricted API access makes independent monitoring difficult. Moreover, many prior methods focus mainly on text and may miss image-based coordination. The paper therefore asks whether influence operations can be detected transparently from public data by exploiting repeated content as a coordination signal.

## Main Content

The paper proposes IO-X, a framework for detecting and attributing content-duplicating influence operations (CD-IOs). It starts from fact-checking reports, monitors candidate accounts, detects near-duplicate text and images using embeddings and FAISS, builds similarity graphs to identify coordinated groups, extracts topics and narratives with BERTopic and LLMs, and attributes groups using ForeignScope for foreign-linked activity and PAN for political alignment.

## Takeaways

Content duplication can be a strong and interpretable signal of coordination.


# Agentix: An Efficient Serving Engine for LLM Agents as General Programs（NSDI'26）

2026-09-09

分享者：杜浩然

## Motivation

Agentic applications involve multiple dependent LLM calls rather than isolated requests. Request-level scheduling overlooks their shared execution history and dependencies, causing repeated queuing and long task completion times. This motivates a serving system that optimizes entire agent programs rather than individual calls alone.

## Main content

Agentix tracks program execution through a shared process table and uses this context to schedule LLM calls. It introduces PLAS for sequential programs and ATLAS for parallel programs, prioritizing calls based on accumulated execution history without requiring knowledge of future calls. Batched KV-cache swapping and locality-aware routing across engines support efficient preemption and state reuse.

## Takeaways

Agentix shows that faster individual calls do not necessarily translate into faster agent tasks. In the evaluated settings, it achieves 4–15× higher program throughput than baseline vLLM at the same latency. Its main contribution is program-aware serving—not a new agent reasoning method—demonstrating how application-level context can improve scheduling and end-to-end efficiency without changing agent logic.


# Strategies and Vulnerabilities of Participants in Venezuelan Influence Operations (USENIX Security'23)

2026-9-17

分享者：闵少杰

## Motivation
Existing studies of influence operations mainly analyze bots, trolls, or social-network traces, while less is known about the human participants—their motivations, organization, strategies, and responses to platform defenses. I think this is one of the few papers that has real participants or organizations, and therefore, ground-truth coordinations.

## Main content
The authors interview 19 participants in Venezuelan influence operations and partially validate their claims using four months of Twitter data and observations from Telegram groups. They find that participants range from paid or coerced operatives to grassroots campaigners, and that both hierarchical and decentralized groups rely heavily on coordinated hashtag promotion and reciprocal amplification. Participants also adapt to Twitter enforcement through rate limiting, backup accounts, and avoiding obvious automation.

## Takeaways
The key contribution is viewing influence operations as **human-centered collaborative systems**, rather than simply botnets or fake-account networks. The authors employed a "snowball" collection strategy to acquire real participants in influence operations. It also shows that the coordination mechanisms that make influence operations effective—such as synchronized amplification and high activity—also create **detectable behavioral traces**.

# From shallow humor to metaphor: Towards label-free harmful meme detection via lmm agent self-improvement

2026-09-22

分享者：黄帆

## Motivation
Existing harmful meme detection methods rely heavily on labeled data, making them costly and difficult to adapt to rapidly evolving harmful content. Moreover, LMMs often struggle to identify subtle harmful meanings conveyed through implicit multimodal expressions.

## Main Content
The paper proposes ALARM, a label-free harmful meme detection framework based on LMM agent self-improvement. First, confidence-based explicit meme identification selects high-confidence samples and assigns pseudo-labels. Second, pairwise learning-guided agent self-improvement constructs contrastive harmful–benign meme pairs, enabling the LMM agent to extract experiences and refine high-level detection references for identifying subtle harmful memes.

## Takeaways
ALARM demonstrates that easy-to-detect unlabeled samples can provide valuable knowledge for more challenging cases, enabling effective detection without manual annotations or model fine-tuning. This offers a promising direction for scalable and adaptive content moderation through agent self-improvement.

# Exposing Cross-Platform Coordinated Inauthentic Activity in the Run-Up to the 2024 U.S. Election (WWW'25)

2026-9-30

分享者：罗雅萧

## Motivation
Existing studies on coordinated inauthentic activity (CoIA) primarily focus on individual social media platforms, overlooking coordinated influence campaigns that operate across multiple platforms. Moreover, existing detection methods often rely on either behavioral similarity or network centrality, potentially missing complex coordination patterns.

## Main Content
The paper proposes an unsupervised network-based framework to detect intra- and cross-platform coordination across X, Telegram, and Facebook during the 2024 U.S. Election. It constructs user similarity networks based on shared URLs and textual content, combining edge weights, eigenvector centrality, and network density to identify coordinated communities. It further analyzes the narratives, credibility, AI-generated content, and engagement associated with these communities, revealing coordinated amplification of partisan, conspiratorial, and low-credibility information.

## Takeaways
Cross-platform analysis reveals coordinated activities that single-platform detection may miss. URL-sharing and text-based coordination capture largely distinct groups, demonstrating the importance of combining multiple behavioral signals. However, behavioral similarity alone cannot establish malicious intent, and stronger statistical validation is needed to distinguish deliberate coordination from organic similarities.


# GraphCogent: Mitigating LLMs’ Working Memory Constraints via Multi-Agent Collaboration in Complex Graph Understanding（WWW'26）

2026-10-6

分享者: 杜浩然

## Motivation
Complex graph tasks require LLMs to interpret graph representations, retain structural information, and coordinate computation. Text-based reasoning can accumulate errors, while fixed toolsets and unrestricted code generation introduce coverage and execution limitations. This motivates a framework that separates graph understanding, data management, and tool execution to reduce the burden on individual model calls.

## Main content
GraphCogent organizes agents into Sensory, Buffer, and Execution modules. Sensory standardizes textual graph inputs, Buffer maintains indexed graph representations across formats, and Execution invokes available tools or requests task-specific tool creation. TPI uses supervised training on reasoning-and-tool demonstrations, while CMPO applies preference optimization to improve decisions between tool invocation and creation. The paper also introduces Graph4real, covering 21 tasks across four domains.

## Takeaways
The evaluated system improves graph-task accuracy and code executability, with token savings varying across tasks and baselines. Its central insight is to externalize graph state and constrain code generation, allowing LLMs to focus on task interpretation and tool decisions. GraphCogent demonstrates how structured data management and capability-aware tool use can make graph reasoning more reliable without requiring the model to maintain every intermediate state or generate an entire solution program.

# RMEval: Bridging Reward Model Evaluation and Policy Evaluation through Ranking Consistency (KDD’26)

2026-10-13

分享者：臧健翔

## Motivation
Traditional reward model benchmarks primarily evaluate response-level preference accuracy, which may not reliably predict downstream policy performance after reinforcement learning. RMEval investigates whether a reward model’s ability to recover the quality ranking of different policies provides a more informative evaluation criterion.

## Main content
The paper introduces RMEval, a framework that evaluates reward models through global ranking consistency. It collects responses from policies of varying quality, including checkpoints from RL training, and measures how consistently a reward model’s assessments align with a reference policy ranking. Experiments examine different reward model types, policy families, and sampling configurations, and assess the relationship between ranking consistency and downstream RL performance.

## Takeaways
RMEval shows stronger predictive relationships with downstream RL performance than traditional preference-accuracy benchmarks in the reported experiments. The results also suggest that larger reward models are not necessarily better and that performance varies across policy families. Additional analyses indicate its potential to reveal reward hacking and excessive refusal, although interpretation depends on the reliability of the reference policy ranking.

# Unsupervised Story Discovery from Continuous News Streams  via Scalable Thematic Embedding (SIGIR'23)

2026-10-20

分享者：罗雅萧

## Motivation
Existing approaches primarily rely on keyword statistics or static text embeddings, which fail to adequately capture semantic information and evolving themes. Moreover, directly encoding entire articles with pretrained language models may introduce irrelevant information and reduce clustering quality. Therefore, this work aims to develop an unsupervised online story discovery framework that considers thematic relevance, temporal dynamics, and computational efficiency.

## Main Content
The paper proposes USTORY, an unsupervised online story discovery framework consisting of two main components: theme- and time-aware dynamic embedding and novelty-aware adaptive clustering. The former identifies thematic keywords based on their recency, popularity, and distinctiveness, and dynamically constructs article and story representations through weighted embedding aggregation. The latter combines semantic similarity and keyword distributions to assign articles to existing stories or discover emerging ones. Additionally, sliding windows and lightweight story summaries enable efficient and scalable stream processing.

## Takeaways
Dynamic embedding and incremental clustering can help identify posts discussing the same event despite differences in wording and narrative perspectives, providing a foundation for subsequent content evolution analysis and coordinated behavior detection. 

# SAHSD: Enhancing Hate Speech Detection in LLM-Powered Web Applications via Sentiment Analysis and Few-Shot Learning (WWW'25)

2026-10-27

分享者：黄帆

## Motivation
Existing hate speech detection methods often rely on extensive labeled data, which are difficult to obtain due to annotation costs and subjective labeling criteria. Meanwhile, the correlation between negative sentiment and hate speech suggests that abundant sentiment analysis data could provide complementary knowledge to improve few-shot detection.

## Main content
The paper proposes SAHSD, a two-stage prompt-based framework for few-shot hate speech detection. First, it leverages sentiment datasets to inject sentiment knowledge into a pretrained language model through prompt tuning. Second, it incorporates learned sentiment prompts and predicted sentiment labels into hate speech detection, fine-tuning the model with limited labeled samples.

## Takeaways
SAHSD achieves near-perfect F1 scores with only 64 training samples and demonstrates strong cross-dataset generalization, highlighting the effectiveness of auxiliary knowledge transfer, although sentiment is not always a reliable indicator of hate speech.

# Leveraging Exposure Networks for Detecting Fake News Sources (KDD'24)

2026-11-3

分享者：闵少杰

## Motivation
Identifying emerging low-credibility news sources requires continuous, costly labeling. Approaches based only on sharing activity also overlook potential **exposed** audiences who do not actively share news, missing information that could help characterize source credibility.

## 主要内容
The authors analyze over 10 million tweets shared by or available to 16,442 US voters during the 2016 election. They construct sharing and potential-exposure networks and combine network, audience, popularity, and text features to classify news domains. Exposure networks cover 49.6% more labeled sources and improve prediction in both retrospective and temporally ordered evaluations. Uncertainty-based active learning achieves performance close to exhaustive labeling using only 24.7% as many labels.

## Takeaways
The key contribution is leveraging **who could receive information, not just who actively shares it**, to improve source-credibility detection and coverage. Network and audience features are also more robust than text features in the paper’s temporal evaluation, while active learning reduces labeling requirements. Importantly, **potential exposure is not verified viewing**, and the predictions concern source credibility rather than individual claims or persuasive effects.

Implication: exposure networks are informative for the prediction of new-source credibility.


# Reducing Belief Deviation in Reinforcement Learning for Active Reasoning (ICLR’26 Oral)

2026-11-10

分享者：杜浩然

## Motivation

Active reasoning requires LLM agents to gather missing information through multiple interactions and track what they have learned. Imperfect belief updates can cause agents to lose track of the problem state and repeat uninformative actions. During reinforcement learning, these unproductive trajectory tails can also distort the credit assigned to useful earlier actions, making effective exploration harder to learn.

## Main content

The paper models active reasoning as a partially observable Markov decision process (POMDP) and analyzes how belief deviation can lead to belief traps. It proposes T³ (Truncating Belief-Trapped Trajectories), which uses observable signals, such as repeated queries or stalled candidate elimination, to stop unproductive training rollouts. T³ integrates with PPO, GRPO, and GSPO and is evaluated on five tasks: GuessNumbers, SituationPuzzles, CircuitDecoding, PreferenceEstimation, and MovieRecommendation.

## Takeaways

T³ improves task performance and training stability while reducing token consumption in the evaluated settings. For example, GRPO’s GuessNumbers accuracy increases from 61.26% to 91.36%. The central insight is that controlling trajectory quality helps preserve learning signals from informative exploration. These results suggest that reliable active reasoning benefits from recognizing when interaction stops making progress, with broader applications depending on suitable progress indicators for different environments.

# Unmasking the Web of Deceit: Uncovering Coordinated Activity to Expose Information Operations on Twitter (WWW24)

2026-11-26

分享者：闵少杰

## Motivation
Coordination detection often relies on a single behavioral trace and strong pairwise similarity, potentially overlooking diverse campaign tactics and coordination visible only through broader network structure.

## 主要内容
The authors analyze approximately 49M IO tweets, alongside control accounts, across six country groupings. They construct five account-similarity networks from co-retweeting, shared URLs, hashtag sequences, fast retweeting, and textual similarity. Pruning accounts by eigenvector centrality improves detection over filtering weak edges, while combining the networks captures complementary behaviors. Node2Vec embeddings of the combined network with a random forest achieve average AUC 0.94 and F1 0.82 in within-dataset cross-validation.

## Takeaways
**Network position and complementary behavioral traces help reveal coordinated participants.** Strong pairwise similarity alone can miss accounts embedded in broader coordination structures. However, these results concern detecting platform-attributed IO accounts: similarity-network centrality does not measure influence, and coordination alone does not establish deceptive intent.

# The Dynamics of (Not) Unfollowing Misinformation Spreaders(WWW'24)

2026-12-06

分享者：罗雅萧

## Motivation
Existing studies on misinformation primarily focus on how users become exposed to misinformation, while little is known about how they disengage from misinformation sources. It remains unclear whether users naturally sever their connections with misinformation spreaders and what factors influence such decisions. Understanding these dynamics is important for determining whether misinformation exposure is self-correcting or self-reinforcing and for designing effective interventions.

## Main Content
This paper conducts a large-scale longitudinal study involving approximately 900,000 followers and 5,000 health misinformation spreaders on Twitter. The authors compare the unfollowing rates of misinformation spreaders and non-spreaders and employ logistic regression to identify predictors of unfollowing behavior. The results show that misinformation ties are highly persistent, with a monthly unfollowing rate of only 0.52%. Users are 31% more likely to unfollow non-misinformation spreaders. Reciprocity, initial misinformation exposure, posting frequency, and political ideology are identified as important predictors of unfollowing behavior.

## Takeaways
The association between higher initial exposure and increased unfollowing suggests a potential self-correcting mechanism, possibly driven by information redundancy or overload. 

# Joint Similar User Exploration and Informative Behavior Guidance for Multi-Modal New Item Recommendation (WWW ’26)

2026-12-15

分享者：杜浩然

## Motivation

Multi-modal new item recommendation faces the cold-start problem, where newly introduced items have rich content features but lack historical interactions. Existing methods often struggle to identify users with genuinely similar preferences and distinguish informative behaviors from irrelevant ones. Moreover, historical interaction data provides supervision for recommendation but rarely indicates which past behaviors are most useful for a specific prediction.

## Main content

The paper proposes SuperG, a framework consisting of three modules. The Similar User Exploration Module (SUEM) learns user representations through contrastive learning to identify users with similar preferences. The Informative Behavior Mining Module (IBMM) leverages LLM feedback to train a personalized behavior retriever by minimizing the KL divergence between retrieval and feedback distributions. The Behavior-Guided Hybrid Recommendation Module (BHRM) integrates textual descriptions and multimodal embeddings into a unified prompt for final interaction prediction. SuperG is evaluated on three datasets including Amazon Baby, Clothes, and TikTok against 11 baselines.

## Takeaways

SuperG improves Recall@10 by 14.8%–16.9% over the strongest baselines across three datasets. Removing similar user selection causes the largest performance drop. The key insight is that existing interaction labels can teach a retriever which past behaviors matter without separate relevance annotations.