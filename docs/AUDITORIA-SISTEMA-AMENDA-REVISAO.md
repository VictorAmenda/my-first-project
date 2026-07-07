# Auditoria Completa — Sistema Amenda de Revisão

**Data:** 07/07/2026
**Escopo:** "Revisor Inteligente de Edição — Método Victor Amenda" + fluxo operacional de entregas/revisão da Amenda Films
**Natureza deste documento:** diagnóstico e planejamento. Nenhuma mudança foi executada — tudo aqui é proposta para execução futura.

---

## 1. O que existe hoje (estado atual)

### 1.1 O sistema é, hoje, um conceito — não um sistema rodando

O único artefato formal do sistema é o documento no Google Drive:

- **`Revisor_IA_Edicao_Victor_Amenda_GPT_CLAUDE.docx`** — documento de visão que define:
  - O problema: editor entrega → Victor assiste tudo → Victor identifica problemas e envia correções manualmente.
  - O objetivo: uma IA que aprenda os critérios de revisão do Victor, reduza tempo de revisão, padronize qualidade e gere relatórios automáticos.
  - Critérios candidatos: ritmo da edição, uso de B-roll, impacto da abertura, tempo de permanência das cenas, uso de drone, legibilidade de textos, sincronia musical, narrativa.
  - Fluxo futuro desejado: editor exporta → IA analisa → IA gera relatório com timestamps → Victor revisa só os pontos críticos → editor ajusta.

Não existe código, script, prompt salvo, planilha de critérios nem base de dados. O repositório GitHub (`my-first-project`) é um repositório de aprendizado com apenas um README.

### 1.2 O fluxo operacional real vive no Google Drive

Estrutura encontrada na pasta **`1 - CUT ROOM - AMENDA FILMS - Entregas Willer`**:

| Item | Observação |
|---|---|
| `1 - AÇÕES` | Projetos ativos, numerados (ex.: `205 - RAM 2500 Night + Sherco`, `207 - CRF 300 + Equipamento`) |
| `FINALIZADOS` | Criada pelo editor (willercaioedicoes@gmail.com) |
| `FINALIZADOS 1` | Criada pelo Victor — **duplicidade** com a pasta acima |
| `GUILHERME NERY - CURSO 20-03-26` | Pasta fora do padrão de nomenclatura, solta na raiz |
| Atalho `1 - AÇÕES` dentro de `1 - AÇÕES` | Atalho circular, provável acidente |

Outros ativos relevantes: arquivo `.drt` (timeline exportada do DaVinci Resolve — `AMENDA - PROVA SOCIAL - RAM 2500 Night + Sherco.drt`), o que confirma que o pipeline de edição é DaVinci Resolve e que **dados estruturados de timeline são exportáveis**.

### 1.3 Diagnóstico dos achados

**Pontos fortes**
1. O problema está bem definido e é real: revisão manual é o gargalo.
2. Já existe numeração sequencial de projetos (205, 207…) — embrião de um ID de projeto.
3. O DaVinci Resolve permite exportar timelines (.drt/.fcpxml/EDL), ou seja, cortes, durações e tracks podem ser lidos por software sem "assistir" o vídeo.
4. As entregas já estão centralizadas no Drive, que tem API — dá para automatizar sem mudar o hábito do editor.

**Pontos fracos / riscos**
1. **O ativo mais valioso do sistema não está sendo capturado.** Os feedbacks do Victor aos editores — a matéria-prima para a IA aprender — não existem em lugar nenhum pesquisável (nenhum documento de feedback foi encontrado no Drive; presumivelmente circulam por WhatsApp/áudio/chamada). Sem esse histórico estruturado, não há "Método Victor Amenda" para a IA aprender.
2. **Sem padronização de estrutura**: pastas duplicadas (`FINALIZADOS` vs `FINALIZADOS 1`), pastas fora do padrão, pasta de projeto vazia (205), atalho circular. Um sistema automático não consegue operar sobre uma estrutura imprevisível.
3. **Sem versionamento de entregas**: não há convenção V01/V02, então não dá para medir "quantas rodadas de revisão cada vídeo levou" — a métrica central do sistema.
4. **Sem registro de decisão**: não há registro de "aprovado/reprovado/aprovado com ressalvas" por versão.
5. **Dependência de uma pessoa (Victor)**: os critérios estão apenas na cabeça dele; o negócio não escala e a qualidade não é auditável.
6. **Nenhuma métrica**: não se sabe hoje quanto tempo se gasta revisando, nem o retrabalho por projeto — logo, não será possível provar que o sistema melhorou algo.

---

## 2. Visão de evolução proposta

### 2.1 Princípio-guia: "rodar em qualquer lugar"

O sistema deve ser **portátil e independente de máquina**: um pipeline containerizado (Docker) com configuração por variáveis de ambiente, capaz de rodar no MacBook do Victor, num VPS barato, ou em cloud — sem alteração de código. Armazenamento e canais de notificação ficam atrás de adaptadores (hoje Google Drive + WhatsApp/e-mail; amanhã S3, Notion, Slack, o que for).

### 2.2 Arquitetura-alvo (alto nível)

```
[Editor sobe vídeo no Drive (pasta padronizada)]
        │  (gatilho: watch da API do Drive ou polling)
        ▼
[Ingestor]  → registra entrega no banco (projeto, versão, editor, data)
        ▼
[Extrator de sinais]  (roda local ou em servidor, via Docker)
   ├─ ffmpeg/PySceneDetect → cortes, duração de cenas, ritmo
   ├─ análise de áudio → loudness, silêncio, sincronia com batidas da música
   ├─ Whisper → transcrição com timestamps
   ├─ frames-chave → legibilidade de textos, enquadramento, abertura
   └─ .drt/.fcpxml (quando disponível) → dados exatos da timeline
        ▼
[Revisor IA — Claude API]
   avalia os sinais contra o "Manual Amenda de Qualidade" (rubrica versionada)
        ▼
[Relatório com timestamps]  (Markdown/HTML com links clicáveis para o momento do vídeo)
   ├─ publicado no Drive junto à entrega
   └─ notificação para Victor e editor
        ▼
[Victor revisa só os pontos críticos e marca cada apontamento: aceito/rejeitado]
        ▼
[Loop de aprendizado]  → apontamentos aceitos/rejeitados refinam a rubrica e os prompts
```

**Decisão técnica importante:** a IA não "assiste" o vídeo inteiro (caro e impreciso hoje). Ela analisa **sinais extraídos** — cortes, transcrição, áudio, frames, timeline — que cobrem a maioria dos critérios do Victor (ritmo, permanência de cena, sincronia musical, legibilidade, narrativa via transcrição, abertura via primeiros N segundos). Isso torna o sistema barato, rápido e auditável.

### 2.3 Stack recomendada

| Camada | Recomendação | Por quê |
|---|---|---|
| Linguagem | Python 3.12 (CLI) | Ecossistema de vídeo/áudio maduro |
| Extração | ffmpeg, PySceneDetect, faster-whisper | Open source, roda local, sem custo por uso |
| IA de revisão | Claude API (Sonnet para rotina; modelo maior só para casos difíceis) | Custo/qualidade; prompts versionados no repo |
| Dados | SQLite no início → Postgres se precisar multiusuário | Zero infraestrutura no MVP |
| Empacotamento | Docker + docker-compose | "Roda em qualquer lugar" |
| Front de relatórios | HTML estático no Drive; depois Notion database | Nenhum servidor necessário no MVP |
| Código e rubrica | Repositório Git dedicado (ex.: `amenda-revisor`) | Rubrica e prompts versionados = qualidade auditável |

---

## 3. Melhorias propostas

### 3.1 Usabilidade (para Victor e para os editores)

1. **Convenção de nomenclatura única** (pré-requisito de tudo):
   - Projeto: `NNN - Cliente - Descrição` (já quase existe: 205, 207).
   - Entrega: `NNN_vNN_AAAA-MM-DD.mp4` (ex.: `205_v02_2026-07-10.mp4`).
   - Estrutura fixa por projeto: `/01-entregas`, `/02-relatorios`, `/03-aprovados`, `/04-assets`.
   - Eliminar `FINALIZADOS 1` (fundir com `FINALIZADOS`), remover atalho circular.
2. **Formulário/planilha de feedback estruturado** — cada apontamento vira uma linha: projeto, versão, timestamp, categoria (ritmo, B-roll, abertura, música, texto, narrativa, drone, cor/técnica), severidade (bloqueia / importante / sugestão), descrição, status (aberto/corrigido/dispensado). Começa manual **já** — é isso que alimenta a IA depois.
3. **Relatório clicável**: cada apontamento com link que abre o vídeo no momento exato (Drive suporta `?t=`); editor não perde tempo procurando a cena.
4. **Checklist pré-entrega para o editor**, derivado do Manual de Qualidade: reduz rodadas antes mesmo da IA existir.
5. **Notificações automáticas**: editor sobe vídeo → Victor recebe aviso com link; relatório sai → editor recebe aviso. (E-mail primeiro; WhatsApp via API depois.)
6. **Painel de status simples** (uma planilha ou Notion): cada projeto com fase (em edição / em revisão / em ajuste / aprovado) e contagem de rodadas.

### 3.2 Resultados (qualidade e escala)

1. **Manual Amenda de Qualidade** — transformar os critérios implícitos do Victor em rubrica objetiva, com peso e definição mensurável por critério (ex.: "abertura: precisa de hook visual ou sonoro nos primeiros 5s"; "cena estática > 4s sem motivo narrativo = apontamento"). É o coração do sistema e também vira material de treinamento de editores novos.
2. **Métricas desde o dia 1** (mesmo antes da IA): rodadas de revisão por vídeo, tempo entre entrega e aprovação, horas do Victor por vídeo, apontamentos por categoria. Sem baseline, não há como provar evolução.
3. **Medir a IA contra o Victor**: % de apontamentos da IA que o Victor aceita (precisão) e % de apontamentos do Victor que a IA antecipou (cobertura). Meta inicial sugerida: 70% de precisão antes de confiar no filtro "revisar só os críticos".
4. **Previsão de aprovação**: com histórico suficiente, a IA atribui nota de "probabilidade de aprovação" antes do Victor assistir — vídeos com nota alta ganham revisão expressa.
5. **Aprendizado contínuo**: cada aceite/rejeição do Victor sobre apontamentos da IA é registrado e usado para refinar rubrica e prompts — o sistema melhora com o uso, sem "treinar modelo" (engenharia de prompt + exemplos curados bastam nessa escala).

---

## 4. Planejamento de execução (para o futuro — nada disto foi executado)

### Fase 0 — Fundação de dados e organização (1 semana de esforço; começa a dar valor imediatamente)
| # | Tarefa | Entregável |
|---|---|---|
| 0.1 | Definir e documentar convenção de nomenclatura e estrutura de pastas | Doc de 1 página + reorganização do CUT ROOM |
| 0.2 | Fundir `FINALIZADOS`/`FINALIZADOS 1`, remover atalho circular, mover pastas fora do padrão | Drive limpo |
| 0.3 | Criar planilha de feedback estruturado e planilha de status de projetos | Templates prontos |
| 0.4 | **Passar a registrar todo feedback na planilha** (mesmo que também vá por WhatsApp) | Hábito instalado; base de dados nascendo |
| 0.5 | Registrar baseline: tempo de revisão e rodadas dos próximos 5–10 vídeos | Números de referência |

**Critério de conclusão:** 100% dos feedbacks de 2+ semanas registrados de forma estruturada.

### Fase 1 — Manual Amenda de Qualidade (1–2 semanas)
| # | Tarefa | Entregável |
|---|---|---|
| 1.1 | Coletar material histórico: feedbacks antigos (WhatsApp, e-mail, memória), vídeos aprovados vs. corrigidos | Corpus inicial |
| 1.2 | Usar Claude para minerar padrões do corpus + entrevista estruturada com Victor | Lista de critérios recorrentes |
| 1.3 | Redigir a rubrica: critério, definição objetiva, peso, exemplos de certo/errado | **Manual Amenda de Qualidade v1** (versionado em Git) |
| 1.4 | Derivar o checklist pré-entrega do editor | Checklist v1 em uso |

**Critério de conclusão:** Victor lê um vídeo pela rubrica e ela cobre ≥80% dos apontamentos que ele faria.

### Fase 2 — MVP do Revisor IA (3–4 semanas)
| # | Tarefa | Entregável |
|---|---|---|
| 2.1 | Criar repositório `amenda-revisor` (Python, Docker, SQLite) | Esqueleto do projeto |
| 2.2 | Extrator de sinais: cortes/cenas (PySceneDetect), áudio/loudness, transcrição (faster-whisper), frames-chave, parser de .drt/.fcpxml | CLI: `revisor extrair <video>` |
| 2.3 | Revisor IA: prompts versionados que avaliam os sinais contra a rubrica | CLI: `revisor analisar <video>` |
| 2.4 | Gerador de relatório HTML/Markdown com timestamps clicáveis | Relatório automático por entrega |
| 2.5 | Integração Drive: detectar nova entrega, baixar, processar, publicar relatório na pasta do projeto | Pipeline ponta a ponta |
| 2.6 | Rodar em paralelo com a revisão manual em 5 vídeos reais (shadow mode) | Medição de precisão/cobertura |

**Critério de conclusão:** relatório automático gerado em <30 min após upload, com ≥60% de precisão nos apontamentos.

### Fase 3 — Loop de aprendizado e confiança (contínuo, iniciando 2–3 semanas após MVP)
| # | Tarefa | Entregável |
|---|---|---|
| 3.1 | Mecanismo de aceite/rejeição de cada apontamento pelo Victor (no próprio relatório) | Dados de calibração |
| 3.2 | Rotina mensal de refino: apontamentos rejeitados → ajuste de rubrica/prompts | Rubrica v2, v3… |
| 3.3 | Nota de "probabilidade de aprovação" por entrega | Triagem expressa |
| 3.4 | Dashboard de métricas (rodadas, tempo, precisão da IA) | Visão de evolução |

**Critério de conclusão:** precisão ≥70% e Victor passando a revisar apenas os pontos marcados como críticos.

### Fase 4 — Portabilidade e operação em qualquer lugar (2 semanas)
| # | Tarefa | Entregável |
|---|---|---|
| 4.1 | Containerizar tudo (Docker + compose), config 100% por variáveis de ambiente | `docker compose up` funciona em qualquer máquina |
| 4.2 | Adaptador de storage (Drive hoje; interface pronta para S3/local) | Independência de fornecedor |
| 4.3 | Deploy em servidor sempre-ligado (VPS ~US$5–10/mês) com gatilho automático por upload | Sistema ativo 24/7, sem depender do MacBook |
| 4.4 | Backup automático do banco e das rubricas | Resiliência |
| 4.5 | Documentação de instalação/operação | Qualquer pessoa sobe o sistema em <1h |

**Critério de conclusão:** editor sobe vídeo de qualquer lugar → relatório aparece sozinho, com Victor apenas acompanhando.

### Dependências e riscos do plano
- **Fase 1 depende da Fase 0**: sem feedbacks registrados, não há o que minerar. O maior risco do projeto é pular a disciplina de registro.
- **Custo estimado de operação**: API Claude ~US$0,10–0,50 por vídeo analisado (sinais + relatório) + VPS. Whisper e extração rodam locais, sem custo por uso.
- **Risco técnico**: critérios muito subjetivos (ex.: "narrativa emocional") terão precisão menor no início — mitigar mantendo-os como "sugestões" no relatório, nunca como bloqueio automático.
- **Risco humano**: adesão do editor à convenção de pastas/nomes — mitigar com o checklist e com o benefício visível (menos rodadas de correção).

### O que o Victor precisa providenciar (insumos)
1. Exportar/salvar conversas de feedback antigas (WhatsApp → exportar chat) para o corpus da Fase 1.
2. Lista de 5–10 vídeos "aprovados de primeira" e 5–10 que precisaram de muitas correções.
3. 2–3 horas para a entrevista estruturada de critérios (Fase 1.2).
4. Conta de API da Anthropic e, na Fase 4, um VPS ou serviço de cloud.

---

## 5. Resumo executivo

O "sistema Amenda de revisão" hoje é uma boa ideia documentada, operando sobre um Drive desorganizado e sem nenhum dado estruturado. A evolução não começa por código: começa por **capturar os feedbacks do Victor de forma estruturada (Fase 0)** e **transformá-los em uma rubrica objetiva (Fase 1)**. Só então o revisor automático (Fase 2) tem o que aplicar. O desenho proposto — extração local de sinais + Claude API + Docker + adaptadores de storage — garante custo baixo e o requisito central pedido: **um sistema ativo, rodando em qualquer lugar**, do MacBook a um servidor na nuvem, aprendendo continuamente com as decisões do Victor.
