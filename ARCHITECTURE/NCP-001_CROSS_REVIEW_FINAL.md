# NCP-001 — CROSS REVIEW FINAL

**Identificador:** NCP-001-CR-FINAL  
**Protocolo:** NCP-001  
**Versões examinadas:**  
- NCP-001 Specification V1.0
- NCP-001 Data Model V0.2-DRAFT
- NCP-001 JSON Schema V0.2

**Estado:** TECHNICAL REVIEW — PENDING HUMAN DELIBERATION  
**Natureza:** Revisão documental cruzada  
**Efeito normativo:** Nenhuma alteração ou aprovação automática

---

## 1. Objetivo

Consolidar a revisão cruzada entre a especificação principal, o modelo de dados e o JSON Schema do NCP-001.

O objetivo é identificar:

- Divergências estruturais.
- Lacunas de especificação.
- Requisitos que dependem de validação externa ao JSON Schema.
- Critérios técnicos necessários para uma futura implementação verificável.

Esta revisão não representa aprovação normativa, implementação operacional ou congelamento técnico.

## 2. Documentos examinados

| Documento | Versão | Estado declarado |
|---|---|---|
| NCP-001 Specification | 1.0 | DRAFT — Pending Human Approval |
| NCP-001 Data Model | 0.2 | DRAFT — Pending Approval |
| NCP-001 JSON Schema | 0.2 | Subject to Review and Approval |

## 3. Resultados da revisão

### SR-01 — Obrigatoriedade de evidence.timestamp_utc

**Classificação:** DIVERGÊNCIA CONFIRMADA

O modelo de dados lista `timestamp_utc` entre os campos de cada registro de evidência.

A seção de convenções gerais determina que campos obrigatórios não podem ser omitidos.

Entretanto, o JSON Schema inclui `timestamp_utc` em `properties`, mas não em `required` dentro de `evidence.items`.

**Consequência:** o schema permite estruturalmente registros de evidência sem timestamp.

**Critério de aceitação proposto:**

Incluir `timestamp_utc` na lista `required` de `evidence.items`, mantendo sua definição atual em `properties`.

### SR-02 — Identificação do algoritmo de artifact_hash

**Classificação:** LACUNA DE ESPECIFICAÇÃO

O modelo de dados define `artifact_hash` como hash do artefato, quando aplicável.

O JSON Schema restringe o valor a uma string hexadecimal de 64 caracteres.

Nenhum dos documentos identifica explicitamente o algoritmo utilizado nesse campo.

A especificação principal determina SHA-256 e SHA3-256 para a integridade do envelope, mas não estende expressamente essa determinação aos hashes individuais dos artefatos.

**Critério de aceitação proposto:**

Deliberar se `artifact_hash` deverá:

1. Aceitar exclusivamente SHA-256;
2. Aceitar SHA-256 e SHA3-256, com identificação explícita do algoritmo;
3. Permitir outros algoritmos mediante extensão formal futura.

Nenhuma alteração deve ser aplicada antes da deliberação.

### SR-03 — Quantidade mínima de posições divergentes

**Classificação:** HARMONIZAÇÃO DOCUMENTAL

O JSON Schema exige pelo menos duas posições no campo `positions`, mediante `minItems: 2`.

O modelo de dados define `positions` como posições divergentes, mas não registra expressamente a quantidade mínima.

**Critério de aceitação proposto:**

Registrar no modelo de dados a exigência de pelo menos duas posições, caso a Direção Humana mantenha a restrição estrutural atual.

A ausência de consenso deverá continuar sendo preservada e não poderá ser interpretada como falha do protocolo.

### SR-04 — Validação estrita de timestamps

**Classificação:** REQUISITO DE VALIDAÇÃO TÉCNICA

A especificação principal exige validade dos timestamps.

O modelo de dados determina ISO 8601 em UTC, terminando em `Z`.

O schema utiliza `format: date-time` e `pattern: Z$`.

A aplicação efetiva da validação de `format` depende da configuração do validador utilizado.

**Critério de aceitação proposto:**

Definir testes explícitos para:

- Timestamp UTC válido.
- Timestamp sem sufixo `Z`.
- Timestamp com offset diferente de UTC.
- Data ou horário inválido.
- Formatos incompletos ou malformados.

O validador deverá rejeitar registros que não atendam à política temporal aprovada.

### SR-05 — Referências internas, unicidade e coerência semântica

**Classificação:** REQUISITO DE VALIDAÇÃO SEMÂNTICA

O modelo de dados determina a verificação de:

- Unicidade dos identificadores.
- Existência de referências internas.
- Correspondência entre decisões aprovadas e autorizações.
- Existência de evidências para estados confirmados.
- Evidência de conclusão para ações concluídas.
- Compatibilidade entre escopo autorizado e operação pretendida.

O JSON Schema verifica parte das condições estruturais, mas não garante sozinho a consistência das referências entre registros.

**Critério de aceitação proposto:**

Especificar uma camada de validação semântica independente, com testes positivos e negativos para todas as condições acima.

### SR-06 — Detecção de chaves JSON duplicadas

**Classificação:** REQUISITO DE PARSING

A especificação principal determina expressamente a rejeição de chaves duplicadas.

O JSON Schema não consegue garantir essa condição depois que o documento já foi convertido em uma estrutura de objetos, pois o tratamento de chaves duplicadas ocorre durante a leitura do JSON.

**Critério de aceitação proposto:**

Implementar detecção de chaves duplicadas durante o parsing, antes da validação estrutural.

A presença de uma chave duplicada deverá resultar em rejeição do documento.

## 4. Fluxo de validação proposto

A implementação futura deverá observar a seguinte sequência:

1. Recepção do documento JSON.
2. Verificação da codificação UTF-8.
3. Parsing estrito e detecção de chaves duplicadas.
4. Validação estrutural pelo JSON Schema.
5. Validação temporal.
6. Validação semântica das referências, identificadores e autorizações.
7. Canonicalização conforme RFC 8785.
8. Cálculo e verificação de SHA-256 e SHA3-256.
9. Classificação final do estado de verificação.

Hashes ausentes ou inválidos deverão resultar em estado NÃO VERIFICADO, conforme a especificação principal.

Nenhuma validação parcial deverá ser apresentada como validação integral.

## 5. Critérios de integridade institucional

A implementação deverá preservar:

- Separação entre contribuição e decisão aprovada.
- Autoridade decisória subordinada ao NARDOMANAGER CHARTER.
- Preservação de divergências.
- Representação explícita de estados desconhecidos.
- Proibição de promoção automática de propostas a decisões aprovadas.
- Rejeição de mensagens cuja integridade não possa ser verificada.

## 6. Quadro consolidado

| Identificador | Natureza | Ação proposta |
|---|---|---|
| SR-01 | Divergência confirmada | Corrigir o JSON Schema |
| SR-02 | Lacuna de especificação | Deliberação sobre algoritmo |
| SR-03 | Harmonização documental | Registrar quantidade mínima |
| SR-04 | Validação técnica | Definir e executar testes temporais |
| SR-05 | Validação semântica | Especificar verificações adicionais |
| SR-06 | Parsing | Implementar detecção de chaves duplicadas |

## 7. Limitações desta revisão

Esta revisão foi realizada por inspeção documental dos três conteúdos apresentados.

Não foram executados:

- Testes automatizados do JSON Schema.
- Testes de parsing.
- Testes de canonicalização RFC 8785.
- Cálculos ou verificações criptográficas.
- Testes de interoperabilidade.
- Validação operacional do protocolo.

As classificações deste documento representam conclusões da revisão documental, não resultados de execução.

## 8. Estado e encaminhamento

**Estado:** TECHNICAL REVIEW COMPLETED — PENDING HUMAN DELIBERATION.

A revisão consolida seis pontos para avaliação.

Nenhum dos seis pontos está automaticamente aprovado como alteração normativa.

A próxima etapa será a apreciação humana das propostas, seguida, se autorizada, da preparação das revisões documentais correspondentes.

O NCP-001 permanece:

- DRAFT.
- NÃO IMPLEMENTADO.
- NÃO VALIDADO OPERACIONALMENTE.
- NÃO CONGELADO.
- PENDENTE DE APROVAÇÃO HUMANA.

---

**Registro de governança:** este documento não substitui a especificação principal, o modelo de dados ou o JSON Schema. É um registro de revisão cruzada e deve permanecer preservado como artefato independente.
