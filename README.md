![Manche Systems — Understand What Connects.](assets/banner.svg)

# Manche Systems

**Dependency intelligence for interconnected smart contracts.**

Smart contracts form an architecture of calls, references, implementations and shared state. Manche Systems is building engineering infrastructure to understand these relationships, compare structural changes, reason about downstream impact, and record evidence with explicit provenance.

Our proposed Manche Dependency Protocol (MDP) is designed with Robinhood Chain as the target ecosystem. Current public repositories contain local reference implementations, an experimental registry and an interactive preview—not a production network service.

## Engineering architecture

```mermaid
flowchart LR
    Graph[Graph discovery] -. proposed ingestion .-> Core[Core snapshots]
    Core --> Impact[Reverse impact]
    Core --> Diff[Structural diff]
    Signal[Signal comparison] -. integration .-> Lab[Lab compatibility]
    Impact -. integration .-> Lab
    Lab -. future publishing .-> Record[Evidence registry]
    Core --> Tools[CLI / MCP]
```

See [protocol architecture](https://github.com/manchesystems/docs/blob/main/architecture.md) for the distinction between implemented modules and planned integrations.

## Repository ecosystem

| Repository | Responsibility | Status |
|---|---|---|
| [core](https://github.com/manchesystems/core) | Dependency normalization, diffs, bounded reverse impact | Local baseline |
| [graph](https://github.com/manchesystems/graph) | Directed graph, reverse queries and cycle detection | Local baseline |
| [signal](https://github.com/manchesystems/signal) | Block-pinned bytecode and implementation comparison | Local baseline |
| [lab](https://github.com/manchesystems/lab) | Compatibility invariants over supplied execution results | Local baseline |
| [contracts](https://github.com/manchesystems/contracts) | Authorized Solidity evidence commitments | CI passed / not deployed |
| [sdk](https://github.com/manchesystems/sdk) | Read-only RPC client and snapshot envelope | Experimental |
| [cli](https://github.com/manchesystems/cli) | Local JSON snapshot commands and report export | Local baseline |
| [mcp](https://github.com/manchesystems/mcp) | Read-only stdio tools, protocol subset 2025-03-26 | Experimental |
| [indexer](https://github.com/manchesystems/indexer) | Canonical history, checkpoints, retry and known-parent rollback | Local baseline |
| [web](https://github.com/manchesystems/web) | Landing page and illustrative interactive workspace | Preview |
| [docs](https://github.com/manchesystems/docs) | Protocol specification and developer guides | Documentation |

## Getting started

Start with the [developer guide](https://github.com/manchesystems/docs/blob/main/developer.md) or [Core](https://github.com/manchesystems/core) for runnable local examples. Use the [workspace preview](https://manchesystems.github.io/web/) to explore the interface.

## Development priorities

Versioned schemas · Verified provider capabilities · Persistent indexing · Reproducible compatibility tests · Evidence registry review.

[Roadmap](https://github.com/manchesystems/docs/blob/main/roadmap.md) · [Security](https://github.com/manchesystems/docs/blob/main/security.md)

**Understand What Connects.**

[Website](https://manchesystems.pro) · [Official X](https://x.com/MancheSystemsHQ)

## Token contract

- Token: `$MANCHE`
- Network: Robinhood Chain
- Contract address: `0xa54ee2ffa869fa5096b54323258cacb7e5982e46`

This is the project-supplied token address, not a deployment address for the experimental evidence registry.
