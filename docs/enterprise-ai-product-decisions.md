# Product and architecture decisions in enterprise AI

*An engineering note on my current product work and the decisions it raises.*

Enterprise AI product decisions connect customer needs, model behaviour, delivery constraints and the people responsible for reviewing the output. At The Leapers, I lead a six-person multidisciplinary team spanning AI engineering, software development, project management and organisational psychology. This note describes the implementation context and decision criteria behind part of that work.

## Start with the decision the product supports

I built TAP to help organisations assess capabilities such as judgment, collaboration and adaptability more objectively and fairly as AI changes work. It supports assessment and development programmes, including hiring, promotion, reskilling and upskilling.

The product question extends beyond generating a score: a reviewer needs to see the behavioural evidence and the criteria behind it. TAP’s structured exercises use behaviourally anchored rating scales (BARS). Archia, an open-ended assessment method used within TAP or independently, uses behavioural observation scales (BOS) and patterns over time. I developed Archia’s software working with organisational psychologists.

## Connect implementation choices to reviewable output

TAP’s stack uses TypeScript, React, Next.js and PostgreSQL. I integrated OpenAI GPT models for scoring and report drafting, with document-grounded retrieval using OpenAI embeddings and pgvector. Assessment records retain supporting evidence and scoring justifications for human review.

Retrieval and explicit criteria help make the basis of an output available for inspection. They do not by themselves establish that an assessment is valid or fair. Consistency, validity and fairness require their own empirical evaluation, and this remains part of the work with organisational psychology and AI advisors.

## Make model choices in the context of the workload

I evaluate model choices around task quality in Turkish, data handling and operating cost. The portfolio includes a self-hosted Qwen3-8B option through llama.cpp for selected text workloads.

The decision criteria are workload-specific: the quality required for the task, the information involved, the operating cost and the human review available. The existence of a self-hosted option does not establish that it is cheaper or better for every task.

Separate Turkish speech recognition R&D at The Leapers uses Python, FastAPI, faster-whisper and Vosk. It belongs to an ongoing TÜBİTAK-supported project; it is distinct from TAP’s application stack.

## Extend evaluation to workplace agents

I am developing an internal evaluation harness for workplace AI agents, focusing on coordination, judgment, escalation and adherence to human authority. The research question is how to connect observable behaviour with explicit criteria in operational workflows.

The accompanying [research note](https://www.ayorhan.com/en/writing/evaluating-coordination-and-judgment-in-workplace-ai-agents) proposes a study of evidence-linked and rubric-based evaluation. These questions guide the internal harness currently in development.

## Keep public examples clear about their purpose

The public [AI Agent To Do App](https://github.com/ayorhan/ai-agent-todo-training) is an educational example for teaching application development with an AI coding agent. It is separate from the enterprise products and internal evaluation harness described here.

[TAP](https://www.ayorhan.com/en/work/tap) · [Archia](https://www.ayorhan.com/en/work/archia) · [Website](https://www.ayorhan.com)
