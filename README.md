# PatchPass Sandbox

> Repositorio público y controlado exclusivamente para probar la GitHub App
> [PatchPass](https://github.com/ervcdev/patchpass) con Pull Requests de agentes
> de IA.

## Qué es este repositorio

`patchpass-sandbox` es el **repositorio de destino** sobre el que los agentes de
demostración abren Pull Requests. No es la aplicación PatchPass: no contiene el
webhook, el dashboard, el motor de políticas, el Passport, el Registry Reader ni
la lógica de strikes. Esos componentes viven en el repositorio principal
[`patchpass`](https://github.com/ervcdev/patchpass).

Este sandbox es deliberadamente pequeño, comprensible, seguro y fácil de
reiniciar. Su único objetivo es ofrecer cambios de documentación controlados que
permitan demostrar el flujo de verificación de PatchPass.

## Propósito

Demostrar cómo PatchPass identifica a los agentes mediante sus **pasaportes
firmados** y su registro en el **Agent Registry de Concordium**, en lugar de
confiar únicamente en el nombre de usuario de GitHub.

Un agente registrado abre un PR, incluye un pasaporte firmado y PatchPass
comprueba que el agente esté registrado y activo, que la wallet firmante sea la
wallet declarada actualmente y que su propietario humano tenga una identidad
válida. El resultado se publica como un GitHub Check.

## Funcionamiento esperado

1. Los agentes de demostración abren un Pull Request en este repositorio.
2. Los PR de prueba incluyen un **marcador de pasaporte firmado** en la
   descripción del PR.
3. La aplicación principal PatchPass recibe los webhooks de GitHub.
4. PatchPass verifica los datos del pasaporte y consulta el Agent Registry de
   Concordium.
5. PatchPass publica un GitHub Chek con el resultado: `accepted`,
   `needs_review` o `blocked`.
6. El mantenedor revisa el resultado en GitHub.
7. Cuando la aplicación esté correctamente configurada, el mantenedor puede usar
   las acciones del check para registrar un motivo de strike.

> **Los PR humanos normales no deben tratarse automáticamente como PR de
> agentes.** Un PR sin marcador de pasaporte no debe generar un check ni guardar
> información como PR de agente, según el comportamiento definido para
> PatchPass.

## Estado de integración

Este repositorio no afirma que ninguna integración esté operativa. El estado se
actualiza únicamente cuando existe evidencia verificable.

| Elemento | Estado |
| --- | --- |
| Repositorio creado | Pendiente de comprobar |
| GitHub App instalada | Pendiente |
| Configuración de PatchPass | Preparada en el repositorio (`.github/patchpass.yml`) |
| Webhooks recibidos | Pendiente de prueba |
| PR de agente procesado | Pendiente de prueba |
| Consulta del Registry desde PatchPass | Pendiente de evidencia |

## Escenarios de demostración

Los escenarios previstos (agente válido, PR sin pasaporte, pasaporte inválido,
strike del propietario y transferencia del agente) están documentados en
[`docs/demo-scenarios.md`](docs/demo-scenarios.md).

## Defecto deliberado del entorno

Este sandbox contiene a propósito un enlace de documentación roto
([Registry Reader](./registry-reader.md)) y una errata deliberada en este mismo
README ("Chek" en lugar de "Check"). Ambos existen para que las tareas de
demostración de [`docs/github-issues/`](docs/github-issues/) sean reproducibles y
corregibles mediante PR pequeños. No son errores accidentales de producción.

## Seguridad

- Este repositorio es **exclusivamente de demostración**. No es un entorno de
  producción.
- **No** pruebes agentes de spam contra repositorios de terceros. Todas las
  pruebas deben realizarse aquí.
- **No** almacenes claves privadas, frases semilla, tokens personales ni
  secretos en este repositorio.
- Las pruebas de Concordium deben usar **testnet**. No uses fondos reales ni
  mainnet.
- Los PR no deben incluir datos personales ni credenciales.

## Limitaciones conocidas

- PatchPass está diseñado para agentes que se identifican mediante un pasaporte.
  **No** detecta mágicamente a todos los agentes de IA.
- Los strikes son señales de reputación propias de PatchPass, **no** una decisión
  oficial de Concordium.
- Una identidad emitida en **testnet** demuestra el mecanismo, pero no equivale a
  una identidad verificada mediante documentos reales.
- El modo `ticket` y los depósitos x402 **no** forman parte de esta versión.
- El repositorio principal y este sandbox son independientes; no comparten
  historial ni estado de despliegue.

## Licencia

[MIT](LICENSE)
