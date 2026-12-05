
# NCP-001 — NARDOMANAGER COMMUNICATION PROTOCOL

Identificador: NCP-001
Versão: 1.0
Estado: DRAFT — PENDING HUMAN APPROVAL

## 1. Objetivo

Estabelecer um protocolo estruturado, verificável
e versionado para intercâmbio de informações
entre participantes e agentes do Nardomanager.

## 2. Formato

- JSON estrito.
- Codificação UTF-8.
- Estrutura versionada.
- Campos obrigatórios definidos pelo esquema.
- Rejeição de chaves duplicadas.
- Timestamps UTC em formato ISO 8601.

## 3. Campos obrigatórios

1. protocol_version
2. project_id
3. investigation_id
4. timestamp_utc
5. artifact_versions
6. confirmed_state
7. decisions
8. contributions
9. evidence
10. preserved_divergences
11. pending_actions
12. authorization_status
13. integrity

## 4. Integridade criptográfica

A representação canônica deverá seguir RFC 8785.

Os algoritmos obrigatórios serão:

- SHA-256
- SHA3-256

Os hashes serão calculados sobre o payload
canônico, excluindo o próprio campo integrity.

## 5. Validação

O validador deverá verificar:

- Presença dos campos obrigatórios.
- Tipos e estruturas dos dados.
- Ausência de chaves duplicadas.
- Validade dos timestamps.
- Conformidade com RFC 8785.
- Correspondência dos hashes.
- Coerência das autorizações.

Hashes ausentes ou inválidos implicam
estado NÃO VERIFICADO.

## 6. Segurança institucional

Nenhuma mensagem poderá promover automaticamente
uma proposta a decisão aprovada.

A autoridade decisória permanece subordinada
ao NARDOMANAGER CHARTER.

Divergências devem ser preservadas.

Estados desconhecidos não podem ser inventados.

## 7. Implementação futura

- JSON Schema.
- Canonicalizador RFC 8785.
- Gerador de hashes.
- Validador independente.
- Testes positivos e negativos.
- Testes de interoperabilidade.

## 8. Estado

ESPECIFICAÇÃO EM ELABORAÇÃO.
PENDENTE DE APROVAÇÃO HUMANA.
NÃO IMPLEMENTADO.
NÃO VALIDADO.
NÃO CONGELADO.
