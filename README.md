
# Quantum Circuit Studio v1.0

**A zero-install, browser-based interactive quantum circuit composer and exact complex statevector simulator** — featuring **Dark & Light themes**, live measurement probabilities, complex phase indicators, reduced single-qubit Bloch coordinates, and one-click **Qiskit (Python)** & **OpenQASM 2.0** code export.

- **Live Demo (GitHub Pages):** `https://mkkotcherla.github.io/quantum-circuit-studio/` *(enable Pages on the `main` branch in repo Settings)*
- **Archive & DOI (Figshare):** `Item Type: Software` — *add your Figshare DOI link here once published*
- **License:** MIT License © 2026 Kotcherla Murali Krishna

---

## Screenshots

| Dark Theme (Bell State) | Light Theme (GHZ State) |
| :---: | :---: |
| <img width="1792" height="985" alt="Screenshot 2026-12-31 at 3 09 43 PM" src="https://github.com/user-attachments/assets/241b90c6-4492-4506-94d7-383c4c71b026" />
 |  <img width="1792" height="960" alt="Screenshot 2026-12-31 at 3 08 57 PM" src="https://github.com/user-attachments/assets/4f381590-b846-4bc7-9f6b-d8bb7a765fd0" />
|

---

## Features

- **Interactive Circuit Canvas (2–4 Qubits, 8 Time Steps):** Click to place or erase single-qubit gates (`H`, `X`, `Y`, `Z`, `S`, `T`), parameterized rotations (`Rx(θ)`, `Ry(θ)`, `Rz(θ)` with configurable angle in degrees), and two-qubit entangling gates (`CNOT`, `CZ`).
- **Built-in Quantum Presets:** One-click loading for:
  - Bell State (`|Φ+⟩`)
  - GHZ State (`3–4` qubits)
  - Uniform Superposition (`H` on all qubits)
  - 2-Qubit Interference (`H-Z-H`)
- **Dark & Light Themes:** One-click theme switcher saved automatically via `localStorage` for comfortable viewing and clean paper/slide screenshots.
- **Exact Complex Statevector Engine:** Real-time computation of all $2^n$ complex amplitudes, measurement probabilities ($\vert{}\alpha\vert{}^2$), color-coded phase indicators ($\arg(\alpha)$), normalization check (`‖ψ‖² = 1.0000`), and reduced single-qubit Bloch coordinates (`⟨X⟩, ⟨Y⟩, ⟨Z⟩`).
- **One-Click Code Export:** Copy generated **Qiskit (Python)** code or **OpenQASM 2.0** directly into Google Colab or IBM Quantum.
- **Zero External Dependencies:** Everything runs 100% locally inside a single self-contained `index.html` file.

---

## Quick Start

### Option 1: Run Locally
Download or clone the repository and double-click **`index.html`** in any modern web browser (Chrome, Firefox, Edge, Safari). No installation, server, or build step required.

### Option 2: Run via GitHub Pages
1. Push this repository to GitHub (`mkkotcherla/quantum-circuit-studio`).
2. Go to **Settings → Pages → Source** and select **Deploy from a branch (`main` / root)**.
3. Open `https://mkkotcherla.github.io/quantum-circuit-studio/`.

---

## Repository Structure

```text
quantum-circuit-studio-v1.0/
├── index.html          # Standalone interactive web app (Dark/Light themes + simulator)
├── README.md           # Documentation & quick-start guide
├── LICENSE             # MIT License © 2026 Kotcherla Murali Krishna
└── CITATION.cff        # Standardized software citation metadata (CFF 1.2.0)
