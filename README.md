# DocForge data architecture examples

Worked data architecture cases from the *Data Architecture Handbook*, each with the documents a data
architecture team writes for it, built with [DocForge](https://github.com/cesarcastrocuba/docforge)
and its architecture pack.

Every case happens in the handbook's reference retailer, Quillmere Retail Group, the same
fictitious company as the
[enterprise architecture](https://github.com/cesarcastrocuba/docforge-enterprise-architecture),
[security architecture](https://github.com/cesarcastrocuba/docforge-security-architecture),
[AI systems architecture](https://github.com/cesarcastrocuba/docforge-ai-systems-architecture) and
[data governance](https://github.com/cesarcastrocuba/docforge-data-governance)
examples, so the documents of one case are the context of the next.

The library has a case site for each of its handbooks.
Architecture: [enterprise architecture](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/), [solutions architecture](https://cesarcastrocuba.github.io/docforge-solutions-architecture/) and [software architecture](https://cesarcastrocuba.github.io/docforge-software-architecture/).
Security: [security architecture](https://cesarcastrocuba.github.io/docforge-security-architecture/), [secure software delivery](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/) and [detection and response](https://cesarcastrocuba.github.io/docforge-detection-response/).
AI: [AI governance](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/), [AI systems architecture](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/) and [AI software engineering](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/).
Data: [data governance](https://cesarcastrocuba.github.io/docforge-data-governance/), data architecture (this site) and [data engineering](https://cesarcastrocuba.github.io/docforge-data-engineering/).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## Cases

| Case | The question | Documents |
| --- | --- | --- |
| [Four stores and two regions for the order platform](cases/order-platform-stores/case.md) | Which stores should hold orders, baskets, order search and stock for five times the average load, and what does each copy promise to the screens that read it? | Technology evaluation, decision record, data architecture, quality scenarios |
| [One lakehouse instead of three platforms](cases/one-lakehouse/case.md) | How can three divisions move to one analytical platform before two support dates without carrying unused data and logic with them? | Business case, migration plan, postmortem |
| [Twelve data products and a feed that went quiet](cases/data-products/case.md) | Which data products come first, on which common architecture, and what must a product prove before others depend on it? | Reference architecture, readiness review, postmortem |
| [A product graph and four thousand fridges](cases/specialized-stores/case.md) | When is a question worth a specialized store, and what must its model say so that the answers keep their meaning? | Technology evaluation, decision record, postmortem |
| [Keys for the lakehouse and a Monday of ransomware](cases/lakehouse-keys-ransomware/case.md) | How is data protected by keys the retailer controls without making them the reason a restore fails, and how long does a restore really take? | Decision record, postmortem, recovery plan |
| [Thirty-eight thousand procedures for the store assistant](cases/procedures-index/case.md) | Where should the vectors live, and how does a library built for browsing become an index that shows no one more than they may see? | Technology evaluation, data architecture, postmortem |

## Building

```bash
make check    # build every document of every case
make site     # build and check the whole site
```

Each case folder holds `case.md`, the brief, `assumptions.yaml`, the figures the handbook does not
give, and one folder per document named by its DocForge type. Sources cited with `[@id]` are in
[`resources/sources.yaml`](resources/sources.yaml).

## Licence

The cases and documents are licensed under CC BY-SA 4.0 ([`LICENSE`](LICENSE)); the build code under
MIT ([`LICENSE-CODE`](LICENSE-CODE)). See [`NOTICE.md`](NOTICE.md).
