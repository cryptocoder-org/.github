# cryptocoder.org

Field notes, reproducible cryptographic verifiers, and certified CUDA GPU engines by **cryptocoder**.

- **Blog & Forensic Dossiers:** [https://cryptocoder.org](https://cryptocoder.org)
- **Open Crypto Puzzles Tracker (51 Tracked):** [https://cryptocoder.org/puzzles/directory/](https://cryptocoder.org/puzzles/directory/)
- **Flagship Public Workbench:** [`cryptocoder-org/crypto-puzzles`](https://github.com/cryptocoder-org/crypto-puzzles)
- **Machine-Readable Feeds:** [`/rss.xml`](https://cryptocoder.org/rss.xml) | [`/llms.txt`](https://cryptocoder.org/llms.txt) | [`/llms-full.txt`](https://cryptocoder.org/llms-full.txt)
- **Contact & Corrections:** `hello@cryptocoder.org`

## Featured Public Repository

### [`cryptocoder-org/crypto-puzzles`](https://github.com/cryptocoder-org/crypto-puzzles)
Complete 51-puzzle catalog (`catalog/INDEX.md` + `catalog/puzzles.json`) paired with our audited **`work/`** folder:
- Zero-dependency pure-Python `secp256k1` verifier for **Arweave Puzzle #9** (reproducing the winning `54e99` key + all 4 Dec 29, 2019 unpublished draft wallets)
- Four self-testing (`--selftest`) CUDA GPU engines sharing `shared/crypto_common.cuh` (**GSMG.io 1.256 BTC**, **BLM 0.201 BTC**, **Path to Greatness 3.026 LTC**, **Arweave #3 & #10**)
- Public PNG forensic auditor for **Arweave Puzzle #11** (published measurements only) and live multi-chain escrow balance checker (`scripts/check_escrows.py`)
