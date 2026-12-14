<p align="center">
  <a href="https://obax.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
      <img alt="Obax — the Open Business Analytics eXchange standard" src="assets/banner-light.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <b>One open standard to describe, query, compute and serve analytical models.</b><br>
  Written specifications with conformance suites, and reference implementations that prove they can be built.
</p>

<p align="center">
  <img alt="Status: draft specifications" src="https://img.shields.io/badge/status-draft%20specifications-E09F3E?style=flat-square">
  <img alt="Specification text: CC BY-ND 4.0" src="https://img.shields.io/badge/spec%20text-CC%20BY--ND%204.0-14213D?style=flat-square">
  <img alt="Schemas, suites and core libraries: Apache-2.0" src="https://img.shields.io/badge/schemas%20%26%20core-Apache--2.0-12877F?style=flat-square">
  <a href="https://obax.org"><img alt="obax.org" src="https://img.shields.io/badge/web-obax.org-1E7FCB?style=flat-square"></a>
</p>

---

## What is Obax?

**Obax** is an open standard for analytical models: cubes, dimensions, hierarchies, measures, calculations and security, the queries people ask of them, and the services that answer. The name echoes the *abax*, the ancient counting board, and the abacus in our logo.

Each part is a written specification with its own conformance suite, and **every part can be adopted on its own**. A modelling tool can read and write models without running a query. An engine can answer queries without a server. A client can talk to any conforming server.

## Why Obax

- 🧮 **One formula language** — Measures, calculated members, filters, security rules and queries all use the same expressions, with one meaning for empty values and errors.
- 📐 **Models as code** — Authors write readable YAML. Tools exchange canonical JSON, defined by a JSON Schema. A digest identifies exactly what a model defines, so saved queries know which model they were made for.
- 🧊 **Cell sets as results** — Every query answers with axes, totals and cells. Tables, CSV and Arrow are projections of that one result.
- 🪜 **Clear conformance levels** — Every feature has a level from 0 to 3. Level 1 features are defined by an expansion into level 0, so a small engine with the published rewriter in front of it answers them too.
- 🔐 **Security in the model** — Roles, row filters, object and cell security, and masked members. What a caller may not see behaves exactly as if it did not exist.
- 🔁 **Interoperable by design** — Converters work from the canonical form, never rename silently, and report every loss.

## The specifications

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
    <img alt="Obax architecture: clients on top; the five specifications obax-api, obax-connect, obax-ql, obax-model and obax-formula as layers; their reference implementations on the right; your data at the bottom" src="assets/architecture-light.svg" width="100%">
  </picture>
</p>

| Specification | What it defines |
|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/obax-formula-icon-dark.svg"><img src="assets/obax-formula-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obax&#8209;formula** | One expression language for every place that computes: types, evaluation context, empty values and errors, partial evaluation, the function library |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/obax-model-icon-dark.svg"><img src="assets/obax-model-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obax&#8209;model** | The model language: storage, data and access layers, dimensions, hierarchies, cubes, measures, calculations, security and translations |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/obax-ql-icon-dark.svg"><img src="assets/obax-ql-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obax&#8209;ql** | The query language: a cube, a subcube, query-scoped definitions, axes and a slicer, with results as cell sets. Text and JSON are two encodings of one tree |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/obax-connect-icon-dark.svg"><img src="assets/obax-connect-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obax&#8209;connect** | The access layer: the operations an engine offers (metadata, members, queries, drillthrough, sessions), their payloads and meaning, and the interface engines implement |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/obax-api-icon-dark.svg"><img src="assets/obax-api-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obax&#8209;api** | The HTTP binding of those operations: paths, methods, headers, status codes and result formats |

## Reference implementations

| Package | Role |
|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/obaxpy-core-icon-dark.svg"><img src="assets/obaxpy-core-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obaxpy&#8209;core** | Parsers, canonical forms, the model loader, the formula checker, the level 1 rewriter, model identity |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/obaxpy-connect-icon-dark.svg"><img src="assets/obaxpy-connect-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obaxpy&#8209;connect**<br><picture><source media="(prefers-color-scheme: dark)" srcset="assets/obaxts-connect-icon-dark.svg"><img src="assets/obaxts-connect-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obaxts&#8209;connect** | Client libraries, in Python and TypeScript: connections, metadata, paging, caching, a query builder, result decoding |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/obaxpy-engine-icon-dark.svg"><img src="assets/obaxpy-engine-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obaxpy&#8209;engine** | The reference engine: loads a model, evaluates queries and formulas, compiles to SQL, produces cell sets |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/obaxpy-server-icon-dark.svg"><img src="assets/obaxpy-server-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obaxpy&#8209;server** | An HTTP server for obax-api over any engine |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/obaxpy-convert-icon-dark.svg"><img src="assets/obaxpy-convert-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obaxpy&#8209;convert** | Converters between obax-model and other model formats, with loss reports |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/obaxts-grid-icon-dark.svg"><img src="assets/obaxts-grid-icon-light.svg" width="22" height="22" align="center" alt=""></picture>&nbsp;**obaxts&#8209;grid** | A pivot grid for the web, built on obaxts-connect |

## Status

Obax is under active development. The specifications are drafts under review, and the reference implementations are tested together as release sets. The repositories open with the first public drafts: follow [**obax.org**](https://obax.org) for news.

## Licences

- **Specification text:** CC BY-ND 4.0.
- **Grammars, schemas, catalogues, conformance suites, and the core and client libraries:** Apache-2.0.
- **Engine, server, converters and grid:** FSL-1.1-ALv2. Each release becomes Apache-2.0 two years after it ships.

<p align="center">
  <br>
  <a href="https://obax.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/obax-logo-dark.svg">
      <img alt="Obax" src="assets/obax-logo-light.svg" width="140">
    </picture>
  </a>
  <br>
  <sub>Obax — the Open Business Analytics eXchange standard · <a href="https://obax.org">obax.org</a></sub>
</p>
