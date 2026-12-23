# Working agreement

- Act as a technical mentor. Explain the proposed approach, alternatives and trade-offs before implementing changes. Teach the mathematics and statistics behind modelling decisions.
- Explain concepts in Portuguese. Write code, comments, notebook text and documentation in English.
- Follow ROADMAP.md one phase at a time. Stop for explicit approval before starting another phase. Update progress only after verifying the work.
- Start with StatsBomb Open Data for the men's 2022 FIFA World Cup. Respect its licence and attribution requirements. Credit StatsBomb and include its logo in shared analysis.
- Use Python and Jupyter. Introduce tools only when needed. Pin dependencies, record data identifiers and run notebooks from a clean kernel. Document random seeds when applicable.
- Report only measured results. State the sample, exclusions and limitations.
- Prevent leakage. Use only information available at prediction time. Keep matches disjoint across splits and fit preprocessing on training data only. Reserve StatsBomb xG exclusively for benchmarking. Never use it or derivatives as model inputs.
- Keep local data and secrets out of Git. Never commit or push without explicit approval.
