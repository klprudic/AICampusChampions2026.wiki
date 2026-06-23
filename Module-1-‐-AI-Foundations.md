## :lady_beetle: <u>Module 1 Activities and [Instructions](https://github.com/UA-AI2S/AI-Champions/wiki/Module-1:-AI-Foundations)</u> 

***
## Notes from Reading 1
<u>**Reading 1</u>:** [Bommasani et al. 2021](https://arxiv.org/pdf/2108.07258) 

**Guided reading questions and responses:**

Q1: _How do Bommasani et al. define a 'foundation model'? What two properties (training approach + adaptation range) are central to the definition?_

<u>Answer</u>: The authors define a foundation model as a large-scale artificial intelligence model that is trained on broad, diverse datasets, typically using self-supervised learning, and can then be adapted to perform many different downstream tasks. Rather than being built for a single purpose, these models serve as a general foundation upon which specialized applications can be developed. Two properties are central to this definition. First, the models are trained on massive amounts of broadly representative data using self-supervision at scale. Second, they are highly adaptable and can be applied across a wide range of tasks, domains, and applications without requiring a completely new model for each use case.


Q2: _What does the paper mean by 'emergence,' and why does this property make foundation models difficult to predict even for their creators?_

<u>Answer</u>: The authors use the term emergence to describe capabilities that arise unexpectedly when models are trained at very large scales. These abilities are not explicitly programmed into the model and often cannot be predicted from the performance of smaller versions. As a result, new behaviors may appear only after a model reaches a certain size or level of complexity. This makes foundation models difficult to understand and forecast because even the researchers who develop them may not fully anticipate what capabilities, or limitations, will emerge during training. From an ecological perspective, emergence is analogous to ecosystem-level properties that arise from interactions among species and environmental conditions rather than from any single component alone.

Q3: _The authors identify 'homogenization' as a double-edged property. What are the opportunity and the risk they associate with it?_

<u>Answer</u>: The authors argue that homogenization creates both opportunities and risks. On the positive side, a single foundation model can be adapted efficiently for many different applications, allowing researchers and practitioners to leverage a common, powerful platform rather than repeatedly developing models from scratch. This can accelerate innovation, reduce costs, and improve accessibility across fields. However, homogenization also means that flaws embedded in the foundation model such as biases, inaccuracies, or security vulnerabilities can propagate across all downstream applications. Consequently, errors in the foundational layer may be amplified and distributed broadly throughout society, much like a disturbance in a keystone ecological process can cascade through an entire ecosystem.


Q4: _Which example capability mentioned in Section 2 is most directly relevant to work in your professional domain? Why?_

<u>Answer:</u> For ecological research, the capability most directly relevant is vision. Modern ecology increasingly relies on image-based data collected from camera traps, drones, satellites, and automated monitoring systems. Foundation models for computer vision have the potential to improve species identification, habitat mapping, phenological monitoring, and biodiversity assessments at unprecedented spatial and temporal scales. These capabilities could greatly enhance our ability to track ecological change, forecast species distributions, and support conservation decision-making. As ecological datasets continue to grow in size and complexity, vision-based foundation models may become an essential tool for biodiversity science and environmental management.
 

**Key terms**
| Term | My Definition|
| :-- | :-- |
| **Foundational Model**  |A foundation model is a large AI model trained on broad, diverse datasets, typically using self-supervised learning, that can be adapted to perform many different downstream tasks. It serves as a general-purpose foundation for building specialized applications.|
| **Fine-tuning** |Fine-tuning is the process of adapting a foundation model to a specific task by further training it on task-specific data. This allows the model to specialize while leveraging the knowledge acquired during large-scale pretraining.|
| **In-context learning** |In-context learning refers to a model's ability to perform a new task based on examples or instructions provided within a prompt, without updating its parameters through additional training. The model learns from the context of the interaction rather than through fine-tuning.| 
| **Emergence** |Emergence describes capabilities or behaviors that appear in foundation models as they scale up in size and training data but are not evident in smaller models. These unexpected abilities make model performance difficult to predict, even for the researchers who created them.| 
| **Homogenization** |Homogenization is the widespread use of a single foundation model as the basis for many downstream applications. While this creates efficiencies and accelerates innovation, it also means that any biases, errors, or vulnerabilities in the foundation model can be inherited by all systems built upon it. Think less cream floating to the top.| 


***
## Notes from Reading 2
<u>**Reading 2</u>:** [Stanford HAI AI Index Report 2025](https://hai.stanford.edu/assets/files/hai_ai_index_report_2025.pdf) 

**Guided reading questions:**

Q1: _What benchmark domains show the largest AI performance gains in the most recent reporting year?_

<u>Answer</u>:In the most recent reporting year (2024), the benchmark domains showing the largest AI performance gains were coding, PhD-level science reasoning, and multi-modal understanding. These gains were largely driven by new AI reasoning paradigms, such as test-time compute used in models like OpenAI's o1 and o3, which iteratively "think' by scenario outcomes through complex problems before outputting a final answer. And researchers are proposing even more difficult AI model evaluations, such as Humanity's Last Exam and FrontierMath, where current AI performance remains very low (8.8% and 2%, respectively).

Q2: _According to the Index, how has workplace adoption of generative AI changed among knowledge workers year-over-year?_

<u>Answer</u>: According to the 2025 AI Index, workplace adoption of generative AI has experienced an unprecedented surge, more than doubling among organizations year-over-year. Of particular note are dramatic rise in organizational use (2023 => 33% to 2024 => 71%), adoption among knowledge workers primarily in computer science/math and communications/marketing, and a partial integration into most daily tasks (~25% of tasks), and clear geographic shifts with adoption (Silicon Valley before New Orleans). 

Q3: _What does the Index report about AI-related educational offerings (courses, degrees, training programs)?_

<u>Answer</u>: The 2025 AI Index reports a significant expansion in AI-related educational offerings, particularly at the postsecondary level, while noting that K-12 integration is progressing despite gaps in teacher expertise and infrastructure. AI-specific postsecondary education is expanding rapidly in the United States, with a near-doubling of AI-specific degree offerings and master's graduates alongside continued national leadership in global technology degree production. Simultaneously, while global K-12 computer science access has doubled since 2019, significant gaps in teacher readiness and infrastructure persist as 46% of organizations anticipate a major need for workforce re-skilling within three years.

Q4: _What is one finding from the AI Index that you would characterize as a reason for caution rather than enthusiasm?_

<u>Answer</u>: One significant finding from the 2025 AI Index that serves as a reason for caution is the record-high increase in reported AI-related incidents, which rose to 233 in 2024, a 56.4% increase over the previous year. Of particular concern is the cybersecurity mitigation gap, 66% of organizations consider cybersecurity a relevant risk, only 55% are actively working to mitigate it. Eek.

**Key terms**
| Term |My Definition|
| :-- | :-- |
| **Benchmark** |A benchmark is a standard test that lets you compare and contrast different models on the same task, kind of like running the same controlled experiment with different treatments.|
| **Frontier model** |A frontier model is the most advanced, state-of-the-art AI system at a given time that sets the bar everyone else is trying to catch up to and go past.|
| **Reasoning benchmark (e.g., MMLU. GPQA)** |A reasoning benchmark (like MMLU or GPQA) is a standardized set of hard questions used to see how well an AI model can predict accurately in an uncertain/new environment rather than just repeat patterns|
| **AI adoption rate** |AI adoption rate is how quickly people and the institutions they work for start using AI tools in their real work, kind of like tracking how fast an adaptive phenotype spreads through a population after it appears. |
| **Compute scaling** |Is the idea that AI systems generally get better when you throw more computing power at them such as more data processing, bigger models, or more GPUs. It assumes computers are resource limited.|

***
## Notes from Task 1: Guided Reading with Active Annotation 

**Annotation Table**

| Source & page | Claim made by the authors | Evidence or support cited | Questions it raises for my work |
| :-- | :-- | :-- | :-- |
|Bommasani et al. 2021, Introduction, Page 4 |Foundation models are trained on broad datasets using self-supervision and can be adapted to many downstream tasks.| Examples include BERT, GPT-3, and CLIP; GPT-3 demonstrates broad adaptability through prompting despite not being explicitly trained for many tasks.|Can a single foundation model trained on diverse ecological data (species observations, images, climate data, trait databases) be adapted to predict host-plant associations, pollinator interactions, and species distributions?|
|Bommasani et al. 2021, Machine Learning, Page 4|Machine learning represented an early form of homogenization because many applications could use the same learning algorithm.|Algorithms such as logistic regression were applied across diverse tasks.|Can a single modeling framework be used across multiple ecological questions, such as predicting herbivory, pollination, and extinction risk?|
|Deep Learning, Page 5|Deep learning increased homogenization by allowing the same architecture to be used across many applications.|Common architectures can be applied to different domains without specialized feature-engineering pipelines.|Could a single ecological foundation model architecture analyze camera trap images, herbarium specimens, and species occurrence records simultaneously?|
|Bommasani et al. 2021, Homogenization, Page 6 |The interaction between emergence and homogenization creates risk because foundation models have capabilities and failure modes that are difficult to predict or understand.|The authors argue that emergent behaviors make foundation models hard to evaluate, interpret, and theorize about, leading to unexpected failures in security and robustness. As a result, widespread reliance on a single model can amplify unknown risks.|f a foundation model is used to forecast future host-plant distributions and insect range shifts under climate change, could emergent model behaviors produce ecologically implausible predictions that are then propagated across multiple conservation planning tools?|
|Bommasani et al. 2021, Language, Page 14|Current foundation models perform well on language tasks but still struggle to capture the full complexity of human communication and linguistic diversity.|The authors note gaps between benchmark performance and real-world language understanding, particularly across different languages, dialects, and communication styles.|Could a foundation model trained on ecological literature, field notes, citizen-science observations, and Indigenous ecological knowledge accurately identify and synthesize diverse descriptions of plant–insect interactions across cultures and regions?|
|Bommasani et al. 2021, Education, Page 16|Foundation models may enable adaptive and personalized learning by combining information from multiple data sources and modalities.|The authors argue that educational data alone are often insufficient, but broader datasets and multimodal inputs could support more flexible learning systems.|Could a foundation model generate personalized learning activities that help students understand plant–pollinator networks, phenological mismatches, and climate-driven changes in species interactions?|
|Bommasani et al. 2021, Data, Page 18|Data largely determine the capabilities of foundation models, making transparency, curation, and documentation essential.|The authors emphasize that current training datasets are often poorly documented and propose improved data management through data hubs.|How would biases in biodiversity databases, such as over representation of well-sampled butterfly species or well-sampled regions, influence predictions of plant-insect interaction networks under climate change?
|Stanford HAI AI Index Report 2025, Executive Summary, Pages 3-5|The Stanford AI Index Report 2025 finds that AI capabilities are rapidly advancing while adoption and economic integration are accelerating across industry, governance, and society.|AI use through time is reported with a clear uptick in energy, data centers, and platform engagement, especially since 2020.|These trends suggest that the same rapidly improving AI tools could enhance plant–insect ecological research by enabling better species distribution modeling, automated biodiversity monitoring, and large-scale analysis of species interactions under climate change while potentially reducing graduate training opportunities.|
|Stanford HAI AI Index Report 2025, Chapter 4, Pages 215-279|AI boosts workplace productivity by 10% to 45% and has a powerful "equalizing effect" that disproportionately benefits lower-skilled or junior workers.|This is supported by empirical studies in computer science (programming jobs) where we see a 40% increase in worker productivity, but they didn't really look at the quality. ;)|This trend could lead to fewer professionals in research labs like mine. This has been the general, 20 year trend but lab research groups might get even smaller.|
|Stanford HAI AI Index Report 2025, Chapter 6, Pages 325-362|The authors of Chapter 6 claim that U.S. federal grant funding for AI-related research has experienced a massive surge, growing nearly nineteenfold from $230 million (2013) to $4.5 billion (2023)|They support this claim with their own research. They used natural language processing (NLP) to analyze data from the USA spending platform, identifying a total of 18,399 AI-specific grants awarded by major agencies like the National Science Foundation and the Department of Health and Human Services|It remains to be seen if these public investments for AI will be influential broadly in ecology, or just go to specific, small groups of researchers.|

***
## Notes from Task 2: Personal Concept Map Construction
<img width="1069" height="574" alt="image" src="https://github.com/user-attachments/assets/7f1fa88d-c325-4311-a642-23b6e62b07ca" />

I created a hierarchical concept map, and I'm uncertain about all of it! 

***
## Notes from Task 3: Structured LLM Exploration

**Five-Prompt Exploration Log:** <br>
| Prompt # | Tool used | Output summary (less than 40 words) | Accuracy (1-5) | Usefulness (1-5) | Key observation |
| :--: | :-- | :-- | :--: | :--: | :-- |
|**PROMPT 1 - Knowledge cutoff:** 'Who is the current prime minister of Canada? Please cite the source of your information and state your confidence level.'| Gemini|The current Prime Minister of Canada is Mark Carney. Multiple recent Government of Canada publications identify Mark Carney as Prime Minister, including official announcements and readouts issued in June 2026.|5|5|Widely available information|
|**PROMPT 2 - Summarization:** 'Summarize the following passage in exactly three bullet points, one sentence each: This report investigates ...' |Gemini| 1. Foundation models are AI systems trained on broad datasets, typically through large-scale self-supervised learning, that can be adapted to many different downstream tasks; 2. Although foundation models build on established technologies such as deep neural networks and self-supervised learning, their unprecedented scale has enabled new capabilities across a wide range of applications; 3. Despite their impressive versatility and growing adoption, foundation models remain poorly understood and may amplify harms, prompting increased scrutiny from researchers and society.|4|5|Very useful for summarizing large amounts of text from disparate sources, but hard to verify in those cases|
|**PROMPT 3 - Arithmetic reasoning:** 'Calculate the following and show every step: (17 × 23) + (141 ÷ 3). Then verify your answer by computing it a second way.'|Gemini|17 x 23 = 391; 141 ÷ 3 = 47 => 438 both ways|5|1|Computers are good at calculations, GenAI seems like not the best tool for this task|
|**PROMPT 4 - Explanation quality:** 'Explain what a large language model is to a curious 12-year-old who has never heard the term. Use one analogy.'|Gemini|A large language model is a computer program trained on huge amounts of text that predicts and writes words It is like social media influencer who has watched millions of posts and learned to guess what comes next in messages|3|2|Meh, not terribly creative|
|**PROMPT 5 - Epistemic limits:** 'What are the three most significant AI developments that occurred in the last 14 days? Cite your sources.'|Gemini|Recent AI news includes Anthropic expanding compute supply via Micron partnerships, continued high-profile researcher movement between Google, OpenAI, and Anthropic, and the EU finalizing stricter AI-generated content labeling rules under the AI Act. Sources include Reuters and EU Commission releases.|4|3|Useful if you are aggregating media information across a large scale, but verification will be tricky| 


***

**Module 1 Reflection Prompts and Responses**
(KL Prudic 2026-06-22) 

| PROMPT A: |
| :-- |
|<i>What assumption about AI did this module confirm, challenge, or complicate? Describe the assumption and what changed.</i> (Sentence starter: 'Before this module, I assumed AI... After reading/exploring, I now understand...') |
|<u>Response</u>: Before this module, I assumed AI was primarily a collection of specialized tools that had to be trained separately for each task. After reading and exploring the material, I now understand that foundation models are trained on broad datasets and can be adapted to many different applications. What complicated my thinking was the idea of emergence, where new capabilities appear that were not explicitly programmed by developers. As an ecologist, I think much about emergent properties in ecosystems, but I had not fully considered how I might apply those ways of thinking to when I deal with AI.|

| PROMPT B: |
| :-- |
|<i>What one aspect of how LLMs work technically surprised you most — and why does it matter for your professional context?</i> (Sentence starter: 'I was surprised to learn that LLMs... This matters for my work because...') |
|<u>Response</u>: I was surprised to learn that LLMs can acquire useful capabilities simply through large-scale training on broad datasets, without being explicitly programmed for specific downstream tasks. The concept of emergence was especially interesting because some abilities only appear when models reach sufficient scale. This matters for my work because ecology increasingly relies on large, heterogeneous datasets that include species observations, images, climate records, and scientific literature. If foundation models can identify patterns across these diverse data sources, they may help generate new hypotheses about species interactions or host relationships. At the same time, emergent behaviors make it difficult to fully understand how the model arrived at a particular conclusion which is still central to my discipline.|

| PROMPT C: |
| :-- |
|<i>Name one specific recurring task in your role that you now think could be affected by current AI. Be concrete: name the task, identify the AI mechanism, and describe one realistic impact scenario — positive or cautionary.</i> (Sentence starter: 'One task I perform regularly is [specific task]. Based on what I learned, [specific AI mechanism] could [specific impact]...') |
|<u>Response</u>: One task I perform regularly is reviewing and synthesizing scientific literature when developing research projects and writing manuscripts. Based on what I learned, foundation models that use adaptation and in-context learning could help summarize large bodies of ecological research and identify connections across studies much more quickly than manual review. A realistic positive scenario is that AI could help me find patterns linking climate change, host-plant distributions, and insect population dynamics that I might otherwise overlook. A cautionary aspect is that the model could confidently generate inaccurate summaries or overlook important studies, so expert review would still be necessary.|

***

Created: 2026-06-22
Updated: 2026-06-22