
# NCP-001 — Schema Review

**Identificador:** NCP-001-SR
**Versão:** 0.1-DRAFT
**Estado:** REVISÃO TÉCNICA PRELIMINAR
**Objeto:** NCP-001_SCHEMA.json v0.2
**Referência:** NCP-001_DATA_MODEL.md v0.2

## 1. Objetivo

Registrar diferenças e limitações identificadas na revisão estática do JSON Schema v0.2.

Esta revisão não representa execução de testes automatizados.

## 2. Verificações estruturais

Foram identificados os seguintes controles:

- Enumerações explícitas para os estados.
- Autorização exigida estruturalmente em decisões approved.
- Evidências exigidas em estados confirmed e partially_confirmed.
- Evidência de conclusão exigida em ações completed.
- Registro de resolução exigido em divergências resolved.
- Separação do objeto de integridade.

## 3. Não conformidades e ajustes necessários

### SR-01 — Timestamp de evidência

O modelo de dados define timestamp_utc como campo obrigatório de evidence.

O schema v0.2 não o inclui na lista required.

**Correção:** tornar timestamp_utc obrigatório em cada registro de evidence.

### SR-02 — Identificação do algoritmo de artifact_hash

O campo artifact_hash aceita 64 caracteres hexadecimais, mas não identifica explicitamente o algoritmo utilizado.

**Correção proposta:** acrescentar artifact_hash_algorithm, com enumeração explícita. A primeira versão poderá aceitar SHA-256 e SHA3-256.

### SR-03 — Referências entre registros

O schema não comprova que:
- authorization_ref aponta para authorization_id existente;
- evidence_refs aponta para evidence_id existente;
- completion_evidence aponta para evidência existente;
- resolution_record aponta para registro existente.

**Correção:** implementar validação semântica específica.

### SR-04 — Unicidade de identificadores

O schema não garante a unicidade de decision_id, evidence_id, authorization_id e outros identificadores dentro de suas respectivas coleções.

**Correção:** implementar verificação de unicidade no validador semântico.

### SR-05 — Formato de datas

A validação de format=date-time depende do suporte e da configuração do validador.

**Correção:** habilitar explicitamente a asserção de formatos e testar datas válidas e inválidas, sempre em UTC.

## 4. Limites do JSON Schema

O JSON Schema não será considerado responsável por:
- verificar a existência real de documentos externos;
- verificar compatibilidade entre escopo autorizado e operação;
- comprovar a autoridade de um participante;
- calcular ou verificar hashes;
- detectar chaves duplicadas durante a leitura de JSON.

Essas verificações pertencem a componentes adicionais.

## 5. Pendências

1. Corrigir SR-01 e SR-02 no modelo e no schema.
2. Definir o comportamento semântico de SR-03 e SR-04.
3. Definir e testar a validação de datas de SR-05.
4. Executar testes positivos e negativos do schema corrigido.
5. Realizar nova revisão cruzada.

## 6. Estado

Revisão preliminar registrada.

Não representa conformidade integral, implementação, aprovação normativa ou congelamento técnico.
