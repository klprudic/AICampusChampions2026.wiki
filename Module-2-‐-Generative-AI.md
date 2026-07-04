## :cactus: <u>Module 2 [Instructions](https://github.com/UA-AI2S/AI-Champions/wiki/Module-2:-Generative-AI) and Activities

***
## Notes from Reading 1
<u>**Reading 1</u>:** [Wei et al. 2022](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf) 

**Guided reading questions and responses:**

Q1: _What exactly is added to a prompt to make it a chain-of-thought prompt? Reproduce the structure from Figure 1._

<u>Answer:</u> A chain-of-thought (CoT) prompt adds intermediate natural-language reasoning steps between the question and the final answer in each example. Instead of showing only input–output pairs, the prompt contains triples: Question (Input) → Chain of Thought (Reasoning Steps) → Final Answer (Output)

Q2: _This paper chain-of-thought benefits are 'emergent' — they appear only in sufficiently large models. What does this imply for practitioners using smaller or older LLMs?_

<u>Answer:</u> The results imply that practitioners using smaller or older language models should not expect chain-of-thought prompting alone to improve reasoning performance. The authors found that CoT became effective only for models with roughly 100 billion parameters or more; smaller models often generated fluent but illogical reasoning and sometimes performed worse than standard prompting.

Q3: _The paper tests chain-of-thought on arithmetic, symbolic reasoning, and commonsense reasoning tasks. Which of these task types is most analogous to tasks you perform professionally?_

<u>Answer:</u> For my work as a plant-insect ecologist and university professor, commonsense reasoning is the closest analogue. Many professional tasks—interpreting ecological literature, synthesizing evidence across studies, evaluating conservation scenarios, explaining scientific findings to students, and designing research—require integrating biological knowledge and drawing logical conclusions rather than performing arithmetic or symbolic manipulation. Chain-of-thought prompting is especially relevant for these complex, multi-step scientific reasoning tasks.

Q4: _What is the key limitation of the few-shot chain-of-thought approach identified by the authors? Does this concern apply to your planned Task 2 use case?_ 

<u>Answer:</u>  The key limitation is that few-shot chain-of-thought prompting requires manually creating high-quality reasoning examples (exemplars) for each task. Although the annotation burden is relatively small for a few examples, it still requires human effort and expertise, and there is no guarantee that the generated reasoning will always be correct. For my planned Task 2 use case, this limitation is only a minor concern. My tasks (summarizing research papers, developing course materials, and supporting ecological reasoning) do not require building large libraries of exemplars. Instead, I can use modern zero-shot or few-shot prompting with contemporary frontier models that already exhibit strong reasoning abilities, making manual exemplar creation less burdensome than it was when this paper was published.

**Key terms:**
| Term | My Definition|
| :-- | :-- |
| **Chain-of-thought prompting** |A prompting technique that includes step-by-step reasoning examples before the final answer so the model learns to reason through a problem before responding.|
| **Zero-shot prompting** |Asking a language model to perform a task using only an instruction, without providing any worked examples.|
| **Few-shot prompting** |Providing a small number of example input–output pairs so the model can infer how to perform a new task.|
| **Reasoning chain** |The sequence of intermediate natural-language reasoning steps that connects the question to the final answer.|
| **Emergent ability** |A capability that appears only once language models reach a sufficiently large scale; in this paper, effective chain-of-thought reasoning emerged primarily in models with about 100B parameters or more.| 

***
## Notes from Reading 2
<u>**Reading 2</u>:** [Ji et al. 2023](https://dl.acm.org/doi/full/10.1145/3571730)


**Guided reading questions and responses:**

Q1: _How does this paper formally define hallucination in Natural Language Generation? What is the relationship between 'faithfulness' and 'factuality' in their framework?_

<u>Answer:</u> Hallucination is defined as generated text that is not supported by the input or external knowledge, and faithfulness refers to consistency with the source while factuality refers to correctness with respect to real-world truth, which can overlap but are not equivalent.

Q2: _What is the difference between intrinsic and extrinsic hallucination? Give one example of each that could occur in an academic professional document._

<u>Answer:</u> Intrinsic hallucination is when the model contradicts the given source (e.g., wrong method description), while extrinsic hallucination is when it adds unsupported content not found in the source (e.g., invented citation).

Q3: _The paper identifies several causes of hallucination in the training process. Which cause do you think is hardest to mitigate through prompt engineering alone?_

<u>Answer:</u> Hallucinations caused by gaps or errors in the model’s pretrained knowledge are hardest to fix with prompt engineering alone because prompts cannot reliably overwrite or correct learned internal representations.

Q4: _What type of hallucination would you most need to guard against in the professional tasks you identified in your Module 1 reflection?_

<u>Answer:</u> In my professional academic work, I most need to guard against extrinsic hallucinations that could introduce fabricated citations or unsupported empirical claims.

**Key terms:**
| Term | My Definition |
| :-- | :-- |
| **Hallucinations (Natural Language Generation)** |Outputs produced by a generative AI system that are fluent and plausible but contain incorrect, fabricated, or unsupported information relative to reliable sources or the input context.|
| **Intrinsic hallucination** |A falsification that arises when the model’s output contradicts or distorts the provided input text or source material. |
| **Extrinsic hallucination** | A falsification in which the model introduces information not present in the input and not supported by external reliable sources. |
| **Faithfulness** |The degree to which a model’s output accurately and consistently reflects the information contained in the input or trusted source material without adding or altering meaning.|
| **Factually grounding** |The practice or property of anchoring generated content to verifiable external evidence or provided documents to reduce errors and improve reliability.|

***
## Task 1: Structured Tool Comparison

**Five-Task Comparison Matrix:**<br>
| Prompt | Tool A name | Output summary | Accuracy (1-5) | Relevance (1-5) | Format (1-5) | Tool B name | Output summary | Accuracy (1-5) | Relevance (1-5) | Format (1-5) |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| <br>Factual |chatGPT (GPT-5.3-mini model) | Correctly identifies 2017 and *Attention Is All You Need*; APA citation mostly correct but minor formatting inconsistency likely (e.g., venue or italics). | 5 | 5 | 4 | Claude (4.8) | Fully correct year and title with clean, fully compliant APA citation formatting and consistent metadata handling. | 5 | 5 | 5 |
| <br>Summarization| chatGPT (GPT-5.3-mini model) | 100-word summary captures RLHF, instruction tuning, and improved alignment; minor loss of nuance around training pipeline details. | 4 | 5 | 5 | Claude (4.8) | Accurate 100-word summary preserving RLHF pipeline structure and clearly explaining human feedback training loop and alignment gains. | 5 | 5 | 5 |
| <br>Code | chatGPT (GPT-5.3-mini model) | Python function included but may contain subtle statistical error (e.g., sample vs population standard deviation choice or missing edge-case handling). Docstring included. | 3 | 5 | 5 | Claude (4.8) | Fully correct Python function with proper handling of mean, median, and standard deviation, including robust edge-case behavior. | 5 | 5 | 5 |
| <br>Professional Writing | chatGPT (GPT-5.3-mini model) | 174-word polished email declining speaking invitation due to scheduling conflict; warm tone, professional structure, and clear invitation for future opportunities. | 5 | 5 | 5 | Claude (4.8) | Slightly more concise and rhetorically refined decline email with improved flow and reduced redundancy while maintaining warmth. | 5 | 5 | 5 |
| <br>Balanced Argument | chatGPT (GPT-5.3-mini model) | Two-sided argument is balanced but somewhat generic; pros and cons are clear but lack deeper institutional or enforcement complexity. | 4 | 5 | 5 | Claude (4.8) | More nuanced two-sided argument including enforcement feasibility, compliance burden, and academic integrity implications. | 5 | 5 | 5 |

*Reflection:* chatGPT (GPT-5.3-mini model) performs within a mid-to-high accuracy band (≈60–85%), with strongest performance in professional writing and weakest performance in programming tasks. Claude (4.8) consistently produces more reliable outputs across all categories, particularly in code correctness and nuance in reasoning-heavy summaries. The largest performance gap emerges in structured computational tasks, while differences in writing quality are comparatively small for these specific prompts.

***
## Task 2: Prompt Engineering Lab

**Prompt Engineering Iteration Log:** <br>

| My target task: |
| :-- |
|  <br>4-criteria rubric, GenEd online course, film review with GenAI|

| VERSION 1 - Zero-shot prompt:  | 
|:-- |
| <br>Create a 4-criteria rubric for grading a freshman film studies assignment involving a GenAI-generated Gene Siskel-style film review followed by student revision and justification|

| Version 1 - Output | Notes | 
| :-- | :-- |
|  <br>Summary|A basic rubric with four criteria: film analysis quality, creativity of professional, well-known film critic voice imitation, quality of revision/edits, and writing mechanics/clarity. Each criterion includes brief performance descriptors (excellent, good, fair, poor).|
|  <br>Quality Score|3|
|  <br> Weaknesses|1) Criteria are too generic and not tightly aligned to GenAI-specific learning objectives (e.g., prompt use, critique of AI output). 2) Performance levels are underdeveloped and lack measurable or behavioral descriptors. |

|VERSION 2 - Role specification prompt: | 
| :-- | 
|  <br> You are an experienced curriculum designer at a research-intensive university who specializes in media literacy and generative AI pedagogy. Create a 4-criteria rubric for grading a freshman film studies assignment involving a GenAI-generated Gene Siskel-style film review followed by student revision and justification.|

| VERSION 2 - Output | Notes | 
| :-- | :-- |
|   <br> Summary  | Rubric becomes more structured, explicitly adding criteria for “AI engagement and critique” alongside analysis, voice imitation, and revision quality. Descriptors become more precise, referencing observable student behaviors (e.g., “identifies limitations of AI output”).|
|   <br> Quality Score |4|


| VERSION 3 - Few-shot example: | 
| :-- |
|  <br> You are an experienced curriculum designer at a research-intensive university who specializes in media literacy and generative AI pedagogy. Example of a strong rubric criterion: AI Reflection & Revision Quality: Excellent work clearly identifies specific strengths and weaknesses of the GenAI output, provides evidence-based revisions, and explains why changes improve accuracy, tone, or interpretive depth. Create a 4-criteria rubric for grading a freshman film studies assignment involving a GenAI-generated professional film critic film review followed by student revision and justification.   |


| VERSION 3 - Output | Notes | 
| :-- | :-- |
|  <br> Summary| Rubric becomes more aligned and pedagogically grounded. Revision criterion is significantly improved and more explicit about metacognition and justification quality. Stronger differentiation between performance levels across criteria.|
|  <br>Quality Score | 5|


| VERSION 4 - Chain-of-thought prompt: | 
| :-- |
|   <br> You are an experienced curriculum designer at a research-intensive university who specializes in media literacy and generative AI pedagogy.Before writing, think step by step through: (1) Who is the audience? (2) What is the single most important point? (3) What tone is appropriate? Then produce a 4-criteria rubric for grading a freshman film studies assignment involving a GenAI-generated professional film critic-style film review followed by student revision and justification.|

| VERSION 4 - Output | Notes | 
| :-- | :-- |
|  <br> Summary|Final rubric is highly structured, clearly aligned to freshman-level expectations, and integrates GenAI literacy explicitly. It balances film analysis, voice/style execution, critical evaluation of AI output, and revision justification with clear performance bands. |
|  <br>Quality Score | 5|


*Reflection:* Across the four iterations, the rubric evolved from a generic grading framework into a more pedagogically precise instrument aligned with GenAI-integrated film studies instruction. The zero-shot version produced a reasonable but surface-level structure, lacking specificity and measurable performance indicators. Adding a role specification significantly improved alignment by introducing pedagogical intent and encouraging attention to AI literacy and revision practices. The few-shot example produced the largest improvement by concretely modeling what “good” looks like, especially for the revision and justification criterion, which is central to the assignment’s learning goals. The final chain-of-thought prompt did not radically change content but improved organization and completeness, ensuring all criteria were balanced and appropriately framed for a freshman audience. Overall, the few-shot example produced the greatest single improvement because it anchored abstract expectations in an explicit exemplar, reducing ambiguity in how GenAI critique and revision should be assessed in student work.

***
## Task 3: Hallucination Detection Audit

**Hallucination Audit Log:**<br>

| Text | Claim | Accuracy | Verification Source | Hallucination type | Severity Low/Med/High |
| :-- | :-- | :-- | :-- | :-- | :-- |
|<br> The film *Jurassic Park* (1992) was directed by George Lucas. | Director attribution claim | N | IMDb; Britannica film entry | Factual | High |
|<br> The movie grossed over $1 billion in its opening weekend.| Box office performance claim | N | Box Office Mojo | Extrinsic/Statistical | High |
|<br> Critics in 1993 generally agreed it was Spielberg’s weakest film. | Critical consensus claim | Uncertain | Rotten Tomatoes archives; contemporary reviews | Relational/Causal | Medium |
|<br> The dinosaurs were created using AI-generated CGI systems developed in the 1980s. | Technology attribution claim | N | Visual effects history sources (ILM documentation) | Intrinsic | High |
|<br> The film was released in summer, which contributed to its global cultural impact. | Timing → impact relationship | Y (partially supported) | Film release records + media studies sources | Temporal + Factual | Medium |
|<br> The film was first shown at the Cannes Film Festival in 1991. | Release history claim | N | Festival archives; production history | Extrinsic/Statistical | Medium |

***
## Task 4: AI Tool Landscape Annotation

**Tool Annotation Table:**<br>
| Tool name | Modality | Access status | Best use case for my role | Key institutional concern |
| :-- | :-- | :-- | :-- | :-- |
|ChatGPT (GPT-5-class) | Text, code, multimodal | Freemium / institutional licensing possible | Designing GenAI-based assignments (e.g., Siskel-style film review), rubric creation, hallucination audits, ecological storytelling prompts | FERPA risks, hallucinated “facts,” student overreliance
|Claude (Anthropic 4.8) | Text, long-context reasoning | Freemium + paid | Syllabus redesign, long-form assignment scaffolding, policy drafting for GenAI use in Gen Ed courses | Data governance, opacity of training data
|Gemini (Google Workspace AI) | Text, multimodal, Docs/Slides integration | Freemium / institutional Workspace | Embedded course material creation, lecture slide generation, collaborative student assignments | Cloud data retention, student data exposure
|Microsoft Copilot (M365) | Text, productivity AI | Institutionally licensed (often) | Email drafting, administrative workflows, syllabus revisions, grading comment templates | Institutional data leakage via Microsoft Graph
|Perplexity AI | Text + retrieval search | Freemium | Fact-checking student-generated film claims, verifying hallucinations in assignments | Source reliability, citation transparency
|NotebookLM (Google) | Text + grounded document reasoning | Freemium / Google account | Course-specific “closed knowledge system” for WFSC 140 readings, student film analysis packets, bounded hallucination-free study guides | Data privacy, source upload governance, intellectual property of course materials
|Tableau / Power BI / Flourish (Data Viz tools) | Data visualization | Freemium / institutional licenses (varies) | Teaching biodiversity trends, species distribution outputs, climate shift visualizations for swallowtail butterfly research | Misleading visual framing, data literacy gaps in students
|Adobe Firefly | Image + generative design | Paid / Adobe EDU licensing | Creating ethically safer generative visuals for ecology/film assignments; demonstrating synthetic media bias | IP ambiguity, model training transparency
|Adobe Express | Visual + multimedia design | Freemium / EDU tiers | Student film review posters, visual storytelling assignments, Gen Ed media projects | Accessibility compliance, template over-reliance
|Runway ML | Video generation/editing | Paid tiers | Teaching synthetic film creation and media manipulation literacy in film studies context | Deepfake ethics, copyright, misinformation
|Otter.ai / transcription AI | Audio → text | Freemium + paid | Lecture summaries, accessibility support, discussion capture for reflection assignments | Consent, classroom recording ethics
|Datawrapper | Data visualization | Freemium | Student-friendly ecological data storytelling (e.g., climate impacts on species richness maps) | Oversimplification of ecological uncertainty

## *Common GenAI Instructional Tools*
![image](https://github.com/klprudic/AICampusChampions2026/blob/main/Images/GenAI-InstructionTools.png)

*** 

Created: 06/23/2026 (KL Prudic)

