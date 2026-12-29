<div align="center">

<img src="./banner.svg" width="100%" alt="Cao Yang — PhD Candidate, Peking University" />

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=20&duration=2600&pause=900&color=1D4ED8&center=true&vCenter=true&width=560&lines=AI+for+Science+%C2%B7+Autonomous+Microscopy;LLM+Agents+for+Real+Lab+Instruments;Deep+Research+%C2%B7+Bayesian+Optimization" alt="AI for Science · Autonomous Microscopy · LLM Agents" />

<p>
  <a href="mailto:yangcao25@stu.pku.edu.cn"><img src="https://img.shields.io/badge/Email-yangcao25%40stu.pku.edu.cn-94070a?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/yang-cao-381061386/"><img src="https://img.shields.io/badge/LinkedIn-Cao%20Yang-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://komarev.com/ghpvc/?username=qingguang0309&style=flat-square&color=0f172a&label=Profile+views" alt="Profile views" />
</p>

</div>

## About me

- 🎓 **PhD candidate at Peking University**, working on **AI for Science**.
- 🔬 Main PhD project: **LLM agents that operate a real scanning electron microscope (SEM)**.
- 🌱 Interested in agents that are reliable, auditable and honest about what they know.

## 🔬 Featured: an LLM agent that runs a scanning electron microscope

You describe the sample in plain language. The agent then works a Hitachi field-emission SEM: it finds the sample, zooms in, sets brightness and contrast, focuses and takes the image. I build the instrument layer, focusing and search methods, agent skills and simulator on top of an existing agent framework and microscope driver library.

1. **Finds the sample by itself** — the agent returns to the stage center, tiles low-magnification views into one map with stage coordinates, lists candidates with reasons, then moves to its choice.
2. **Focuses in a closed loop, twice as fast** — timing every command showed that fixed communication waits and slow probe images took most of the time; cutting both halved autofocus time in our ×1000 test, with the same final focus.
3. **Leaves judgment to the model, routine to code** — fixed sequences such as focus-and-capture run as one device operation, so the model only chooses targets, checks images and handles exceptions.
4. **Keeps safety in code, not in prompts** — stage moves are off by default and geofenced; high voltage, venting, tilt and sample exchange stay with a human.
5. **Goes offline → simulator → real instrument** — the simulator reproduces quirks seen on the real SEM, and every operation is logged with its commands, timing and images.

| Tested on the real SEM | Before | Now |
| :-- | :-: | :-: |
| Autofocus at ×1000, same start and end focus | 116.8 s | **55.5 s** |
| Reading the microscope state | 3.6 s | **0.17 s** |
| Finding a fiber about 21 mm away, then imaging it at ×1000 | not found | **14 min 13 s**, no human help in the search |

<sub>Work in progress: the search result is one successful run and still needs repeat tests. An operator still handles alignment and astigmatism correction, which that run needed for a sharp ×1000 image.</sub>

## 🤖 LLM research agents

I adapted the open-source [MiroFlow](https://github.com/MiroMindAI/MiroFlow) framework into an **adjudicating-hub agent** for hard, multi-step research questions: sub-agents gather evidence, and the main agent keeps every defensible candidate and decides once, at the end.

- **Neutral orchestration** — sub-tasks ask for data, never for a pre-chosen reading of the question.
- **Evidence-first workers** — workers return verbatim quotes, sources and archived values, not conclusions.
- **Terminal adjudication** — candidates are compared once, from the question-writer's point of view.
- **Traceable verdict** — the final answer is transcribed from the evidence, never re-solved.

## 📌 Projects

| Project | What it does |
| :-- | :-- |
| [**BO4Geopolymer**](https://github.com/qingguang0309/BO4Geopolymer) | Bayesian optimization + LLM literature reasoning for geopolymer CO₂ sorbents |
| [**BO4DAC**](https://github.com/qingguang0309/BO4DAC) | Bayesian-optimization platform that suggests sorbent formulations for direct air capture |
| [**academic-skills**](https://github.com/qingguang0309/academic-skills) | Claude skills for researchers: journal-grade figures, talk slides, manuscript polishing |
| [**minimax-h3-video-pipeline**](https://github.com/qingguang0309/minimax-h3-video-pipeline) | Storyboard → 60-second animated short in ~21 min on one RTX 4090 D |
| [**llm-from-scratch**](https://github.com/qingguang0309/llm-from-scratch-assignment1-basics) | Stanford CS336 A1: tokenizer, Transformer LM and training loop from scratch |

## 🛠 Tech stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/LLM%20Agents-0f172a?style=flat-square&logo=openai&logoColor=white" alt="LLM Agents" />
  <img src="https://img.shields.io/badge/Lab%20Automation-0e7490?style=flat-square" alt="Lab Automation" />
  <img src="https://img.shields.io/badge/MCP-1d4ed8?style=flat-square&logo=anthropic&logoColor=white" alt="MCP" />
  <img src="https://img.shields.io/badge/LangGraph-1c3c3c?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Bayesian%20Optimization-6d28d9?style=flat-square" alt="Bayesian Optimization" />
  <img src="https://img.shields.io/badge/ComfyUI-111827?style=flat-square" alt="ComfyUI" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS" />
</p>

## 📊 GitHub stats

<p align="center">
  <img height="170" src="https://github-stats-alpha.vercel.app/api?username=qingguang0309&cc=0f172a&tc=7aa2ff&ic=f2c464&bc=0f172a" alt="GitHub stats" />
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=qingguang0309&theme=tokyonight" alt="Repos per language" />
</p>

