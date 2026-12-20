![Emma Desktop System](./assets/emma-logo-line.svg)

А complete, lightweight, and high-performance desktop environment for Linux and BSD, written entirely in Apple Swift: the discipline of 1993 CDE, the modern look of Java Desktop System, and the native speed of contemporary engineering.

[![Swift](https://img.shields.io/badge/Swift-6.x-F05138.svg?logo=swift&logoColor=white)](https://swift.org/)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20FreeBSD-blue.svg)](#supported-platforms)
[![Display](https://img.shields.io/badge/Display-X11-orange.svg)](#architecture)
[![Display](https://img.shields.io/badge/Display-Wayland-orange.svg)](#architecture)
[![License](https://img.shields.io/badge/License-LGPL--2.1-lightgrey.svg)](LICENSE)


Emma Desktop System is a modern, high-performance, and lightweight desktop environment for Linux and BSD, written entirely in Apple Swift. The name Emma carries the meaning of completeness—"whole," "universal," "great," "entire," and "complete"—reflecting the ambition to unite the historical discipline of Unix workstations with modern systems architecture.

## Concept and Heritage

Emma builds upon two distinct architectural and visual layers from Unix history:

* **Behavior and Philosophy (CDE, 1993)**: Inspired by the Common Desktop Environment (CDE), developed by IBM, Sun Microsystems, Hewlett-Packard, and Unix System Laboratories as a predictable, stable, and productivity-oriented environment. The focus remains on clear hierarchy, quick access to tools, consistent workspaces, and the absence of unnecessary bloat.

* **Visuals and Ergonomics (Java Desktop System)**: In terms of design and overall feel, it nods to the Java Desktop System—the late-2000s / circa-2010 vision of a more modern, polished, and approachable Unix desktop, but without heavy runtime layers or compromises in responsiveness.

## Why Apple Swift?

Choosing Apple Swift as the primary language for the entire environment serves concrete engineering goals:

* High-level clarity: Enables a clean modular architecture, memory safety, and expressive code for panels, window managers, dialogs, and system services.

* Speed and predictable performance: Compiled native code delivers low latency and modest resource usage, suited for both modern workstations and more restrained Linux/BSD machines.

* Direct C interoperability: Native support for C calls allows seamless integration with X11/Wayland, system *libc* interfaces, graphics libraries, and existing Unix/BSD components without heavy wrappers.

<!--
![We ♥ Linux & BSD](./assets/welove.webp)
-->

![Desktop 1](../desktop-1.png)

![Destktop 2](../desktop-2.png)