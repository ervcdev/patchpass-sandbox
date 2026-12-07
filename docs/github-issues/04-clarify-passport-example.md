# 04 — Aclarar el ejemplo de pasaporte

## Título

Aclarar qué información representa un pasaporte de agente

## Descripción del problema

La documentación menciona "pasaporte firmado" sin un ejemplo comentado que
permita a un desarrollador entender qué campos representa (versión, agente,
propietario, wallet declarada, autor, repositorio, expiración, firma). Sin esta
aclaración es fácil confundir la firma del agente con otros datos.

## Resultado esperado

La documentación incluye un ejemplo **ilustrativo y no funcional** de pasaporte
que:

- Explica el significado de cada campo, sin inventar campos fuera de la
  especificación.
- Aclara que la wallet firmante debe coincidir con la declarada en el Registry.
- No incluye claves privadas, firmas reales ni direcciones de producción.
- Indica que los valores son de ejemplo.

## Criterios de aceptación

- [ ] El ejemplo es claramente ilustrativo y sin datos reales.
- [ ] Cada campo relevante está explicado.
- [ ] No se inventan campos ni métodos no contemplados por la especificación.
- [ ] El PR referencia este issue.

## Archivos que probablemente se modificarían

- `docs/overview.md`
- Opcionalmente un nuevo `docs/passport-example.md`

## Etiqueta recomendada

`documentation`
