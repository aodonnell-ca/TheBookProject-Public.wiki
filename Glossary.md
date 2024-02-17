# Glossary

## Contents

- [Why A Glossary](#why-a-glossary)
  - [A ChatGPT to help build this glossary.](#a-chatgpt-to-help-build-this-glossary)
- [A-R](#a-r)
- [S-Z](#s-z)
- [Non-alphabetic](#non-alphabetic)

## Why A Glossary

Every organization uses keywords, phrases, acronyms and abbreviations.
Some are only used within the organization.
Some are globally known terms.

In the case of common terms, there may need to be disambiguation. 
`PCB` is such an overloaded acronym, meaning different things to software, hardware, and chemical engineers.

- Process Control Block

- Printed Circuit Board

- Polychlorinated Biphenyl

When working in a cross-functional team or organization, an internal glossary is a valuable resource.
You are in control of the definitions.
In-house terms are not discoverable on the web.
As mentioned, some terms are overloaded in the wider world, and so a web search may lead to the wrong definition for the internal use case.

Good documentation will define terms used when first used.
For a domain expert, these definitions are unnecessary; for a novice, they are essential.

In the case of this glossary it is a companion to my [blog](https://glorifiedplumbing.blog).
As such, it is aimed at software engineers and hobbyists who are entering the world of embedded programming.

### A ChatGPT to help build this glossary.

I can write glossary definitions for most terms I use.
It takes about 10 minutes to phrase it well and find a link I like.

For a term I don't know as well, I would spend 20-30 minutes researching to get the definition.
It may take longer, especially if there are competing definitions.

Having a ChatGPT to assist with research, writing, and formatting consistently makes it a minute or so of effort.
The hardest part is to insert it in the glossary page alphabetically.

[Alex's Glossary Generator](https://chat.openai.com/g/g-KZrdSuNcc-glossary-generator)

You may ask, "If you have an AI to create a glossary, why keep a glossary?"
The answer is simple.
This is still 2024, Chatbots are efficient and relatively accurate.
ChatGPT's training data is two years old, the term may be newer.
Chatbots sometimes create fiction, not fact.
These errors are known as `hallucinations`.
In most cases, I can spot these and correct them.
I have already rejected definitions that were in the wrong subject domain, or had bad URLs and citations.
And now I have added `hallucination` to this glossary.

# A-R

## Arduino

*Domain:* Embedded Systems and Electronics.

*Origin:* Italian, named after a bar in Ivrea, Italy, where the founders of the Arduino project used to meet.

Arduino refers to an open-source electronics platform based on easy-to-use hardware and software. Arduino boards are able to read inputs - light on a sensor, a finger on a button, or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something online. Users can tell their board what to do by sending a set of instructions to the microcontroller on the board through the Arduino programming language (based on Wiring) and the Arduino Development Environment (based on Processing). Arduino was designed to be accessible to beginners and flexible enough for advanced users, ideal for rapid prototyping and educational projects.

*Links:*
[Arduino Official Website](https://arduino.cc/)

## Directory

**Domain:** Computer Science.

See [`Folder`](#folder).

## Folder

**Domain:** Computer Science.

A `folder`, also known as a directory in file systems, is a virtual container within a computer's storage system used to organize files and other folders. It enables users and programs to manage and structure data efficiently, allowing for hierarchical storage paths that reflect organizational logic or project structure. Folders can contain files, other folders, or a combination of both, and they are accessible through file system paths which denote their location on the storage medium.

## Hallucination

**Domain:** Artificial Intelligence

A phenomenon in AI, particularly in natural language processing and generation, where a model generates false or misleading information that does not align with the input data or expected output. 
It often occurs in complex language models like GPT (Generative Pre-trained Transformer) during tasks such as text generation, summarization, or translation. 
AI hallucinations raise challenges for reliability and accuracy, necessitating strategies for mitigation in critical applications.

## IDE

**Domain:** Software Engineering

**Origin:** Acronym for Integrated Development Environment

An Integrated Development Environment (IDE) is a software application that provides comprehensive facilities to computer programmers for software development. An IDE typically includes a source code editor, build automation tools, and a debugger. Some IDEs also contain a compiler, interpreter, or both, and advanced features like code suggestions, version control integration, and various extensions to simplify the development process. IDEs are designed to maximize programmer productivity by providing tight-knit components with a user-friendly interface. Popular examples include Visual Studio Code, IntelliJ IDEA, and Eclipse.

## Library

**Domain:** Software Engineering.

A `library` in software development is a collection of precompiled routines, functions, or classes that a program can use to perform specific tasks, thereby avoiding the need to rewrite commonly used code. Libraries are designed to provide a means to share, optimize, and standardize code across different projects or applications. They can be linked to software in either a static or dynamic way: static libraries are included at compile time, while dynamic libraries (or shared libraries) are loaded at run time. This modularity facilitates code reuse, simplifies development, and enhances maintainability.

## Microwire

**Domain:** Electronics

**Proprietary:** National Semiconductor

A serial communication interface developed by National Semiconductor. 
Microwire is used primarily for connecting integrated circuits in low-bandwidth or control-oriented environments. 
It is a three-wire interface consisting of `Serial Data Input (SDI)`, `Serial Data Output (SDO)`, and `Serial Clock (CLK)` lines, facilitating simple, synchronous serial data exchange between microcontrollers and peripheral devices such as shift registers, display drivers, and ADCs.

## Mono-repo

**Domain:** Software Engineering

A `mono-repo` refers to a version control strategy where the codebases for multiple projects are stored in a single repository. This approach facilitates easier dependency management, streamlined code sharing and reuse, and simplified project governance. Despite potential challenges with scaling and build performance, many organizations leverage mono-repos to enhance collaboration and maintain consistency across diverse projects.

## PlatformIO

**Domain:** Software Development

PlatformIO is an open-source ecosystem for IoT development that integrates with multiple IDEs (Integrated Development Environments) such as `Visual Studio Code`, `Atom`, `CLion`, and more. It supports over a thousand embedded boards, frameworks, and libraries. PlatformIO offers a cross-platform build system, library management, continuous integration, and other tools to facilitate professional embedded software development. Its versatility and comprehensive toolset make it a popular choice among developers working on IoT, embedded systems, and cross-platform applications.

*Links:*
[PlatformIO Official Website](https://platformio.org/)

## Repo

**Domain:** Software Engineering.

A `repo` or repository in the context of version control, is a central file storage location where developers can store, track, and share code changes. It serves as the backbone for version control systems like `Git`, facilitating collaboration among developers by allowing them to branch off, commit changes, and merge code. Repositories can be hosted on platforms such as `GitHub`, `GitLab`, and `Bitbucket`, providing tools for issue tracking, pull requests, and code review to enhance project management and quality.

# S-Z
## Sketch

*Domain:* Embedded Systems, specifically related to Arduino development.

A `Sketch` in Arduino terminology refers to the code written and uploaded to an Arduino board. It is the program that runs on the Arduino microcontroller. Written in a language based on C/C++, a sketch follows a basic structure with two main functions: `setup()`, which

## Sketchbook

*Domain:* Embedded Systems, specifically related to Arduino development.

*Origin:* Arduino, open-source electronics platform.

A `Sketchbook` in the context of Arduino is a special folder on a user's computer where Arduino IDE stores all of the user's sketches and libraries.
Sketches are programs written using the Arduino IDE, designed to be uploaded to an Arduino

## Sub-1GHz

**Domain:** Wireless Communications.

`Sub-1GHz` refers to radio frequencies below 1 gigahertz (GHz) in the electromagnetic spectrum, commonly utilized in wireless communication technologies. This frequency range is prized for its ability to provide longer range and better penetration through obstacles like walls and foliage compared to higher frequency bands. It is widely used in applications such as home automation, smart metering, and long-range sensor networks, where power efficiency and wide coverage are crucial. Technologies operating in the Sub-1GHz band include but are not limited to LoRa, Zigbee, and certain forms of Wi-Fi and Bluetooth that are designed for low power and long range.

# Non-Alphabetic

No entries yet

