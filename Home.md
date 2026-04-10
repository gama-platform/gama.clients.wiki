# Overview and Usage Guide

## A/ Introduction

The `gama.clients` repository provides client libraries for interacting with a running **GAMA Headless Server**.
These libraries act as wrappers around the GAMA server communication protocol, allowing external applications to connect to GAMA, manage experiments, and control simulation execution programmatically.

The repository currently contains two main client implementations:

### 1. Python Client

Located in the `python/` folder. Used for Python-based applications.

The 'tests' folder inside is intended for library development, and **usage examples / reference implementations**. These can be useful for understanding expected client behavior and API usage.

---

### 2. TypeScript Client

Located in the `typescript/` folder. Used for web-related integrations, and JavaScript projects.

The 'tests' folder inside is intended for library development, and **usage examples / reference implementations**. These can be useful for understanding expected client behavior and API usage.

---

## B/ Running the TypeScript Library Locally (Recommended First Step)

Before integrating the library into another project, it is recommended to run and validate the TypeScript client directly inside the repository to understand its API usage patterns and verify that your local GAMA server setup is working correctly.

### Step 1 — Install Dependencies

Navigate to the `typescript/` directory and install the required packages:

```bash
npm install
```

---

### Step 2 — Start GAMA Headless Server

Open GAMA to have a local headless server running and accessible on the configured port.

---

### Step 3 — Run the Core Test Suite

Execute this provided test file to verify basic connectivity and experiment lifecycle operations:

```bash
npx jest tests/gama_clients.test.ts
```

This test suite validates key features such as:

* Connecting to GAMA server
* Loading experiments
* Playing / pausing / stopping simulations
* Stepping simulations
* Reloading experiments

---

## C/ Installing the TypeScript Client in a JavaScript Project

### 1. Important Note on Browser Usage

The TypeScript GAMA client is distributed as an npm package:

```bash
@gama-platform/gama-client
```

To use this library in a browser-based JavaScript project, your project must use a **bundler/build tool** (such as Vite, Webpack, etc.) to properly resolve npm modules.

If your project is currently a plain JavaScript/HTML project without a bundler, follow the steps below as an example to setup Vite.

---

### Step 1 — Create a New Vite Project

```bash
npm create vite@latest
```

Recommended options:

* **Framework:** Vanilla
* **Variant:** JavaScript

(You may choose another framework/variant depending on project needs.)

---

### Step 2 — Migrate Existing Project Files

Copy your source code from the original non-bundled project into the new Vite project structure.

---

### Step 3 — Install Project Dependencies

Navigate into the Vite project folder and run:

```bash
npm install
```

---

### Step 4 — Install the GAMA Client Library

```bash
npm install @gama-platform/gama-client@2.0.1
```

---

### Step 5 — Start the Development Server

```bash
npm run dev
```

Vite will provide a local development URL (typically `http://localhost:5173/`) where the application can be accessed.

After this, you should have the GAMA client library up and running. Take those test files in the TypeScript Library as references on how to use it properly in your project.

---

## D/ Notes

For production web deployments, a backend layer is generally recommended between frontend clients and the GAMA Headless Server.

---

