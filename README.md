# Spencer-Morais Node

Reference **Fog Node** for [StrataMesh Laboratory](https://github.com/StrataMesh-Laboratory).

The node is a reference implementation of the laboratory's distributed-ledger infrastructure, situated at the Fog layer of the holonic architecture. It provides public technical documentation, service status and a reference point for Fog/Edge resource coordination and the STRATA economy.

[Glossary (PT/EN)](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/GLOSSARY.md) · [Vocabulary data (JSON)](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/GLOSSARY.json).

| Field | Value |
|-------|--------|
| **Current node ID** | `FOG-NODE-PT-SM-001` (PT-SM-001) |
| **Name** | Spencer-Morais Node (SMN) / Nó de Névoa Spencer-Morais |
| **Locality** | Lisboa, Portugal (~38.7169, −9.1427) |
| **Institutional operator** | ISM (institutional operator, latent; non-commercial project) |
| **Laboratory** | [StrataMesh-Laboratory](https://github.com/StrataMesh-Laboratory) |
| **Protocol core** | [stratamesh-core](https://github.com/StrataMesh-Laboratory/stratamesh-core) |
| **Portal** | https://node.spencer-morais.pt/ |
| **Previous designation** | Calhegas Morais Node (CMN), at calhegasmorais.pt |
| **Institutional contact** | Casa Spencer-Morais: [+351 308 800 218](tel:+351308800218) |
| **Status JSON** | https://node.spencer-morais.pt/status/status |
| **Status live** | https://node.spencer-morais.pt/status/live |

## Previous designation

The Calhegas Morais Node (CMN) and the Spencer-Morais Node (SMN) are one and the same node, which changed its name and domain. CMN is the legacy, extinct designation of this node; its current name is Spencer-Morais Node, served at <https://node.spencer-morais.pt/>. The SMN is the current node itself: it is not a portal or a mirror of the CMN, and no second node called CMN exists. The old CM identifier is superseded and is not the current node identifier. The current identifier is `FOG-NODE-PT-SM-001` (PT-SM-001). Node pages on calhegasmorais.pt and its node subdomains redirect permanently (HTTP 301) to https://node.spencer-morais.pt/.


All previous CM node identity and endpoint statements are superseded by the [canonical SM identity record](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/docs/REFERENCE-NODE-NOMENCLATURE.md). They are legacy, not current.

## What this repository is

Registry and operational description of the **reference node** — identity, holonic role, treasury model, public endpoints, and lab ops pointers.

The subject–object economy distinguishes human Subjects and autonomous computational beings (ACBs; Portuguese: SCA, *Ser Computacional Autónomo*) with identity, volition and functional standing from Objects such as STRATA, NFTs and resources. Accounts represent Subject identity; wallets account for balances. The node belongs to the infrastructure layer.

Protocol implementation lives in **stratamesh-core**. This repo does not duplicate the full worker tree.

## Documents

| Doc | Purpose |
|-----|---------|
| [NODE.md](./NODE.md) | Identity card and live posture |
| [docs/HOLONIC-ROLE.md](./docs/HOLONIC-ROLE.md) | Fog Node inside the holonic stack |
| [docs/TREASURY.md](./docs/TREASURY.md) | `NODE_WALLET` vs Subject accounts (human or ACB/SCA) |
| [docs/ENDPOINTS.md](./docs/ENDPOINTS.md) | Public URLs and guided links |
| [docs/OPS.md](./docs/OPS.md) | Lab operations pointers |
| [config/node.identity.example.json](./config/node.identity.example.json) | Example identity document |

## Lab notice

This node runs **laboratory** infrastructure (`lab: true`). Not production mainnet.

## Community

- Public technical questions: [GitHub Issues](https://github.com/StrataMesh-Laboratory/stratamesh-core/issues); design discussion: [GitHub Discussions](https://github.com/StrataMesh-Laboratory/stratamesh-core/discussions).
- Historical discussion records belong to the retired archive; current public channels are listed here.
- Lab org: https://github.com/StrataMesh-Laboratory
- Public contact: Casa Spencer-Morais: [+351 308 800 218](tel:+351308800218)
- ISM is the latent institutional operator designation of the non-commercial laboratory. This designation identifies the institutional role; legal personality and financial solicitation are outside its scope.
