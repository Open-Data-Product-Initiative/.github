# Open Data Product Specification (ODPS)

The **Open Data Product Specification (ODPS)** is an open, vendor-neutral, machine-readable metadata model for describing data products. It provides a common way to describe what a data product offers, how it can be accessed and governed, and how it supports business goals. This helps people, software, and AI agents discover and work with data products across tools and organizations.

The Open Data Product Initiative develops ODPS alongside complementary specifications and tools for managing data product portfolios, relationships, vocabulary, and workflows.

![AI Agent First Standards for Data Products](https://raw.githubusercontent.com/Open-Data-Product-Initiative/.github/main/profile/odps-standards.png)

**Open** refers to the standards. Data products described with them can be open, restricted, or commercial.

[Explore ODPS](https://opendataproducts.org/) · [How-to guides and examples](https://opendataproducts.org/howto/) · [Get involved](https://github.com/Open-Data-Product-Initiative/governance)

## The standards family

Each specification addresses a different part of data product management. They can be used together or separately.

| Specification | Purpose | Repository |
| --- | --- | --- |
| **Open Data Product Specification (ODPS)** | Describe an individual data product, including its access, governance, and business context. | [ODPS 4.1](https://github.com/Open-Data-Product-Initiative/v4.1) · [ODPS 4.2](https://github.com/Open-Data-Product-Initiative/v4.2) |
| **Open Data Product Catalogs (ODPC)** | Organize products and related portfolio objects, such as use cases, objectives, and KPIs. | [ODPC 1.1](https://github.com/Open-Data-Product-Initiative/odpc-v1.1) |
| **Open Data Product Graphs (ODPG)** | Describe relationships between products, business objectives, policies, and other assets. | [ODPG 1.0](https://github.com/Open-Data-Product-Initiative/odpg-v1.0) |
| **Open Data Products Vocabulary (ODPV)** | Provide shared terms and interoperability profiles across the family. | [ODPV 1.1](https://github.com/Open-Data-Product-Initiative/odpv-v1.1) |
| **Data Product Recipe Specification (ODPR)** | Describe reusable, machine-readable workflows for data product work. | [ODPR](https://github.com/Open-Data-Product-Initiative/odpr-v1.0) |

The [Open Data Product Harness (ODPH)](https://github.com/Open-Data-Product-Initiative/odph-v1.0) is a draft specification for a change package connecting a business need, graph work, and evidence. The [ODPS semantics repository](https://github.com/Open-Data-Product-Initiative/semantics) contains development work on data semantics. Check each repository for its current status and compatibility details.

## Tools and guidance

- [Open Data Products Python SDK](https://github.com/Open-Data-Product-Initiative/odp-agent-sdk) — create and validate specifications, work with catalogs and graphs, and use CLI and AI-agent workflows. Install with `pip install open-data-products`.
- [Data Product Operating Framework](https://github.com/Open-Data-Product-Initiative/framework) — a draft operating model for directing, defining, operating, and assuring data products, with guidance on using the standards together.
- [How-to guides and knowledge base](https://opendataproducts.org/howto/) — practical FAQs, examples, SDK guides, and learning resources.

## Governance and participation

The [Technical Charter](https://github.com/Open-Data-Product-Initiative/governance/blob/main/CHARTER.md) governs the ODPS Project. The scope of formal authority over the other specifications remains to be clarified. The [governance repository](https://github.com/Open-Data-Product-Initiative/governance) contains the Technical Steering Committee information, proposals, decisions, and roadmap.

Found a problem or have an idea? Open an issue or propose a pull request in the relevant repository. For cross-project governance or enhancement proposals, start in the [governance repository](https://github.com/Open-Data-Product-Initiative/governance/issues).

ODPS was originally created by Jarkko Moilanen and Jussi Niilahti. See the [membership and maintainers record](https://github.com/Open-Data-Product-Initiative/governance/blob/main/tsc/MEMBERS.md) for documented maintainer information.
