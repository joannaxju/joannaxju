# Hi, I'm Joanna 👋🏻

I'm a **Computer Engineering student at UC San Diego** focused on **processor design, computer architecture, embedded systems, and digital hardware**. I enjoy working where hardware meets software, understanding and improving computing systems from the hardware level up.

## 💼 Experience

* **High Performance Computing & Embedded Systems Intern**, NASA Armstrong Flight Research Center (AFRC), Fall 2026 (Embedded Linux / BSP development)
* **Software Team Member (supporting Avionics)**, UC San Diego Rocket Propulsion Laboratory

## 🧠 Featured Project

### [Custom 8-Bit RISC Processor](https://github.com/joannaxju/custom-8bit-risc-processor)

A complete single-cycle processor, designed from the ISA through hardware implementation and software tooling.

* Custom **9-bit fixed-length RISC ISA** with an **8-bit datapath**, ALU, register file, flags, and control logic
* **SystemVerilog RTL** implementation
* Custom **two-pass C++ assembler** with automatic label and PC-relative offset resolution
* Three assembly programs running on the processor: closest and farthest Hamming pairs, closest and farthest arithmetic pairs, and signed 16 × 16-bit multiplication with a 32-bit result, all on an 8-bit datapath
* Verified by running all three programs against ten separate input test files through the full processor in **Questa/ModelSim** simulation
* **Intel Quartus** FPGA synthesis and RTL analysis on a Cyclone IV
* Key tradeoff: cutting the branch set from six instruction types to two shrank the type field from 3 bits to 1, which widened the PC-relative offset from 3 bits to 5 (reach 7 to 31) and cut the jumps needed in the first two programs by an estimated 2–4x

**Architecture → ISA → RTL → Assembly → Assembler → Verification → FPGA**

## 🔭 What I'm Building Toward

I'm interested in how processor architecture and hardware/software co-design affect performance across different workloads. After designing a custom 8-bit RISC processor, I'm working toward more advanced architectures while building experience in **real-time embedded systems and high-performance computing**.

During the 2026–27 school year, I'm strengthening my foundation in **algorithms and parallel computing**, followed in 2027–28 by **computer graphics, machine learning, and computer networks**, to understand how different workloads shape architectural decisions.

Long term, I want to explore **general-purpose, parallel, and specialized architectures** for embedded and real-time systems, graphics, AI, and high-performance computing.

## 🔗 Links

📄 [Resume](joanna_ju_resume_pub.pdf) · 💼 [LinkedIn](https://www.linkedin.com/in/joannaxiaolinju/)
