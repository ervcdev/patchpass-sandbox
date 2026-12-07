# Contributing to PatchPass Sandbox

Gracias por tu interés. Este repositorio es un entorno de demostración para la
GitHub App PatchPass. Las contribuciones que no formen parte de los escenarios de
demostración pueden no ser aceptadas.

## Antes de contribuir

1. Lee [`README.md`](README.md) y [`docs/overview.md`](docs/overview.md).
2. Revisa los escenarios en [`docs/demo-scenarios.md`](docs/demo-scenarios.md).
3. Comprueba si ya existe un issue relacionado en `docs/github-issues/`.

## Reglas

- No incluyas secretos, claves privadas, frases semilla, tokens ni datos
  personales.
- No añadas dependencias, código de aplicación, backend, webhook ni lógica de
  Concordium a este repositorio.
- No modifiques `.github/patchpass.yml` ni las plantillas salvo que el issue lo
  pida explícitamente.
- Mantén los cambios pequeños y centrados en un único issue.
- Usa Concordium **testnet** si algún día se requiere una prueba de red. No uses
  mainnet ni fondos reales.
- No ejecutes automatizaciones que cierren PR, desplieguen o modifiquen ramas.

## Pull Requests

Usa la plantilla de Pull Request. Indica el issue que resuelve, los archivos
modificados, el comportamiento que cambia y cómo se verificó el cambio.

## Reportar problemas

Usa las plantillas en `.github/ISSUE_TEMPLATE/`. Recuerda que este sandbox es de
demostración: no publiques información sensible ni datos de terceros.
