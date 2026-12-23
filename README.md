# Sushant Mishra

Electrical engineering student at DTU, working toward the semiconductor industry. The reason is simple: everything else gets built on top of silicon.

Most of what I build sits on one question, asked from both ends: what does ML need from the hardware, and what can the hardware do for ML? Digital design and computer architecture on one side, models that have to run somewhere real on the other. They are not a pivot from one to the other. They run in parallel, and each keeps making the other make more sense.

## NoSlack Labs

An independent two-person engineering lab I run with Sampoorn Nagpal, for FPGAs, embedded hardware and robotics. One rule: nothing counts as working until we've measured it.

**[tapeout-automation](https://github.com/noslacklabs/tapeout-automation)** — Takes a digital chip from RTL to layout, then checks the result itself: DRC, LVS, parasitics, timing over three corners, and simulation of both the RTL and the routed netlist. A check needs evidence before it can pass, and one that couldn't run is reported as exactly that. Two reference designs build cleanly on the open IHP SG13G2 process through LibreLane. It's a development flow, not signoff yet.

**[pcb-automation](https://github.com/noslacklabs/pcb-automation)** — A board declared in Python becomes a KiCad schematic and an expected netlist. KiCad then exports its own netlist, the two are compared pin by pin, and any mismatch fails the build. The schematic side works end to end on an example USB-C board with an STM32. Layout, mechanical checks and routing come next.

## Selected work

**[e-hvgp](https://github.com/sushant-mishra-dtu/e-hvgp)** — A RISC-V Vector (RVV 1.0) core in plain Verilog-2001. Vector units are where ML-shaped arithmetic actually runs, and quantized inference is full of widening and narrowing ops that produce register groups of different sizes from the same instruction stream. The question the core was built to test: if vector-register-file bank placement is chosen per group from EMUL/LMUL/SEW at rename time, do those mixed-width bank conflicts go down? Two builds differ in exactly one module, produce byte-identical architectural results, and are compared by counters. v1 does not beat the baseline. The result is negative, reproducible, and the cause is isolated to a design constraint. Xcelium for simulation, Vivado for synthesis.

**[NVIDIA-NeMo/labs-OO-Agents](https://github.com/NVIDIA-NeMo/labs-OO-Agents)** — Upstream contributor to NVIDIA's object-oriented agent framework, with [14 merged PRs](https://github.com/NVIDIA-NeMo/labs-OO-Agents/pulls?q=is%3Apr+is%3Amerged+author%3Asushant-mishra-dtu). The first fix we landed, opened by Sampoorn Nagpal, was a cross-platform encoding bug: skill instruction files were read with the platform default encoding, which is UTF-8 on Linux and cp1252 on Windows, so the same file gave the model different instructions depending on the OS. Mine since then include closing storage connections when a commit fails, tolerating a malformed MCP token cache, decoding subprocess output safely, writing trajectory JSON as UTF-8, packing injected memory by whole records, and rolling back a trace payload that fails partway through ingest. Each one lands with a regression test.

**[coworkAI](https://github.com/sushant-mishra-dtu/coworkAI)** — An enterprise AI platform split into two services: a Core Platform for document-grounded team chat, agent-to-agent calls and MCP tools, and an LLM Configurator that routes models through LiteLLM and enforces rate limits and PII guardrails. Built end to end with Sampoorn Nagpal — both FastAPI services, ChromaDB retrieval, model routing, JWT auth and the React + Vite frontend.

**[Real-Time-Conversational-AI-Commentator](https://github.com/sushant-mishra-dtu/Real-Time-Conversational-AI-Commentator)** — The systems end of edge inference: a 7B speech model (PersonaPlex, Q4_K) running full-duplex on a consumer AMD GPU through Vulkan/ROCm, behind a FastAPI orchestrator with a server-authoritative state machine, VAD, an AudioMux that arbitrates two voices into one stream, and lean RAG over SQLite + FAISS for tool-augmented stats retrieval. React front end that acts as a dumb mirror.

**[ADAS](https://github.com/sushant-mishra-dtu/ADAS)** — Uses the accelerator already in everyone's pocket. Driver assistance for India's chaotic, unstructured traffic that runs entirely on the phone's NPU/GPU through TFLite, with CameraX feeding frames in Kotlin. No cloud, because the road doesn't wait for a round trip.

**[FPGA-Accelerated-Edge-Intelligence-System](https://github.com/sushant-mishra-dtu/FPGA-Accelerated-Edge-Intelligence-System)** — Inference moved into logic. A VHDL pipeline on a PYNQ-Z2 (Zynq-7020) with an ESP32-S3 host: UART frame parser, threshold detector, FSM classifier, 8-sample pattern matcher. The classifier is deliberately simple; the point was a deterministic pipeline and finding where the time actually goes. Four GHDL testbenches, ~57 µs per frame end to end in simulation, of which the FPGA takes three clock cycles. The rest is UART. SemiXthon 2026, Digital Design & VLSI track.

## Also on the bench

**[C-RTL](https://github.com/sushant-mishra-dtu/campusconnect-labs)** — Prove a hardware skill on a borrowed FPGA and get a signed certificate for it. Verilog written in the browser is built with Yosys and nextpnr, then a separate examiner tests the circuit and signs the verdict. I built the RTL challenges and testbenches, the lab node agent, the ESP32 examiner firmware and the iCE40 flow. We don't have a board yet, so lab nodes simulate one and every certificate says so. HackShift 2026, team of four.

**[BurnWatch](https://github.com/sushant-mishra-dtu/Burnwatch)** — Spots smoke from open burning in video. An integer reference model and a SystemVerilog core each turn a 1280×720 frame into 3,600 tile scores, and over 80 simulated frames the two agreed on all 288,000. Getting the core onto the board is the next step.

**NAVDISHA** (SIH-26168, private team repo) — One continuously running Invariant EKF on SE₂(3) for GNSS-denied dead reckoning, with a learned speed head exactly where the physics runs out, NHC/ZUPT/ZARU constraints, and HMM map matching over an offline OSM graph. All on a phone IMU at 125 Hz in an Android operator app. Smart India Hackathon 2026.

## Currently

Working on the state-augmented fix for E-HVGP v2, keeping PRs flowing into NeMo, and looking for RTL, digital design, or FPGA internships.

[NoSlack Labs](https://noslacklabs.com) · [Portfolio](https://sushant-mishra-dtu.github.io/Portfolio/) · [LinkedIn](https://www.linkedin.com/in/sushant-mishra-dtu)
