
# Overview and Usage Guide

## A/ Introduction

The `gama.clients` repository provides client libraries for interacting with a running **GAMA Headless Server**.
These libraries act as wrappers around the GAMA server communication protocol, allowing external applications to connect to GAMA, manage experiments, and control simulation execution programmatically.

The repository currently contains two main client implementations: Python Client, located in the `python/` folder, is used for Python-based applications, and TypeScript Client, located in the `typescript/` folder, is used for web-related integrations, and JavaScript projects.


---

## B/ Installing the TypeScript Client in a JavaScript Project

### 1. Important Note on Browser Usage

The TypeScript GAMA client is distributed as an npm package:

```bash
@gama-platform/gama-client
```

To use this library in a browser-based JavaScript project, your project must use a **bundler/build tool** (such as Vite, Webpack, etc.) to properly resolve npm modules.

If your project is currently a plain JavaScript/HTML project without a bundler, you will need to set one up and integrate your existing codebase into it, ensuring all dependencies are installed before proceeding. Then, install the library by: 

---

### Step 1 — Install the GAMA Client Library

```bash
npm install @gama-platform/gama-client@<latest_version>
```

---

### Step 2 — Start the Development Server

```bash
npm run dev
```

Your bundler will provide a local development URL (typically `http://localhost:5173/`) where the application can be accessed. After this, you should have the GAMA client library up and running. 

---


## C/ Library Usage Syntax

### 1. General Usage Pattern

When using the GAMA client in a web application, it is recommended to wrap it inside a **Singleton service class** (e.g., `GamaService`). This ensures that only **one connection** to the GAMA Headless Server is maintained and **one experiment instance** is managed at a time to avoid potential conflicts between multiple simulations or connections.

Additionally, most interactions with the GAMA server are **asynchronous**, since they involve network communication.  Therefore, these methods return Promises and should typically be used with `async/await` to ensure correct execution order.

---

### 2. Import the Library

```javascript
import GamaClient from "@gama-platform/gama-client";
```

---

### 3. Connect to the GAMA Server

First, initialize the client with the server configuration:

```javascript
const client = new GamaClient(<port>, "<host>");
```

Then establish the connection:

```javascript
await client.connectGama();
```

You can check the connection status using:

```javascript
client.isConnected();
```

---

### 4. Load a Model and Experiment

After connecting, load a model and its experiment:

```javascript
await client.loadExperiment(<modelPath>, <experimentName>);
```

If successful, you can retrieve:

-   Experiment state:
    
    ```javascript
    client.getExperimentState(); // typically "PAUSED"
    ```
    
-   Experiment ID:
    
    ```javascript
    client.getExperimentId();
    ```
    
-   Model path:
    
    ```javascript
    client.getModelPath();
    ```
    
-   Experiment name:
    
    ```javascript
    client.getExperimentName();
    ```

---

### 5. Retrieve Model Description

You can get metadata about the model (including species):

```javascript
const description  =  await client.describe(<modelPath>);
```

---

### 6. Send Commands to the GAMA Interactive Console

You can execute GAML expressions directly using:

```javascript
await client.expression(<gama_command>);
```

#### Example 1 — Export species to GeoJSON

```javascript
await client.expression(  
  `to_geojson(${speciesName}, "EPSG:4326", ["location", "color"])`  
);
```

#### Example 2 — Get simulation location

```javascript
await client.expression(  
  'CRS_transform(world.location, "EPSG:4326")'  
);
```

---
