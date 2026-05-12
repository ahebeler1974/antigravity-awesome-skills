# Skill: RACI Matrix

Skill para **criar, revisar e auditar Matrizes de Responsabilidade RACI** (Responsible, Accountable, Consulted, Informed) em projetos de engenharia, consultoria, TI e contratos complexos.

## Conteúdo desta pasta

| Arquivo | Descrição |
|---------|-----------|
| `SKILL.md` | Definição da skill (com frontmatter `name` + `description`). Cobre regras canônicas, antipadrões, fórmulas de validação, procedimentos de criação e revisão. |
| `RACI_SHINERAY_v02.xlsx` | Exemplo real aplicado: Matriz RACI do projeto SHINERAY Test Center (Suape/PE), Rev.02 — todas as 47 atividades validadas como `OK`. Serve como template de referência. |

## Como usar como skill no Claude Code

### Instalação local (por projeto)
```bash
mkdir -p .claude/skills
cp SKILL.md .claude/skills/raci-matrix.md
```

### Instalação global (todos os projetos)
```bash
mkdir -p ~/.claude/skills
cp SKILL.md ~/.claude/skills/raci-matrix.md
```

Após instalação, o Claude invoca a skill automaticamente quando você pedir:
- "Crie uma matriz RACI para o projeto X"
- "Revise a coerência desta matriz de responsabilidade"
- "Verifique se há duplo A nesta planilha"

## Estrutura do template Excel (`RACI_SHINERAY_v02.xlsx`)

5 abas em ordem fixa:

1. **Capa** — Identificação do projeto, legenda RACI, controle de versão
2. **Stakeholders** — 13 papéis com sigla, função, empresa, contato e lado (CLIENTE / CONTRATADA / SUBCONTRATADA / REPRES.CLIENTE)
3. **Matriz RACI** — 47 atividades em 6 fases, com:
   - Coluna `Origem` rastreando documento + cláusula
   - `Σ R`, `Σ A` e fórmula `Validação` automáticas em cada linha
   - Codificação por cor (R=verde, A=vermelho, C=amarelo, I=azul)
4. **Pontos de Atenção** — Cláusulas críticas, premissas, exclusões, riscos, conformidade
5. **Changelog** — Histórico de revisões item-a-item

## Regras de validação aplicadas

| Regra | Descrição |
|-------|-----------|
| REGRA-A1 | Exatamente 1 `A` por linha (sem FALTA A nem DUPLO A) |
| REGRA-R1 | Pelo menos 1 `R` por linha |
| REGRA-CONFLITO | Emissão e aprovação em linhas separadas quando envolvem partes distintas |
| REGRA-VAZIA | Nenhuma linha 100% sem atribuição |
| REGRA-STAKEHOLDER-ÓRFÃO | Todo stakeholder listado aparece em ≥ 1 linha |
| REGRA-RASTREABILIDADE | Toda linha cita documento-fonte + cláusula |
| REGRA-NUMERAÇÃO | IDs sequenciais sem lacunas |
| REGRA-COBERTURA-MULTI | Atividades multidisciplinares listam todas as disciplinas |

Detalhes completos em [`SKILL.md`](./SKILL.md).
