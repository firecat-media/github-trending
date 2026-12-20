# Knolo

[ ](https://github.com/sponsors/HiveForensics-AI)

Knolo is the open framework AI agents use to share knowledge with one
another: pack it into a portable Knowledge Image, pin it by digest, mount
it locally, and prove what was used.

One agent packs knowledge into a file. Another agent mounts that file on
its own machine. The pin is the digest. A query returns a receipt id and
the state root. The receipt file stays on the machine that ran the query.
It is an integrity check. It does not mean a claim is proven. The next
agent checks the mounted image against its pin. Knolo does not call a
model, and it does not run the agent. The short guide is
[two agents sharing knowledge](docs/guides/agents-sharing-knowledge.md).

> **Knowledge should be an asset you can inspect, verify, migrate, and run—not opaque context trapped inside an application.**

**V6 · KAR · V5 Knowledge Images · V4 compatible · Local-first · Deterministic · Verifiable**

## Current release

This tree is Knolo 6.2.0. V6 adds [KAR](docs/kar/README.md): deterministic retrieval of a minimum evidence set from a V5 Knowledge Image and a Committed Evidence Graph. 6.1.0 adds [verifiable composition](docs/composition/README.md). 6.2.0 adds [Knolo Cortex](docs/cortex/README.md): bounded evidence retrieval with a verifiable trace. The host owns any model. Verification does not mean an answer is true. Lexical retrieval, V5 images, and V4 packs stay in place.

```ts
import {
  createKarSession,
  evaluateKar,
  verifyKar,
  explainKarResult,
  createKarDossier,
  createKarCoverage,
} from '@knolo/core/kar';
```

The root `@knolo/core` entry does not load KAR. `@knolo/core/experimental/kar` remains a compatibility entry for this cycle. `SATISFIED` means the declared evidence requirements were met. It does not mean a claim is proven. `UNSATISFIED_EVIDENCE_REQUIREMENTS` means those requirements were not met. It does not mean the claim is false.

Published `@knolo/core` is `6.2.6`. This tree's core package file is `6.2.6`. `6.2.1` adds optional `textQuery` plans: a kept term matches as a whole word. An EQL `SEARCH` plan without `textQuery` still requires every term as a substring, in object id order. `@knolo/langchain`, `@knolo/llamaindex`, `@knolo/semantic-ollama`, and `create-knolo-app` stay `6.2.1` and depend on `@knolo/core` `^6.0.0`. This tree's `@knolo/cli` package file is `6.2.12` and depends on `@knolo/core` `^6.2.3` and `@knolo/exchange` `^0.1.1`. npm `latest` for the CLI is `6.2.12`. `6.2.10` includes `knolo persona`, `knolo ask`, and `knolo compose`. `6.2.11` adds `knolo receipt export`, `knolo receipt verify`, `knolo receipt cite`, and `knolo outdated`. `@knolo/cli@6.2.8` has no `ask.mjs` and no `--category`. It includes `knolo kite`, `knolo research verify`, and `knolo exchange relay`. `@knolo/cli@6.2.7` includes `knolo kite` and does not include research verify or the relay. `@knolo/cli@6.2.5` does not include `knolo kite`. npm `latest` for `@knolo/exchange` is `0.1.2`. `@knolo
