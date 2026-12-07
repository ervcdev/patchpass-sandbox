# Demo Scenarios

Escenarios previstos para probar PatchPass contra este sandbox. Son
**expectativas de demostración**, no pruebas ejecutadas. No se simulan
transacciones reales ni se inventan resultados.

## Escenario A — Agente válido

Un agente registrado y activo abre un PR con un pasaporte válido, firmado por la
wallet actualmente declarada en el Agent Registry de Concordium.

**Resultado esperado:** `accepted`, siempre que el propietario tenga identidad
válida y no tenga strikes que alteren su estado.

**Evidencia a recoger:** URL del PR, URL del GitHub Check, modo activo
(`observe` o `verified-owner`) y referencia de la consulta al Registry.

## Escenario B — Agente sin pasaporte

Un PR normal no incluye el marcador de pasaporte en la descripción.

**Resultado esperado:** PatchPass lo ignora. No crea un check ni almacena
información de ese PR como PR de agente.

**Evidencia a recoger:** URL del PR y ausencia de check asociado.

## Escenario C — Pasaporte inválido

El agente presenta un pasaporte manipulado, expirado o asociado a otro autor o
repositorio distinto del PR real.

**Resultado esperado:** PatchPass identifica el error y aplica la decisión
definida por su política (por ejemplo, `needs_review` o `blocked` según el modo).

**Evidencia a recoger:** URL del PR, URL del check y motivo reportado por
PatchPass.

## Escenario D — Strike del propietario

El mantenedor marca como spam un PR de prueba usando uno de los motivos
disponibles:

- `no_effect`
- `malicious`
- `off_topic`

El strike nace como **provisional** y tiene una ventana de disputa. Cuando
corresponda, se firma y se ancla el hash de su registro en Concordium.

**Resultado esperado:** el estado del propietario se actualiza y afecta a los
siguientes PR según los umbrales configurados. Los strikes pertenecen al
propietario, no a la dirección del agente.

**Evidencia a recoger:** URL del PR, motivo del strike, estado del registro y,
si existe, hash/transacción real verificada.

## Escenario E — Transferencia del agente

Se transfiere el NFT del agente en Concordium. El Registry deja de mostrar la
wallet declarada anteriormente.

**Resultado esperado:** el antiguo pasaporte deja de ser válido porque la wallet
firmante ya no coincide con la wallet actualmente declarada.

**Evidencia a recoger:** referencia de la transferencia en testnet, estado del
Registry y URL del check del PR afectado.

## Notas

- Todos los escenarios usan Concordium **testnet**. Sin mainnet ni fondos reales.
- No se declara ningún escenario como "ejecutado" hasta disponer de URLs y
  evidencia real.
- Las transacciones solo se consideran confirmadas tras verificar su resultado
  real en la red.
