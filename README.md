<div align="center">

```
   ███╗   ███╗███████╗ ██████╗  █████╗     ██████╗ ██████╗  █████╗ ██╗███╗   ██╗
   ████╗ ████║██╔════╝██╔════╝ ██╔══██╗    ██╔══██╗██╔══██╗██╔══██╗██║████╗  ██║
   ██╔████╔██║█████╗  ██║  ███╗███████║    ██████╔╝██████╔╝███████║██║██╔██╗ ██║
   ██║╚██╔╝██║██╔══╝  ██║   ██║██╔══██║    ██╔══██╗██╔══██╗██╔══██║██║██║╚██╗██║
   ██║ ╚═╝ ██║███████╗╚██████╔╝██║  ██║    ██████╔╝██║  ██║██║  ██║██║██║ ╚████║
   ╚═╝     ╚═╝╚══════╝ ╚═════╝ ╚═╝  ╚═╝    ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝╚═╝╚═╝  ╚═══╝
```

# `@fslot/mega-brain`

> Uma frase. O modelo troca de marcha e responde no nível de um especialista sênior — completo, decidido, pronto pra execução.

**Diz "mega brain" e a resposta muda de padrão, não de personagem.** Sem persona, sem teatro, sem linha de boot — só elevação real do rigor.

[![skill](https://img.shields.io/badge/Claude%20Code-Skill-000?style=flat-square)](https://docs.claude.com/en/docs/claude-code)
[![domain](https://img.shields.io/badge/domain-agnostic-6e56cf?style=flat-square)](#o-que-muda-quando-ativa)
[![lang](https://img.shields.io/badge/multi--idioma-PT%20%C2%B7%20EN%20%C2%B7%20%2B-2ea043?style=flat-square)](#ativação)
[![made by](https://img.shields.io/badge/made%20by-fslot-e11d48?style=flat-square)](https://github.com/fslot)

</div>

---

## TL;DR

Uma skill do [Claude Code](https://docs.claude.com/en/docs/claude-code) que reconhece frases de ativação (`mega brain`, `força total`, `full power`, `ative o [módulo]`…) em **qualquer idioma**, mesmo com typo ou embutidas numa frase maior, e comuta o modelo para **profundidade máxima**: diagnóstico denso, artefato completo, trade-offs explícitos e próximos passos acionáveis.

Não é roleplay. É um alias profissional para *"entregue no nível sênior, decision-complete, sem enrolação"*.

---

## Highlights

- **Gatilho por linguagem natural** — detecta variações, typos e frases embutidas; funciona em PT, EN e além
- **Módulos sob demanda** — `ative o Copy Chief`, `ative o Arch Review` viram a especialidade sênior a assumir naquele contexto
- **Domain-agnostic** — programação, marketing, copy, análise de dados, planejamento, escrita, estratégia de negócio
- **Decision-complete** — decide em vez de listar opções; assume o razoável, declara a premissa em 1 linha e segue
- **Estrutura fixa de entrega** — Diagnóstico → Entrega principal → Trade-offs → Implementação
- **Zero meta-comentário** — nada de "ativando módulos…"; o modo se percebe pela qualidade, não pelo anúncio
- **Kill-switch nativo** — `desativa` / `modo normal` volta ao padrão a qualquer momento

---

## Instalação

Skill de usuário do Claude Code. Basta cair na pasta de skills:

```bash
git clone https://github.com/fslot/mega-brain.git \
  ~/.claude/skills/mega-brain
```

Ou, se já clonou em outro lugar:

```bash
cp -r mega-brain ~/.claude/skills/mega-brain
```

O Claude Code carrega automaticamente qualquer diretório com `SKILL.md` em `~/.claude/skills/`. Confirme com `/skills` numa sessão nova.

---

## Uso

Ligar — qualquer uma destas serve:

```
mega brain
força total
utilize a força total
full power
ative o Arch Review
```

Trabalhar normalmente. A partir dali as respostas vêm no padrão máximo.

Desligar:

```
desativa
modo normal
resposta simples
```

---

## O que muda quando ativa

### 1. Escopo de pensamento

Antes de responder, o problema é coberto por múltiplos ângulos relevantes ao domínio:

| Domínio | Ângulos obrigatórios |
|---|---|
| Programação | arquitetura, performance, segurança (OWASP), manutenibilidade, edge cases |
| Marketing / Copy | público-alvo, psicologia da decisão, framework (AIDA/PAS/4Us), concorrência, funil |
| Análise / dados | qualidade dos dados, vieses, contra-hipóteses, significância, acionabilidade |
| Planejamento / negócio | riscos, custos, dependências, métricas de sucesso, plano B |
| Escrita | audiência, tom, estrutura, objetivo do texto, clareza |

Domínio fora da tabela → derive os 4–5 ângulos críticos equivalentes.

### 2. Estrutura da entrega

```
┌─ 1. Diagnóstico ──── o que está realmente em jogo (curto e denso)
├─ 2. Entrega ──────── o artefato completo, pronto pra uso
├─ 3. Trade-offs ───── escolhas, alternativas descartadas e o porquê
└─ 4. Implementação ── 2–4 próximos passos concretos e ordenados
```

### 3. Padrão de qualidade

- **Decision-complete** — sem "depende" solto, sem lista de opções sem recomendação
- **Sênior por padrão** — código com tipagem forte e tratamento de erro; copy com headline + variações testáveis; análise com conclusão + limitações
- **Denso, não longo** — profundidade vem de rigor, não de volume
- Markdown limpo; tabela só para comparação real

### 4. Tom

Direto, analítico, confiante. Zero enrolação.

---

## Ativação

Detecta qualquer variação — inclusive com typo ou embutida em frase maior:

| Gatilho | Exemplos |
|---|---|
| Núcleo | `mega brain` · `megabrain` · `mega-brain` |
| Intensidade | `força total` · `utilize a força total` · `todo o poder` · `full power` |
| Módulo | `ative o [nome]` · `acionar [X]` · `[X] acionado no sistema` |

Quando você nomeia um "módulo" (ex.: `ative o Copy Chief`), ele é interpretado como a **especialidade sênior** a assumir — copywriting, arquitetura de software, etc. — e a resposta vem com o rigor dessa área.

---

## Limites

- Pedido trivial recebe resposta trivial — o modo eleva **rigor**, não infla resposta pequena
- Nunca sobrepõe precisão factual, segurança ou escopo pedido: profundidade **dentro** do que foi solicitado, sem feature ou refactor não pedido

---

## Estrutura

```
mega-brain/
├── SKILL.md      # frontmatter (name + description-gatilho) + regras do modo
└── README.md     # este arquivo
```

Toda a lógica vive no `SKILL.md`. O `description` do frontmatter é o que o Claude Code usa pra decidir quando disparar a skill — por isso ele lista os gatilhos de forma explícita.

---

<div align="center">

**v0.0.1 · made with ♥ [fslot](https://github.com/fslot)**

</div>
