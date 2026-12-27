<!-- SPDX-License-Identifier: MIT -->
# MyCPU + CFU: An Integrated ML Acceleration SoC

**Contributor:** Keira Supharada J. ([@mato8q](https://github.com/mato8q))<br>
**Course:** Computer Architecture 2026, National Cheng Kung University<br>
**Project page:** [An Integrated ML Acceleration SoC from MyCPU and CFU Playground](https://hackmd.io/@sysprog/BkY4GU4xQl)

In this project, I connect a small hardware accelerator, called a Custom Function Unit (CFU), to the
five-stage RISC-V CPU I worked on in Lab 3. The CFU comes from
[CFU Playground](https://github.com/google/CFU-Playground).

The goal is to make a machine learning model run faster. The model does keyword spotting: it listens
to a short sound and tells which word it heard. I then check two things: the answers stay the same,
and the model needs fewer clock cycles.


## How It Works

Most of the model's time goes into one operation, repeated many times: `sum += input * weight`. The
CPU alone handles one pair at a time. The CFU handles up to four pairs in one `custom-0` instruction.

```
        IF  ->  ID  ->  EX  ->  MEM  ->  WB        MyCPU pipeline
                        |  ^
     function id, rs1,  |  |  result for rd
     rs2 (cmd)          v  |  (rsp)
                     +---------+
                     |   CFU   |                   from CFU Playground, unmodified
                     +---------+
```

A CFU can keep state, such as a running sum. A command it has accepted cannot be undone, so each
`custom-0` instruction must reach the CFU exactly once, even when an interrupt arrives.

## Status

| Stage | Work | State |
|-------|------|-------|
| 1 | Toolchain, baseline tests and choice of the model | In progress |
| 2 | Connect the CFU's Verilog to the Chisel design | Not started |
| 3 | Run `custom-0` in the pipeline | Not started |
| 4 | Run the model on MyCPU | Not started |
| 5 | Compare the outputs on MyCPU and on CFU Playground's SoC | Not started |
| 6 | Measure the cycles; target: at most 0.8 times those without the CFU | Not started |

There are no performance results yet.

## What I Compare With

The CFU design and the model come from CFU Playground [1]. The same CFU and the same model run on two
systems: my SoC, and CFU Playground's own SoC with a VexRiscv core. On both, I compare the outputs and
the cycles with and without the CFU.

The paper reports a 75x speedup for keyword spotting on a small FPGA board (Fomu), and attributes about
3x of it to the CFU; the rest came from the CPU, the software and the memory system. This project
measures the CFU's effect on a different processor in simulation, so the 75x is background, not a target.

## What Comes From Where

| Part | Origin |
|------|--------|
| Processor framework, tests and simulator | [sysprog21/ca2026-mycpu](https://github.com/sysprog21/ca2026-mycpu) |
| The exercises of the processor, T1 to T5 | My Lab 3 work, [mato8q/ca2026-mycpu](https://github.com/mato8q/ca2026-mycpu) |
| CFU design, model and TensorFlow Lite Micro | CFU Playground, commit `7f8ec4147b39` |
| Connection of the CFU, software port and measurements | This project |

## Repository Layout

| Path | Contents |
|------|----------|
| `4-pipeline/` | The pipeline, where the CFU will be connected |
| `5-soc/` | The system-on-chip that will run the model |
| `sim/` | The Verilator build |
| `software/cfu/` | Planned: the port of the model to MyCPU |
| `docs/cfu.md` | Planned: the CFU design, and every file added or changed |
| `docs/workload.md` | Planned: the model, its inputs and the speedup |
| `results/` | Planned: tool versions, outputs and cycle counts |
| [`docs/mycpu.md`](docs/mycpu.md) | The manual of the original MyCPU |

## Build and Test

Install the tools listed in [docs/toolchain.md](docs/toolchain.md). The build also needs a finished
[chisel-bootcamp](https://github.com/sysprog21/chisel-bootcamp) Module 5, which is not part of this
repository; [docs/mycpu.md](docs/mycpu.md#the-bootcamp-gate) explains how to point to it.

```shell
make fetch            # download the pinned external repositories
make check-deps       # check the tools
make rv32emu          # build the reference emulator
make check-bootcamp   # check the bootcamp answers
make -C 5-soc test    # test the processor
```

The commands for the CFU will be added with each stage.

## Reference

[1] S. Prakash, T. Callahan, J. Bushagour, C. Banbury, A. V. Green, P. Warden, T. Ansell, and
V. J. Reddi, "CFU Playground: Full-Stack Open-Source Framework for Tiny Machine Learning (tinyML)
Acceleration on FPGAs," in *IEEE International Symposium on Performance Analysis of Systems and
Software (ISPASS)*, 2023, pp. 157-167.
[doi:10.1109/ISPASS57527.2023.00024](https://doi.org/10.1109/ISPASS57527.2023.00024),
[arXiv:2201.01863](https://arxiv.org/abs/2201.01863)

## License

MIT, see [LICENSE](LICENSE). [NOTICE.md](NOTICE.md) lists the third-party files. CFU Playground is
licensed under Apache-2.0 and is downloaded separately.
