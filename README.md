# IDSX — XML schemas 0.3

IDSX provides XML vocabulary for engineering rules and allowed relationships, reusing buildingSMART Information Delivery Specification (IDS) 1.0 types.

This is a structural schema candidate, not a normative engineering standard or a guarantee of checker execution. XML Schema validation, semantic validation, and model evaluation are distinct.

| Profile | Entrypoint | Document root |
| --- | --- | --- |
| Engineering rules | [idsx-engineering-rules.xsd](schema/idsx-engineering-rules.xsd) | `idsx:rulePackage` or `idsx:idiomLibrary` |
| Allowed relationships | [idsx-allowed-relationships.xsd](schema/idsx-allowed-relationships.xsd) | `idsx:relationshipPackage` |

Both entrypoints use the IDSX namespace `https://w3id.org/idsx`. Select the schema by document profile. Each imports the original versioned IDS schema; no derived IDS or W3C schema is distributed.

See [schema usage](docs/schema-usage.md), [dependency notices](docs/dependencies.md), and the two synthetic examples in `examples/`.

Versioned persistent schema URLs are proposed, not yet registered or verified. No endorsement by buildingSMART or W3C is implied.

## Licence and attribution

Copyright 2026 Daniel Luiz de Mattos Nascimento (IDSX project rights holder). IDSX-owned material in this repository is licensed under [Creative Commons Attribution 4.0 International](LICENSE). Attribute this material to Daniel Luiz de Mattos Nascimento and the IDSX project. External IDS 1.0 remains under buildingSMART International's [CC BY-ND 4.0 licence](https://github.com/buildingSMART/IDS/blob/v1.0.0/LICENSE); no licence to modify or redistribute adaptations of IDS is granted here. See [dependency notices](docs/dependencies.md).

## Project rights holder

**Daniel Luiz de Mattos Nascimento** — Professor and researcher, University of Barcelona (UB), Spain.

- [University of Barcelona academic profile](https://sira.ub.edu/fitxes/EconomiaIEmpresa.html?id=danielmattos.ub.edu&lang=en)
- [UB Business School profile](https://www.ub.edu/business-school/member/daniel-de-mattos-nascimento/)
- [GitHub](https://github.com/daniellmn)

The academic affiliation identifies the individual and does not imply institutional endorsement of IDSX.
