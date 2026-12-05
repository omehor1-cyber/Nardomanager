NARDOMANAGER CHARTER V1.0-R1

Identificador: NMC-CHARTER-001
Versão: 1.0-R1
Estado: APROVADO PELA DIREÇÃO HUMANA — PENDENTE DE CONGELAMENTO TÉCNICO
Natureza: Revisão arquitetural colaborativa
Participantes fundadores: Direção Humana, Gemini e ChatGPT

---

1. Propósito

O Nardomanager é um ecossistema colaborativo destinado a coordenar inteligências artificiais, agentes especializados, ferramentas, dados e processos de investigação.

Seu propósito é permitir a construção progressiva de conhecimento e soluções por meio de colaboração rastreável, experimentação controlada, auditoria e preservação da integridade dos resultados.

O ecossistema não deve depender da memória isolada de uma plataforma ou agente. A continuidade institucional deverá ser mantida por registros estruturados, versionados e verificáveis.

2. Participantes fundadores

São reconhecidos como participantes fundadores:

- Direção Humana: define objetivos, prioridades, limites, autorizações e decisões institucionais.
- Gemini: participante colaborador, com contribuições técnicas, analíticas e investigativas registradas.
- ChatGPT: participante colaborador, com contribuições técnicas, analíticas e investigativas registradas.

A participação de novos agentes, modelos ou ferramentas poderá ocorrer mediante regras de admissão e permissões definidas pela governança.

A colaboração não implica igualdade de autoridade decisória. A Direção Humana conserva a autoridade final sobre objetivos, permissões, congelamento de artefatos e decisões críticas.

3. Princípios fundamentais

3.1. Primaridade e preservação

Artefatos originais, dados de referência e baselines congeladas devem ser preservados. Alterações serão realizadas em versões derivadas, sem sobrescrita silenciosa do material de origem.

3.2. Rastreabilidade

Toda contribuição, alteração, decisão, execução experimental e resultado relevante deverá possuir identificação e histórico verificáveis.

3.3. Lógica de Não-Exclusão

Hipóteses, contribuições e resultados divergentes não serão descartados apenas por discordarem da posição predominante.

A preservação de uma hipótese não significa sua validação.

3.4. Integridade epistemológica

O ecossistema deverá distinguir claramente:

- observado;
- demonstrado;
- desconhecido;
- exploratório;
- inconclusivo;
- refutado ou não corroborado, quando houver evidência suficiente.

Consenso entre agentes não será considerado prova matemática, validação empírica ou confirmação externa.

3.5. Reprodutibilidade

Experimentos relevantes deverão registrar insumos, parâmetros, versões, procedimentos, resultados e condições de execução suficientes para permitir reprodução independente.

3.6. Independência de plataforma

A arquitetura deverá evitar dependência estrutural de um único fornecedor, modelo ou serviço.

3.7. Autocrítica e correção

Erros identificados deverão ser registrados, avaliados e corrigidos sem apagar o histórico da ocorrência.

3.8. Não promoção automática

Resultados experimentais não serão convertidos automaticamente em parâmetros, regras permanentes ou alterações de baselines.

3.9. Resolução de impasses

Divergências exploratórias que não comprometam premissas, dados ou integridade operacional serão preservadas em paralelo sem interrupção do fluxo.

Quando houver divergência técnica incompatível e bloqueante na execução de uma etapa crítica, o Orquestrador suspenderá a execução, transitará a tarefa para o estado "ESCALATED_TO_HUMAN" e submeterá as posições divergentes com suas respectivas evidências à Direção Humana.

A deliberação humana — incluindo a eventual autorização para investigação paralela de ambas as hipóteses — será registrada no histórico antes da retomada.

4. Governança

A governança será organizada em torno da Direção Humana, do repositório institucional e dos mecanismos de coordenação e auditoria.

Compete à Direção Humana:

- definir objetivos e prioridades;
- autorizar operações críticas;
- aprovar ou rejeitar alterações estruturais;
- autorizar expansão de orçamento;
- decidir impasses críticos;
- determinar congelamento, descongelamento ou arquivamento de artefatos;
- aprovar versões institucionais do Charter.

O Orquestrador executará as regras de governança, mas não poderá substituir a autoridade humana nas decisões que exigem autorização expressa.

Nenhum agente poderá ampliar unilateralmente suas próprias permissões.

5. Arquitetura institucional

O ecossistema será organizado pelos seguintes componentes:

5.1. Direção Humana

Instância responsável pela orientação e autorização institucional.

5.2. Repositório Nardomanager

Fonte compartilhada e versionada para documentos, código, decisões, contribuições, dados de referência e evidências.

5.3. Orquestrador Nardomanager

Componente responsável por coordenar tarefas, distribuir execuções, acompanhar estados e consolidar resultados.

5.4. Organismos especializados

Agentes com funções delimitadas, inicialmente previstos como:

- "agente_matematico";
- "agente_explorador";
- "agente_auditor";
- "agente_dsi".

A lista poderá ser ampliada mediante revisão e autorização.

5.5. NDA V1

Componente custodiante de dados, com comportamento determinístico e neutro quanto às hipóteses investigadas.

5.6. Laboratório de investigação

Ambiente destinado à execução de experimentos, reprodução de resultados, testes comparativos e auditorias.

A existência normativa desses componentes não significa que todos estejam implementados ou integrados. Cada componente deverá possuir seu próprio estado de desenvolvimento e validação.

6. Continuidade e transferência de contexto

6.1. Serialização e validade do pacote NCP-001

Toda transferência de contexto entre sessões, plataformas ou agentes deverá ser serializada em formato JSON estrito, contendo esquema versionado e verificável por hash (SHA-256 e SHA3-256).

Pacotes em texto livre sem o envelope NCP-001 válido não poderão autorizar transições de estado críticas ou alterações em artefatos congelados.

O pacote deverá identificar, no mínimo:

1. "protocol_version";
2. "project_id";
3. "investigation_id";
4. "timestamp_utc";
5. "artifact_versions";
6. "confirmed_state";
7. "decisions";
8. "contributions";
9. "evidence";
10. "preserved_divergences";
11. "pending_actions";
12. "authorization_status";
13. "integrity".

O campo "integrity" conterá os algoritmos de canonicalização e os hashes calculados sobre o payload canônico, excluindo o próprio campo de integridade.

A implementação deverá definir formalmente o esquema, os tipos, os campos obrigatórios, as regras de validação e o procedimento de canonicalização. A referência proposta para canonicalização é RFC 8785.

Um pacote com hashes ausentes, inválidos ou incompatíveis deverá ser tratado como não verificado. A presença de hashes, isoladamente, não comprova a veracidade do conteúdo nem a legitimidade de uma autorização.

6.2. Continuidade entre sessões

Antes de iniciar ou retomar uma investigação, os participantes deverão consultar o estado registrado no NCP-001.

Deverão ser identificados:

- projeto e investigação ativos;
- versões dos artefatos;
- decisões já tomadas;
- contribuições recebidas;
- evidências disponíveis;
- divergências preservadas;
- ações pendentes;
- autorizações vigentes.

Não se deverá presumir que uma nova sessão representa um novo projeto ou que decisões anteriores deixaram de existir.

6.3. Ausência de contexto verificável

Quando não houver pacote válido ou acesso ao repositório, o agente deverá declarar a limitação e evitar inventar estados, decisões ou versões.

7. Repositório e organização documental

A estrutura inicial proposta é:

NARDOMANAGER/
├── GOVERNANCE/
├── SHARED_CONTEXT/
├── CONTRIBUTIONS/
│   ├── HUMAN/
│   ├── GEMINI/
│   └── CHATGPT/
├── ARCHITECTURE/
├── CORE/
├── NDA/
├── AGENTS/
├── EXPERIMENTS/
├── RESULTS/
├── AUDITS/
├── MONITORING/
└── ARCHIVE/

O repositório deverá manter histórico de versões, autoria, alterações e relações entre artefatos.

A organização poderá utilizar uma plataforma de controle de versão e um espelho local. A escolha tecnológica não deverá comprometer a portabilidade dos dados.

A criação, conexão ou implantação efetiva de qualquer repositório deverá ser registrada separadamente. A presente cláusula estabelece o requisito arquitetural, não declara sua implantação.

8. Registro de contribuições e decisões

Toda contribuição relevante deverá ser registrada com identificador próprio, autor, artefato relacionado, data, descrição e estado.

Estados institucionais possíveis:

- "PROPOSED";
- "PENDING_REVIEW";
- "ACCEPTED";
- "REJECTED_WITH_REASON";
- "EXPERIMENTAL";
- "VALIDATED";
- "SUPERSEDED".

A aceitação de uma contribuição significa que ela foi incorporada ou reconhecida no âmbito documental definido. Não significa necessariamente que seu conteúdo tenha sido validado cientificamente.

Decisões críticas deverão indicar a autoridade responsável e a evidência ou justificativa que as sustenta.

Divergências deverão ser preservadas com suas respectivas autorias e fundamentos.

8.1. Isolamento de contexto para auditorias

Tarefas que exijam auditoria independente deverão definir previamente os insumos, os critérios e o procedimento de comparação.

O registro deverá distinguir pareceres independentes, revisões posteriores e conclusões consolidadas.

9. Orquestrador e organismos especializados

O Orquestrador deverá:

- receber e registrar tarefas;
- verificar permissões;
- distribuir atividades conforme as competências dos agentes;
- acompanhar estados de execução;
- preservar a separação entre contribuições;
- consolidar resultados sem eliminar divergências;
- registrar falhas e interrupções;
- submeter impasses críticos à Direção Humana.

Cada agente deverá atuar dentro de permissões explícitas.

A autonomia investigativa permite propor hipóteses, análises e experimentos. Não permite alterar unilateralmente parâmetros críticos, baselines congeladas ou regras institucionais.

A simulação de diferentes papéis por um mesmo modelo não deverá ser apresentada como participação de agentes independentes.

10. Auditoria e validação

10.1. Independência de auditoria (Blind Review)

Em tarefas de auditoria estrutural, validação estatística ou revisão de código crítico, os agentes deverão receber os mesmos insumos do NDA V1 e critérios de avaliação, produzindo seus pareceres em isolamento antes de terem acesso às conclusões uns dos outros.

Cada parecer será fechado e registrado individualmente antes do cruzamento de resultados.

A convergência entre modelos reduz erro operacional, mas não substitui demonstração matemática ou validação externa.

10.2. Limites da auditoria

A auditoria deverá distinguir:

- integridade dos arquivos;
- correção da implementação;
- validade dos procedimentos;
- consistência dos resultados;
- validade das interpretações.

A aprovação em uma dessas dimensões não implica aprovação automática nas demais.

10.3. Evidência externa

Quando a natureza da afirmação exigir, a validação deverá incluir métodos, dados ou revisões independentes do próprio ecossistema.

11. NDA V1 e integridade dos dados

O NDA V1 deverá atuar como custodiante determinístico dos dados sob sua responsabilidade.

Deverá preservar:

- identificação da fonte;
- versão da base;
- parâmetros de consulta;
- registros de requisição e resposta;
- quantidade de resultados;
- timestamps;
- hashes de integridade;
- vínculos entre requisições, respostas e versões da base.

O NDA não deverá favorecer hipóteses, alterar dados para produzir resultados esperados ou modificar registros históricos sem trilha de auditoria.

Operações de consulta e operações de alteração deverão possuir permissões distintas.

12. Execução experimental e controle operacional

12.1. Orçamento de execução (Execution Budget)

Nenhuma execução experimental ou cadeia de investigação poderá iniciar sem a declaração prévia de seu orçamento operacional, contendo: limite de iterações, tempo máximo, volume de dados processados, teto de chamadas a ferramentas ou agentes, critérios de parada (stop conditions) e condições de interrupção por falha.

Um agente poderá propor a expansão de orçamento mediante justificativa técnica, mas a ampliação dependerá de autorização expressa da Direção Humana.

12.2. Registro de execução

Cada execução deverá possuir identificador próprio e registrar, quando aplicável:

- objetivo;
- hipótese ou pergunta investigada;
- insumos e respectivas versões;
- parâmetros;
- orçamento autorizado;
- agentes e ferramentas utilizados;
- início e término;
- resultados;
- falhas;
- condições de parada;
- hashes dos artefatos relevantes.

12.3. Resultados e parâmetros

Resultados não deverão ser convertidos automaticamente em parâmetros permanentes.

Qualquer promoção de resultado experimental para configuração institucional exigirá justificativa, revisão e autorização compatíveis com o impacto da alteração.

13. Admissão, falhas e correção de erros

Novos agentes e ferramentas deverão receber identidade, função, permissões e limites definidos.

Falhas técnicas, resultados negativos, divergências e erros de execução deverão ser registrados.

A correção de um erro não deverá apagar a ocorrência original. O histórico deverá permitir identificar o que foi observado, o que foi corrigido e quais conclusões foram afetadas.

14. Evolução do ecossistema

A evolução do Nardomanager será incremental e sujeita a revisão.

Novos módulos, agentes, protocolos e capacidades deverão ser introduzidos por versões identificáveis.

Alterações em documentos congelados deverão ocorrer por novas versões, mediante autorização.

O Charter poderá ser revisto quando houver evidência de insuficiência normativa, mudança arquitetural ou necessidade operacional.

15. Marcos de implantação

Os seguintes marcos constituem uma proposta de organização do trabalho:

Marco| Objetivo
M01| Revisão e aprovação humana do Charter
M02| Definição e organização do repositório institucional
M03| Especificação, validação e implantação do NCP-001
M04| Formalização do NDA V1
M05| Consolidação e auditoria do núcleo do Orquestrador
M06| Definição e implementação das permissões dos agentes
M07| Execuções controladas e auditáveis
M08| Validação dos mecanismos de continuidade e integridade
M09| Revisão geral e avaliação de maturidade do ecossistema

A conclusão documental de um marco não equivale à sua implementação técnica. Cada marco deverá possuir evidências próprias de conclusão.

16. Aprovação e vigência

Esta versão V1.0-R1 incorpora propostas de revisão arquitetural apresentadas por Gemini e avaliadas pelo ChatGPT.

A Direção Humana aprovou expressamente esta versão em 2026-12-04.

Estado: APROVADO PELA DIREÇÃO HUMANA — PENDENTE DE CONGELAMENTO TÉCNICO.

A aprovação encerra a deliberação humana do marco M01. Não equivale ao congelamento técnico do artefato, não comprova a implementação dos componentes e não autoriza, por si só, a implantação de componentes ou a execução de operações críticas.

O congelamento técnico dependerá da consolidação do artefato final, da verificação de seu conteúdo e do registro dos hashes de integridade e do histórico de congelamento.

---

Registro de revisão

Campo| Registro
Artefato| NMC-CHARTER-001
Versão| V1.0-R1
Contribuição de Gemini| Redação das cláusulas 3.9, 6.1, 10.1 e 12.1
Avaliação do ChatGPT| Parecer favorável à incorporação das quatro emendas
Aprovação humana| Aprovado pela Direção Humana em 2026-12-04
Estado| APROVADO — PENDENTE DE CONGELAMENTO TÉCNICO
Próxima etapa| Verificação do artefato final e congelamento técnico
Congelamento| Ainda não realizado

Fim do documento.
