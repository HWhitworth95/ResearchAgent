Academic Research Assistant built using LangGraph

An automated literature review pipeline built with LangGraph that converts an open research question into a rigorous, cited academic report by querying multiple scholarly databases in parallel using a Fan Out Fan In (FIFO) architecture.

What It Does

- Generates a targeted search strategy with subquestions from a general query.
- Simultaneously searches **arXiv**, **Semantic Scholar**, and **OpenAlex**.
- Deduplicates and normalizes retrieved papers using DOI or title matching.
- Performs an independent critical evaluation of gathered evidence.
- Writes a structured research report containing inline citations (`[P1]`, `[P2]`), findings, contradictions, limitations, and research gaps.
