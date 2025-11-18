# **HammsterHalo2**

**HammsterHalo2** is a full-stack zero-knowledge application built with
**Next.js** and a custom circuit implemented in
**[Halo2](https://halo2.dev/)**.\
It computes the **Hamming distance** between two 8‑bit binary vectors
and generates a **zero‑knowledge proof** asserting that the claimed
distance is correct---without revealing the inputs themselves.

This project demonstrates how modern web technologies and
high‑performance zk‑SNARK frameworks can be combined to create
practical, privacy‑preserving applications.

------------------------------------------------------------------------

## **🌐 Production Deployment**

Live demo: **https://hammster.vercel.app/**

------------------------------------------------------------------------

## **📦 Features**

-   ✔ Next.js frontend for input, proof generation, and visualization\
-   ✔ Halo2 ZK circuit written in Rust\
-   ✔ WASM compilation for browser‑based proving\
-   ✔ Verifier logic integrated directly into the frontend\
-   ✔ Efficient Hamming distance proof for fixed 8‑element binary
    vectors

------------------------------------------------------------------------

## **🛠 Prerequisites**

Before building or running the project, ensure you have the following
installed:

### **Required Tools**

-   **Node.js & npm**\
    Install from: https://nodejs.org/en/download

-   **Rust toolchain**\
    Install from: https://www.rust-lang.org/tools/install

-   **rustup package manager**\
    Install from: https://rustup.rs/

-   **wasm-pack**\
    Required to compile Rust → WebAssembly\
    Guide:
    https://developer.mozilla.org/en-US/docs/WebAssembly/Rust_to_wasm#rust_environment_setup

### **For Apple Silicon Users**

    rustup toolchain install stable-aarch64-apple-darwin

This ensures compatibility with Halo2 builds on Apple M-series
processors.

------------------------------------------------------------------------

## **🚀 Getting Started**

Clone the repository and install dependencies:

``` bash
npm install
```

Build the WASM package:

``` bash
wasm-pack build
```

Start the development server:

``` bash
npm run dev
```

------------------------------------------------------------------------

## **📚 Project Overview**

### **Zero‑Knowledge Circuit**

The Halo2 circuit: - Accepts two 8‑length binary vectors\
- Enforces bit constraints (0/1)\
- Computes the Hamming distance\
- Emits a proof asserting correctness

### **Frontend**

The Next.js UI: - Collects inputs\
- Calls WASM-prover functions\
- Displays proof artifacts and verification results

------------------------------------------------------------------------

## **🤝 Contributing**

Contributions, issues, and feature requests are welcome.\
Feel free to submit a PR!

------------------------------------------------------------------------

## **📄 License**

Refer to the repository for licensing details.
