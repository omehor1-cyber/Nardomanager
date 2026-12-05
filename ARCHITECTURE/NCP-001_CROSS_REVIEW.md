
# NCP-001 — Cross-Document Review

**Identificador:** NCP-001-CRR
**Versão:** 0.1
**Estado:** DRAFT — PENDENTE DE DELIBERAÇÃO HUMANA
**Escopo:** Revisão cruzada dos quatro artefatos documentais do NCP-001.

## 1. Documentos examinados

1. NCP-001_SPECIFICATION.md
2. NCP-001_SCHEMA.json
3. NCP-001_DATA_MODEL.md
4. NCP-001_CONSISTENCY_RULES.md

## 2. Resultado preliminar

A estrutura documental apresenta coerência conceitual geral, mas ainda existem lacunas entre as regras normativas, o modelo de dados e o schema.

Esta revisão é preliminar e baseada nas versões de trabalho descritas durante a elaboração. Não constitui inspeção independente do conteúdo publicado no repositório.

## 3. Não conformidades e propostas

### CR-01 — Enumerações não formalizadas no schema

**Constatação:** os estados definidos nas regras de consistência não estão formalizados no JSON Schema inicial.

**Proposta:** utilizar enumerações explícitas para todos os campos de estado.

**Prioridade:** alta.

### CR-02 — Rastreabilidade de decisões aprovadas

**Constatação:** o modelo não estabelece uma ligação individual e inequívoca entre cada decisão aprovada e sua autorização.

**Proposta:** acrescentar authorization_ref a cada decisão aprovada e exigir que a referência corresponda a um registro de autorização verificável.

**Prioridade:** crítica.

### CR-03 — Evidência do estado confirmado

**Constatação:** confirmed_state exige evidência, mas não possui referência explícita a ela.

**Proposta:** acrescentar evidence_refs ao objeto confirmed_state.

**Prioridade:** alta.

### CR-04 — Multiplicidade de autorizações

**Constatação:** um único registro global de autorização pode não representar decisões com autoridades, escopos ou estados diferentes.

**Proposta:** preservar authorization_status como campo superior e definir nele uma coleção de registros de autorização identificáveis.

Cada registro deverá conter:
- authorization_id;
- state;
- authority;
- scope;
- timestamp_utc;
- authorization_ref.

**Prioridade:** crítica.

### CR-05 — Separação entre validação estrutural e criptográfica

**Constatação:** o JSON Schema não comprova a correção dos hashes nem a aplicação efetiva da canonicalização RFC 8785.

**Proposta:** separar:
- validação sintática do JSON;
- validação estrutural pelo JSON Schema;
- validação semântica e de referências;
- canonicalização RFC 8785;
- verificação SHA-256 e SHA3-256.

**Prioridade:** crítica.

## 4. Regras de falha segura

O protocolo deverá rejeitar ou classificar como não verificado qualquer pacote que apresente:

- decisão aprovada sem autorização verificável;
- estado confirmado sem evidência correspondente;
- ação concluída sem evidência de conclusão;
- referência a registro inexistente;
- enumeração não permitida;
- inconsistência entre conteúdo e hashes;
- ausência de autorização para transição crítica.

## 5. Pendências

1. Deliberação humana sobre CR-01 a CR-05.
2. Revisão dos quatro documentos originais.
3. Atualização do modelo de dados.
4. Atualização do JSON Schema.
5. Testes estruturais e semânticos.
6. Implementação do validador criptográfico.

## 6. Limites desta revisão

Este documento não declara os problemas corrigidos.

Não representa aprovação normativa, implementação, teste operacional ou congelamento técnico.

As propostas permanecem sujeitas à deliberação humana.
