# Nethr: Anonymous Metadata-Resistant P2P Protocol

An infrastructure adversary does not need to break your encryption. 
It only needs to recognize your packets and drop them. 

Nethr is a censorship-resistant communication protocol designed to 
look like nothing. Every byte of every packet, including the header, 
is computationally indistinguishable from uniform random noise.

Designed to provide metadata resistance while remaining 
completely usable and performant.

## Core Architecture

### Indistinguishable Wire Format
Nethr eliminates these signatures using keyed BLAKE3-masked headers. 
The result is a protocol that passes chi-square uniformity and 
Shannon entropy tests across the entire packet.

### Symmetric Trial Decryption
Nethr removes the "to" field from networking using bounded epidemic propagation. 
A node receiving a packet has no idea who it is for. 
It attempts decryption against its active session keys; if it fails, 
it forwards the packet to k-random peers. 
From an external observer's perspective, 
the behavior of a recipient and a relay is identical.
Switched from standard asymmetric approaches to gain a significant 
amount of performance.

## Technical Stack

*   **Implementation:** C++20 daemon controlled over IPC. Dart Flutter GUI.
*   **Cryptography:** Hybrid post-quantum handshake (X25519 + sntrup761) inside a Noise XX pattern, using liboqs and libsodium.
*   **Encryption:** ChaCha20-Poly1305 AEAD.
*   **Hashing:** BLAKE3, BLAKE2.
*   **Simulation:** Custom C++ engine for testing resilience under targeted percolation attacks.

## Project Status

Nethr is a research project. 
This repository contains the reference implementation, 
the simulation suite, and the academic paper awarded the 
**1st Special Diploma** at the National Talent Competition.

The bootstrap problem and participant-set unobservability 
are the current areas of ongoing research.

The next step in the development of Nethr is introducing 
blockchain technologies as a proof of trust between nodes, 
which will mitigate current vulnerabilities in the bootstrap phase.

This C++ implementation is a research prototype and is not audited 
for production use. It may contain security vulnerabilities. 
A complete rewrite in Rust is planned, featuring formal verification 
and rigorous cryptanalytic testing.
