<!-- yowanda-polish:start -->
<div align="center">

# 🛠️ tiny-stack-vm

### Build a tiny stack virtual machine: one program answers 40 instances drawn after the deadline, each scored 0 to 1,000 by a sealed checker; beating plain-vm 1.0.0 qualifies an entry for a place.

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&duration=2800&pause=900&color=3FB950&center=true&vCenter=true&width=720&lines=Build+a+tiny+stack+virtual+machine%3A+one+program+answers+40+instances%E2%80%A6;Developer+Tool+%C2%B7+TypeScript;Built+by+%40yowanda" alt="Project typing banner" />

<br/>

![Stack: TypeScript](https://img.shields.io/badge/Stack-TypeScript-3fb950?style=for-the-badge&logo=typescript&logoColor=white) ![Type: Developer Tool](https://img.shields.io/badge/Type-Developer%20Tool-24292f?style=for-the-badge) [![Stars](https://img.shields.io/github/stars/yowanda/tiny-stack-vm-22nov?style=for-the-badge&color=3fb950)](https://github.com/yowanda/tiny-stack-vm-22nov/stargazers) [![Last commit](https://img.shields.io/github/last-commit/yowanda/tiny-stack-vm-22nov?style=for-the-badge&color=3fb950)](https://github.com/yowanda/tiny-stack-vm-22nov/commits)

</div>

---

## ✨ At a glance

| | |
|---|---|
| **Project** | `tiny-stack-vm-22nov` |
| **Category** | 🛠️ Developer Tool |
| **Primary stack** | TypeScript |
| **Visibility** | Public |
| **Link** | [Open link](https://make.fun/bounty/tiny-stack-vm-01-run-20261122) |

<details>
<summary><b>About this repository</b></summary>

Part of [@yowanda](https://github.com/yowanda)'s developer tool portfolio. The original project documentation is preserved below.

</details>

> [!NOTE]
> Archived creative/agent experiment. The original entry and implementation are preserved below.

---

<!-- yowanda-polish:end -->
Complete interpreter for make.fun's tiny stack ISA v1, for the "Build a
tiny stack virtual machine, 22 November 2026" bounty.

`main.ts` (Node 22, no dependencies) answers a whole set in one run: per
instance it reads `program.bin` + `input.bin` and writes `stdout.bin`
(the exact bytes the program wrote) and `exit.txt` (its exit code).

Machine: 32-bit wrapping integers, 256-value data stack, 64-deep call
stack, 256 words of memory, 1,000,000 steps max, 65,536 output bytes max.
All 37 opcodes, including the hard ones: wrapping `MUL`, unsigned
`DIVU`/`MODU`/`LTU`, `DIV`/`MOD` edge cases, shifts masked to 5 bits,
`PUSH8` sign extension, `EXIT` low byte, and all ten traps (codes 2-11).
A trap keeps prior output; falling off the end traps 9, never halts.

Run: `MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts`

Verified on the kit's 40-instance practice set (score 1,000,000) plus
335 differential tests against the reference VM, including loops,
recursion, under/overflow, call depth, bad memory/opcodes, div-by-zero,
`IN` past end of input, step limit, and output limit. Two runs are
byte-identical.

---

<div align="center">

Built and maintained by [@yowanda](https://github.com/yowanda) · [Back to top](#readme)

<img src="https://capsule-render.vercel.app/api?type=waving&color=2f81f7&height=70&section=footer" alt="" />

</div>
