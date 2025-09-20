# Ginger Science BioAgent

### 🧬 Created in BioAgent x AI Hackathon

We are extending **BioAgent** functionality to support marketplace data delivery for the **Chronium/Chainlink Hackathon – June 2025**.

---

## 🧠 Core Features

1. **Research Paper Monitoring**  
   Watches a Google Drive folder for research papers. When a paper is uploaded, it automatically analyzes it and adds it to the knowledge graph.

2. **Vivian Flame – Hypothesis Generation**  
   The frontend agent *Vivian Flame* generates novel hypotheses from the processed data.

3. **NFT Collection Trigger**  
   Vivian calls `plugin-nft-generation` on `/GENERATE_COLLECTION`.

4. **Social Posting**  
   Automatically posts results to **Ginger Science Discord** and **X (Twitter)**.

---

## ✅ TODO

- Refine social posting instructions for production  
- Improve metadata on plugin to ensure mint functions trigger smoothly  

---

## 🛠️ Setup Instructions

Follow these steps to run **BioAgent** locally:

- **Clone this repo**  
  ```bash
  git clone https://github.com/bio-xyz/BioAgents-v1.git
  cd BioAgents-v1
  ```

- **Setup dependencies**  
  [SETUP.md](https://github.com/bio-xyz/BioAgents-v1/blob/main/SETUP.md)

- **Database & Quickstart**  
  [QUICKSTART.md](https://github.com/bio-xyz/BioAgents-v1/blob/main/QUICKSTART.md)

> 💡 **Tip:** If you get an error, run `nvm use 20` and try again.

---

## 🤖 BioAgent Framework

An agentic framework for **biological research and analysis**.

### Getting Started

- Detailed local setup guide: [SETUP.md](https://github.com/bio-xyz/BioAgents-v1/blob/main/SETUP.md)  
- Quickstart guide: [QUICKSTART.md](https://github.com/bio-xyz/BioAgents-v1/blob/main/QUICKSTART.md)

---

**Proudly powered by [Eliza v2 🤖](https://github.com/elizaOS/eliza)**
