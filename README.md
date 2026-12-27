# Brinery

Brinery lets infrastructure be written in [Pkl](https://pkl-lang.org) and deployed by [Pulumi](https://www.pulumi.com).

> Nothing is implemented yet. Version 0.0.0 holds the crate's name while the design is worked out here.

It is to do two jobs. The first turns a provider's schema into a Pkl package, so that a program is checked against the provider's own types as it is written. The second evaluates a program and renders it as Terraform's JSON syntax, which Pulumi's HCL runtime plans and applies.

## Why

A Pulumi program in TypeScript can do anything while it is deciding what to deploy: read the clock, fetch a URL, start a process. HCL cannot, but its types are thin. Pkl has types, constraints and templates, and few side effects. Since version 0.32 it can also refer, with a type, to a value that exists only once something has been deployed.

## How it fits together

| Project | Part |
|---|---|
| Brinery | Generates the Pkl packages, evaluates programs and renders them |
| [Halfsour](https://github.com/radiosilence/halfsour) | Lets Pulumi run a Pkl program directly, as `runtime: pkl` |
| [Jarred](https://github.com/radiosilence/jarred) | Kubernetes charts as Pkl packages |
| [Piccalilli](https://github.com/radiosilence/piccalilli) | An engine that would apply the same programs without Pulumi |

Programs are to be evaluated by [pklr](https://github.com/jdx/pklr), a Pkl evaluator in Rust.

## Licence

MIT; see [LICENSE](LICENSE).
