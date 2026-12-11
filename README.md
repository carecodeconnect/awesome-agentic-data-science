# Awesome Agentic Data Science [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of agents, harnesses, skills, benchmarks, papers and reports for doing data science with AI agents, and for doing it soundly.

Agents can now explore data, build pipelines and report scores on their own. The hard part is no longer getting code that runs; it is getting a result that is *valid*. This list favours resources that help with both, and gives a separate place to the work on how agent-built pipelines fail.

## Contents

- [Reports and surveys](#reports-and-surveys)
- [Silent failures and evaluation](#silent-failures-and-evaluation)
- [Data science agents](#data-science-agents)
- [Benchmarks](#benchmarks)
- [Harnesses and skills](#harnesses-and-skills)
- [Coding agents](#coding-agents)
- [Books](#books)
- [Python tools](#python-tools)
- [R tools](#r-tools)
- [Planning and specification](#planning-and-specification)
- [Tabular models and AutoML baselines](#tabular-models-and-automl-baselines)
- [Local models](#local-models)
- [Remote and phone access](#remote-and-phone-access)
- [Plots and tables](#plots-and-tables)
- [Worked setups](#worked-setups)
- [Related lists](#related-lists)

## Reports and surveys

- [The State of Tabular AI Report 2026](https://hello.probabl.ai/state-of-tabular-ai-report-2026) - Probabl's first annual report on scikit-learn, tabular foundation models and data science agents.
- [The State of Agentic Data Science](https://hugobowne.substack.com/p/the-state-of-agentic-data-science) - Vanishing Gradients episode and write-up on how data scientists delegate work to agents and verify it; companion to the 2026 survey with PyMC Labs.
- [Agentic Data Science: Specify the Work, Verify the Claim](https://hugobowne.substack.com/p/the-agentic-data-science-playbook) - Vanishing Gradients playbook for working with data science agents.
- [Which AI agents are data scientists using?](https://blog.probabl.ai/data-deep-dive-2) - Probabl data deep dive on agent adoption across the stages of the workflow.
- [The path toward Data Scientist Agents that enterprises can trust in production](https://probabl.substack.com/p/the-path-toward-data-scientist-agents) - Probabl on what end-to-end data science agents still lack.
- [Automating Data Science: Prospects and Challenges](https://arxiv.org/abs/2105.05699) - De Bie et al., the framing of which parts of data science can be automated.
- [Large Language Model-based Data Science Agent: A Survey](https://arxiv.org/abs/2508.02744) - Survey by agent design and by data science stage.
- [LLM-Based Data Science Agents: A Survey of Capabilities, Challenges, and Future Directions](https://arxiv.org/abs/2510.04023) - Maps 45 systems onto the six stages of the data science lifecycle.
- [What is an agent?](https://tidydesign.substack.com/p/what-is-an-agent) - Hadley Wickham on agents as a model inside a harness that runs local tools, with ellmer, Claude Code and Codex as examples.
- [Your LLM can't math (and that's ok)](https://substack.hadley.nz/p/your-llm-cant-math-and-thats-ok) - Hadley Wickham on giving the model tools for computation instead of trusting its arithmetic.
- [Measuring Data Science Automation](https://arxiv.org/abs/2506.08800) - Review of how data science assistants and agents are evaluated, and what no evaluation covers.
- [A Survey on Large Language Model-based Agents for Statistics and Data Science](https://arxiv.org/abs/2412.14222) - Sun et al., agents for statistical analysis and data science work.
- [A Survey of Data Agents: Emerging Paradigm or Overstated Hype?](https://arxiv.org/abs/2510.23587) - Zhu et al., levels of autonomy for data agents.
- [Data Agents: Agentic Data Systems](https://arxiv.org/abs/2609.24137) - Li et al., data systems built around agents.

## Silent failures and evaluation

- [The Silent Failures in Agentic Data Science](https://trl-lab.github.io/ds-agent-failures/) - Li et al. (2026): half of agent-built pipelines carry a methodological failure the score hides, and leakage raises scores. Taxonomy, controlled test suite and LLM judge.
- [How to avoid machine learning pitfalls](https://arxiv.org/abs/2108.02497) - Lones, the practical checklist of pitfalls many failure taxonomies build on.
- [Navigating Pitfalls: Evaluating LLMs in Machine Learning Programming Education](https://arxiv.org/abs/2505.18220) - Kumar et al. on which ML pitfalls LLMs catch and miss.
- [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) - Cemri et al., a failure taxonomy for multi-agent systems.
- [Why Do Open-Source LLMs Struggle with Data Analysis?](https://arxiv.org/abs/2506.19794) - Zhu et al. on where open models fail at data analysis.
- [Elephants Never Forget](https://arxiv.org/abs/2404.06209) - Bordt et al. on LLMs memorising tabular datasets, and how to test for it.
- [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) - Zheng et al., the basis for using a model to review a pipeline.
- [Measuring Agents in Production](https://arxiv.org/abs/2512.04123) - Pan et al. on how agents are deployed and evaluated in practice.
- [skore](https://github.com/probabl-ai/skore) - Evaluation reports for scikit-learn estimators, with built-in methodological checks.
- [Sanity Checks for Agentic Data Science](https://arxiv.org/abs/2604.11003) - Rewolinski et al., checks that show whether an agent's conclusion holds up.
- [Many AI Analysts, One Dataset](https://arxiv.org/abs/2602.18710) - Bertran et al. (PNAS), how far conclusions vary when many agents analyse the same data.
- [Fail Loudly: An Auditable Runtime for Agentic Data Analysis](https://arxiv.org/abs/2609.32528) - Yan et al., a runtime that makes agent analyses auditable.
- [Ambig-DS](https://arxiv.org/abs/2605.09698) - Stoisser et al., whether agents notice that a task is ambiguously framed.

## Data science agents

- [AIDE](https://github.com/WecoAI/aideml) - Tree search over candidate solutions, scored by a validation metric.
- [MLEvolve](https://arxiv.org/abs/2606.06473) - Self-evolving multi-agent system using graph search and retrospective memory.
- [DS-Agent](https://github.com/guosyjlu/DS-Agent) - Case-based reasoning over past Kaggle solutions.
- [DeepAnalyze](https://github.com/ruc-datalab/DeepAnalyze) - Agentic LLM trained for autonomous data science.
- [AI Data Science Team](https://github.com/business-science/ai-data-science-team) - A team of specialised agents for common data science tasks.
- [ReAct](https://arxiv.org/abs/2210.03629) - Yao et al., the reason-and-act loop most simple agents follow.
- [Data Interpreter](https://arxiv.org/abs/2402.18679) - Hong et al., hierarchical graph planning for data science tasks.
- [DS-STAR](https://arxiv.org/abs/2509.21825) - Nam et al., data science agent for heterogeneous files and open-ended questions.
- [CEDAR](https://arxiv.org/abs/2601.06606) - Roy et al., context engineering for agentic data science.
- [DS-Lighting](https://arxiv.org/abs/2608.28590) - Liu, making the agent harness explicit in data science automation.

## Benchmarks

- [MLE-bench](https://github.com/openai/mle-bench) - Kaggle competitions as an ML engineering benchmark.
- [DSBench](https://github.com/LiqiangJing/DSBench) - Data analysis and modelling tasks from real competitions.
- [MLAgentBench](https://github.com/snap-stanford/MLAgentBench) - ML experimentation tasks for language agents.
- [TabArena](https://github.com/autogluon/tabarena) - Living benchmark for tabular machine learning; the reference to beat.
- [DSGym](https://arxiv.org/abs/2601.16344) - Nie et al., a framework to evaluate and train data science agents.
- [DSAEval](https://arxiv.org/abs/2601.13591) - Sun et al., real-world data science problems across domains.
- [DSAgentBench](https://arxiv.org/abs/2608.10366) - Rahman et al., end-to-end workflows in real computer environments.
- [DataSciBench](https://arxiv.org/abs/2502.13897) - Zhang et al., LLM agent benchmark for data science.
- [DA-Code](https://arxiv.org/abs/2410.07331) - Huang et al., agentic data science code generation.
- [Benchmarking Data Science Agents](https://arxiv.org/abs/2402.17168) - Zhang et al., DSEval, an early evaluation paradigm for data science agents.
- [TML-Bench](https://arxiv.org/abs/2603.05764) - Pinchuk, tabular ML tasks for data science agents.
- [CausalDS](https://arxiv.org/abs/2607.08093) - Leban et al., causal reasoning in data science agents.
- [DSArena](https://arxiv.org/abs/2611.36888) - Sun et al., data science agents compared by human preference.

## Harnesses and skills

- [skore-skills](https://github.com/probabl-ai/skore-skills) - Agent skills that take a model from framing through exploration, pipeline, smoke test, evaluation and audit.
- [marimo-pair](https://github.com/marimo-team/marimo-pair) - Lets an agent inspect and edit a live marimo notebook.
- [Superpowers](https://github.com/obra/superpowers) - Skills library for planning, test-driven work and review with coding agents.
- [anthropics/skills](https://github.com/anthropics/skills) - Anthropic's official agent skills.

## Coding agents

- [Claude Code](https://github.com/anthropics/claude-code) - Anthropic's agentic coding tool for the terminal.
- [OpenCode](https://github.com/anomalyco/opencode) - Open-source terminal coding agent that works with many model providers.
- [pi](https://github.com/earendil-works/pi) - Minimal, extensible coding agent that runs well on local models.

## Books

- [AI Agents in Action, Second Edition](https://www.manning.com/books/ai-agents-in-action-second-edition) - Lanham (Manning), designing, evaluating and deploying agents.
- [Build an AI Agent (From Scratch)](https://www.manning.com/books/build-an-ai-agent-from-scratch) - Hur and Song (Manning), an agent with search, local file exploration and retrieval.
- [Learn AI Data Engineering](https://www.manning.com/books/learn-ai-data-engineering) - Manning, AI inside data pipelines, including agentic workflows for cleaning and transforming data.
- [AI Agents: The Definitive Guide](https://books.google.com/books/about/AI_Agents_The_Definitive_Guide.html?id=4-IFEgAAQBAJ) - Koenigstein (O'Reilly), design, deployment and evaluation of agents.
- [Generative AI with LangChain, Second Edition](https://www.packtpub.com/en-us/product/generative-ai-with-langchain-9781837022014) - Auffarth and Kuligin (Packt), with a chapter on agents for data analysis and data science.

## Python tools

- [marimo](https://github.com/marimo-team/marimo) - Reactive Python notebooks stored as plain scripts.
- [MLflow](https://github.com/mlflow/mlflow) - Experiment tracking, model registry and agent traces.
- [skrub](https://github.com/skrub-data/skrub) - Machine learning on messy dataframes, with table reports.
- [scikit-learn](https://github.com/scikit-learn/scikit-learn) - Pipelines and cross-validation that keep preprocessing inside the folds.
- [Dagster](https://github.com/dagster-io/dagster) - Orchestration for work with several dependent steps.
- [AgentsView](https://github.com/kenn-io/agentsview) - Browse and search coding-agent sessions.

## R tools

- [ellmer](https://github.com/tidyverse/ellmer) - Call LLM APIs from R, with tool calling and structured extraction.
- [btw](https://github.com/posit-dev/btw) - Describes your R session, data and package docs to an LLM; tools for agents working in R.
- [mcptools](https://github.com/posit-dev/mcptools) - Model Context Protocol for R: let agents run R, or give R sessions MCP tools.
- [vitals](https://github.com/tidyverse/vitals) - Evaluate LLM applications from R.
- [ragnar](https://github.com/tidyverse/ragnar) - Retrieval-augmented generation in R.
- [querychat](https://github.com/posit-dev/querychat) - Chat with a data frame through generated SQL, in R and Python.
- [gander](https://github.com/simonpcouch/gander) - LLM assistance in the R editor that sees your data.
- [tidymodels](https://github.com/tidymodels/tidymodels) - Modelling with resampling that keeps preprocessing inside the folds.
- [probably](https://github.com/tidymodels/probably) - Calibration and threshold post-processing for tidymodels.
- [mlr3](https://github.com/mlr-org/mlr3) - Machine learning in R with pipelines and resampling.
- [Positron](https://github.com/posit-dev/positron) - Data science IDE for Python and R, with an assistant and the Databot agent.

## Planning and specification

- [OpenSpec](https://github.com/Fission-AI/OpenSpec) - Spec-driven development: agree a proposal, specs and tasks before the agent writes code.

## Tabular models and AutoML baselines

- [AutoGluon](https://github.com/autogluon/autogluon) - AutoML for tabular data; a strong baseline that is not an agent.
- [TabPFN](https://github.com/PriorLabs/TabPFN) - Tabular foundation model for small data.
- [TabICL](https://github.com/soda-inria/tabicl) - Tabular foundation model for in-context learning on larger data.

## Local models

- [Ollama](https://github.com/ollama/ollama) - Run open models locally.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - LLM inference in C/C++, the engine behind many local setups.

## Remote and phone access

- [T3 Code](https://github.com/pingdotgg/t3code) - Web and mobile front end for coding agents running on your own machine.

## Plots and tables

- [plotnine](https://github.com/has2k1/plotnine) - Grammar of graphics for Python.
- [Great Tables](https://github.com/posit-dev/great-tables) - Publication-quality tables from dataframes.

## Worked setups

- [pi_sandbox](https://github.com/carecodeconnect/pi_sandbox) - Local-first agentic data science: OpenSpec plan, skore-skills harness, marimo, MLflow, clean-room container and phone access, with a [review of the silent-failures paper against that workflow](https://github.com/carecodeconnect/pi_sandbox/blob/main/docs/21-silent-failures-agentic-ds.md).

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

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
