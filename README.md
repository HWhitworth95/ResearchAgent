Academic Research Assistant built using LangGraph

An automated literature review pipeline built with LangGraph that converts an open research question into a rigorous, cited academic report by querying multiple scholarly databases in parallel using a Fan Out Fan In (FIFO) architecture.

What It Does

- Generates a targeted search strategy with subquestions from a general query.
- Simultaneously searches **arXiv**, **Semantic Scholar**, and **OpenAlex**.
- Deduplicates and normalizes retrieved papers using DOI or title matching.
- Performs an independent critical evaluation of gathered evidence.
- Writes a structured research report containing inline citations (`[P1]`, `[P2]`), findings, contradictions, limitations, and research gaps.

```mermaid
flowchart TD
    START([START]) --> P

    P["research_planner<br/><i>LLM → structured ResearchPlan</i><br/>search_query · subquestions · keywords"]

    subgraph FANOUT["Parallel retrieval (fan-out)"]
        direction LR
        A["arxiv_search<br/>arXiv Atom API"]
        S["semantic_scholar_search<br/>S2 Graph API"]
        O["openalex_search<br/>OpenAlex Works API"]
    end

    P --> A
    P --> S
    P --> O

    A -- "papers += / errors +=" --> M
    S -- "papers += / errors +=" --> M
    O -- "papers += / errors +=" --> M

    M["merge_evidence<br/>dedupe by DOI → normalised title<br/>keep richest abstract · assign P1…Pn"]

    M --> C["evidence_critic<br/><i>LLM</i><br/>compare, weigh, find gaps<br/>uses evidence + subquestions"]
    C --> W["write_report<br/><i>LLM</i><br/>structured report with [Pn] citations<br/>uses evidence + critique"]
    W --> END([END])

    classDef llm fill:#e8f0fe,stroke:#4a6fd1,color:#111;
    classDef api fill:#eef7ee,stroke:#3c8d40,color:#111;
    classDef det fill:#fff6e5,stroke:#c88a12,color:#111;
    class P,C,W llm;
    class A,S,O api;
    class M det;

```
