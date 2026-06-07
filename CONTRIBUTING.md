# Contributing to Navfolio

Languages: English | [Español](#espanol)

Navfolio is a quiet Astro starter for personal publishing. Contributions should keep the project readable, lightweight, and easy to maintain.

## Discuss First

Open an issue before starting any non-trivial PR. In that issue, please make these points clear:

- which page, component, config field, or content workflow will change;
- what real use case is blocked or improved by the change;
- whether it changes visuals, routes, schemas, dependencies, or existing user config;

Typos, broken links, and small documentation fixes can go straight to a PR.

## PR Rules

- Link the issue unless the PR is a tiny fix.
- Keep the diff focused on one problem.
- Use Bun commands and existing Astro, TypeScript, content collection, and CSS token patterns.
- Do not add dependencies, broad refactors, or visual redesigns without agreement in the issue.
- Include screenshots for UI changes.
- Update docs when behavior or configuration changes.

## Local Checks

```sh
bun install
bun run dev
bun run build
bun run format:check
```

Run `bun install` only when dependencies are missing or changed. For meaningful code, route, schema, or config changes, run `bun run build` before submitting.

We also add the `pre-commit` hook to help you do not forget checking.

## Review

Maintainers review for project fit, scope, build health, reading comfort, mobile behavior, and maintenance cost. A PR may be closed if the idea is useful only for a personal fork or if the implementation expands beyond the issue agreement.

---

<a id="espanol"></a>

# Contribuir

Navfolio es un starter tranquilo de Astro para publicación personal. Las contribuciones deben mantener el proyecto legible, ligero y fácil de mantener.

## Conversar primero

Abre un issue antes de empezar cualquier PR que no sea trivial. En ese issue, deja claros estos puntos:

- qué página, componente, campo de configuración o flujo de contenido va a cambiar;
- qué caso de uso real queda desbloqueado o mejora con el cambio;
- si afecta visuales, rutas, schemas, dependencias o configuración existente de usuarios;

Las erratas, enlaces rotos y correcciones pequeñas de documentación pueden ir directamente a un PR.

## Reglas para PR

- Enlaza el issue salvo que el PR sea una corrección mínima.
- Mantén el diff enfocado en un solo problema claro.
- Usa Bun y sigue los patrones existentes de Astro, TypeScript, colecciones de contenido y tokens CSS.
- No agregues dependencias, refactors amplios ni rediseños visuales sin acuerdo previo en el issue.
- Incluye capturas de pantalla para cambios de UI.
- Actualiza la documentación cuando cambien el comportamiento o la configuración.

## Comprobaciones locales

```sh
bun install
bun run dev
bun run build
bun run format:check
```

Ejecuta `bun install` solo cuando falten dependencias o hayan cambiado. Para cambios relevantes de código, rutas, schemas o configuración, ejecuta `bun run build` antes de enviar.

También configuramos la herramienta `pre-commit` para ayudarte a no olvidar estas comprobaciones.

## Review

Las personas mantenedoras revisan el encaje con el proyecto, el alcance, el estado de build, la comodidad de lectura, el comportamiento móvil y el costo de mantenimiento. Un PR puede cerrarse si la idea solo encaja en un fork personal o si la implementación se expande más allá de lo acordado en el issue.
