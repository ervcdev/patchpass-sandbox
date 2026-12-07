# 03 — Mejorar la explicación del modo observe

## Título

Explicar con más claridad el modo `observe`

## Descripción del problema

El modo `observe` se menciona en `.github/patchpass.yml` y en
`docs/overview.md`, pero no se explica con precisión qué hace: evalúa todos los
controles y muestra qué habría sucedido, sin aplicar restricciones. Un lector
nuevo puede confundirlo con `verified-owner`.

## Resultado esperado

La documentación describe de forma breve y correcta:

- Qué evalúa el modo `observe`.
- Que no bloquea ni restringe PR automáticamente.
- La diferencia con `verified-owner`.
- Que `ticket` no está disponible en esta versión.

## Criterios de aceptación

- [ ] Existe una explicación clara del modo `observe`.
- [ ] Se distingue explícitamente de `verified-owner`.
- [ ] Se aclara que `ticket` no forma parte de esta entrega.
- [ ] El PR referencia este issue.

## Archivos que probablemente se modificarían

- `docs/overview.md`
- Opcionalmente `README.md`

## Etiqueta recomendada

`documentation`
