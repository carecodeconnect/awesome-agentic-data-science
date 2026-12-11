# Contribution guidelines

Thanks for helping. Please:

- Add one item per pull request, in the section where it fits, at the end of the list.
- Use the format `- [Name](link) - Short description ending in a full stop.`
- For a paper, or a tool or benchmark that has a paper, end the line with a citation in italics:
  `*First-author surname et al., Venue Year.*`
  - One author: `*Lones, Patterns 2021.*` Two: `*Liu and Liu, arXiv 2026.*` Three or more: `*Chen et al., TMLR 2025.*`
  - Venue is the peer-reviewed place it appeared, in its short form (NeurIPS, ICML, ICLR, ACL, EMNLP,
    TMLR, PNAS, Commun. ACM). A preprint with no published version is `arXiv`. Update it when the paper is published.
  - Year is the year of that venue, or of the first arXiv version.
  - Keep author names out of the description; they belong in the citation.
  - Example: `- [DA-Code](https://arxiv.org/abs/2410.07331) - Agentic data science code generation. *Huang et al., EMNLP 2024.*`
- Link the canonical source: the repository, the paper's arXiv, OpenReview or DOI page, the report's own page.
- Add things that help someone *do* agentic data science well: agents, harnesses, skills,
  evaluation, benchmarks, methods that catch silent failures, and honest reports on how it goes.
- Leave out products with no public documentation, and generic agent tooling with nothing
  specific to data science (other awesome lists cover those).
- Check spelling and that the link works.
- Figures in `media/` must carry a licence that allows reuse (for example CC BY or MIT), with the source and licence
  in the caption. Link to figures under any other licence instead of copying them.
