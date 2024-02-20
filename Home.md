# Virtual processor Team 2 Wiki

# Overview: 2023-2024 Virtual Processor Project

## Project Introduction

Welcome to the 2023-2024 Virtual Processor Project. This initiative aims to develop a virtual processor capable of interpreting and running assembly code. The project is a blend of software engineering and computer architecture, bridging the gap between high-level programming and low-level machine operations.

## Goal of the Project

The primary goal is to create a virtual processor and an accompanying interpreter. This system will enable the execution of a custom assembly language, designed specifically for this processor. The project focuses on understanding and implementing core concepts of computer architecture and assembly language processing in a virtual environment.

## Development Specifications

- **Programming Language**: The project is to be developed in plain, portable C, using only the C standard libraries.
- **Recommended Tools**:
  - **Compiler**: gcc (GNU Compiler Collection)
  - **Integrated Development Environment (IDE)**: Visual Studio Code

## Assembly Language Requirements

- **Minimal Assembly Language**: Invent a minimal assembly language for the processor.
- **Instruction Set**:
  - Storing an immediate value in a register.
  - Copying values between registers.
  - Memory read and write operations using registers.
  - Register content comparison.
  - Unconditional and conditional jumps to labels.
  - Subroutine call and return operations.
  - Basic arithmetic operations: addition, subtraction, multiplication, division.
  - Basic logical operations: OR, AND, XOR, NOT.

## Interpreter Development

- **C Program**: Develop a C program to read and execute programs written in the custom assembly language.
- **Error Checking**: Ensure the program checks for both semantic validity and syntactical errors in the assembly code.
- **Virtual System Call**: Implement a virtual system call for displaying text in a virtual terminal accessible from the assembly code.
- **Debugging Features**: Include functionalities to display register contents and integrate a built-in debugger.

## Documentation

- **Functional Specification**: Detailed description of the assembly language.
- **Technical Specification**: Description of how the C program operates and interprets the assembly code.

## Testing

- Write small assembly programs, akin to unit tests, to validate the functionality and reliability of the virtual processor and its interpreter.

This Wiki serves as a comprehensive guide to understanding, developing, and contributing to the Virtual Processor Project. Explore the following pages for detailed information on the assembly language, interpreter functionalities, development guidelines, and more.
