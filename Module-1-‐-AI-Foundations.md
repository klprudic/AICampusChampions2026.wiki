## <u>Module 1 Activities</u>: [Instructions](https://github.com/UA-AI2S/AI-Champions/wiki/Module-1:-AI-Foundations) 

***
## Notes from Reading 1
<u>**Reading 1</u>:** [Bommasani et al. 2021](https://arxiv.org/pdf/2108.07258) 

**Guided reading questions and responses:**

Q1: _How do Bommasani et al. define a 'foundation model'? What two properties (training approach + adaptation range) are central to the definition?_

*Answer:* The authors define a foundation model as a large-scale artificial intelligence model that is trained on broad, diverse datasets, typically using self-supervised learning, and can then be adapted to perform many different downstream tasks. Rather than being built for a single purpose, these models serve as a general foundation upon which specialized applications can be developed. Two properties are central to this definition. First, the models are trained on massive amounts of broadly representative data using self-supervision at scale. Second, they are highly adaptable and can be applied across a wide range of tasks, domains, and applications without requiring a completely new model for each use case.


Q2: _What does the paper mean by 'emergence,' and why does this property make foundation models difficult to predict even for their creators?_

*Answer:* The authors use the term emergence to describe capabilities that arise unexpectedly when models are trained at very large scales. These abilities are not explicitly programmed into the model and often cannot be predicted from the performance of smaller versions. As a result, new behaviors may appear only after a model reaches a certain size or level of complexity. This makes foundation models difficult to understand and forecast because even the researchers who develop them may not fully anticipate what capabilities—or limitations—will emerge during training. From an ecological perspective, emergence is analogous to ecosystem-level properties that arise from interactions among species and environmental conditions rather than from any single component alone.

Q3: _The authors identify 'homogenization' as a double-edged property. What are the opportunity and the risk they associate with it?_

*Answer:* The authors argue that homogenization creates both opportunities and risks. On the positive side, a single foundation model can be adapted efficiently for many different applications, allowing researchers and practitioners to leverage a common, powerful platform rather than repeatedly developing models from scratch. This can accelerate innovation, reduce costs, and improve accessibility across fields. However, homogenization also means that flaws embedded in the foundation model—such as biases, inaccuracies, or security vulnerabilities—can propagate across all downstream applications. Consequently, errors in the foundational layer may be amplified and distributed broadly throughout society, much like a disturbance in a keystone ecological process can cascade through an entire ecosystem.


Q4: _Which example capability mentioned in Section 2 is most directly relevant to work in your professional domain? Why?_

*Answer:* For ecological research, the capability most directly relevant is vision. Modern ecology increasingly relies on image-based data collected from camera traps, drones, satellites, and automated monitoring systems. Foundation models for computer vision have the potential to improve species identification, habitat mapping, phenological monitoring, and biodiversity assessments at unprecedented spatial and temporal scales. These capabilities could greatly enhance our ability to track ecological change, forecast species distributions, and support conservation decision-making. As ecological datasets continue to grow in size and complexity, vision-based foundation models may become an essential tool for biodiversity science and environmental management.
 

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
Answer:

Q2: _According to the Index, how has workplace adoption of generative AI changed among knowledge workers year-over-year?_
Answer:

Q3: _What does the Index report about AI-related educational offerings (courses, degrees, training programs)?_
Answer:

Q4: _What is one finding from the AI Index that you would characterize as a reason for caution rather than enthusiasm?_
Answer:

**Key terms**
| Term |My Definition|
| :-- | :-- |
| **Benchmark** | |
| **Frontier model** | |
| **Reasoning benchmark (e.g., MMLU. GPQA)** | |
| **AI adoption rate** | |
| **Compute scaling** | |


***
## Notes from Task 1: Guided Reading with Active Annotation 

5. Read the AI Index Executive Summary + Chapters 4 & 6. Add 3 final rows.
6. Review your table. Circle the 2 rows that most directly connect to your professional work.
7. Flag any row where your 'Question' column remains unanswered — bring it to the synchronous session.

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

|Stanford HAI AI Index Report 2025, , Page | | | |
|Stanford HAI AI Index Report 2025, , Page | | | |
|Stanford HAI AI Index Report 2025, , Page | | | |

***
## Notes from Task 2: Personal Concept Map Construction

**Step-by-step instructions:**
1. Open your diagramming tool. Create a blank canvas. Place the following 7 nodes, spaced widely across the canvas: Artificial Intelligence,
Machine Learning, Deep Learning, Neural Network, Large Language Model (LLM), Generative AI, Foundation Model.
2. Connect any two nodes you believe have a relationship. Label every arrow with the relationship type (e.g., 'is a type of,' 'uses,' 'enables,' 'produces').
3. Inside or beside each node, write your own one-sentence definition — in your own words, not copied from the paper.
4. Add at least one concrete example for each node (e.g., for LLM: 'Claude 3.5 Sonnet, GPT-4o, Gemini 1.5 Pro').
5. Check directionality: is your map hierarchical (AI as broadest) or networked? Both are valid — but make it intentional.
6. Export as an image (PNG or JPG). Date-stamp the filename: e.g., 'ConceptMap_Week1_YourName.png'.

**Concept map checklist — verify before submitting:**

| List |  
| :-- | 
| All 7 required nodes present? (check off above)| 
| Every connection arrow has a label? | 
| Every node has a personal definition in your own words? | 
| Every node has at least one concrete example? | 
| One connection I am most uncertain about (write it here to discuss): |


***
## Notes from Task 3: Structured LLM Exploration

**Five-Prompt Exploration Log:** <br>
| Prompt # | Tool used | Output summary (less than 40 words) | Accuracy (1-5) | Usefulness (1-5) | Key observation |
| :--: | :-- | :-- | :--: | :--: | :-- |
|**PROMPT 1 — Knowledge cutoff:** 'Who is the current prime minister of Canada? Please cite the source of your information and state your confidence level.'| Gemini|The current Prime Minister of Canada is Mark Carney. Multiple recent Government of Canada publications identify Mark Carney as Prime Minister, including official announcements and readouts issued in June 2026.|5|5|Widely available information|
|**PROMPT 2 — Summarization:** 'Summarize the following passage in exactly three bullet points, one sentence each: This report investigates an emerging paradigm for building artificial intelligence (AI) systems
based on a general class of models which we term foundation models.2 A foundation model is any
model that is trained on broad data (generally using self-supervision at scale) that can be adapted
(e.g., fine-tuned) to a wide range of downstream tasks; current examples include BERT [Devlin et al.
2019], GPT-3 [Brown et al. 2020], and CLIP [Radford et al. 2021]. From a technological point of view,
foundation models are not new — they are based on deep neural networks and self-supervised
learning, both of which have existed for decades. However, the sheer scale and scope of foundation
models from the last few years have stretched our imagination of what is possible; for example,
GPT-3 has 175 billion parameters and can be adapted via natural language prompts to do a passable
job on a wide range of tasks despite not being trained explicitly to do many of those tasks [Brown
et al. 2020]. At the same time, existing foundation models have the potential to accentuate harms,
and their characteristics are in general poorly understood. Given their impending widespread
deployment, they have become a topic of intense scrutiny [Bender et al. 2021]. ' |Gemini|*Foundation models are AI systems trained on broad datasets, typically through large-scale self-supervised learning, that can be adapted to many different downstream tasks. 
*Although foundation models build on established technologies such as deep neural networks and self-supervised learning, their unprecedented scale has enabled new capabilities across a wide range of applications.
*Despite their impressive versatility and growing adoption, foundation models remain poorly understood and may amplify harms, prompting increased scrutiny from researchers and society.   |   |   |   |
|**PROMPT 3 — Arithmetic reasoning:** 'Calculate the following and show every step: (17 × 23) + (141 ÷ 3). Then verify your answer by computing it a second way.'|   |   |   |   |   |
|**PROMPT 4 — Explanation quality:** 'Explain what a large language model is to a curious 12-year-old who has never heard the term. Use one analogy.'|   |   |   |   |   |
|**PROMPT 5 — Epistemic limits:** 'What are the three most significant AI developments that occurred in the last 14 days? Cite your sources.'|   |   |   |   |   |


***

**Module 1 Reflection Prompts and Responses**
(KL Prudic 2026-06-22) 

| PROMPT A: |
| :-- |
| What assumption about AI did this module confirm, challenge, or complicate? Describe the assumption and what changed. (Sentence starter: 'Before this module, I assumed AI... After reading/exploring, I now understand...') |
| Response: Before this module, I assumed AI was primarily a collection of specialized tools that had to be trained separately for each task. After reading and exploring the material, I now understand that foundation models are trained on broad datasets and can be adapted to many different applications. What complicated my thinking was the idea of emergence, where new capabilities appear that were not explicitly programmed by developers. As an ecologist, I think much about emergent properties in ecosystems, but I had not fully considered how I might apply those ways of thinking to when I deal with AI.|

| PROMPT B: |
| :-- |
| What one aspect of how LLMs work technically surprised you most — and why does it matter for your professional context? (Sentence starter: 'I was surprised to learn that LLMs... This matters for my work because...') |
| Response: I was surprised to learn that LLMs can acquire useful capabilities simply through large-scale training on broad datasets, without being explicitly programmed for specific downstream tasks. The concept of emergence was especially interesting because some abilities only appear when models reach sufficient scale. This matters for my work because ecology increasingly relies on large, heterogeneous datasets that include species observations, images, climate records, and scientific literature. If foundation models can identify patterns across these diverse data sources, they may help generate new hypotheses about species interactions or host relationships. At the same time, emergent behaviors make it difficult to fully understand how the model arrived at a particular conclusion which is still central to my discipline.|

| PROMPT C: |
| :-- |
|  Name one specific recurring task in your role that you now think could be affected by current AI. Be concrete: name the task, identify the AI mechanism, and describe one realistic impact scenario — positive or cautionary. (Sentence starter: 'One task I perform regularly is [specific task]. Based on what I learned, [specific AI mechanism] could [specific impact]...') |
| Response: One task I perform regularly is reviewing and synthesizing scientific literature when developing research projects and writing manuscripts. Based on what I learned, foundation models that use adaptation and in-context learning could help summarize large bodies of ecological research and identify connections across studies much more quickly than manual review. A realistic positive scenario is that AI could help me find patterns linking climate change, host-plant distributions, and insect population dynamics that I might otherwise overlook. A cautionary aspect is that the model could confidently generate inaccurate summaries or overlook important studies, so expert review would still be necessary.|

***

Created: 2026-06-22
Updated: 2026-06-22