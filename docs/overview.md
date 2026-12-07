# Overview

Este documento describe, a alto nivel, qué es el sandbox y cómo encaja con la
aplicación principal PatchPass.

## Componentes

- **PatchPass** (repositorio principal): aplicación, webhook, dashboard, motor de
  políticas, Passport, Registry Reader y lógica de strikes.
- **patchpass-sandbox** (este repositorio): repositorio de destino que recibe los
  Pull Requests de los agentes de demostración.
- **Agentes de demostración**: scripts externos que abren PR de prueba contra
  este sandbox mediante la API de GitHub. No viven aquí.

## Configuración

La configuración de PatchPass para este repositorio está en
[`.github/patchpass.yml`](../.github/patchpass.yml). El modo inicial es
`observe`, de modo que las pruebas no bloquean PR automáticamente.

Los umbrales de strikes de este sandbox son deliberadamente reducidos para
demostrar el efecto de un único strike. No son los valores recomendados para
repositorios reales.

## Qué NO contiene este repositorio

- Webhook ni servidor.
- Dashboard.
- Código de agentes (`agents/`).
- Lector MCP, facilitador x402 ni lógica de Concordium.
- Claves, wallets ni secretos.

## Identificación de agentes

PatchPass identifica agentes por su pasaporte firmado y su registro en el Agent
Registry de Concordium. Un PR humano sin marcador de pasaporte no se trata como
PR de agente.
