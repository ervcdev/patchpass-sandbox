# 02 — Corregir enlace de documentación roto

## Título

Corregir el enlace roto a "Registry Reader" en el README

## Descripción del problema

El `README.md` incluye a propósito un enlace
`[Registry Reader](./registry-reader.md)` que apunta a un archivo inexistente en
la raíz del repositorio. Es un defecto deliberado del entorno de demostración.
El enlace debe apuntar a una sección o documento válido, o eliminarse si no
procede.

## Resultado esperado

Ningún enlace del README devuelve 404. El enlace afectado apunta a un destino
existente (por ejemplo, una sección de `docs/overview.md`) o se elimina
conservando el texto.

## Criterios de aceptación

- [ ] El enlace ya no apunta a `./registry-reader.md`.
- [ ] El destino existe en el repositorio o el enlace fue eliminado.
- [ ] El resto del README permanece coherente.
- [ ] El PR referencia este issue.

## Archivos que probablemente se modificarían

- `README.md`
- Opcionalmente `docs/overview.md` si se crea la sección de destino

## Etiqueta recomendada

`documentation`
