# HarLens

> **An advanced, offline-first HTTP Archive (HAR) analyzer built for API testing, web security auditing, and network traffic forensics.**  
> Analyzing complex HTTP archive files across multiple sessions and microservices often leads to browser memory bloat, unreadable payloads, and fragmented workflows; **HarLens** solves this by providing a unified, client-side engine that ingests, normalizes, and cross-correlates multi-archive network logs with native format previews, Arabic/Unicode deep search, JSON table unrolling, and native Excel XLSX export.

[![Live Web Tool](https://img.shields.io/badge/Live%20App-harlens.vercel.app-2563eb?style=for-the-badge&logo=vercel&logoColor=white)](https://harlens.vercel.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-00e599?style=for-the-badge)](LICENSE)

---

## 🚀 Live Access

**No download, installation, or configuration required.**  
Access the web tool directly from any browser or mobile device:

### 👉 **[https://harlens.vercel.app/](https://harlens.vercel.app/)**

Simply drag & drop your `.har` file(s) into the browser window—or click **⚡ Try Sample HAR** to explore instantly with zero setup. All processing runs 100% locally on your machine; no data is uploaded to any server.

---

## 📸 Live Demo Screenshots & Visual Walkthrough

### 1. Multi-Archive Traffic & Status Overview
Inspect multi-session archives with real-time transfer metrics, HTTP status code badges (`2xx`, `3xx`, `4xx`, `5xx`), method tags, and granular asset category pills (`JSON`, `HTML`, `JS`, `CSS`, `Images`, `PDF`, `Sheets`).
![Multi-Archive Traffic Overview](assets/screenshots/demo-traffic-overview.png)

---

### 2. Interactive JSON Table Unroller & Duplicate Merging
Automatically unroll nested JSON arrays and sequential paged API calls into clean interactive spreadsheets. Collapse redundant records sharing common keys (e.g., `order_id`, `id`, `uuid`) into aggregated rows with duplicate badges (`2x`), live column toggling, drag-resizing, and instant **Excel XLSX export**.
![JSON Table Unroller & Duplicate Merging](assets/screenshots/demo-json-table-unroller.png)

---

### 3. Native Format Previews, Detail Inspector & Sandboxed Webpage Replay
Inspect JSON responses with one-click copy, view raw source code, headers, query parameters, ready-to-paste cURL commands, and safely replay captured HTML web pages inside an isolated sandbox.
![Format Preview & Detail Inspector](assets/screenshots/demo-detail-inspector.png)

---

### 4. Deep Unicode & Arabic Normalized Search
Perform instant multi-token search across URLs, request/response headers, query parameters, and payload bodies. Fully handles Arabic diacritic stripping (Tashkeel) and Alef/Taa/Yaa unification for resilient global text matching.
![Unicode & Arabic Normalized Search](assets/screenshots/04-unicode-arabic-search.svg)

---

### 5. Hierarchical Route & Domain Tree Topology
Gain immediate structural visibility over multi-domain microservice architectures, API route hierarchies, and error distributions in an interactive tree topology canvas.
![Tree Topology Diagram](assets/screenshots/demo-tree-diagram.png)

---

### 6. All Input Values — IDOR / BOLA Scanner
Automatically extract and classify every input identifier across **URL path segments** (e.g., `/v1/orders/1002` → `1002`), **query parameters**, **JSON / form / raw request bodies** (e.g., `ordernumber: 1002`), and **request headers & cookies** (e.g., `X-Account-Id: ACCT-9001`). Select one or multiple values—or type any custom value—to instantly correlate every request where that identifier appears.
![IDOR / BOLA Scanner](assets/screenshots/demo-idor-scanner.png)

---

## Core Features Summary

- **Multi-Archive Ingestion & Merging**: Load multiple `.har`, `.json`, or raw HTTP logs concurrently. Toggle between individual archives or analyze a unified cross-archive timeline.
- **Deep Unicode & Arabic Normalized Search**: Multi-token search with diacritic stripping and full-corpus indexing across URLs, headers, queries, and bodies.
- **Native Format-First Inspector**: In-app rendering for sandboxed HTML replay, base64 images, interactive PDFs, CSV sheets, and syntax-highlighted JSON with one-click value copying.
- **JSON Table Unroller with Smart Duplicate Merging**: Flatten JSON records into interactive tables with automatic candidate key detection.
- **Zero-Dependency XLSX & CSV Export**: Export analyzed tables directly into native Microsoft Excel (`.xlsx` SpreadsheetML) or UTF-8 CSV entirely client-side.
- **Hierarchical Tree Diagram**: Visual domain-and-route diagram providing instant architectural visibility of endpoint topologies.
- **All Input Values (IDOR / BOLA Scanner)**: Scan URL paths, query strings, JSON/form/raw bodies, and headers/cookies to extract object IDs, UUIDs, and tokens; multi-select or enter custom values to correlate all matching requests.
- **Strict Client-Side Privacy**: Runs 100% locally in modern browsers. Zero telemetry, zero external network requests, zero data collection.

---

## Tech Stack & Architecture

- **Runtime & Engine**: Vanilla ECMAScript 2022+ (Zero external runtime dependencies).
- **Interface & Design**: Semantic HTML5 and modern CSS3 utilizing CSS Custom Properties, flexbox/grid layout, and adaptive Dark/Light theme switching.
- **Data Export Pipeline**: Native SpreadsheetML XML generation for compliant, high-performance Microsoft Excel files.
- **Sandboxing & Security**: Isolated iframe rendering with strict script boundary sandboxing to prevent cross-origin contamination from captured responses.
- **Deployment Platform**: Optimized for Vercel static edge hosting with HTTP security headers and aggressive asset caching.

```
HarLens/
├── assets/
│   ├── icon.svg                      # Vector application icon
│   └── screenshots/                  # Visual walkthrough illustrations
│       ├── 01-traffic-overview.svg
│       ├── 02-json-table-unroller.svg
│       ├── 03-format-preview.svg
│       ├── 04-unicode-arabic-search.svg
│       └── 05-tree-diagram.svg
├── css/
│   └── style.css                     # Production stylesheet & dark/light palettes
├── js/
│   └── app.js                        # Core parsing, table unrolling & export engine
├── .env.example                      # Environment variables template
├── .gitignore                        # Production ignore rules
├── index.html                        # Semantic HTML5 entry point
├── LICENSE                           # MIT License
├── package.json                      # Project manifest and dev server scripts
├── README.md                         # Executive documentation & visual walkthrough
├── robots.txt                        # Search engine crawler directives
├── sitemap.xml                       # Search engine sitemap
├── tool.json                         # Native application descriptor
└── vercel.json                       # Vercel deployment & security headers configuration
```

---

## Usage Guide

### 1. Ingesting HAR Archives
- Drag and drop one or more `.har` files into the universal dropzone or click to select files.
- When loading multiple files, the **Imported Archives** bar allows switching between individual files or viewing all requests combined.

### 2. Deep Search & Filtering
- Use `Ctrl + K` or `/` to focus the deep search input.
- Type search terms (including Arabic text or Unicode characters); the engine normalizes variants and searches URLs, headers, payloads, and response bodies simultaneously.
- Filter by HTTP Method (`GET`, `POST`, `PUT`, `DELETE`), HTTP Status (`2xx`, `3xx`, `4xx`, `5xx`, `ERR`), or Asset Category (`JSON`, `HTML`, `JS`, `CSS`, `Images`, `PDF`, `Sheets`).

### 3. Native Previews & Inspection
- Click on any request row to open the **Detail Inspector Modal**.
- Navigate between tabs:
  - **Format Preview**: Automatically renders webpages, images, PDFs, media, or copy-ready JSON.
  - **Source Code**: Full raw text viewer with case-insensitive search and line matching.
  - **Headers & Query**: Structured tables displaying all request/response metadata.
  - **cURL**: Generate clean, ready-to-paste cURL CLI commands.
  - **Table / Records**: Unroll JSON responses into spreadsheet tables.

### 4. JSON Table Unrolling & Excel Export
- From the detail modal or the **Path Tables** combiner modal, select endpoints to unroll.
- Toggle **Merge Duplicates** to collapse repeated items sharing a common key.
- Toggle columns on/off using the **Columns** dropdown.
- Click **Export XLSX** to generate a native `.xlsx` spreadsheet on the fly.

---

## Author

**Faysal Alibrahim**  
GitHub: [https://github.com/FAYSAL-Q8](https://github.com/FAYSAL-Q8)

---

## License

This project is open-source software licensed under the [MIT License](LICENSE).
