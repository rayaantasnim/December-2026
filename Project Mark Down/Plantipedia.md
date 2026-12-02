<div align="left">
  <a href="../README.md">← Back to Master Roadmap</a>
</div>

<br>

<br>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&height=220&color=0:04120c,100:10b981&section=header&text=PLANTIPEDIA&fontSize=54&fontColor=ecfdf5&desc=Bilingual%20Digital%20Botanical%20Archive&descSize=18&descColor=d1fae5" alt="Plantipedia Banner" width="100%">
</div>

<br><br>

<div align="center">
  <img src="https://img.shields.io/badge/ARCHIVE-1.6M%2B_TAXA-10b981?style=for-the-badge&logo=leaflet&logoColor=04120c" alt="1.6M+ Taxa">
  <img src="https://img.shields.io/badge/LOCALE-EN_%2F_বাংলা-059669?style=for-the-badge" alt="Bilingual">
  <img src="https://img.shields.io/badge/ARCHITECTURE-ZERO_BUNDLER_ES6%2B-047857?style=for-the-badge&logo=javascript&logoColor=ecfdf5" alt="Zero Bundler ES6+">
  <img src="https://img.shields.io/badge/LICENSE-MIT_OPEN_ACCESS-34d399?style=for-the-badge&logo=opensourceinitiative&logoColor=04120c" alt="MIT Open Access">
  <img src="https://img.shields.io/badge/VERSION-v3.4_TO_v5.2-065f46?style=for-the-badge" alt="Version History">
</div>

<br>

<p align="center">
  <strong>An open-access bilingual (English &amp; বাংলা) digital botanical archive and federated taxonomic workbench covering 1.6M+ taxa, 50 fifteen-chapter monographs, and resilient multi-source specimen retrieval.</strong>
</p>

<br>

<p align="center">
  🌿 <a href="https://plantipedia.rayaantasnim.workers.dev/"><strong>Live Botanical Archive</strong></a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  📦 <a href="https://github.com/rayaantasnim/Botany"><strong>Source Repository</strong></a>
</p>

<br>

---

<br>

## 01. Architectural Overview & Core Vision

**Plantipedia** bridges rigorous botanical taxonomy, bilingual scholarly publishing (**English &amp; বাংলা**), and garden field stewardship inside a **Zero-Bundler Vanilla ES6+** web architecture. Designed to scale across **1.6M+ taxa** without build-tool overhead or framework lock-in, the platform pairs curated reference monographs with live queries across six global biodiversity and knowledge sources.

All scholarly monographs in Plantipedia are published under **MIT Open Access**, enabling researchers, educators, students, and botanical stewards to read, cite, print, and adapt structured plant knowledge freely.

<br>

---

<br>

## 02. Technology Stack & Federated Engine

| Subsystem / Layer | Implementation &amp; Stack | Technical Role &amp; Resilience Guarantees |
| :--- | :--- | :--- |
| **Runtime &amp; Modules** | Zero-Bundler Vanilla ES6+ Modules | Native browser ES modules with zero webpack/Vite build step and minimal client overhead. |
| **Bilingual Publishing** | English (`EN`) &amp; বাংলা (`BN`) · MIT Open Access | Dual-script editorial system with **50 Curated 15-Chapter Bilingual Monographs** and automated **APA / MLA / BibTeX** citation generators. |
| **Federated Botanical Server** | 6-Source Aggregation Pipeline | Queries **GBIF**, **MediaWiki**, **Wikidata**, **iNaturalist**, **EOL**, and **Open Tree of Life** in a unified lookup flow. |
| **Timeout &amp; Cache Layer** | `AbortController` (`3.5s`) + `localStorage` | Enforces strict **3.5-second** per-request abort boundaries and **zero-requery `localStorage` caching** for repeat lookups. |
| **Search &amp; Discovery** | Levenshtein Fuzzy Search + 34-Family Explorer | Tolerates spelling variants across vernacular and scientific names while organizing lineage across a **34-Family Taxonomic Explorer**. |
| **Field &amp; Print Studio** | Garden QR Tag Studio &amp; Field Plaques | Generates per-monograph field plaques and batch garden labels with **SVG**, **PNG**, and **A4 batch printing** support. |

<br>

---

<br>

## 03. Federated Data Flow & Resilience Pipeline

```mermaid
flowchart TB
    subgraph UI["BILINGUAL (EN / বাংলা) CLIENT WORKBENCH"]
        SRCH["Levenshtein Fuzzy Search & 34-Family Taxonomic Explorer"]
        MONO["50 Curated 15-Chapter Monographs + APA / MLA / BibTeX"]
        TOOLS["Split Specimen Comparator · 6-Season Shororitu Calendar · QR Tag Studio"]
    end

    subgraph CACHE["ZERO-REQUERY CACHE & RESILIENCE GUARD"]
        LS[("localStorage Zero-Requery Cache")]
        AC["AbortController (3.5s Hard Timeout)"]
    end

    subgraph FED["6-SOURCE FEDERATED GLOBAL BOTANICAL SERVER (1.6M+ TAXA)"]
        direction LR
        GBIF["GBIF"]
        MW["MediaWiki"]
        WD["Wikidata"]
        INAT["iNaturalist"]
        EOL["EOL"]
        OTOL["Open Tree of Life"]
    end

    SRCH --> LS
    MONO --> LS
    TOOLS --> LS

    LS -->|"Cache Hit (Zero Requery)"| UI
    LS -->|"Cache Miss"| AC
    AC -->|"Bounded 3.5s Fan-Out"| FED
    FED -->|"Normalized Taxon & Media Records"| LS
    LS --> UI
```

<br>

---

<br>

## 04. Key Modules & Interactive Suites

### Scholarly Monographs & Citation Engine
* **50 Curated 15-Chapter Bilingual Monographs:** Deep, structured botanical profiles authored in **English and বাংলা**, organized into **15 chapters** per species under **MIT Open Access**.
* **Automated Academic Citations:** Instant one-click export in **APA**, **MLA**, and **BibTeX** formats for each monograph.

### 6-Source Federated Botanical Server & Caching
* **Six Global Sources:** Aggregates occurrence, taxonomic hierarchy, encyclopedia text, structured entities, field observations, and phylogenetic relationships from **GBIF**, **MediaWiki**, **Wikidata**, **iNaturalist**, **EOL**, and **Open Tree of Life**.
* **3.5s `AbortController` &amp; `localStorage` Caching:** Each upstream call is guarded by a **3.5-second `AbortController` timeout** so slow endpoints never stall the UI, while resolved payloads persist in **`localStorage`** for **zero-requery** instant reloads.

### Interactive Analytical & Field Suites
* **Split Specimen Comparator:** Side-by-side comparison view for contrasting two taxa across traits, taxonomy, seasonality, and notes.
* **6-Season *Shororitu* Calendar:** Maps botanical phenology and garden care windows across the six traditional *Shororitu* seasons.
* **34-Family Taxonomic Explorer &amp; Levenshtein Fuzzy Search:** Browse structured plant families or locate species through typo-tolerant Levenshtein distance matching across **1.6M+ taxa**.
* **Garden QR Tag Studio &amp; Per-Monograph Field Plaques:** Generates scannable QR tags and per-monograph field plaques ready for **SVG** export, **PNG** download, and **A4 batch printing**.

<br>

---

<br>

## 05. Version Roadmap (`v3.4` → `v5.2`)

| Release Milestone | Target Capabilities &amp; Architecture Evolution |
| :--- | :--- |
| **v3.4 (Current Foundation)** | Zero-Bundler Vanilla ES6+ archive across **1.6M+ taxa**, **50** 15-chapter bilingual (`EN` / `বাংলা`) MIT monographs, APA/MLA/BibTeX citations, 6-source federated server with **3.5s `AbortController`** and **`localStorage`** zero-requery caching, Levenshtein fuzzy search, 34-Family Taxonomic Explorer, Split Specimen Comparator, 6-Season *Shororitu* Calendar, and Garden QR Tag Studio (**SVG / PNG / A4** batch print). |
| **v4.0 (Botanical Akinator)** | Introduces interactive trait-and-clue deduction (**Botanical Akinator**) to narrow down candidate species dynamically across the taxonomic catalog. |
| **v5.0 → v5.2 (Offline-First PWA &amp; Native App Installers)** | Evolves into an **Offline-First Progressive Web App (PWA)** with **Native App installers**, expanding offline field access for monographs, cached taxa, and garden plaques. |

<br>

---

<br>

<div align="center">
  <sub><strong>PLANTIPEDIA</strong> · Bilingual EN / বাংলা Digital Botanical Archive · MIT Open Access </sub>
</div>