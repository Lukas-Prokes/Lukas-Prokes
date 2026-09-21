# hey, I'm Lukáš Prokeš 

I’m a dev focused on low-overhead systems, memory layouts, and making code run as fast as possible on the hardware level. I like squeezing performance out of massive datasets and writing clean, cache-friendly software that doesn't waste RAM or CPU cycles.

---

### How I Think About Code
*   **Mechanical Sympathy:** I write code with a deep respect for CPU caches. Data-oriented structures always beat object-oriented bloat when you need predictable performance.
*   **Zero Allocations:** During hot paths, the heap should be dead. Pre-allocating arrays and recycling buffers in-place keeps execution tight and removes allocator lag.
*   **Concepts to Code, Fast:** I focus on breaking down dense specs—whether it's control theory or sparse matrix routing—and turning them into verified, working systems layouts quickly.
*   **Defensive Testing:** Optimization is useless if it breaks under pressure. I back my modules with strict automated firewalls and multi-seed holdout tests to mathematically prove they can handle chaotic data.

---

### What I Mess Around With
*   **Systems Architecture:** Asynchronous control kernels, pointer-free matrix compression (CSR), and lock-free pipelines.
*   **Control Theory & Compilers:** Discrete-time loops (PID with anti-windup), signal smoothing, and protocol translation down to asynchronous processes.
*   **Tech Stack:** Anything low-overhead and fast. 

---

*“The cleanest allocation pattern is the one that never hits the allocator.”*
