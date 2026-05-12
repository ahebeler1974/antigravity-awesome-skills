---
name: raci-matrix
description: Construir, revisar ou auditar Matrizes de Responsabilidade RACI (Responsible, Accountable, Consulted, Informed) para projetos de engenharia, consultoria, TI ou contratos complexos. Use quando o usuário pedir para "criar/revisar/montar matriz RACI", "matriz de responsabilidade", "verificar coerência de RACI", ou anexar uma planilha com atribuições R/A/C/I. Aplica regras canônicas (1 A por linha, ≥1 R por linha, rastreabilidade documental, separação execução/aprovação).
---

# Skill: Matriz de Responsabilidade RACI

## Quando usar

- Usuário pede para **criar** uma matriz RACI a partir de escopo, contrato, proposta ou WBS.
- Usuário pede para **revisar/auditar** uma matriz existente (Excel, CSV, Markdown).
- Usuário pergunta se a matriz está **coerente**, **válida** ou **alinhada ao contrato**.
- Há ambiguidade de papéis em projetos com cliente + contratada + subcontratada.

## Definições canônicas

| Letra | Papel | Definição operacional | Quantidade por linha |
|-------|-------|----------------------|----------------------|
| **R** | Responsible | EXECUTA a atividade. Faz o trabalho. | **≥ 1** (pode haver vários em entregáveis multidisciplinares) |
| **A** | Accountable | APROVA e responde pelo resultado. Tem autoridade final. | **= 1** (exatamente um, sempre) |
| **C** | Consulted | É CONSULTADO antes da execução. Comunicação **bidirecional**. | 0..n |
| **I** | Informed | É INFORMADO após a execução. Comunicação **unidirecional**. | 0..n |

> Convenção alternativa quando o mesmo papel é A e R: marcar **"A/R"**, **"AR"** ou manter só **"A"** com nota explicativa. Nunca duas pessoas distintas com A.

## Regras de validação (checklist obrigatório)

Para cada linha da matriz, verifique:

1. **REGRA-A1**: existe exatamente UM `A`. Se 0 → `FALTA A`. Se >1 → `DUPLO A` (split necessário).
2. **REGRA-R1**: existe pelo menos UM `R`. Se 0 → `FALTA R`.
3. **REGRA-CONFLITO**: aprovação de entregável do cliente NÃO pode ter A na contratada (e vice-versa). Separar em "Proposição" (A=executor) e "Aprovação" (A=aprovador).
4. **REGRA-VAZIA**: não pode haver linha 100% vazia de atribuições.
5. **REGRA-STAKEHOLDER-ÓRFÃO**: todo stakeholder listado deve aparecer em **pelo menos uma** linha. Caso contrário, justificar ou remover.
6. **REGRA-RASTREABILIDADE**: cada linha referencia **documento-fonte + cláusula/item** (contrato, proposta, norma, política).
7. **REGRA-NUMERAÇÃO**: identificadores de atividades são sequenciais sem lacunas dentro de cada fase.
8. **REGRA-COBERTURA-MULTI**: atividades multidisciplinares (compatibilização, visitas técnicas, modelos federados) devem listar **todas** as disciplinas envolvidas como R ou C.

## Antipadrões frequentes

| Antipadrão | Sintoma | Correção |
|-----------|---------|----------|
| **Duplo A em aprovação cliente/contratada** | GP-Contratada=A e Diretor-Cliente=A na mesma linha de "validação" | Dividir em 2 linhas: emissão (A=contratada) + aprovação (A=cliente) |
| **PM órfão** | PMO listado nos stakeholders mas ausente de toda a matriz | Adicionar coluna ativa e atribuir ao menos I/C em governança |
| **Governança sem A** | Itens transversais (riscos, prazos, financeiro, closeout) sem aprovador | Atribuir A ao GP e R ao PMO |
| **R sem A** | Atividade tem executor mas ninguém responde por ela | Atribuir A ao gerente da área executora |
| **Excesso de A** | Tentativa de "ninguém ficar de fora" | Lembrar: A é autoridade, não opinião — opiniões são C |
| **Disciplina ausente em multidisciplinar** | Visita técnica sem EQ-ELE quando há levantamento elétrico | Incluir todas as disciplinas como R |
| **Cliente como R em atividade técnica de contratada** | CLI-ENG = R em modelagem BIM | Cliente é C (consulta) ou I (informe), não executor |

## Estrutura recomendada do arquivo (Excel)

A planilha deve conter as abas, nesta ordem:

1. **Capa** — Identificação do projeto, cláusulas-resumo, legenda RACI, controle de versão.
2. **Stakeholders** — Sigla, função, empresa, responsável indicado, contato, lado (CLIENTE / CONTRATADA / SUBCONTRATADA / REPRES.CLIENTE).
3. **Matriz RACI** — Colunas fixas: `#` | `Fase` | `Atividade/Marco` | `Origem (doc+cláusula)` | uma coluna por stakeholder | `Σ R` | `Σ A` | `Validação`.
4. **Pontos de Atenção** — Cláusulas críticas, premissas, exclusões de escopo, riscos, conformidade.
5. **Changelog** — Histórico de revisões (Rev., Data, Item, Descrição).

### Fórmulas de validação obrigatórias

Em cada linha de atividade (substitua `E:Q` pelo range real das colunas de stakeholders):

```
Σ R       = COUNTIF(E{linha}:Q{linha},"R")
Σ A       = COUNTIF(E{linha}:Q{linha},"A")
Validação = IF(ΣA=1, IF(ΣR>=1,"OK","FALTA R"), IF(ΣA=0,"FALTA A","DUPLO A"))
```

### Codificação visual (formatação condicional)

- `R` → verde claro (`#C6EFCE`)
- `A` → vermelho claro (`#FFC7CE`)
- `C` → amarelo claro (`#FFEB9C`)
- `I` → azul claro (`#DDEBF7`)
- Linha `Validação ≠ OK` → fundo vermelho na célula de validação

## Procedimento de revisão (passo-a-passo)

Quando o usuário entregar uma matriz para revisar:

1. **Leia todas as abas** (Capa, Stakeholders, Matriz, Pontos de Atenção, se existirem).
2. **Liste os stakeholders** que aparecem como coluna na matriz vs. os listados na aba Stakeholders. Reporte divergências.
3. **Para cada linha**, calcule `Σ R` e `Σ A` manualmente (não confie só na fórmula) e classifique:
   - `OK` | `FALTA A` | `FALTA R` | `DUPLO A` | `VAZIA`
4. **Identifique lacunas de numeração** (ex: 1.1 → 1.3 sem 1.2).
5. **Verifique cobertura multidisciplinar** em atividades-chave: visitas, compatibilização, modelo federado, hand-over.
6. **Verifique rastreabilidade**: toda linha tem origem documental?
7. **Reporte** em tabela ordenada por criticidade:
   - 🔴 Crítico: FALTA R e A (atividade órfã), Controle Financeiro sem dono
   - 🟠 Alto: DUPLO A, FALTA A em governança
   - 🟡 Médio: stakeholder órfão, lacuna de numeração, disciplina ausente
   - 🔵 Baixo: melhoria de C/I, papel sub-representado

## Procedimento de criação (passo-a-passo)

Quando o usuário pedir para criar uma matriz nova:

1. **Solicite ou extraia**: contrato, proposta, escopo, lista de stakeholders e fases do projeto.
2. **Decomponha o escopo em atividades-marco**: tipicamente 30–60 linhas, agrupadas em 4–7 fases.
3. **Para cada atividade**, atribua R/A/C/I aplicando as regras canônicas.
4. **Adicione coluna de origem documental** em cada linha.
5. **Inclua fase transversal de governança** (coordenação, status, change requests, riscos, financeiro, prazos, encerramento) — frequentemente esquecida.
6. **Valide com as fórmulas** antes de entregar.
7. **Gere Changelog** já na Rev.01.

## Template mínimo de linha

```
| # | Fase | Atividade | Origem | PMO | GP | KAM | ENG | GP-SUB | EQ-X | CLI-DIR | CLI-ENG | ΣR | ΣA | Val |
|---|------|-----------|--------|-----|----|----|-----|--------|------|---------|---------|----|----|-----|
|1.1| Init | Kick-off  |Contr.V§5|  I  | A  | C  |  C  |   R    |      |    I    |    C    | 1  | 1  | OK  |
```

## Stakeholders típicos por lado (sugestão)

**Contratada**: PMO, GP, KAM (comercial), ENG (técnica), FIN (financeiro)
**Subcontratada**: GP-SUB, ENG-SUB, equipes por disciplina (ARQ, CIV, ELE, MEC, etc.)
**Cliente**: Diretoria, Engenharia/Gerência Técnica, Compras, Jurídico, Operações
**Externos**: Consultor técnico do cliente, Órgãos públicos (Bombeiros, VS, Prefeitura), Certificadores

## Fases-padrão (engenharia/consultoria)

1. **Iniciação e Kick-Off** — designação, BEP, plano de trabalho, canais
2. **Levantamento de Dados** — visita, programa de necessidades, levantamentos por disciplina
3. **Estudo Preliminar (EP)** — LOD 100, dossiê, aprovação
4. **Anteprojeto + Projeto Básico (AP/PB)** — LOD 200/300, projeto legal, compatibilização
5. **Projeto Executivo ou Pré-Executivo (PE)** — LOD 350+, clash detection, ART/RRT, entrega final
6. **Governança Transversal e Encerramento** — coordenação, status, CR, riscos, financeiro, prazos, encerramento, lições aprendidas

## Heurísticas para resolver dúvidas comuns

- **"Quem aprova a designação do GP?"** → PMO ou Diretoria da Contratada (A=PMO).
- **"Quem é A na visita técnica?"** → GP da contratada que organiza a visita (geralmente GP-SUB).
- **"Quem aprova entregável EP/PB/PE?"** → Cliente (A=CLI-DIR ou CLI-ENG), nunca a Contratada.
- **"Quem é A no Change Request?"** → SEMPRE dividir: emissão (A=GP-Contratada) + aprovação (A=Cliente).
- **"Controle financeiro do projeto?"** → R=PMO, A=GP, C=KAM.
- **"Quem é A no risco?"** → GP (responde pelo projeto); R=PMO mantém o registro.
- **"Cliente pode ser R?"** → Sim, apenas em atividades do cliente: validação de programa, aprovações, fornecimento de dados.

## Saída esperada

Ao concluir uma revisão, apresente:

1. **Resumo executivo** (3–5 linhas).
2. **Tabela de violações** ordenada por criticidade.
3. **Lacunas estruturais** (stakeholders órfãos, numeração, cobertura).
4. **Observações semânticas** (sub/super-representação de papéis).
5. **Lista de ações priorizadas** com sugestão de correção concreta para cada item.

Ao concluir uma criação, entregue:

1. Arquivo `.xlsx` com 5 abas (Capa, Stakeholders, Matriz, Pontos de Atenção, Changelog).
2. Fórmulas de validação ativas em todas as linhas.
3. Formatação condicional aplicada.
4. Changelog Rev.01 preenchido.

## Referências

- PMBOK Guide — Project Resource Management (RACI como ferramenta de Plan Resource Management).
- BS ISO 21500:2012 — Guidance on project management.
- Boa prática: cada linha da matriz deve poder ser auditada contra um documento-fonte (contrato, proposta, norma ou política interna).
