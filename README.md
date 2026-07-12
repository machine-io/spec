# machine-io / spec

Requirements and specifications for AI in manufacturing.

This repository collects real-world pain points and requirements from the
manufacturing industry, and turns the validated ones into written specs that
drive what machine-io builds.

[中文版 README](README.zh.md)

## How it works

1. **Collect** — anyone can file an industry pain point or requirement as an
   issue, using the issue templates.
2. **Discuss** — requirements are triaged and discussed in the issue thread;
   duplicates are merged, vague ones are refined.
3. **Specify** — accepted requirements are written up as a spec under
   [`specs/`](specs/) via pull request, following
   [`specs/TEMPLATE.md`](specs/TEMPLATE.md).

## Scope

Anything at the intersection of AI and manufacturing, for example:

- Production planning and scheduling
- Quality inspection (vision, acoustic, sensor-based)
- Predictive maintenance
- Process parameter optimization
- Supply chain and inventory
- Shop-floor knowledge management (SOPs, tribal knowledge)
- Human-machine interfaces for operators

## Contributing

Open an issue with one of the templates:

- **Pain point** — a concrete problem you see in production today
- **Requirement** — a specific capability you want to exist

No format police here: a rough description of a real problem is worth more
than a polished description of an imagined one.
