# NCP-001 — Schema Review

**Identificador:** NCP-001-SR  
**Versão:** 0.2-DRAFT  
**Estado:** REVISÃO TÉCNICA — VALIDAÇÃO LOCAL PARCIAL  
**Objeto:** `NCP-001_SCHEMA.json` v0.2  
**Referência:** `NCP-001_DATA_MODEL.md` v0.2  
**Data de atualização:** 07/12/2026

---

## 1. Objetivo

Registrar os resultados da revisão técnica do JSON Schema do protocolo NCP-001, incluindo:

- diferenças identificadas na revisão preliminar;
- decisões posteriores sobre os ajustes propostos;
- verificações estruturais e comportamentais realizadas;
- limitações do JSON Schema;
- pendências para validação integral do protocolo.

Este documento distingue expressamente análise estática, deliberação humana, execução de testes e validação técnica. Uma etapa não será considerada concluída apenas porque outra foi realizada.

## 2. Verificações estruturais preliminares

Na revisão inicial do Schema foram identificados os seguintes controles:

- Enumerações explícitas para os estados.
- Autorização exigida estruturalmente em decisões `approved`.
- Evidências exigidas em estados `confirmed` e `partially_confirmed`.
- Evidência de conclusão exigida em ações `completed`.
- Registro de resolução exigido em divergências `resolved`.
- Separação do objeto de integridade.

Essas observações correspondem à análise estrutural preliminar e não constituem, isoladamente, comprovação de conformidade integral.

## 3. Não conformidades identificadas e decisões posteriores

### SR-01 — Timestamp de evidência

**Achado original:**

O modelo de dados define `timestamp_utc` como campo obrigatório de `evidence`, mas o Schema v0.2 inicialmente não o incluía na lista `required`.

**Decisão:** aprovado tornar `timestamp_utc` obrigatório em cada registro de `evidence`.

**Verificação local:** aprovada. Os testes comportamentais confirmaram a rejeição de uma evidência sem `timestamp_utc`.

**Limite:** ainda são necessários testes específicos de valores inválidos, datas malformadas e restrição efetiva a UTC.

### SR-02 — Identificação do algoritmo de artifact_hash

**Achado original:**

O campo `artifact_hash` aceita 64 caracteres hexadecimais, mas não identifica explicitamente o algoritmo utilizado.

**Decisão:** aprovado acrescentar `artifact_hash_algorithm`, com valor fixo `SHA-256`.

**Verificação local:** aprovada. Os testes confirmaram:

- rejeição de hash sem algoritmo;
- rejeição de algoritmo sem hash;
- rejeição de algoritmo diferente de `SHA-256`;
- aceitação da combinação de hash e algoritmo corretos.

**Limite:** os testes verificaram a estrutura e a dependência entre os campos, não o cálculo criptográfico ou a correspondência entre o hash declarado e o conteúdo real do artefato.

### SR-03 — Referências entre registros

O Schema não comprova, por si só, que:

- `authorization_ref` aponta para `authorization_id` existente;
- `evidence_refs` aponta para `evidence_id` existente;
- `completion_evidence` aponta para evidência existente;
- `resolution_record` aponta para registro existente.

**Tratamento previsto:** implementar validação semântica específica.

**Estado:** PENDENTE.

### SR-04 — Unicidade de identificadores

O Schema não garante a unicidade de `decision_id`, `evidence_id`, `authorization_id` e outros identificadores dentro de suas respectivas coleções.

**Tratamento previsto:** implementar verificação de unicidade no validador semântico.

**Estado:** PENDENTE.

### SR-05 — Formato de datas

A validação de `format=date-time` depende do suporte e da configuração do validador.

**Tratamento previsto:**

- habilitar explicitamente a verificação de formatos;
- testar datas válidas e inválidas;
- verificar a aceitação de timestamps UTC;
- verificar a rejeição de valores que não atendam à política UTC definida pelo protocolo.

**Estado:** PARCIALMENTE VERIFICADO. O ambiente de teste utilizou `FORMAT_CHECKER`, mas ainda não foi executada uma bateria específica de casos positivos e negativos para datas.

## 4. Limites do JSON Schema

O JSON Schema não será considerado responsável por:

- verificar a existência real de documentos externos;
- verificar compatibilidade entre escopo autorizado e operação;
- comprovar a autoridade de um participante;
- calcular ou verificar hashes de artefatos;
- detectar chaves duplicadas durante a leitura de JSON;
- garantir referências cruzadas entre coleções independentes;
- substituir controles operacionais e de governança.

Essas verificações pertencem a componentes adicionais do protocolo.

## 5. Registro de validação local — 06 e 07/12/2026

Após as deliberações sobre SR-01 e SR-02, foram realizadas validações locais da cópia de `NCP-001_SCHEMA.json`.

### 5.1 Ambiente

- Sistema: Windows / PowerShell
- Python: 3.12.10
- Biblioteca: `jsonschema` 4.26.0
- Dialeto: JSON Schema Draft 2020-12

### 5.2 Verificações estruturais — 06/12/2026 e 07/12/2026

| Verificação | Resultado |
|---|---|
| Leitura sintática do JSON | APROVADA |
| Identificação do Draft 2020-12 | CONFIRMADA |
| `Draft202012Validator.check_schema` | APROVADA |

As verificações estruturais foram repetidas em 07/12/2026 na cópia local atual do Schema.

### 5.3 Testes comportamentais — 06/12/2026

Foram executados seis testes sobre o subschema `evidence.items`, com acesso às definições referenciadas na raiz do Schema.

| Teste | Resultado esperado | Resultado |
|---|---|---|
| Evidência válida com timestamp | Aceitação | PASSOU |
| Timestamp ausente | Rejeição | PASSOU |
| Hash sem algoritmo | Rejeição | PASSOU |
| Algoritmo sem hash | Rejeição | PASSOU |
| Algoritmo diferente de SHA-256 | Rejeição | PASSOU |
| Hash e algoritmo SHA-256 corretos | Aceitação | PASSOU |

**Resultado: 6 de 6 testes passaram.**

### 5.4 Interpretação dos resultados

Os testes de 06/12/2026 confirmaram, na cópia local examinada, o comportamento estrutural esperado para:

- SR-01: obrigatoriedade de `timestamp_utc` em cada evidência;
- SR-02: associação obrigatória entre `artifact_hash` e `artifact_hash_algorithm`, com algoritmo fixado em `SHA-256`.

A validação comportamental foi limitada ao subschema de evidências. Não representa validação de instâncias completas do NCP-001 nem comprovação de conformidade integral do protocolo.

### 5.5 Reexecução dos testes comportamentais — 07/12/2026

Em 07/12/2026 foi realizada nova execução dos seis testes comportamentais, utilizando a cópia local atual do Schema.

**Ambiente de execução:**

- Sistema: Windows / PowerShell
- Python: 3.12.10
- Biblioteca `jsonschema`: 4.26.0
- Arquivo validado: `NCP-001_SCHEMA.json`
- Script temporário: `Documents/test_ncp001.py`

**Escopo:** repetição dos seis testes comportamentais relativos às decisões SR-01 e SR-02, utilizando o subschema `evidence.items` e as definições referenciadas na raiz do Schema.

**Resultados:**

| Teste | Resultado |
|---|---|
| Timestamp válido | PASSOU |
| Ausência de timestamp | PASSOU — rejeição esperada |
| Hash sem algoritmo | PASSOU — rejeição esperada |
| Algoritmo sem hash | PASSOU — rejeição esperada |
| Algoritmo diferente de SHA-256 | PASSOU — rejeição esperada |
| Declaração de hash com SHA-256 | PASSOU |

**Resultado consolidado: 6/6 PASSOU.**

Os testes confirmaram novamente o comportamento esperado das regras SR-01 e SR-02 no subschema `evidence.items`.

**Limitações:** esta execução não comprova a validação de instâncias completas do Schema, a integridade criptográfica real dos artefatos, nem a conclusão das verificações SR-03, SR-04 e SR-05.

O script utilizado é temporário e não integra o artefato oficial do NCP-001.

## 6. Pendências técnicas

Permanecem necessárias as seguintes atividades:

1. Implementar e testar a validação semântica de referências entre registros — SR-03.
2. Implementar e testar a unicidade dos identificadores — SR-04.
3. Completar os testes de datas e restrição UTC — SR-05.
4. Implementar leitura estrita de JSON com detecção de chaves duplicadas.
5. Executar testes positivos e negativos de instâncias completas do Schema.
6. Verificar a integridade criptográfica dos artefatos e a interoperabilidade dos componentes.
7. Realizar nova revisão cruzada após a conclusão das etapas aplicáveis.

## 7. Estado atualizado

**Estado:** VALIDAÇÃO LOCAL PARCIAL — SR-01 E SR-02 VERIFICADOS.

Os resultados documentados neste registro correspondem às validações estruturais realizadas em 06/12/2026 e 07/12/2026 e aos testes comportamentais realizados nessas mesmas datas.

A validação confirma os comportamentos testados no subschema de evidências e a validade estrutural do Schema contra o meta-schema Draft 2020-12.

Não comprova:

- validação integral de instâncias completas;
- conclusão de SR-03, SR-04 ou SR-05;
- verificação criptográfica dos artefatos;
- publicação desta revisão no repositório remoto;
- aprovação normativa integral;
- congelamento técnico do NCP-001.

## 8. Encerramento

A revisão preliminar permanece documentada neste arquivo, juntamente com as decisões posteriores e os resultados de validação local.

O NCP-001 continua em revisão técnica. A conclusão dos testes parciais de SR-01 e SR-02 não encerra as demais verificações nem substitui a aprovação formal e o congelamento técnico.

Qualquer declaração posterior de conformidade deverá estar apoiada em evidências verificáveis, resultados reproduzíveis e registro formal das deliberações aplicáveis.
