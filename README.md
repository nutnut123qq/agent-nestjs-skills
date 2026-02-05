# Agent NestJS Skills

NestJS best-practices skill for AI coding agents (Cursor and other [skills](https://skills.sh)-compatible agents). Covers dynamic configurable modules, custom domain exceptions, Mongoose data access, feature-module structure, constructor injection, DTO validation with class-validator, and guards (JWT, TOTP, Throttler).

## Install

Install the skill into Cursor (project-level):

```bash
npx skills add https://github.com/<your-org>/agent-nestjs-skills --skill nestjs-best-practices -a cursor
```

Replace `<your-org>` with your GitHub org or username.

### Options

- **Global install** (available across all projects): add `-g`
  ```bash
  npx skills add https://github.com/<your-org>/agent-nestjs-skills --skill nestjs-best-practices -a cursor -g
  ```
- **List skills in this repo** (without installing):
  ```bash
  npx skills add https://github.com/<your-org>/agent-nestjs-skills --list
  ```

## Skill contents

- **arch-dynamic-modules** — ConfigurableModuleBuilder, `*-module-definition.ts`, `register()`
- **arch-feature-modules** — Feature-based layout under `src/modules/`
- **error-custom-exceptions** — AbstractException, domain exceptions, metadata
- **db-mongoose-data-access** — Connection injection, `connection.model(Schema.name)`
- **di-constructor-injection** — Constructor injection with `private readonly`
- **api-dto-validation** — DTOs with class-validator
- **security-guards** — Throttler (Redis), JWT, TOTP guards

## License

MIT
