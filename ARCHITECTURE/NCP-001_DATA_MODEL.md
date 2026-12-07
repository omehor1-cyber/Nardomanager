# NCP-001 — Data Model

**Identificador:** NCP-001-DM  
**Versão:** 0.3-DRAFT  
**Estado:** REVISÃO TÉCNICA — PENDENTE DE APROVAÇÃO  
**Vinculação:** NCP-001  
**Base deliberativa:** NCP-001-CR-DECISION-001  
**Referência anterior:** NCP-001-DM v0.2-DRAFT  
**Data:** 07/12/2026

---

## 1. Objetivo

Definir a estrutura interna dos registros utilizados pelo NCP-001, incorporando as deliberações CR-01 a CR-05 e formalizando os requisitos de consistência entre registros.

Esta versão amplia a especificação das referências internas, das dependências entre ações e das condições de autorização, preservando a distinção entre estrutura documental, validação semântica e verificação operacional.

As decisões incorporadas nesta versão incluem:

- criação de uma coleção própria `resolution_records`;
- definição de `artifact_refs` como referências externas identificadas por URI.

## 2. Convenções gerais

- Identificadores devem ser únicos dentro do pacote.
- Campos obrigatórios não podem ser omitidos.
- Valores desconhecidos devem ser explicitamente representados, conforme o tipo de campo e as regras aplicáveis.
- Datas e horários devem utilizar ISO 8601 em UTC, terminando em `Z`.
- Registros históricos não devem ser sobrescritos silenciosamente.
- Estados propostos não devem ser apresentados como aprovados.
- Referências internas devem apontar para registros existentes.
- Referências devem respeitar o tipo de registro de destino.
- A existência de uma referência não comprova, isoladamente, sua validade semântica.
- Falhas de referência não devem ser corrigidas ou ignoradas automaticamente.
- A validação deverá distinguir erros estruturais, referenciais e semânticos.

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

- `confirmed` exige ao menos uma referência de evidência válida.
- `partially_confirmed` exige ao menos uma referência de evidência válida.
- `unknown` não pode ser apresentado como confirmação.
- `superseded` indica que o estado foi substituído por outro registro.
- Cada elemento de `evidence_refs` deverá corresponder a um `evidence_id` existente.
- A existência da evidência não comprova automaticamente sua suficiência ou pertinência.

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

Regras:

- Cada `decision_id` deverá ser único dentro do pacote.
- Cada elemento de `evidence_refs` deverá apontar para um `evidence_id` existente.
- Uma decisão com status `approved` deverá conter `authorization_ref` válido.
- A autorização referenciada deverá existir em `authorization_status.records`.
- A autorização deverá estar no estado `approved`.
- O escopo da autorização deverá ser compatível com a decisão correspondente.
- Uma autorização revogada não poderá sustentar novas transições críticas.

A existência de uma autorização não será considerada suficiente sem a verificação de seu estado e escopo.

## 5. contributions

Lista de contribuições dos participantes.

Cada elemento contém:

- `contribution_id`: identificador único.
- `participant`: participante ou agente.
- `role`: função exercida.
- `description`: contribuição realizada.
- `artifact_refs`: referências URI dos artefatos relacionados.
- `timestamp_utc`: data e hora.

Regras:

- Cada `contribution_id` deverá ser único dentro do pacote.
- Uma contribuição não equivale automaticamente a decisão aprovada, autorização ou validação.
- Cada elemento de `artifact_refs` deverá ser uma URI absoluta sintaticamente válida.
- As referências deverão identificar os artefatos relacionados à contribuição.
- A existência de uma URI não comprova que o recurso esteja disponível, acessível ou íntegro.
- A verificação de disponibilidade e integridade do artefato será realizada por componente específico.

As referências URI não deverão ser interpretadas como identificadores de registros internos do NCP-001.

## 6. evidence

Lista de evidências.

Cada elemento contém:

- `evidence_id`: identificador único.
- `classification`: observed, demonstrated ou unknown.
- `description`: descrição da evidência.
- `source`: origem identificável.
- `artifact_hash`: hash do artefato, quando aplicável.
- `artifact_hash_algorithm`: algoritmo utilizado, quando `artifact_hash` estiver presente.
- `timestamp_utc`: data e hora.
- `limitations`: limitações da evidência.

Regras:

- Cada `evidence_id` deverá ser único dentro do pacote.
- Evidência ausente não pode ser tratada como confirmação.
- A classificação
