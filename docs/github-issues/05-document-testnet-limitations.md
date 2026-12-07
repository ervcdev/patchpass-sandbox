# 05 — Documentar las limitaciones de concordium testnet

## Título

Documentar las limitaciones de usar Concordium testnet

## Descripción del problema

El sandbox utiliza Concordium testnet, pero la documentación puede llevar a
pensar que una identidad de testnet equivale a una identidad verificada con
documentos reales. Falta una sección clara sobre las limitaciones.

## Resultado esperado

La documentación aclara que:

- Testnet sirve para demostrar el mecanismo.
- Una identidad emitida en testnet no equivale a verificación documental real.
- No se deben usar fondos reales ni mainnet.
- Los resultados de testnet no son válidos como verificación de producción.

## Criterios de aceptación

- [ ] Existe una sección explícita sobre limitaciones de testnet.
- [ ] Se indica que no se usa mainnet ni fondos reales.
- [ ] Se distingue testnet de verificación documental real.
- [ ] El PR referencia este issue.

## Archivos que probablemente se modificarían

- `README.md`
- `docs/overview.md`

## Etiqueta recomendada

`documentation`
