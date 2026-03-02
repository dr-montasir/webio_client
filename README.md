# 🦅 webio_client

`webio_client` is an optional, high-performance HTTP client crate designed for the **WebIO** framework. Built with a zero-dependency philosophy, it integrates seamlessly into WebIO's core, providing maximum speed and flexibility without imposing any external dependencies or runtime overhead by default.

---

## Overview

WebIO's primary goal is to deliver a **clean developer experience** while maintaining **zero dependencies** in its core. To achieve this, WebIO allows users to opt-in to additional functionalities through optional crates like `webio_client`. 

`webio_client` leverages the power of `ureq` for HTTP requests, optimized for speed and flexibility, enabling developers to perform network operations efficiently when needed, without affecting the core WebIO ecosystem.

---

## Features

- **Zero dependency core**: WebIO core remains dependency-free for maximum speed and simplicity.
- **Opt-in HTTP client**: Users can add `webio_client` as an optional crate to enhance their web applications with fast, reliable HTTP capabilities.
- **Re-exports `ureq` as `http`**: Simple API for performing HTTP requests.
- **Supports JSON**: Easy JSON serialization/deserialization with `serde_json`.

---

## 🛠 Installation

Run the following Cargo command in your project directory:

```shell
cargo add webio webio_client
```

Or in your `Cargo.toml`, include `webio_client`:

```toml
[dependencies]
webio_client = "MAJOR.MINOR.PATCH" # Replace with the latest version
```