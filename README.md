# SimpISA Engine

A custom instruction set simulator and assembler for experimenting with low-level architecture and execution models.

## Introduction

SimpISA Engine is an educational assembler and CPU simulator based on a custom-designed instruction set architecture (ISA). It translates assembly programs into machine-level form and simulates their execution step-by-step.

It helps in understanding core concepts of computer architecture such as instruction decoding, memory handling, and execution flow.

---

## Features

- Custom ISA design  
- Two-pass assembler  
- Symbol & opcode table handling  
- Machine code generation  
- Step-by-step execution simulation  

---

## Workflow

Assembly → Parsing → Pass 1 → Pass 2 → Execution → Output

---

## Project Structure


simpisa-engine/
├── isa_parser.c
├── assembler_pass1.c
├── assembler_pass2.c
├── simulator_loader.c
├── isa_tables.c
├── simpisa_main.c
├── demo_program.asm
├── Makefile
└── README.md


---

## Build & Run


make
./simpisa demo_program.asm


## Example

### Input

LOAD 5
ADD 10
STORE 100

### Output

PC: 0 | ACC: 5
PC: 1 | ACC: 15
PC: 2 | ACC: 15
Total Instructions Executed: 3

## Instruction Set (Sample)
LOAD X
ADD X
SUB X
STORE X
JMP X
HLT

## Author

Sneha Kumari
B.Tech CSE, IIIT Una