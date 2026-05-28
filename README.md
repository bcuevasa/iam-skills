# IAM Skills

Monorepo de skills AI para el equipo IAM. Contiene las instrucciones y patrones que potencian el agente de desarrollo del equipo.

## Skills incluidas

| Skill | Versión | Estado | Descripción |
|-------|---------|--------|-------------|
| [team-onboarding](skills/team-onboarding/) | 1.0.0 | stable | FAQ y guía de onboarding: entornos, compañeros, checklists |
| [addendum-generator](skills/addendum-generator/) | 1.0.0 | stable | Genera y revisa addendums SAPUI5 (Fragment, Controller, Model) |

## Estructura

```text
iam-skills/
├── skills/
│   ├── team-onboarding/
│   │   ├── skill.yaml
│   │   ├── AGENTS.md
│   │   ├── README.md
│   │   ├── examples/
│   │   └── tests/
│   ├── addendum-generator/
│   │   ├── skill.yaml
│   │   ├── AGENTS.md
│   │   ├── README.md
│   │   ├── examples/
│   │   └── tests/
├── releases/
├── CHANGELOG.md
└── README.md
```

## Convenciones

- **Versionado**: SemVer (`MAJOR.MINOR.PATCH`)
- **Tags**: globales `v1.0.0` o por skill `<skill>@<version>`
- **Commits**: convencionales — `feat(team-onboarding): ...`, `fix(addendum-generator): ...`
- **Status**: `draft` | `stable` | `deprecated`
