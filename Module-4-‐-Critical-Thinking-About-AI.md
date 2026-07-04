## :beetle: <u>Module 4 [Instructions](https://github.com/UA-AI2S/AI-Champions/wiki/Module-4:-Critical-Thinking-About-AI) and Activities

***
## Notes from Reading 1
<u>**Reading 1</u>:** [Buolamwini & Gebru 2018](https://proceedings.mlr.press/v81/buolamwini18a/buolamwini18a.pdf)

**Guided reading questions and responses:**

Q1: _Buolamwini & Gebru use the Fitzpatrick skin type scale as a measurement instrument. What are its limitations for this study? How does measurement instrument choice become a source of bias in the study itself — and what does that imply for how we interpret the findings?_

<u>Answer:</u>The Fitzpatrick scale is limited by its skew toward lighter skin and coarse categorization of darker tones, which introduces a measurement bias that may understate disparities within the "sepia spectrum"; consequently, the study's high error rates for darker females should be interpreted as conservative, "optimistic" estimates of algorithmic failure in real-world conditions.

Q2: _The study found that women of color showed the largest accuracy disparity across all three commercial systems tested. What combination of representation bias (in training data) and measurement bias (in the Fitzpatrick scale) could account for this specific intersectional pattern?_

<u>Answer:</u> The accuracy disparity for women of color results from representation bias leaving them severely underrepresented in datasets dominated by lighter-skinned males and measurement bias in the Fitzpatrick scale, which provides only coarse categorizations for darker skin that fail to capture the skin color and gender variation necessary for accurate algorithmic learning.

Q3: _The paper was published in 2018. IBM, Microsoft, and Face++ were notified of the findings. What remediation steps did these companies take? Were those steps sufficient to address the root causes identified in the paper? (Note: subsequent audits by researchers including the ACLU in 2018 and 2019 found continued disparities.)_

<u>Answer:</u> These companies released updated algorithms and more diverse datasets, but these measures were insufficient as later audits confirmed that intersectional accuracy disparities remained, which aligns with the 2025 AI Index's finding of a persistent "mitigation gap" where only 26% of organizations are actively addressing risks related to equity and fairness.

Q4: _If a university deployed a facial recognition system for building access management, what populations would be most at risk based on the Gender Shades findings? What governance steps would be required before such a deployment?_

<u>Answer:</u> Based on these findings, darker-skinned females and individuals aged 18–30 would be most at risk of building access errors, necessitating governance measures such as rigorous intersectional accuracy testing, transparent reporting of subgroup performance metrics, and the creation of clear institutional mechanisms for informed consent and redress. It would be a process both computationally and socially. 

**Key terms:**
| Term | My Definition|
| :-- | :-- |
| **Intersectional Bias** |Compounded errors occurring when multiple traits overlap, such as classification failures for darker females that neither gender nor skin type alone can explain.|
| **Fitzpatrick Skin Type Scale** |A six-point dermatology system (Type I–VI) used as an objective phenotypic label to measure diversity more precisely than unstable racial categories. |
| **Representation Bias** |Occurs when groups like women and people of color are underrepresented in training data, causing systems to perform poorly for those specific populations.|
| **Benchmark Dataset Bias** | Inaccuracies arising when evaluation datasets have significant demographic skews, often because they were compiled using earlier automated tools with systematic errors.|
| **Accuracy Disparity** |The measurable performance gap between subgroups, exemplified by error rates near 0% for lighter males versus nearly 35% for darker females. |

***
## Notes from Reading 2
<u>**Reading 2</u>:** [Bender et al. 2021](https://dl.acm.org/doi/pdf/10.1145/3442188.3445922?__cf_chl_f_tk=Ch4uCh_WDS6vAmGEGL2yAZQKsZmEL5tZFMHDbaf.WZY-1782944883-1.0.1.1-.MIXEvXcBkOXqQetSyLqIuI6ioRs5sYKSR9XH2qBVc0)

**Guided reading questions and responses:**

Q1: _What is the 'stochastic parrot' metaphor and what precise claim does it make about the relationship between LLM-generated text and meaning or understanding? Do you find this framing accurate, overstated, or understated?_

<u>Answer:</u> The "stochastic parrot" metaphor claims LLMs haphazardly stitch linguistic forms by probability without grounding in meaning or true understanding. Its status as overstated or understated remains an external debate, I suspect it can be either or both depending on circumstances.

Q2: _Section 6.2 argues that LLM training on internet text encodes and amplifies existing social biases because internet text over-represents certain demographics and viewpoints. How does this argument connect to the Gender Shades findings from Reading 1?_

<u>Answer:</u> Section 6.2 explains that internet data over-represents hegemonic viewpoints, providing the sociotechnical cause for the extreme intersectional accuracy disparities measured in the Gender Shades study. This connection demonstrates how representation bias in training data leads to systematic technical failures for those at the intersection of multiple marginalized identities, specifically darker-skinned females.

Q3: _The paper was published at FAccT 2021 and generated significant controversy, partly because it led to a researcher's departure from Google. Does the paper's institutional context (two of its four authors were at Google; one was asked to retract or remove her name) affect how you read its arguments? Why or why not?_

<u>Answer:</u>No, not at all. I do think companies, particularly CEOs, who are not in the trenches of making, deploying, validating, or curating LLMs ultimately have to manage the socioeconomic aspects of their products. This was not an easy message for many folks to hear let alone address as it represents long-standing structural problems across many governments and economic systems.    

Q4: _Wei et al. (2022), from Module 2, argue that emergent reasoning capabilities in LLMs suggest something beyond pure pattern-matching. Does this finding challenge, complement, or leave unaddressed the Bender et al. 'stochastic parrot' claim? Explain your reasoning._

<u>Answer:</u> Wei et al.’s findings on emergent reasoning directly challenge the "stochastic parrot" claim by suggesting that extreme scale enables internal logic beyond pure pattern-matching, while Bender et al. contend that such models only manipulate linguistic form and any perceived understanding is a human-imputed illusion. Both are probably right depending on context and task. I suspect given the training data, the Bender et al. paper may be more frequent than we all feel comfortable with. 

**Key terms:**
| Term | My Definition|
| :-- | :-- |
| **Stochastic Parrot** |A large language model characterized as a system for haphazardly stitching together linguistic forms observed in its training data based on probabilistic patterns, but without any grounding in meaning or communicative intent. |
| **Bias Encoding in Training Data** |The process where large, uncurated internet datasets capture and amplify social prejudices such as white supremacist, misogynistic, and ableist viewpoints which the model then learns as statistical associations.|
| **Representation Bias** |A skew in datasets where privileged demographics and hegemonic viewpoints are over-represented while the voices of marginalized groups are minimized or filtered out, leading models to prioritize dominant social perspectives.|
| **Misdirected Research Efforts** |The opportunity cost of focusing resources on achieving high scores on leaderboards that can be "cheated" through pattern matching instead of developing technologies that facilitate true machine language understanding.|
| **Coherence Without Comprehension** |An illusion created when human observers impute meaning and logic into fluent AI-generated text, despite the model lacking a world model or any actual understanding of the symbols it manipulates. |

***
## Task 1: Structured Case Study Analysis

***
## Task 2: Personal Bias Audit

***
## Task 3: Critical Annotation

***
## Task 4: Fairness Framework Application


*** 

Created: 06/23/2026 (KL Prudic)

