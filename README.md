# Ginger Science BioAgent
### Created in BioAgent x AI hackathon

We will extend the BioAgent functionality to marketplace delivery of data in Chronium/Chainlink hackathon June 2025.

---

## 🚀 New Release v1.0.0

BioAgents latest version **v1.0.0** is now available (released August 19, 2025).

Download ZIP:  
[https://github.com/bio-xyz/BioAgents/archive/refs/tags/v1.0.0.zip](https://github.com/bio-xyz/BioAgents/archive/refs/tags/v1.0.0.zip)

Or clone with git:

```bash
git clone --branch v1.0.0 https://github.com/bio-xyz/BioAgents.git
cd BioAgents
```

### 🔑 What's New
- Stable **Google Drive monitoring** for automated paper ingestion  
- Improved **knowledge graph pipeline** with faster linking  
- Added **Vivian Flame frontend agent** for hypothesis generation  
- Smooth **NFT collection generation** trigger via `/GENERATE_COLLECTION`  
- Optimized posting to **Discord** + **X (Twitter)**  

---

## 🧠 Core Functions

1. **Research Paper Monitoring**  
   Watches a Google Drive folder for new research papers. When a paper is added, it is analyzed and added to the knowledge graph.

2. **Vivian Flame – Frontend Agent**  
   Uses the data to generate novel hypotheses and trigger actions.

3. **NFT Collection Generation**  
   Calls plugin-nft-generation on `/GENERATE_COLLECTION`.

4. **Social Posting**  
   Posts results and insights to Ginger Science Discord and X.

---

## ✅ TODO
- Refine social posting instructions for production  
- Refine metadata on plugin so mint functions trigger smoothly  

---

## 🛠️ Setup Instructions

Follow these steps to run the BioAgent locally:

- Clone this repo (latest release v1.0.0):  
  ```bash
  git clone --branch v1.0.0 https://github.com/bio-xyz/BioAgents.git
  cd BioAgents
  ```
- Setup dependencies  
  [SETUP.md](https://github.com/bio-xyz/BioAgents/blob/refs/tags/v1.0.0/SETUP.md)  
- Setup the plugin  
  [plugin-bioagent](https://github.com/bio-xyz/plugin-bioagent)  
- Configure database & quickstart  
  [QUICKSTART.md](https://github.com/bio-xyz/BioAgents/blob/refs/tags/v1.0.0/QUICKSTART.md)

> **Tip:** If you get an error, run `nvm use 20` and try again.

---

## 🤖 BioAgent

An agentic framework for biological research and analysis.

### Getting Started

See [SETUP.md](https://github.com/bio-xyz/BioAgents/blob/refs/tags/v1.0.0/SETUP.md) for detailed local development setup instructions.  
See [QUICKSTART.md](https://github.com/bio-xyz/BioAgents/blob/refs/tags/v1.0.0/QUICKSTART.md) for the quickstart guide.

Proudly powered by [Eliza v2 🤖](https://github.com/elizaOS/eliza)
