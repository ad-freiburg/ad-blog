---
title: "GRASP: Demonstrating Multimodal Reasoning and SPARQL Generation across Knowledge Graphs"
date: 2026-11-29T12:00:00+01:00
author: "Yorick Schiffer"
tags: [grasp, multimodal, sparql, question-answering, knowledge-graphs]
categories: ["project"]
draft: false
description: "GRASP answers natural-language questions over arbitrary knowledge graphs — now with multimodal inputs: images, audio, documents and OCR."
image: "img/grasp-multimodal-thumbnail.png"
---

## Introduction

GRASP [[1]](#ref-grasp) is an approach for answering questions on arbitrary given knowledge graphs without requiring training or graph-specific information.
The GRASP Agent (LLM) iteratively explores a given knowledge graph through predefined functions and constructs a SPARQL query to answer a natural-language question.

This work extends the 2025 GRASP demo system [[2]](#ref-grasp-demo) with multimodal capabilities.
Besides exploring RDF knowledge graphs, the system can process and retrieve information
from linked text, images, audio and documents using vision language models (VLMs), audio language models (ALMs) and OCR.
The resulting multimodal evidence is linked to the knowledge graph and can be used by the GRASP agent
when answering questions and generating SPARQL queries.
The system comprises the GRASP Agent, multimodal processing and indexing components, knowledge graph storage,
and a web application (see figure below).

## Related Work

SPARQL-based question answering is part of knowledge-graph question answering,
where approaches are commonly fine-tuned for a particular benchmark or knowledge graph [[4]](#ref-decaf), [[5]](#ref-rog), [[6]](#ref-chatkbqa),
use graph-specific in-context examples or schema information [[7]](#ref-few-shot-transfer), [[8]](#ref-dont-generate), [[9]](#ref-debate-on-graph), [[12]](#ref-dabramo2025),
or explore the knowledge graph iteratively while constructing a query [[1]](#ref-grasp), [[10]](#ref-spinach), [[11]](#ref-think-on-graph), [[13]](#ref-aruqula2025).

GRASP [[1]](#ref-grasp) belongs to the latter category and is designed for arbitrary RDF knowledge graphs.
This demo implements multimodal inputs that guide its graph exploration.
Among related exploratory systems, [SPINACH](https://spinach.genie.stanford.edu) [[10]](#ref-spinach)
provides a public conversational demo but is limited to Wikidata [[3]](#ref-wikidata).

Related multimodal knowledge-based question answering approaches combine
multiple modalities with structured knowledge graphs [[14]](#ref-mail), [[15]](#ref-mr-mkg).

## System

In the following, we describe the main components of the system, which consist of
an LLM-based agent that controls the function calls (see [GRASP Agent](#grasp-agent)),
the indices used by the agent to search the knowledge graphs,
the configuration options that allow users to adapt the system to their needs
and additional multimodal components for processing different types of user inputs like audio and images (see [Multimodal Pipeline and Processing](#multimodal-pipeline-and-processing)).

The GRASP CLI is the main tool for working with the GRASP system.
It is used to prepare knowledge graphs, build indices, start a GRASP server and
run the GRASP agent. GRASP can also be used in a full client-server setup,
see Fig. 1 ([PDF](img/GRASP-flow.pdf), [SVG](img/GRASP-flow.svg)).

<img src="img/GRASP-flow.png" width="850">

*Fig. 1: The GRASP system — webapp, server with the GRASP agent, multimodal components, indices and SPARQL endpoints.*

The GRASP system retains the general architecture of the GRASP demo system from 2025.
Knowledge graphs can be accessed by the GRASP agent through SPARQL endpoints and
complemented by pre-computed search indices: prefix-keyword indices support efficient entity lookup,
whereas similarity-based indices retrieve semantically related properties.
A single YAML configuration file configures the language model (LLM) used for the agent,
as well as the vision language models (VLMs) and audio language models (ALMs) for multimodal analysis.
Also the selectable knowledge graphs and endpoints as well as the deployment settings can be customised in this manner.

Our 2026 extension adds multimodal inputs and retrieval to this architecture.
Besides a textual question or STT transcription, users can provide documents*, images, or audio files alongside their natural-language question, see Figure below.

\* Document ingestion is implemented via frontend PDF-page-to-image conversion and downstream extraction is performed through image-analysis using OCR.

<img src="img/grasp-input.png" width="600">

### GRASP Agent

GRASP employs an LLM agent that iteratively explores one or more RDF knowledge graphs through function calls.
The agent identifies relevant entities and properties, inspects local graph structure,
executes SPARQL queries, and produces an answer based on the obtained results.
Where supported by the model provider, constrained decoding ensures
that generated function calls conform to the available signatures.

In contrast to the previous demo system, the agent can additionally
access processed multimodal inputs. It may load an attachment,
request a modality-specific analysis, and use the resulting evidence to
identify entities or relations before generating a SPARQL query.
Multimodal information therefore serves as contextual guidance for the exploration process,
while the final answer remains grounded in the selected knowledge graph.

The system also supports general question answering and multi-turn interaction.
For follow-up questions, the interaction history preserves both prior agent actions
and the intermediate representations derived from uploaded inputs.

### Multimodal Pipeline and Processing

The main addition in this demo is a multimodal pipeline that converts
non-graph inputs into compact textual evidence for the agent. The pipeline
supports text, documents, images, and audio. Rather than passing raw media
directly to the agent by default, it constructs a structured representation
containing extracted text, candidate entities and relations, source references,
and confidence estimates. When the `--load-user-input` option is
enabled and supported by the selected model, the GRASP agent can additionally load
the original user-provided media directly into context.

For images, a vision-language model can generate descriptions, identify visible
entities and relations, and perform OCR where possible.
Audio is captioned or analysed by an audio-capable language model,
which produces a summary and may describe the spoken language and sound quality.
The resulting evidence is made available to the GRASP agent during its exploration of the knowledge graph.

The agent can also retrieve and analyse multimodal artifacts linked to knowledge-graph entities.
This allows it to combine information from visual or audio artifacts with textual graph data.
The extracted evidence, candidate entity and property links, and references to source fragments are added to the agent context.
However, these extractions are treated as hypotheses rather than as verified facts.
Before using an extracted entity or relation in an executable SPARQL query,
the agent is instructed to validate it through entity or property search,
graph inspection, or a preliminary query.

Intermediate evidence is retained across turns, enabling follow-up questions
about prior uploads. For example, a user can request further knowledge-graph
information about an entity identified in a previously submitted image.

### Multimodal Functions

The multimodal extension provides two additional functions for loading and
analysing user-provided or knowledge-graph-linked artifacts.
Both functions complement the existing knowledge-graph exploration functions and do not replace entity search,
property search, graph inspection, or SPARQL execution.

- **`load(input, modality)`:**
    Prepares an image or audio input for use by a model. The input can be a
    user attachment, an artifact linked to a knowledge-graph entity, a public
    URL, a local file, a Base64 string, or a data URL. A reference such as
    `USER_INPUT<i>` points to an attachment supplied earlier.

    For images, the function returns an `image_url` object and may
    resize or compress the image to meet payload limits. For audio, it returns
    an `input_audio` object with Base64-encoded audio and normalised
    format metadata. The function prepares the media without interpreting
    its contents.

- **`analyse(input, modality, models, prompt)`:**
    Extracts evidence from the media. For images, it passes a task-specific
    `prompt` to one or more configured vision-language models. For
    audio, it uses a configured audio-capable language model, with captioning
    as a fallback where applicable.

    The function returns free text or JSON that conforms to a predefined
    schema, depending on the configuration. For an image, it can describe the
    scene, read visible text, suggest entities and relations, and provide
    clues about the location. It can also suggest identities and report the
    confidence and evidence for those suggestions. For audio, it can
    summarize the content, identify the language, list key points, note
    noise or recording quality, and suggest identities.

    GRASP uses these outputs as leads. Before relying on a candidate entity
    or relation in a SPARQL query or factual answer, the agent checks it
    against the graph by searching for entities or properties, inspecting
    graph triples, or running a query.

<img src="img/analyze-input.png" width="400">
<img src="img/analyze-output.png" width="700">

*Structured evidence extracted from a newspaper front page [[19]](#ref-gt-frontpage) by GRASP, including visible text and the entity Angela Merkel.*

## Evaluation

We assessed multimodal GRASP capabilities for knowledge grounded visual question answering (VQA)
with a focus on tasks that combine recognition of entities from a visual anchor with external factual knowledge.
For this, we considered three different VQA benchmarks: WikiVQABench [[17]](#ref-wikivqa) for assessing
capabilities on knowledge grounded questions over Wikipedia images, an adapted subset of the
ReasonVQA benchmark [[16]](#ref-reasonvqa) and the M³VQA benchmark [[18]](#ref-m3vqa), focusing more on extensive multi-hop reasoning.
The benchmarks evaluate the ability to recognize objects or entities in an image and trace relation chains to fetch outside information that can not be inferred based on the image alone.

### Benchmarks

All methods received the same image question pairs and
answer options and were scored using the
same evaluation methods.

**WikiVQA** — The WikiVQABench benchmark [[17]](#ref-wikivqa) consists of 344 human-curated multiple-choice questions.
It combines Wikipedia images and their captions with structured knowledge from Wikidata [[3]](#ref-wikidata).

<img src="img/wikivqa_168.jpg" width="300">

*Example question: "There is a famous battle, named after the place marked in red in the picture. In which year did it take place?" — the reasoning chain goes from the red-marked location (Wareo, map [[21]](#ref-fig-wareo-map)) to the associated event (Battle of Wareo) to the year (1943).*

**ReasonVQA** — For ReasonVQA [[16]](#ref-reasonvqa) we selected a subset covering a wide variety of question categories, prioritizing multi step reasoning questions that combine visual information with structured knowledge.
Because the dataset was generated, we additionally modified our subset of 100 questions by curating
the wording of the questions to avoid ambiguity and removing unsuitable options from the multiple-choice selection.

<img src="img/reasonvqa_4434145.jpg" width="300">

*Example question (image from Visual Genome [[20]](#ref-krishna2017visualgenome)): "In this photo, a drinking glass on the table stands next to a bottle of hot sauce; where was the founder of that hot sauce born?" — the reasoning chain goes from the bottle (Tabasco) to its founder (Edmund McIlhenny) to his birthplace (Hagerstown).*

**M³VQA** — The 124 question subset from the M³VQA benchmark [[18]](#ref-m3vqa) is made up of the most complex questions featuring six or more entities in their reasoning chain to evaluate multimodal, multi-entity and multi-hop reasoning.
This subset is selected for its higher reasoning complexity combining visual evidence from multiple images through sequential and parallel reasoning steps.
However it comes with a low diversity of question topics relative to the entire benchmark.

<img src="img/m3vqa_0003818.jpg" width="300">

*Example question: "Which of the brands in the picture, Facebook and Mercedes-Benz, was established latest?" — the reasoning chain collects founding years of six brands visible in the image and mentioned in the question and picks the most recent one (Facebook).*

### Setup

We evaluated GRASP with three different GRASP agent models:
`DeepSeek-V4.1 Flash`, `GLM-5.3 Flash` and `GPT-6 Luna`.
We used the `sparql-qa` task mode with
the config `--load-user-input` turned on, as this gave the best results for GRASP and outperformed the separate
GRASP Agent and VLM analyse setup.

We additionally compare against a PydanticAI-based agent that directly processes the image and question
and accesses the knowledge graph through simple label-search and SPARQL-query tools.

The RAW baseline uses the same model backbones to answer each question from the provided image and answer options,
relying only on internal knowledge without accessing any tools.

The basic KG agent baseline (Pydantic) answers directly from the given image, question and options. Implemented with [PydanticAI](https://github.com/pydantic/pydantic-ai) [[22]](#ref-pydanticai), it uses the same model backbones with two simple tool calls for KG access:
`query_sparql` which executes an arbitrary SPARQL query and
`search_label` that searches for entities or properties in the knowledge graph by label or alias substring.

### Results

| Benchmark | Model | RAW | GRASP | Pydantic |
|---|---|---|---|---|
| M³VQA | GLM-5.3 Flash | 26.6 | 23.4 | **29.0** |
|  | GPT-6 Luna | **34.7** | 31.5 | 33.9 |
|  | DeepSeek V4.1 Flash | 21.8 | **34.7** | 33.9 |
| WikiVQABench | GLM-5.3 Flash | 78.8 | **82.6** | 77.6 |
|  | GPT-6 Luna | 75.3 | **81.7** | 74.7 |
|  | DeepSeek V4.1 Flash | 72.1 | **80.8** | 75.3 |
| ReasonVQA | GLM-5.3 Flash | 92.0 | **94.0** | 88.0 |
|  | GPT-6 Luna | 94.0 | **96.0** | 90.0 |
|  | DeepSeek V4.1 Flash | 87.0 | **95.0** | 93.0 |

GRASP shows a high improvement in the WikiVQA benchmark while the differences in performance over the ReasonVQA subset remain small.
On M³VQA there is no clear winner as the questions remain hard for all methods and models and the scoring is more difficult, as the benchmark is built as a clear multiple-choice quiz with exact answers.
In total GRASP could outperform the baselines on two benchmarks.

## Conclusion

We present a multimodal extension to GRASP that can provide verifiable answers and generate SPARQL queries over arbitrary knowledge graphs based on textual, visual and acoustic inputs.

### Findings

Trace-level analysis showed that GRASP can effectively combine visual recognition with explicit Wikidata retrieval to succeed where single-shot answering over the model's parametric knowledge fails.

However, a successful SPARQL execution is not enough, when initial image-to-entity anchoring is incorrect.

Answer finalisation was also a notable failure mode, as GPT-6 Luna answered correctly through the required `answer()` tool call in 50.3% of the WikiVQABench questions, while another 31.4% could only be salvaged from the last assistant message, where the GRASP Agent had answered but never committed its solution.

**Successful trace** [[17]](#ref-wikivqa): GRASP correctly identifies Duvvuri Subbamma from the inscription of a sculpture and retrieves her party affiliation (Indian National Congress) from Wikidata.

<img src="img/wikivqa_129.jpg" width="300">

**Failure trace** [[17]](#ref-wikivqa): GRASP misidentifies a temple as the Temple of Eshmun and then retrieves Sidon as its location — a valid SPARQL result, but incorrect for the image.

<img src="img/wikivqa_121.jpg" width="300">

### Limitations

The evaluation is limited by the generalization of the benchmarks and their small, curated subsets:
the full 344-question WikiVQA test set, a quota-sampled subset of 100 ReasonVQA
questions, and the 124 hardest (six- and seven-hop) M³VQA
questions. The results may not generalize to the full ReasonVQA or M³VQA benchmarks or other knowledge-grounded VQA beyond Wikidata.

Finding the correct answer relies on the recognition of a suitable visual anchor,
as the knowledge graph exploration depends on the recognized entities in order for the GRASP Agent to retrieve the right properties,
entities and relations and on the selected knowledge graph containing the required information.
A valid SPARQL result therefore does not guarantee a correct answer.

The scoring also introduces an issue, as GRASP can successfully solve a VQA question but fail to submit the final answer through the required `answer()` call.
Therefore we scored the model's final assistant message in an independent audit, when no output was committed by the GRASP Agent.
The M³VQA scores were not audited in this way and should be interpreted as an upper-bound estimate.

In prior tests, we observed that loading the multimodal evidence directly into context improves the performance, outperforming visual extraction by a separate model.

<footer>
    <h1 id="references"> References </h1>
    <ol id="references-ol">
        <li id="ref-grasp"> S. Walter and H. Bast, "GRASP: Generic Reasoning and SPARQL Generation across Knowledge Graphs," in <em>The Semantic Web – ISWC 2025</em>, LNCS vol. 16140, Springer, pp. 271–289, 2025. doi: <a href="https://doi.org/10.1007/978-3-032-09527-5_15">10.1007/978-3-032-09527-5_15</a>, <a href="https://arxiv.org/abs/2507.08107">arXiv:2507.08107</a>. </li>
        <li id="ref-grasp-demo"> S. Walter and H. Bast, "GRASP: Generic Reasoning and SPARQL Generation across Knowledge Graphs – Demo System," in <em>ISWC 2025 Companion Volume</em>, 2025, pp. 475–482. </li>
        <li id="ref-wikidata"> D. Vrandečić and M. Krötzsch, "Wikidata: A Free Collaborative Knowledgebase," <em>Communications of the ACM</em>, vol. 57, pp. 78–85, 2014. </li>
        <li id="ref-decaf"> D. Yu et al., "DecAF: Joint Decoding of Answers and Logical Forms for Question Answering over Knowledge Bases," in <em>ICLR</em>, OpenReview.net, 2023. </li>
        <li id="ref-rog"> L. Luo, Y. Li, G. Haffari, and S. Pan, "Reasoning on Graphs: Faithful and Interpretable Large Language Model Reasoning," in <em>ICLR</em>, OpenReview.net, 2024. </li>
        <li id="ref-chatkbqa"> H. Luo et al., "ChatKBQA: A Generate-then-Retrieve Framework for Knowledge Base Question Answering with Fine-tuned Large Language Models," in <em>ACL (Findings)</em>, Association for Computational Linguistics, 2024, pp. 2039–2056. </li>
        <li id="ref-few-shot-transfer"> M. Patidar, R. Sawhney, A. K. Singh, B. Chatterjee, Mausam, and I. Bhattacharya, "Few-shot Transfer Learning for Knowledge Base Question Answering: Fusing Supervised Models with In-context Learning," in <em>ACL (1)</em>, Association for Computational Linguistics, 2024, pp. 9147–9165. </li>
        <li id="ref-dont-generate"> Y. Gu, X. Deng, and Y. Su, "Don't Generate, Discriminate: A Proposal for Grounding Language Models to Real-World Environments," in <em>ACL (1)</em>, Association for Computational Linguistics, 2023, pp. 4928–4949. </li>
        <li id="ref-debate-on-graph"> J. Ma et al., "Debate on Graph: A Flexible and Reliable Reasoning Framework for Large Language Models," in <em>AAAI</em>, AAAI Press, 2025, pp. 24768–24776. </li>
        <li id="ref-spinach"> S. Liu, S. J. Semnani, H. Triedman, J. Xu, I. D. Zhao, and M. S. Lam, "SPINACH: SPARQL-based Information Navigation for Challenging Real-World Questions," in <em>EMNLP (Findings)</em>, Association for Computational Linguistics, 2024, pp. 15977–16001. Demo: <a href="https://spinach.genie.stanford.edu">spinach.genie.stanford.edu</a>. </li>
        <li id="ref-think-on-graph"> J. Sun et al., "Think-on-Graph: Deep and Responsible Reasoning of Large Language Model on Knowledge Graph," in <em>ICLR</em>, OpenReview.net, 2024. </li>
        <li id="ref-dabramo2025"> J. D'Abramo, A. Zugarini, and P. Torroni, "Investigating Large Language Models for Text-to-SPARQL Generation," in <em>Proceedings of the 4th International Workshop on Knowledge-Augmented Methods for Natural Language Processing</em>, Association for Computational Linguistics, 2025, pp. 66–80. doi: <a href="https://doi.org/10.18653/v1/2025.knowledgenlp-1.5">10.18653/v1/2025.knowledgenlp-1.5</a>. </li>
        <li id="ref-aruqula2025"> F. Brei, L. Bühmann, J. Frey, D. Gerber, L.-P. Meyer, C. Stadler, and K. Bulert, "ARUQULA: An LLM-based Text2SPARQL Approach Using ReAct and Knowledge Graph Exploration Utilities," in <em>Proceedings of the First International TEXT2SPARQL Challenge</em>, CEUR Workshop Proceedings, 2025, pp. 49–63. <a href="https://ceur-ws.org/Vol-4094/">https://ceur-ws.org/Vol-4094/</a>. </li>
        <li id="ref-mail"> J. Dong, Q. Zhang, H. Zhou, D. Zha, P. Zheng, and X. Huang, "Modality-aware Integration with Large Language Models for Knowledge-based Visual Question Answering," in <em>Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)</em>, Association for Computational Linguistics, 2024, pp. 2417–2429. doi: <a href="https://doi.org/10.18653/v1/2024.acl-long.132">10.18653/v1/2024.acl-long.132</a>. </li>
        <li id="ref-mr-mkg"> J. Lee, S. Park, J. Lee, H. Kim, J. Kim, H. Kim, and J. Kang, "Multimodal Reasoning with Multimodal Knowledge Graph," in <em>Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)</em>, Association for Computational Linguistics, 2024, pp. 10674–10691. doi: <a href="https://doi.org/10.18653/v1/2024.acl-long.579">10.18653/v1/2024.acl-long.579</a>. </li>
        <li id="ref-reasonvqa"> D. T. Tran, T.-K. Tran, M. Hauswirth, and D. Le Phuoc, "ReasonVQA: A Multi-hop Reasoning Benchmark with Structural Knowledge for Visual Question Answering," in <em>Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV)</em>, 2025, pp. 18793–18803. <a href="https://arxiv.org/abs/2507.16403">arXiv:2507.16403</a>. </li>
        <li id="ref-wikivqa"> B. Shbita, P. Li, and A. L. Gentile, "WikiVQABench: A Knowledge-Grounded Visual Question Answering Benchmark from Wikipedia and Wikidata," IBM Research, arXiv preprint <a href="https://arxiv.org/abs/2605.21479">arXiv:2605.21479</a>, 2026. </li>
        <li id="ref-m3vqa"> J. Ma, L. Guo, Y. Liu, Z. Zhao, D. Hao, X. Lin, and J. Liu, "M³VQA: A Benchmark for Multimodal, Multi-Entity, Multi-Hop Visual Question Answering," Chinese Academy of Sciences, arXiv preprint <a href="https://arxiv.org/abs/2604.25122">arXiv:2604.25122</a>, 2026. </li>
        <li id="ref-gt-frontpage"> J. Vardaman, "Front page of the <em>Georgia Times</em>, 29 May 2009," Wikimedia Commons, 2009. Licensed under CC BY-SA 3.0. <a href="https://commons.wikimedia.org/wiki/File:GT_29_May09_frontpage.jpg">commons.wikimedia.org/wiki/File:GT_29_May09_frontpage.jpg</a>. </li>
        <li id="ref-krishna2017visualgenome"> R. Krishna et al., "Visual Genome: Connecting Language and Vision Using Crowdsourced Dense Image Annotations," <em>International Journal of Computer Vision</em>, vol. 123, pp. 32–73, 2017. doi: <a href="https://doi.org/10.1007/s11263-016-0981-7">10.1007/s11263-016-0981-7</a>. </li>
        <li id="ref-fig-wareo-map"> SpoolWhippetsWC, "Map of the Mandated Territory of New Guinea, Papua and Bougainville 1942–45, showing location of Wareo," Wikimedia Commons, 2012. Licensed under CC BY-SA 3.0. <a href="https://commons.wikimedia.org/wiki/File:Wareo_location.jpg">commons.wikimedia.org/wiki/File:Wareo_location.jpg</a>. </li>
        <li id="ref-pydanticai"> D. Maan, D. Sanchez, A. Vardhan, D. Montague, M. Trylesinski, A. Hall, and S. Colvin, "Pydantic AI" [software]. <a href="https://github.com/pydantic/pydantic-ai">github.com/pydantic/pydantic-ai</a> (accessed Nov. 2026). </li>
    </ol>
</footer>

