
# NCP-001 — Data Model

**Identificador:** NCP-001-DM  
**Versão:** 0.1-DRAFT  
**Estado:** PROPOSTA TÉCNICA — PENDENTE DE REVISÃO  
**Vinculação:** NCP-001

## 1. Objetivo

Definir a estrutura interna dos registros utilizados pelo NCP-001.

Este documento complementa a especificação e o JSON Schema. Não constitui aprovação normativa nem implementação do protocolo.

## 2. Convenções gerais

- Identificadores devem ser únicos dentro do pacote.
- Campos obrigatórios não podem ser omitidos.
- Valores desconhecidos devem ser explicitamente representados, nunca inventados.
- Datas e horários devem utilizar ISO 8601 em UTC, terminando em Z.
- Registros históricos não devem ser sobrescritos silenciosamente.
- Estados propostos não devem ser apresentados como aprovados.

## 3. confirmed_state

Objeto que descreve o estado confirmado do projeto ou investigação.

Campos propostos:

- `status`: estado geral.
- `summary`: descrição objetiva.
- `confirmed_at`: data da confirmação.
- `confirmed_by`: agente ou autoridade responsável.
- `limitations`: limitações conhecidas.

## 4. decisions

Lista de decisões registradas.

Cada elemento deve conter:

- `decision_id`: identificador único.
- `description`: conteúdo da decisão.
- `status`: proposed, approved, rejected ou superseded.
- `responsible`: autoridade responsável.
- `timestamp_utc`: data e hora.
- `evidence_refs`: referências às evidências relacionadas.

Uma decisão só pode ser marcada como approved quando houver autorização verificável.

## 5. contributions

Lista de contribuições dos participantes.

Cada elemento deve conter:

- `contribution_id`: identificador único.
- `participant`: participante ou agente.
- `role`: função exercida.
- `description`: contribuição realizada.
- `artifact_refs`: artefatos relacionados.
- `timestamp_utc`: data e hora.

Uma contribuição não equivale automaticamente a uma decisão aprovada.

## 6. evidence

Lista de evidências.

Cada elemento deve conter:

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

Cada elemento deve conter:

- `divergence_id`: identificador único.
- `subject`: assunto da divergência.
- `positions`: posições divergentes.
- `participants`: participantes envolvidos.
- `status`: open, resolved ou unresolved.
- `resolution_record`: referência à resolução, se existente.

A divergência não deve ser eliminada apenas para produzir consenso aparente.

## 8. pending_actions

Lista de ações pendentes.

Cada elemento deve conter:

- `action_id`: identificador único.
- `description`: ação necessária.
- `responsible`: responsável designado.
- `status`: open, in_progress, blocked ou completed.
- `dependencies`: dependências.
- `due_date`: prazo, quando definido.
- `completion_evidence`: evidência de conclusão, quando existente.

Uma ação concluída exige evidência verificável de conclusão.

## 9. authorization_status

Objeto de autorização.

Campos propostos:

- `state`: not_requested, pending, approved, rejected ou revoked.
- `authority`: autoridade competente.
- `scope`: escopo da autorização.
- `timestamp_utc`: data e hora.
- `authorization_ref`: referência ao registro comprobatório.

A ausência de autorização deve ser interpretada como ausência de permissão.

## 10. integrity

O objeto de integridade deverá conter:

- `canonicalization`: RFC8785.
- `hash_scope`: payload_without_integrity.
- `sha256`: hash SHA-256.
- `sha3_256`: hash SHA3-256.

Os hashes serão calculados sobre o payload canônico, excluindo integralmente o próprio objeto integrity.

A validação criptográfica será executada por componente específico, não apenas pelo JSON Schema.

## 11. Pendências técnicas

1. Revisar os tipos e campos com os participantes.
2. Definir formalmente os valores permitidos para cada enumeração.
3. Atualizar o JSON Schema com as estruturas internas.
4. Definir regras de consistência entre decisões, evidências e autorizações.
5. Implementar canonicalização RFC 8785.
6. Implementar geração e verificação dos hashes.
7. Criar testes negativos e positivos do validador.

## 12. Estado documental

Este modelo é uma proposta técnica.

Não autoriza transições críticas, não comprova integridade criptográfica e não substitui a aprovação humana.
