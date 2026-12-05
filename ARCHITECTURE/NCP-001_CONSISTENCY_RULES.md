
# NCP-001 — Consistency Rules

**Identificador:** NCP-001-CR
**Versão:** 0.1-DRAFT
**Estado:** PROPOSTA TÉCNICA — PENDENTE DE REVISÃO

## 1. Objetivo

Definir regras de consistência entre os campos do NCP-001.

## 2. Estado confirmado

O campo confirmed_state.status deverá distinguir:

- proposed
- confirmed
- partially_confirmed
- unknown
- superseded

O estado confirmed somente poderá ser utilizado quando houver evidência verificável.

## 3. Classificação das evidências

O campo evidence.classification deverá aceitar:

- observed: informação diretamente registrada ou observada.
- demonstrated: informação sustentada por demonstração reproduzível.
- unknown: informação ainda não estabelecida.

A classificação não poderá ser elevada sem evidência adicional.

## 4. Decisões

O campo decisions.status deverá aceitar:

- proposed
- approved
- rejected
- superseded

Uma decisão approved deverá possuir:
- autoridade identificada;
- escopo explícito;
- registro de autorização verificável;
- timestamp válido.

Sem esses elementos, a decisão não poderá ser considerada aprovada.

## 5. Contribuições

Uma contribuição documenta participação.

A existência de uma contribuição não implica:
- aprovação;
- autorização;
- validação;
- consenso.

## 6. Divergências

O estado de uma divergência deverá aceitar:

- open
- resolved
- unresolved

Uma divergência resolved deverá apontar para um registro de resolução.

A ausência de consenso não constitui falha do protocolo.

## 7. Ações pendentes

O estado deverá aceitar:

- open
- in_progress
- blocked
- completed

Uma ação completed deverá conter completion_evidence verificável.

## 8. Autorizações

O estado de autorização deverá aceitar:

- not_requested
- pending
- approved
- rejected
- revoked

A ausência de autorização será interpretada como ausência de permissão.

Uma autorização revoked não poderá sustentar novas transições críticas.

## 9. Integridade

Os hashes deverão ser calculados sobre a representação canônica RFC 8785 do payload sem o campo integrity.

O validador deverá rejeitar:
- hashes ausentes;
- hashes inválidos;
- chaves duplicadas;
- timestamps inválidos;
- divergência entre o conteúdo e os hashes calculados.

## 10. Falha segura

Qualquer inconsistência crítica deverá resultar em estado não verificado.

O protocolo não deverá converter ausência de evidência em aprovação ou confirmação.

## 11. Estado deste documento

Estas regras são propostas técnicas e dependem de revisão e aprovação humana.

Não representam implementação ou validação operacional.
