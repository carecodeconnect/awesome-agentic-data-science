# Awesome Agentic Data Science [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of agents, harnesses, skills, benchmarks, papers and reports for doing data science with AI agents, and for doing it soundly.

Agents can now explore data, build pipelines and report scores on their own. The hard part is no longer getting code that runs; it is getting a result that is *valid*. This list favours resources that help with both, and gives a separate place to the work on how agent-built pipelines fail.

## Contents

- [Workflows](#workflows)
- [Reports and surveys](#reports-and-surveys)
- [Silent failures and evaluation](#silent-failures-and-evaluation)
- [Data science agents](#data-science-agents)
- [Benchmarks](#benchmarks)
- [Harnesses and skills](#harnesses-and-skills)
- [Books](#books)
- [Courses](#courses)
- [Talks and podcasts](#talks-and-podcasts)
- [Tools for R and Python](#tools-for-r-and-python)
- [Local models](#local-models)
- [Worked setups](#worked-setups)
- [Related lists](#related-lists)

## Workflows

How the pieces fit: who plans, who writes the code, and where the checks sit.

![Two-agent data science workflow: an author agent retrieves data and writes code, a reviewer agent checks it and validates plots, sharing a memory and a tool hub.](media/rahman-2025-two-agent-workflow.png)

*A two-agent loop, author and reviewer. Figure 3 of Rahman et al., [LLM-Based Data Science Agents: A Survey of Capabilities, Challenges, and Future Directions](https://arxiv.org/abs/2510.04023), CC BY 4.0, cropped.*

![The agentic-ds-workbench loop: plan with OpenSpec, then explore, frame, design, build, smoke test, evaluate and audit with the skore skills, track in MLflow, check, and rerun in a no-network container.](media/agentic-ds-workbench-loop.svg)

*A plan-first loop with a statistical harness and independent review, from [agentic-ds-workbench](https://github.com/carecodeconnect/agentic-ds-workbench), MIT.*

![Data Interpreter: a project is split into a graph of tasks (explore, correlate, engineer features, train, evaluate, visualise), each task into actions; generators build the graphs and an executor runs them with feedback.](media/hong-2024-data-interpreter-workflow.png)

*Planning as a task graph. Figure 2 of Hong et al., [Data Interpreter: An LLM Agent For Data Science](https://arxiv.org/abs/2402.18679), ACL 2024, CC BY 4.0, cropped.*

![DS-STAR: a file analyser, then planner, coder and verifier agents with a router that adds or removes steps until the verifier is satisfied; DS-STAR+ splits an open question into sub-questions and writes a report with references.](media/nam-2025-ds-star-overview.png)

*Plan, code, verify, route. Figure 1 of Nam et al., [DS-STAR](https://arxiv.org/abs/2509.21825), CC BY 4.0, cropped.*

![DSAgentBench: a task is set up in a virtual desktop, a vision-language agent acts on screenshots and the accessibility tree, and an evaluator checks existence, format and accuracy of the result.](media/rahman-2026-dsagentbench-execution-workflow.png)

*An agent working in a real desktop, checked by an evaluator. Figure 4 of Rahman et al., [DSAgentBench](https://arxiv.org/abs/2608.10366), EMNLP 2026, CC BY 4.0, cropped.*

- [R³DAO framework (Figure 1)](https://openreview.net/forum?id=KxOlRNsRDG) - A closed loop of hierarchical exploration, execution and local recovery for long data agent runs. *Liu et al., ICML 2026.*
- [Data analysis agent failure taxonomy (Figure 1)](https://openreview.net/forum?id=qkGykXowMU) - Failures mapped across planning, data, method, execution, insight and communication, with a critic in the loop. *Liu et al., COLM 2026.*
- [Agentic data science workflow (Figure 10)](https://hello.probabl.ai/state-of-tabular-ai-report-2026) - The State of Tabular AI Report 2026's diagram of a data scientist steering an agent through a statistical harness, chapter 5.
- [The agentic data science playbook](https://www.oreilly.com/radar/the-agentic-data-science-playbook/) - Specification and verification as the human's two jobs, with context and harness files the agent reads.
- [How to Do Agentic Data Science](https://ericmjl.github.io/blog/2026/2/1/how-to-do-agentic-data-science) - A practitioner's loop: observable goals, project structure, fast iteration.

## Reports and surveys

- [The State of Tabular AI Report 2026](https://hello.probabl.ai/state-of-tabular-ai-report-2026) - Probabl's first annual report on scikit-learn, tabular foundation models and data science agents.
- [The State of Agentic Data Science](https://hugobowne.substack.com/p/the-state-of-agentic-data-science) - Vanishing Gradients episode and write-up on how data scientists delegate work to agents and verify it; companion to the 2026 survey with PyMC Labs.
- [Agentic Data Science: Specify the Work, Verify the Claim](https://hugobowne.substack.com/p/the-agentic-data-science-playbook) - Vanishing Gradients playbook for working with data science agents.
- [Which AI agents are data scientists using?](https://blog.probabl.ai/data-deep-dive-2) - Probabl data deep dive on agent adoption across the stages of the workflow.
- [The path toward Data Scientist Agents that enterprises can trust in production](https://probabl.substack.com/p/the-path-toward-data-scientist-agents) - Probabl on what end-to-end data science agents still lack.
- [Automating Data Science: Prospects and Challenges](https://arxiv.org/abs/2105.05699) - The framing of which parts of data science can be automated. *De Bie et al., Commun. ACM 2021.*
- [Large Language Model-based Data Science Agent: A Survey](https://arxiv.org/abs/2508.02744) - Survey by agent design and by data science stage. *Chen et al., TMLR 2025.*
- [LLM-Based Data Science Agents: A Survey of Capabilities, Challenges, and Future Directions](https://arxiv.org/abs/2510.04023) - Maps 45 systems onto the six stages of the data science lifecycle. *Rahman et al., arXiv 2025.*
- [What is an agent?](https://tidydesign.substack.com/p/what-is-an-agent) - Hadley Wickham on agents as a model inside a harness that runs local tools, with ellmer, Claude Code and Codex as examples.
- [Your LLM can't math (and that's ok)](https://substack.hadley.nz/p/your-llm-cant-math-and-thats-ok) - Hadley Wickham on giving the model tools for computation instead of trusting its arithmetic.
- [Measuring Data Science Automation](https://arxiv.org/abs/2506.08800) - How data science assistants and agents are evaluated, and what no evaluation covers. *Testini et al., TMLR 2025.*
- [A Survey on Large Language Model-based Agents for Statistics and Data Science](https://arxiv.org/abs/2412.14222) - Agents for statistical analysis and data science work. *Sun et al., The American Statistician 2024.*
- [A Survey of Data Agents: Emerging Paradigm or Overstated Hype?](https://arxiv.org/abs/2510.23587) - Levels of autonomy for data agents. *Zhu et al., arXiv 2025.*
- [Data Agents: Agentic Data Systems](https://arxiv.org/abs/2609.24137) - Data systems built around agents. *Li et al., IEEE TKDE 2026.*
- [Coding agents in the social sciences](https://www.anthropic.com/research/coding-agents-social-sciences) - Anthropic research on how coding agents are used for social-science data analysis.
- [The Unreasonable Effectiveness of Quarto](https://www.jhelvy.com/blog/2026-05-12-quarto-optimal-claude-output/) - John Paul Helveston on Quarto as the output format for agent-written analyses.
- [Documenting your software libraries for agents](https://jacobtomlinson.dev/posts/2026/documenting-your-software-libraries-for-agents/) - Jacob Tomlinson on writing data library docs that agents can use.
- [We're teaching agents the skills of data science](https://www.probabl.ai/blog/teaching-agents-data-science-skills/) - Probabl on methodology and statistical thinking as skills, and what a statistical harness must do.
- [Agentic data scientists: redefining the future of analytics](https://developer.ibm.com/articles/agentic-data-scientists) - IBM on data science as a hybrid of human expertise and agents.
- [How to Do Agentic Data Science](https://ericmjl.github.io/blog/2026/2/1/how-to-do-agentic-data-science) - Eric J. Ma's ten lessons from doing data science with coding agents.
- [The Agentic Data Science Research Lab](https://hugobowne.substack.com/p/the-agentic-data-science-research) - Hugo Bowne-Anderson on a research lab setup run with agents.

## Silent failures and evaluation

- [The Silent Failures in Agentic Data Science](https://trl-lab.github.io/ds-agent-failures/) - Half of agent-built pipelines carry a methodological failure the score hides, and leakage raises scores. Taxonomy, controlled test suite and LLM judge. *Li et al., arXiv 2026.*
- [How to avoid machine learning pitfalls](https://arxiv.org/abs/2108.02497) - The practical checklist of pitfalls many failure taxonomies build on. *Lones, Patterns 2021.*
- [Navigating Pitfalls: Evaluating LLMs in Machine Learning Programming Education](https://arxiv.org/abs/2505.18220) - Which ML pitfalls LLMs catch and miss. *Kumar et al., arXiv 2025.*
- [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) - A failure taxonomy for multi-agent systems. *Cemri et al., NeurIPS 2025.*
- [Why Do Open-Source LLMs Struggle with Data Analysis?](https://arxiv.org/abs/2506.19794) - Where open models fail at data analysis. *Zhu et al., AAAI 2025.*
- [Elephants Never Forget](https://arxiv.org/abs/2404.06209) - LLMs memorising tabular datasets, and how to test for it. *Bordt et al., arXiv 2024.*
- [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) - The basis for using a model to review a pipeline. *Zheng et al., NeurIPS 2023.*
- [Measuring Agents in Production](https://arxiv.org/abs/2512.04123) - How agents are deployed and evaluated in practice. *Pan et al., arXiv 2025.*
- [skore](https://github.com/probabl-ai/skore) - Evaluation reports for scikit-learn estimators, with built-in methodological checks.
- [Sanity Checks for Agentic Data Science](https://arxiv.org/abs/2604.11003) - Checks that show whether an agent's conclusion holds up. *Rewolinski et al., arXiv 2026.*
- [Many AI Analysts, One Dataset](https://arxiv.org/abs/2602.18710) - How far conclusions vary when many agents analyse the same data. *Bertran et al., PNAS 2026.*
- [Fail Loudly: An Auditable Runtime for Agentic Data Analysis](https://arxiv.org/abs/2609.32528) - A runtime that makes agent analyses auditable. *Yan et al., arXiv 2026.*
- [Ambig-DS](https://arxiv.org/abs/2605.09698) - Whether agents notice that a task is ambiguously framed. *Stoisser et al., arXiv 2026.*
- [Measuring reliability in AI-assisted Bayesian modeling](https://www.pymc-labs.com/blog-posts/improving-ai-agent-performance-with-domain-skills) - PyMC Labs benchmark: a modelling skill raised working Bayesian models from 60% to 93% of agent runs.
- [AgentDS Technical Report: Benchmarking the Future of Human-AI Collaboration in Domain-Specific Data Science](https://arxiv.org/abs/2603.19005) - In domain-specific data science, human-led and AI-assisted work beats autonomous agents. *Luo et al., arXiv 2026.*
- [A Diagnostic Failure Taxonomy and Trajectory Critic for Data Agent Improvement](https://openreview.net/forum?id=qkGykXowMU) - Where data analysis agents fail, stage by stage, and a runtime critic that catches cascading failures. *Liu et al., COLM 2026.*

## Data science agents

- [AIDE](https://github.com/WecoAI/aideml) - Tree search over candidate solutions, scored by a validation metric. *Jiang et al., arXiv 2025.*
- [MLEvolve](https://arxiv.org/abs/2606.06473) - Self-evolving multi-agent system using graph search and retrospective memory. *Du et al., arXiv 2026.*
- [DS-Agent](https://github.com/guosyjlu/DS-Agent) - Case-based reasoning over past Kaggle solutions. *Guo et al., ICML 2024.*
- [DeepAnalyze](https://github.com/ruc-datalab/DeepAnalyze) - Agentic LLM trained for autonomous data science.
- [AI Data Science Team](https://github.com/business-science/ai-data-science-team) - A team of specialised agents for common data science tasks.
- [ReAct](https://arxiv.org/abs/2210.03629) - The reason-and-act loop most simple agents follow. *Yao et al., ICLR 2023.*
- [Data Interpreter](https://arxiv.org/abs/2402.18679) - Hierarchical graph planning for data science tasks. *Hong et al., ACL 2024.*
- [DS-STAR](https://arxiv.org/abs/2509.21825) - Data science agent for heterogeneous files and open-ended questions. *Nam et al., arXiv 2025.*
- [CEDAR](https://arxiv.org/abs/2601.06606) - Context engineering for agentic data science. *Roy et al., ECIR 2026.*
- [DS-Lighting](https://arxiv.org/abs/2608.28590) - Making the agent harness explicit in data science automation. *Liu and Liu, arXiv 2026.*
- [autoresearch](https://github.com/karpathy/autoresearch) - Andrej Karpathy's agents that run ML research autonomously, editing and training nanochat on a single GPU.
- [CoMind](https://github.com/comind-ml/CoMind) - Community-augmented ML engineering agent that draws on Kaggle discussions.
- [AutoKaggle](https://github.com/multimodal-art-projection/AutoKaggle) - Multi-agent framework for end-to-end Kaggle-style data science competitions.
- [R³DAO: Reactive Recovery and Reconstruction for Long-horizon Data Agent Orchestration](https://openreview.net/forum?id=KxOlRNsRDG) - Hierarchical planning and local recovery to keep long data science runs on track. *Liu et al., ICML 2026.*

## Benchmarks

- [MLE-bench](https://github.com/openai/mle-bench) - Kaggle competitions as an ML engineering benchmark. *Chan et al., ICLR 2025.*
- [DSBench](https://github.com/LiqiangJing/DSBench) - Data analysis and modelling tasks from real competitions. *Jing et al., ICLR 2025.*
- [MLAgentBench](https://github.com/snap-stanford/MLAgentBench) - ML experimentation tasks for language agents. *Huang et al., ICML 2024.*
- [TabArena](https://github.com/autogluon/tabarena) - Living benchmark for tabular machine learning; the reference to beat. *Erickson et al., NeurIPS 2025.*
- [DSGym](https://arxiv.org/abs/2601.16344) - A framework to evaluate and train data science agents. *Nie et al., arXiv 2026.*
- [DSAEval](https://arxiv.org/abs/2601.13591) - Real-world data science problems across domains. *Sun et al., EMNLP 2026.*
- [DSAgentBench](https://arxiv.org/abs/2608.10366) - End-to-end workflows in real computer environments. *Rahman et al., EMNLP 2026.*
- [DataSciBench](https://arxiv.org/abs/2502.13897) - LLM agent benchmark for data science. *Zhang et al., arXiv 2025.*
- [DA-Code](https://arxiv.org/abs/2410.07331) - Agentic data science code generation. *Huang et al., EMNLP 2024.*
- [Benchmarking Data Science Agents](https://arxiv.org/abs/2402.17168) - DSEval, an early evaluation paradigm for data science agents. *Zhang et al., ACL 2024.*
- [TML-Bench](https://arxiv.org/abs/2603.05764) - Tabular ML tasks for data science agents. *Pinchuk, arXiv 2026.*
- [CausalDS](https://arxiv.org/abs/2607.08093) - Causal reasoning in data science agents. *Leban and Sun, arXiv 2026.*
- [DSArena](https://arxiv.org/abs/2611.36888) - Data science agents compared by human preference. *Sun et al., arXiv 2026.*

## Harnesses and skills

- [skore-skills](https://github.com/probabl-ai/skore-skills) - Agent skills that take a model from framing through exploration, pipeline, smoke test, evaluation and audit.
- [marimo-pair](https://github.com/marimo-team/marimo-pair) - Lets an agent inspect and edit a live marimo notebook.
- [kedro-skills](https://github.com/kedro-org/kedro-skills) - Skills that give coding agents Kedro's pipeline conventions, for projects mixing deterministic and agentic steps.
- [pymc-agent-skills](https://github.com/pymc-devs/pymc-agent-skills) - PyMC skills for Bayesian modelling, prior elicitation and ArviZ diagnostics.
- [data-scientist skill](https://github.com/magnus919/agent-skills/tree/main/data-scientist) - Statistical methodology for agents: test choice, experimental design, causal inference, regression, Bayesian workflow.
- [data-analytics-skills](https://github.com/nimrodfisher/data-analytics-skills) - Analytics skills for Claude and Codex, including data quality audits, an assumptions log and A/B test analysis.
- [build-statistical-harness](https://github.com/carecodeconnect/agentic-ds-workbench/blob/main/.agents/skills/build-statistical-harness/SKILL.md) - Builds a harness for one kind of data science work from existing skills plus a cited review of R, Python and statistics literature.

## Books

- [Learn AI Data Engineering](https://www.manning.com/books/learn-ai-data-engineering) - Manning, AI inside data pipelines, including agentic workflows for cleaning and transforming data.
- [Generative AI with LangChain, Second Edition](https://www.packtpub.com/en-us/product/generative-ai-with-langchain-9781837022014) - Auffarth and Kuligin (Packt), with a chapter on agents for data analysis and data science.

## Courses

- [Agentic AI for Data Science](https://www.pymc-labs.com/courses/agentic-ai-data-science) - PyMC Labs live workshop on agent workflows that keep statistical rigour, reproducibility and trust.
- [Tabular Foundation Models for Data Science Agents](https://www.deeplearning.ai/courses/tabular-foundation-models-for-data-science-agents) - DeepLearning.AI short course with Prior Labs, introduced by Andrew Ng, on giving agents TabPFN for predictions on tables.
- [Building and Evaluating Data Agents](https://www.deeplearning.ai/courses/building-and-evaluating-data-agents) - DeepLearning.AI and Snowflake on a multi-agent system that plans, queries data sources and is evaluated.
- [Agentic AI](https://www.deeplearning.ai/courses/agentic-ai) - Andrew Ng's course on reflection, tool use, planning and multi-agent patterns, with a research agent as the project.

## Talks and podcasts

- [The State of Agentic Data Science: From Hype to Real-World Impact](https://www.youtube.com/watch?v=OX0UhEVdc_4) - PyMC Labs panel on the survey results, evaluation as the bottleneck, and agents checking agents.
- [Agentic Data Science: How to engineer trust into Analytics and Modeling agents](https://www.youtube.com/watch?v=ess4qV8JKQc) - PyMC Labs webinar on verification stacks and a skill registry, with a marketing mix case study.
- [The Future of Agentic Data Science](https://www.youtube.com/watch?v=fm5fd-OlYkM) - Vanishing Gradients livestream with Hugo Bowne-Anderson and Thomas Wiecki.
- [Data Science Meets Agentic AI: From Notebooks to Production](https://www.youtube.com/watch?v=jfSRxxO3aRo) - Vanishing Gradients livestream with Michael Kennedy on engineering discipline for agent-driven data science.
- [Agentic Data Science with Eric Ma](https://www.youtube.com/watch?v=hgIMw-P9ylI) - ODSC AI X podcast: delegating analysis, verifying it, harnesses, and marimo notebooks.
- [Agentic Data Science in a Reproducible Marimo Notebook](https://www.youtube.com/watch?v=Ietl5dUXa7c) - Agents and Engineers podcast with Eric Ma on agents as collaborators in exploratory work.
- [Productive Patterns for Agent-Assisted Programming](https://www.youtube.com/watch?v=XXR2_pYGNgs) - Eric Ma at PyData Boston 2025.
- [How to Do Agentic Data Analysis](https://www.youtube.com/watch?v=GHyw7inPMS4) - DataCamp live session on an agent-assisted analysis workflow in Jupyter.
- [Agent-Based Hyperparameter Optimization for Gradient Boosted Trees](https://www.youtube.com/watch?v=O6Zp5J56FCI) - PyCon DE and PyData talk on agents tuning tabular models.
- [Engineering a reliable analytics agent from scratch](https://www.youtube.com/watch?v=XvsrRUqyTpg) - PyData talk, "SQL is Dead, Long Live SQL", on building and testing an analytics agent.
- [DataFramed: Can AI Agents Outperform a Data Scientist?](https://www.datacamp.com/podcast/can-ai-agents-outperform-a-data-scientist) - James Zou of Stanford on how far data science agents get.
- [Talk Python To Me #526: Building Data Science with Foundation LLM Models](https://talkpython.fm/526) - Hugo Bowne-Anderson on data science workflows built on LLMs and agents.

## Tools for R and Python

- [MLflow](https://github.com/mlflow/mlflow) - Experiment tracking, model registry and agent traces.
- [ellmer](https://github.com/tidyverse/ellmer) - Call LLM APIs from R, with tool calling and structured extraction.
- [btw](https://github.com/posit-dev/btw) - Describes your R session, data and package docs to an LLM; tools for agents working in R.
- [mcptools](https://github.com/posit-dev/mcptools) - Model Context Protocol for R: let agents run R, or give R sessions MCP tools.
- [querychat](https://github.com/posit-dev/querychat) - Chat with a data frame through generated SQL, in R and Python.
- [gander](https://github.com/simonpcouch/gander) - LLM assistance in the R editor that sees your data.
- [Positron](https://github.com/posit-dev/positron) - Data science IDE for Python and R, with an assistant and the Databot agent.

## Local models

- [Satyrn](https://satyrn.ai/) - Local-first, open community project for Python developers working with AI, with its own models, evals and engine.
- [Satyrn Models](https://huggingface.co/satyrn-ai) - Open-weight fine-tunes (Mellum2.1, Qwen3.8, Ornith) trained for agentic Python 3.15 work, with GGUF builds for local use; [training pipeline](https://github.com/satyrn-ai/satyrn-models).
- [Satyrn Evals](https://github.com/satyrn-ai/satyrn-evals) - Evidence-driven evaluation harnesses for agent work with local models.
- [Satyrn Pi](https://github.com/satyrn-ai/satyrn-pi) - A small local model as a bounded coding worker inside the pi agent; early, package skeletons only.

## Worked setups

- [agentic-ds-workbench](https://github.com/carecodeconnect/agentic-ds-workbench) - Local-first agentic data science: OpenSpec plan, skore-skills harness, marimo, MLflow, clean-room container and phone access, with a [review of the silent-failures paper against that workflow](https://github.com/carecodeconnect/agentic-ds-workbench/blob/main/docs/21-silent-failures-agentic-ds.md).

## Related lists

- [Awesome Data Agent Papers](https://github.com/SJTU-DMTai/Awesome-Data-Agent-Papers) - Reading list on LLM-based data agents.
- [Awesome AI Agents for ML](https://github.com/OpenJobsAI/awesome-ai-agents-for-ml) - Open-source projects that use agents for ML research.
- [Awesome Human-Agent Collaboration in Data Science](https://github.com/JJYDXFS-Lab/awesome-human-agent-collaboration-in-data-science) - Papers on people and agents doing data science together.
- [Awesome Data Science](https://github.com/academic/awesome-datascience) - The classic data science list.
- [Awesome Agents](https://github.com/kyrolabs/awesome-agents) - Tools and products for building AI agents.

## Contributing

Contributions welcome. Read the [contribution guidelines](contributing.md) first. This project follows a [code of conduct](code-of-conduct.md).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work. The figures in `media/` keep their own licences, given under each one.
