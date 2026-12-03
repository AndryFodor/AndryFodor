## Hi, I'm Andrii Fodor

I'm a **Frontend Engineer** with ~4 years of commercial experience building web and mobile applications across product, outsourcing, and outstaffing teams.

My day-to-day focus is **TypeScript, React, Next.js, and React Native** — designing predictable state architectures, responsive interfaces, and data-heavy client apps that stay fast and maintainable as they scale. I care about solid engineering fundamentals: strict typing, thoughtful UX, automated testing, and owning features from architecture to production delivery.

### Tech Stack

- **Frontend & Mobile:** TypeScript, JavaScript, React, Next.js (App Router), React Native (Expo), Vue 3
- **State & Data:** TanStack Query, Zustand, Redux Toolkit, GraphQL (Apollo Client), React Hook Form, Zod
- **Styling & UI:** Tailwind CSS, shadcn/ui, MUI, Fluent UI
- **Testing & Delivery:** Vitest, Jest, GitHub Actions, Cloudflare Workers, AWS, Azure

---

### Selected Personal Work: Space Sim

One of my recent personal projects — and the one I'm most proud of — is **[Space Sim](https://space-sim.andriif.workers.dev)**, a real-time 2D N-body gravitational simulator built for my Master's thesis. While my commercial work centers on web and mobile product engineering, this project was a chance to push browser performance to its limits with **Rust, WebAssembly, and WebGL**.

[![Space Sim — N-body gravity simulation](https://space-sim.andriif.workers.dev/og-image.jpg)](https://space-sim.andriif.workers.dev)

**[Launch Live App →](https://space-sim.andriif.workers.dev)**

**Technical highlights:**
- **Barnes-Hut algorithm (`O(N log N)`):** Replaces naive `O(N²)` pairwise gravity calculations with a spatial quadtree approximation, enabling real-time simulation of **50,000 interacting particles at ~60 FPS** directly in the browser.
- **Rust & multithreaded WebAssembly:** The physics core is written in Rust and compiled to multithreaded WASM running across 4 Web Workers with zero-copy particle buffers over `SharedArrayBuffer` (`COOP`/`COEP` cross-origin isolation), plus an automatic single-threaded WASM fallback (`?threads=1`).
- **WebGL rendering & controls:** Custom GPU-accelerated renderer with smooth pan and zoom across mouse, trackpad, and two-finger touch gestures.
- **Live "Crash Test" (WASM vs. Pure JS):** Built-in toggle that hot-swaps the physics engine between Rust/WASM and Pure JavaScript mid-simulation without resetting state, making the speedup immediately visible.
- **Interactive Sandbox & Binary Snapshots:** Place massive bodies with custom velocity vectors, paint or erase particle clusters, save states locally, and export/import portable binary `.nbsnap` files.
- **Production-grade engineering:** Self-hosted **~200 KB gzipped** (~171 KB Brotli) initial load, bilingual UI (EN / UK), **1,500+ automated tests** across Rust and TypeScript, and a GitHub Actions CI/CD pipeline deploying to **Cloudflare Workers Static Assets** with live post-deploy header smoke tests.

> **Note on source code:** The repository is currently private while I finalize and defend my Master's thesis, so feel free to try the [live deployment](https://space-sim.andriif.workers.dev). I'm always happy to share the codebase and walk through the architecture during technical interviews.

---

### Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/andrii-fodor-6b73452a4/)
[![Email](https://img.shields.io/badge/andrijfodor%40gmail.com-1F2937?style=for-the-badge&logo=gmail&logoColor=white)](mailto:andrijfodor@gmail.com)
