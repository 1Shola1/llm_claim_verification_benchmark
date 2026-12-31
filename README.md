# Grounded Claim-Verification & Hallucination Evaluation Dataset (v1.0)

**Curated by [Hear Ai]** | *Managed Human-in-the-Loop (HITL) Fact-Checking & RLHF Annotation*

## Overview
Large Language Models frequently produce subtle factual errors, temporal inaccuracies, and ungrounded extrapolations—especially in Retrieval-Augmented Generation (RAG) and enterprise workflows.

This benchmark dataset contains **100 human-verified evaluation tasks** demonstrating our team's claim-level annotation methodology, primary-source verification standards, and gold-standard Supervised Fine-Tuning (SFT) rewrites.

## Dataset Structure
* **task_id**: Unique task identifier (FC-001 to FC-100).
* **domain**: Industry vertical (Tech & Finance, Healthcare & Life Sciences, Legal & Compliance, RAG Context Grounding).
* **prompt**: Tricky user query designed to test for hallucinations.
* **reference_context**: Provided source passage for closed-book RAG testing, or "Open-Web Verification".
* **model_response**: LLM response containing realistic factual or grounding errors.
* **claim_breakdown**: Sentence-by-sentence breakdown of every factual claim with True/False verification notes.
* **verdict**: Overall classification (Supported, Partially Supported, or Refuted).
* **evidence_urls**: Direct links to authoritative, primary sources verifying the ground truth.
* **gold_corrected_response**: Human-rewritten, 100% factually grounded response.

## Quality Assurance & Annotation Rubric
1. **Atomic Claim Decomposition:** Annotators break complex paragraphs into single, verifiable claims.
2. **Primary-Source Mandate:** Claims must be verified against official filings, peer-reviewed journals, or primary newsrooms.
3. **Senior Reviewer Audit:** 100% of tasks are audited by a senior lead reviewer trained on frontier LLM RLHF evaluation rubrics.

## Contact for Custom Datasets & Evals
We operate an agile, vetted specialist pod providing custom **RLHF, RAG grounding audits, red-teaming, and SFT dataset creation** for AI startups and ML engineering teams.

* **Email:** [sholaadebc0@gmail.com]
* **LinkedIn:** [https://www.linkedin.com/in/oluwashola-adebisi]
