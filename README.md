# Pristina Transit Assistant

An open-source evidence assistant for the transit planners of the Municipality of Pristina, built on the [GENIE.AI](https://genie-ai-7e342b.opensource.unicc.org/docs/) framework. It is our team's entry to the **GenAI for Good Challenge: Cities Edition 2026**.

> **Status: design stage.** This repository is in early setup, and no working code is published yet.

## What it will do

Planners ask questions in **Albanian, Serbian or English** and get short answers. Each answer cites its sources, so planners can verify it before they act. The assistant is built around one rule: **the language model never computes evidence.**

- **Deterministic code** combines route, GPS, traffic and complaint data, then flags where service may no longer match demand. A flag is tiered by how many independent data sources agree.
- **The language model** only explains and translates those findings.
- **An automatic checker** verifies every cited record and number. When the evidence is insufficient, the assistant says so instead of guessing.
- **Route review flagging** highlights places that need review. It never recommends changes, and planners make the decisions.

Until real city data is available, development uses labelled synthetic data.

## Principles

- **Open:** Apache-2.0 code and open models, with no external AI APIs.
- **Sovereign:** self-hosted on GENIE.AI.
- **Private by design:** personal data is anonymised before indexing, in line with Kosovo Law No. 06/L-082.

## Team

Evidence Line: [Kasim Lohar](https://github.com/kasimlohar) and [Riya Redkar](https://github.com/RiyaRedkar).

## License

[Apache License 2.0](LICENSE)

*References to Kosovo shall be understood to be in the context of Security Council resolution 1244 (1999).*
