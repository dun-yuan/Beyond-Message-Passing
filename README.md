# Beyond Message Passing: A Semantic View of Agent Communication Protocols

<p align="center">
  <a href="https://arxiv.org/abs/2604.02369"><strong>Paper arXiv</strong></a>
</p>
<p align="center">
  <a href="https://protocol.yuan-dun.com/"><strong>Project Website</strong></a>
</p>

<p align="center">
  A survey of agent communication protocols through a human-inspired three-layer framework:
  <strong>communication</strong>, <strong>syntactic</strong>, and <strong>semantic</strong>.
</p>

---

## Overview

Agent communication protocols are becoming critical infrastructure for large language model (LLM) systems that must use tools, coordinate with other agents, and operate across heterogeneous environments.

This paper presents a human-inspired perspective on the emerging protocol landscape by organizing agent communication into three layers:

- **Communication layer** — reliable transport and message exchange  
- **Syntactic layer** — shared schemas, structured interaction, and lifecycle handling  
- **Semantic layer** — clarification, context alignment, and meaning-level verification  

Using this framework, we systematically analyze **18 representative protocols** and show a recurring imbalance in current designs: many protocols provide increasingly mature support for transport, streaming, schema definition, and lifecycle management, but still offer limited protocol-level support for semantic alignment.

In addition to the taxonomy and protocol analysis, the paper identifies forms of **technical debt** emerging in today’s protocol ecosystem and distills **practical guidance** for selecting protocols under different deployment settings.

---

## Human-Inspired Three-Layer View

The central idea of the paper is that robust agent communication should be understood through the same lens as human communication: from signal exchange, to structural compatibility, to shared understanding.

<p align="center">
  <img src="./agents-human.png" alt="Agent communication and human communication comparison" width="100%">
</p>

This perspective motivates the paper’s three-layer taxonomy:

- **Communication**: Can messages be exchanged reliably?
- **Syntactic**: Do agents share a common structure or interaction language?
- **Semantic**: Do agents actually mean the same thing, resolve ambiguity, and verify interpretations?

The paper argues that current protocols are generally strong in the first two layers, but much weaker in the third.

---

## Protocol Selection Guidance

Beyond taxonomy and analysis, the paper also provides practical guidance for choosing protocols under different deployment settings.

<p align="center">
  <img src="./protocol.png" alt="Protocol selection map" width="100%">
</p>

This map highlights different “go-to” protocol options depending on needs such as:

- multi-step routines,
- simpler schemas,
- single-tenant deployment,
- intra-organization collaboration,
- trust boundaries,
- web-native interoperability,
- repeated exchanges,
- escrow and reputation,
- and governance or ethics considerations.

---

## Why This Matters

Many current systems can exchange messages correctly without ensuring that collaborating agents interpret those messages in the same way.

In practice, this means that clarification, confirmation, repair, and context alignment are often pushed into:

- prompts,
- wrappers,
- orchestration logic,
- or application-specific adapters.

This paper argues that future protocol design should move **beyond message passing** toward **shared understanding**.

---

## Key Contributions

- We introduce a **three-layer taxonomy** for agent communication protocols: communication, syntactic, and semantic.
- We provide a **systematic analysis of 18 representative protocols** through this lens.
- We show that current protocol ecosystems are strong in transport and structure, but often weak in **meaning alignment**.
- We identify emerging forms of **semantic technical debt**.
- We provide **practical guidance** for selecting protocols across deployment settings.
- We outline a research agenda for building **interoperable, secure, and semantically robust** agent ecosystems.

---

## Project Website

For the full paper website, figures, and updates, visit:

**https://protocol.yuan-dun.com/**

---

## Authors

- Dun Yuan
- Fuyuan Lyu (Co-first author)
- Ye Yuan
- Weixu Zhang
- Bowei He
- Jiayi Geng
- Linfeng Du
- Zipeng Sun
- Yankai Chen
- Changjiang Han
- Jikun Kang
- Alex Chen
- Haolun Wu
- Xue Liu

---

## Citation

```bibtex
@article{yuan2026beyondmessagepassing,
  title   = {Beyond Message Passing: A Semantic View of Agent Communication Protocols},
  author  = {Yuan, Dun and Lyu, Fuyuan and Yuan, Ye and Zhang, Weixu and He, Bowei and Geng, Jiayi and Du, Linfeng and Sun, Zipeng and Chen, Yankai and Han, Changjiang and Kang, Jikun and Chen, Alex and Wu, Haolun and Liu, Xue},
  year    = {2026},
  journal = {Preprint}
}
````

## Acknowledgment

This repository accompanies the paper:

**Beyond Message Passing: A Semantic View of Agent Communication Protocols**

It serves as the GitHub companion page for the project website, paper, and figures.