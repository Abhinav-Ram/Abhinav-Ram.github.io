---
title: "Postgraduate Studies"
collection: academics
# type: "masters's Degree"
# permalink: /academics/2016-08-masters-example
organisation: "Uppsala University, Uppsala, Sweden"
designation: "Master of Science"
field: "Computer Science"
start_date: "09/2024"
end_date: "06/2026"
---

## Overview
To repeat my words from the main page, I enjoy exploring several methods to solve a particular project task while simultaneously paying respect to proven and effective ones in the literature. At the same time, I had a growing interest to step up from reiterating knowledge to create my own or applying the learned knowledge in highly novel and potentially unsolved problems. To me, doing a master's from a Scandinavian country, which are at the forefront when it comes to quality and relevancy of knowledge, felt like the right transition step to achieve my goals. On top of that, Uppsala University is the oldest university in Sweden and home to multiple Nobel Laureates and some of the smartest people in the world. Having completed my studies now, I can say with zero doubts that I've been provided with a strong capacity for critical thinking and nuance.

## Relevant Coursework
During my Bachelor's Program, I have been exposed to an Introduction in **Artificial Intelligence** and **Machine Learning**, along with **Data Science Foundations**. Building on that, I have taken up more advanced courses including **Statistical Machine Learning** and **Advanced Probabilistic Machine Learning**, and **Natural Computation Methods** such as **Neural Networks**, **Reinforcement Learning** and **Swarm Optimization methods**. I further explored alone **High-Performance Computing** and **Advanced GPU Programming** to reinforce my knowledge in the infrastructure essential to run powerful programs and AI/ML applications. I strengthened my **security and data privacy** fundamentals with appropriate courses, and gained awareness in the more overlooked **ethical/moral/legal frameworks** crucial for a good computer scientist. An extra unique and interesting course I took up was **Medical Informatics**, where I realized the amount of engineering rigour it takes to make healthcare data and computer systems interact smoothly and safely. My **Master's Thesis** also was at the intersection of clinical data and AI/ML systems. Of course, it wouldn't be an up-to-date education without **Large Language Models**.

## Projects
### Master's Thesis
I did my Master's thesis at KTH, where I researched the development of a pipeline to transform EHR tables into canonical knowledge graph representations. The pipeline was meant as one component of a wider, standard-agnostic framework that links siloed clinical sources into a unified graph representation and reduces the semantic interoperability problems between different healthcare standards. Unlike traditional approaches that rely on predefined schemas or rigid standardisation, the pipeline infers structure from the data itself. It works in three stages: profiling the EHR tables, classifying them into entities and events, and decomposing mixed tables to obtain the resulting entities and relationships. At each stage, I benchmarked traditional structural methods against more advanced semantic methods like LLMs, experimenting with different input representations and prompting strategies, and chose each method by how well it fit the stage rather than its novelty. I evaluated the design on high-quality, de-identified, public medical datasets. The experience sparked a deeper interest in graph-based representations of real-world data and how they handle reliability and uncertainty. My takeaways were as follows:

- Input representation plays a significant role, as it directly influences how well the model aligns with the task's goal.
- Interpreting the results matters as much as the scores themselves, because it changes which conclusions the comparison supports.
- Systematically comparing LLM and non-LLM approaches emphasised the importance of evaluating whether an LLM-based approach is appropriate, rather than defaulting to it.

Here is my Thesis Report: [Thesis Report]({{ site.url }}{{ site.baseurl }}/files/Projects/MastersThesis.pdf)

### Course Projects
- Developed a scalable uncertainty-aware inference pipeline to obtain the posterior distribution of the diffusion tensor and baseline MRI signal for a single voxel, where I worked with real-world MRI data and compared multiple Bayesian inference methods: Metropolis-Hastings, Importance Sampling, Variational Inference, and the Laplace approximation. [Report]({{ site.url }}{{ site.baseurl }}/files/Projects/APML_Project_Report.pdf)
- Analysed the patient discharge process in COSMIC EHR to identify workflow inefficiencies and usability pain points through literature review and clinical survey, where I identified key issues including duplicate documentation and communication gaps, and proposed interface redesign using Nielsen’s usability heuristics. [Report]({{ site.url }}{{ site.baseurl }}/files/Projects/Project_MI.pdf)
- Worked on a SER project where I trained and evaluated three different models (Machine Learning, Deep Learning and Transfer Learning) for recognising speech emotion labels from an input Audio. Here I used the Interactive Emotional Dyadic Motion Capture (IEMOCAP) dataset, which consists of approximately 12 hours of audiovisual data. [Report]({{ site.url }}{{ site.baseurl }}/files/Projects/NCML_Project_Report.pdf)
- Designed and Implemented an LLM-powered Career Assistant with three action paths: General Q&A, Career Coach, and Cover Letter Generation. I implemented a TF‑IDF RAG system for context‑aware cover letter generation, integrated Google Calendar OAuth, designed a modular FastAPI back‑end and implemented cover letter quality evaluation using JD similarity (TF‑IDF cosine). [Code](https://github.com/Abhinav-Ramalingam/LLMProject) · [Report]({{ site.url }}{{ site.baseurl }}/files/Projects/Project_LLM.pdf)
- Worked on a Social Data Mining Project where I analysed ∼1.7M tweets from the 2020 US Presidential Election to study structural and semantic polarisation across Trump and Biden discourse networks. E.g., I applied Louvain community detection to retweet and mention graphs, quantified semantic divergence using BERTopic and SharedLDA with Jensen‑Shannon divergence. [Report]({{ site.url }}{{ site.baseurl }}/files/Projects/Project_MSD.pdf)
- Implemented and benchmarked Sparse Matrix‑Vector Multiplication (SpMVM) for a Conjugate Gradient solver using CRS and SELL‑C‑σ formats on NVIDIA GPU via CUDA. I analysed format conversion and host‑device transfer overhead, proposing amortisation strategies and GPU‑side conversion to mitigate SELL‑C‑σ setup costs. [Report]({{ site.url }}{{ site.baseurl }}/files/Projects/Project_ABP.pdf)
- Developed a real‑time communication system between Two Raspberry Pi devices using MQTT Protocol and designed an intuitive User Interface to exchange messages. [Code](https://github.com/Abhinav-Ramalingam/PiSquared) · [Report]({{ site.url }}{{ site.baseurl }}/files/Projects/Project_ACSS.pdf)

Where am I in my journey?
------
I graduated in June 2026. Check it out: [Master's Transcript]({{ site.url }}{{ site.baseurl }}/files/TranscriptMSc.pdf).

Recommendations
------
My professor Ekta Vats, who taught me Large Language Models, had a few kind words to say about my performance during the course. Check this out as well: [Recommendation]({{ site.url }}{{ site.baseurl }}/files/Letters/Letter_EV.pdf).
