
# NCP-001 — Data Model

**Identificador:** NCP-001-DM
**Versão:** 0.2-DRAFT
**Estado:** REVISÃO TÉCNICA — PENDENTE DE APROVAÇÃO
**Vinculação:** NCP-001
**Base deliberativa:** NCP-001-CR-DECISION-001

## 1. Objetivo

Definir a estrutura interna dos registros utilizados pelo NCP-001, incorporando as deliberações CR-01 a CR-05.

## 2. Convenções gerais

- Identificadores devem ser únicos dentro do pacote.
- Campos obrigatórios não podem ser omitidos.
- Valores desconhecidos devem ser explicitamente representados.
- Datas e horários devem utilizar ISO 8601 em UTC, terminando em Z.
- Registros históricos não devem ser sobrescritos silenciosamente.
- Estados propostos não devem ser apresentados como aprovados.
- Referências internas devem apontar para registros existentes.

## 3. confirmed_state

Objeto que descreve o estado confirmado do projeto ou investigação.

Campos:

- `status`: proposed, confirmed, partially_confirmed, unknown ou superseded.
- `summary`: descrição objetiva.
- `confirmed_at`: data da confirmação, quando aplicável.
- `confirmed_by`: autoridade ou agente responsável.
- `evidence_refs`: identificadores das evidências relacionadas.
- `limitations`: limitações conhecidas.

Regras:

- confirmed exige ao menos uma referência de evidência.
- partially_confirmed exige ao menos uma referência de evidência.
- unknown não pode ser apresentado como confirmação.
- superseded indica que o estado foi substituído por outro registro.

## 4. decisions

Lista de decisões registradas.

Cada elemento contém:

- `decision_id`: identificador único.
- `description`: conteúdo da decisão.
- `status`: proposed, approved, rejected ou superseded.
- `responsible`: autoridade responsável.
- `timestamp_utc`: data e hora.
- `evidence_refs`: referências às evidências relacionadas.
- `authorization_ref`: identificador da autorização correspondente.

Regra crítica:

Uma decisão com status approved deverá conter authorization_ref válido, correspondente a um registro existente em authorization_status.records.

## 5. contributions

Lista de contribuições dos participantes.

Cada elemento contém:

- `contribution_id`: identificador único.
- `participant`: participante ou agente.
- `role`: função exercida.
- `description`: contribuição realizada.
- `artifact_refs`: artefatos relacionados.
- `timestamp_utc`: data e hora.

Uma contribuição não equivale automaticamente a decisão aprovada, autorização ou validação.

## 6. evidence

Lista de evidências.

Cada elemento contém:

- `evidence_id`: identificador único.
- `classification`: observed, demonstrated ou unknown.
- `description`: descrição da evidência.
- `source`: origem identificável.
- `artifact_hash`: hash do artefato, quando aplicável.
- `timestamp_utc`: data e hora.
- `limitations`: limitações da evidência.

Evidência ausente não pode ser tratada como confirmação.

## 7. preserved_divergences

Lista de divergências preservadas.

Cada elemento contém:

- `divergence_id`: identificador único.
- `subject`: assunto da divergência.
- `positions`: posições divergentes.
- `participants`: participantes envolvidos.
- `status`: open, resolved ou unresolved.
- `resolution_record`: referência à resolução, se existente.

Uma divergência resolved deverá apontar para um registro de resolução.

A ausência de consenso não constitui falha do protocolo.

## 8. pending_actions

Lista de ações pendentes.

Cada elemento contém:

- `action_id`: identificador único.
- `description`: ação necessária.
- `responsible`: responsável designado.
- `status`: open, in_progress, blocked ou completed.
- `dependencies`: dependências.
- `due_date`: prazo, quando definido.
- `completion_evidence`: evidência de conclusão, quando existente.

Uma ação completed exige evidência verificável de conclusão.

## 9. authorization_status

Objeto que mantém os registros de autorização.

Estrutura:

- `records`: coleção de autorizações.

Cada registro contém:

- `authorization_id`: identificador único.
- `state`: not_requested, pending, approved, rejected ou revoked.
- `authority`: autoridade competente.
- `scope`: escopo delimitado da autorização.
- `timestamp_utc`: data e hora.
- `record_ref`: referência ao documento ou registro comprobatório.

Regras:

- Cada autorização deverá possuir identificador próprio.
- Uma autorização deverá ser compatível com o escopo da decisão correspondente.
- Uma autorização revoked não poderá sustentar novas transições críticas.
- A ausência de autorização será interpretada como ausência de permissão.
- Decisões approved deverão apontar para uma autorização existente e válida.

## 10. integrity

O objeto de integridade deverá conter:

- `canonicalization`: RFC8785.
- `hash_scope`: payload_without_integrity.
- `sha256`: hash SHA-256.
- `sha3_256`: hash SHA3-256.

Os hashes serão calculados sobre o payload canônico, excluindo integralmente o próprio objeto integrity.

A verificação criptográfica será executada por componente específico.

## 11. Referências e consistência

O validador deverá verificar:

1. Unicidade dos identificadores.
2. Existência de referências internas.
3. Correspondência entre decisões aprovadas e autorizações.
4. Existência de evidências para estados confirmados.
5. Existência de evidência de conclusão para ações completed.
6. Compatibilidade entre o escopo autorizado e a operação pretendida.

O JSON Schema verificará a estrutura. As referências entre registros e a compatibilidade semântica exigirão validação adicional.

## 12. Pendências técnicas

1. Atualizar o JSON Schema.
2. Formalizar as condições entre campos relacionados.
3. Implementar validação de referências.
4. Implementar canonicalização RFC 8785.
5. Implementar geração e verificação de hashes.
6. Criar testes positivos e negativos.

## 13. Estado documental

Esta versão incorpora as cinco propostas aceitas pela Direção Humana.

Permanece DRAFT, pendente de revisão e aprovação normativa.

Não representa implementação, validação operacional ou congelamento técnico.
