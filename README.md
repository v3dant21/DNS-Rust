# 🛠️ DNS‑Rust

**Rust DNS Client & Server • Built for Learning & Network Protocol Fun**

DNS‑Rust is a lightweight, experimental implementation of a **Domain Name System (DNS) client and server** written in **Rust**. The project is designed for developers who want to understand how DNS works under the hood while learning how to build low‑level network protocols using Rust’s safety and performance guarantees.

---

## 🚀 Features

✨ **What this project does**

* 📡 Implements a simple **DNS client** that can send DNS queries and parse responses
* 🖥️ Implements a basic **DNS server** that listens for DNS requests and replies
* 🧠 Written entirely in **Rust** with a focus on clarity and learning
* 🧪 Ideal for experimenting with **network programming, UDP sockets, and DNS packets**

> 🔍 DNS (Domain Name System) is a core Internet protocol that translates human‑readable domain names like `example.com` into machine‑readable IP addresses.

---

## 🦀 Why Rust?

Rust is an excellent choice for networking and systems programming because it provides:

* 🔒 Memory safety without garbage collection
* ⚡ High performance and low‑level control
* 📦 Excellent tooling via `cargo`
* 🧩 Strong type system that prevents many runtime bugs

This makes Rust ideal for building reliable protocol implementations like DNS.

---

## 📦 Getting Started

### 🏁 Prerequisites

Make sure you have the following installed:

* Rust toolchain (install via `rustup`)
* Basic knowledge of Rust and networking concepts

---

## 🛠️ Installation

Clone the repository:

```bash
git clone https://github.com/v3dant21/DNS-Rust
cd DNS-Rust
```

Build the project:

```bash
cargo build --release
```

---

## 🧭 Usage

### 📡 Running the DNS Client

```bash
cargo run -- client <DNS_SERVER_IP> <DOMAIN_NAME>
```

Example:

```bash
cargo run -- client 8.8.8.8 example.com
```

This sends a DNS query to the specified DNS server and prints the response.

---

### 🖥️ Running the DNS Server

```bash
cargo run -- server
```

This starts a simple DNS server that listens for incoming DNS queries and responds based on the implemented logic.

> ⚠️ This server is for educational purposes only and is **not production‑ready**.

---

## 📁 Example Output

```text
Query: example.com
Answer: 93.184.216.34
```

---

## 📚 Learning Goals

This repository is a great starting point for learning:

* 🧩 DNS packet structure and parsing
* 📦 UDP socket programming in Rust
* 🔁 Request–response protocol design
* ⚙️ Extending DNS support (A, AAAA, CNAME, etc.)
* 🚀 Transitioning to async DNS with Tokio

---
## 📌 References & Inspiration

* RFC 1034 & RFC 1035 — DNS specifications
* Rust standard library networking modules
* Open‑source DNS implementations for learning

---

✨ Happy hacking!

Build safe, fast, and educational networking tools with Rust 🚀
