# NetFileService

> **Z-series open-source navigation**: this project is part of the Z-series open-source ecosystem. Project entry [zpascal.net/capabilities.html?cat=systems](https://zpascal.net/capabilities.html?cat=systems) · Capability and download overview [zpascal.net](https://zpascal.net/) · Desktop workbench [Z-Studio](https://zpascal.net/zstudio.html) · GitHub [@PassByYou888](https://github.com/PassByYou888) · Feedback [Issues](https://github.com/PassByYou888/NetFileService/issues)

> Chinese version: [README.md](README.md) | English version: [README_en.md](README_en.md)

> **Development philosophy: human-centered, AI-assisted.** All of Lao Zhang's projects follow this principle: without AI, people can still competently take over and continue the existing development. For example, you can take a repository's code and carry on development completely independently of AI, relying on the source code, documentation and standard engineering workflows; AI is a force that accelerates development, not a barrier to taking over a project.

### A standalone file-transfer tool for AI toolchains

- **Built on ZS + p2pVM**
- Reason 1: Z-AI modeling systems consist of large files, so transferring large files over Remote Desktop on an HPC is very slow, Remote Desktop disconnects easily, and uploads/downloads cannot resume.
- Reason 2: FTP works well, but is complex to configure securely; setting it up across a cluster of dozens of supercomputers is too much work.

---

## Special notes

- NetFileService uses Bitcoin-style post-quantum cryptography for its verification system.
- NetFileService's in-transit protocol cannot be broken.
- **Compiling NetFileService requires** [ZServer4D](https://github.com/PassByYou888/ZServer4D).

---

## The project is open source

**To make everyday use and learning easier, I have released NetFileService as an open-source project.**

### Latest update 2021-03-14

- FileService has been ported to ARM Linux with Lazarus + FPC; p2pVM works well there; you need to set up a Lazarus environment on Linux yourself.

### Earlier updates

- Added drag-and-drop: files can be dragged straight onto the client to upload.
- The client can display the password.

---

## Project dependencies

- Toolchains, third-party components, models and other dependencies needed for building and running are described in the sections above.
- Related repositories and projects: [ZServer4D](https://github.com/PassByYou888/ZServer4D).

---

## Technology Systems

Classified by source files:

- Server stack: low-level networking and I/O engine (S03), server VM (S06)
- Foundation library (S01)
- Object data and storage (S02)

---

## Code Statistics

- Code lines (non-empty, non-comment): 161,785
- Physical lines: 198,366
- Code files: 129
- Language breakdown: Pascal 161,344 lines (99.7%); ASM 415 lines (0.3%); Shell/Bat/PS 26 lines (0.0%)
- Counting rules: code lines are non-empty, non-comment lines; binaries and form/project descriptor files are excluded.

---

## Hypothetical AI Regeneration Cost Estimate

> Note: This repository was not necessarily written entirely by AI; much of the code may be human-written. The figures below are only a hypothetical budget for regenerating the entire codebase with AI from scratch, not actual expenses. Based on December 2026 API list prices (1 USD ≈ 7.1 CNY), assuming daytime work (no DeepSeek off-peak discount) and, based on statistical estimates, an average of 3 or more failed attempts per project; here we conservatively assume 3 failures (1 success + 3 failed retries = 4 attempts in total), with 5x source tokens for input and 2x for output per attempt, excluding caching and Batch discounts.
>
> No project is conjured out of thin air: every project is built through repeated failures, setbacks, and retries, which is the normal way an AI agent develops software. Before agents and the AI era became mainstream, the author also frequently overturned his own designs and architectures; each overturn was a step forward, and each overturn meant starting over from scratch. Traces of this evolution can be seen in projects such as ZServer4D and in the path from ZNet to ZNetV2.

- Source size: about 1,894,237 tokens (estimated at 3.34 characters/token)
- Estimated token consumption: about 37,884,740 input tokens, about 15,153,896 output tokens
- DeepSeek (deepseek-v4-pro daytime): about ¥750 ($106)
- Claude (Claude Sonnet 5.5/5.6): about ¥1,614 ($227)
- GPT (GPT-6.2 Sol): about ¥1,614 ($227)

---

## by,qq600585

## Licensing and legal risk self-assessment checklist

> This checklist is an engineering self-assessment. It is not legal advice and does not warrant clean title; read the root `LICENSE`, `THIRD_PARTY_NOTICES.md` and `LICENSES/` before use or distribution.

- **Root license**: MIT (see the root `LICENSE`); third-party components (if any) retain their own licenses.
- **Source redistribution**: keep the root `LICENSE`, copyright notices, source-file headers and third-party license notices; when modifying third-party files, keep the original notices and state the changes.
- **Binary and model distribution**: ship this repository's license and third-party notices with the package; if Release assets contain third-party libraries or models, attach their full license texts and attribution as required upstream.
- **Commercial / closed-source distribution**: you may use the original parts after retaining the copyright and license notices; if GPL/LGPL/proprietary third-party files are included, check their obligations item by item and replace them or obtain a license first.
- **Patents and standards**: where codecs, algorithms, models or industry standards are involved, the repository license grants no patent license; perform your own FTO / patent assessment before commercial distribution.
- **No warranty**: the software is provided "as is", without warranties of merchantability, fitness for a particular purpose or non-infringement; use at your own risk.
- **Conclusion**: if you cannot accept any residual risk above, replace the relevant components, obtain a license, or stop using or distributing the project.
