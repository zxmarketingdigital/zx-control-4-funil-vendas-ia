# AGENTS.md — ZX Control 4 · Setup de Funil de Vendas com IA (Kit Lançador)

Instruções operacionais para qualquer agente de IA (Claude Code, Codex, Cursor, Gemini CLI,
Copilot ou outro) que for trabalhar neste repositório ou conduzir um aluno por ele.

Repositório: `zxmarketingdigital/zx-control-4-funil-vendas-ia` · Setup 14 da v4 "Launch".

---

## 1. O que é

Um orquestrador + 7 skills que o aluno instala no próprio agente para lançar, de ponta a ponta,
um produto digital **low-ticket white-label** (R$ 9–97, pagamento único):

```
planejar produto → criar o mini-app de IA do nicho → landing page → checkout Pagar.me
→ funil (order bump + upsell) → entrega (acesso ao mini-app) → divulgação em massa
```

O repositório **não contém o produto**. Ele contém o método: cada skill é um documento
autossuficiente que descreve a anatomia do artefato a construir. O agente lê a skill e constrói
o artefato na máquina do aluno.

Público-alvo: aluno **não programador**. Ele conduz e aprova; o agente escreve, monta e organiza.

---

## 2. Mapa de arquivos

```
README.md                                  sinopse de uma linha
CLAUDE.md                                  onboarding do aluno (prosa, passo a passo)
AGENTS.md                                  este arquivo
skills/
  kit-lancador/
    SKILL.md                               orquestrador: menu, roteamento, gates
    estado.py                              progresso persistido (stdlib pura)
    marca.py                               contrato de marca: cor, logo, contraste
    test_marca.py                           testes do contrato de marca
  planejar-produto-lowticket/SKILL.md      etapa 1
  criar-miniapp/SKILL.md                   etapa 2
  lp-lowticket/SKILL.md                    etapa 3
  checkout-white-label/SKILL.md            etapa 4
  funil-lowticket/SKILL.md                 etapa 5
  entregar-miniapp/SKILL.md                etapa 6
  divulgar-lowticket/SKILL.md              etapa 7
```

Nenhum build, nenhuma dependência externa: só Markdown e Python de biblioteca padrão. Pillow é
opcional (carrossel da etapa 7) e tem fallback.

---

## 3. Instalação (uma vez, na máquina do aluno)

```bash
mkdir -p ~/.claude/skills && cp -R skills/* ~/.claude/skills/
```

Instala 8 skills: o orquestrador `kit-lancador` + as 7 etapas.

Em agentes que não leem `~/.claude/skills/`, aponte o leitor de skills para a pasta `skills/`
deste repositório. Os caminhos canônicos dos helpers continuam sendo
`~/.claude/skills/kit-lancador/estado.py` e `~/.claude/skills/kit-lancador/marca.py` — as skills
chamam esses caminhos literalmente. Se instalar em outro lugar, ajuste as chamadas.

Depois da instalação o Kit funciona **de qualquer pasta**, com este repositório fechado: o estado
e os helpers vivem fora dele.

---

## 4. Como entrar no fluxo

Com o repositório aberto, o aluno escreve:

> `leia o CLAUDE.md e me conduza`

O agente carrega o menu numérico das 7 etapas, mostrando o que já foi feito e o que falta:

```
1. Planejar produto (oferta/blueprint)
2. Agente Criador de Mini-Apps (constrói o app do nicho do zero)
3. Landing page
4. Checkout Pagar.me
5. Funil (order bump + upsell + copy)
6. Entrega (provisionar acesso ao mini-app)
7. Divulgação (email + posts + carrossel)

S. Status   ·   C. Continuar de onde parei   ·   R. Refazer uma etapa
```

`INICIAR` começa do 1. `C` retoma exatamente onde parou.

---

## 5. Máquina de estados (ordem é lei)

| # | Gate | Skill | Produz |
|---|------|-------|--------|
| 1 | `planejar` | `/planejar-produto-lowticket` | Blueprint da oferta (preço, benefit stack, order bump, upsell, garantia) |
| 2 | `criar-miniapp` | `/criar-miniapp` | Mini-app de IA do nicho do zero (1–5 agentes): painel + demo + apresentação + proposta |
| 3 | `lp` | `/lp-lowticket` | Landing page HTML single-file com a marca do aluno |
| 4 | `checkout` | `/checkout-white-label` | Checkout transparente Pagar.me (principal + order bump) |
| 5 | `funil` | `/funil-lowticket` | Copy do funil: order bump, upsell OTO, recuperação de checkout |
| 6 | `entrega` | `/entregar-miniapp` | Provisionamento de acesso (credenciais + email de boas-vindas) |
| 7 | `divulgar` | `/divulgar-lowticket` | Email de lançamento, copy de post social, carrossel PNG |

**Cada gate só libera com o anterior `done`.** Não pular etapa. A etapa 3 (LP) exige a 2
(mini-app) porque a página precisa anunciar exatamente o app que existe — não um app imaginado.

### Estado

Fonte da verdade: `~/.kit-lancador/estado.json`. Leia e escreva **só** pelo helper (escrita
atômica, nunca editar o JSON à mão):

```bash
python3 ~/.claude/skills/kit-lancador/estado.py status            # tabela dos 7 gates + próximo
python3 ~/.claude/skills/kit-lancador/estado.py continuar         # imprime o próximo gate pendente
python3 ~/.claude/skills/kit-lancador/estado.py can <gate>        # exit 0 libera, 1 bloqueado
python3 ~/.claude/skills/kit-lancador/estado.py start <gate>      # marca in-progress
python3 ~/.claude/skills/kit-lancador/estado.py done <gate> <art> # marca done + caminho do artefato
python3 ~/.claude/skills/kit-lancador/estado.py gate <gate>       # JSON de um gate
python3 ~/.claude/skills/kit-lancador/estado.py redo <gate>       # volta um gate pra pending
python3 ~/.claude/skills/kit-lancador/estado.py abortar           # arquiva e zera o estado
```

Protocolo de toda etapa: `can <gate>` → `start <gate>` → trabalho → `done <gate> <artefato>`.

`abortar` é destrutivo para o progresso corrente (arquiva e zera). Confirme com o aluno antes.

---

## 6. Marca do aluno (nada hardcoded)

Identidade visual em `~/.operacao-ia/config/marca.json` (ou no diretório de
`OPERACAO_IA_CONFIG_DIR`). Campos cobertos pelo contrato: `marca`, `cores.acento` (cor da marca,
obrigatória), `cores.primaria`, `cores.secundaria`, `cores.fundo`, `logo`, `cor_padrao_zx`.
Os demais campos (nicho, persona, tom, cta, preço) são preservados intactos.

```bash
python3 ~/.claude/skills/kit-lancador/marca.py check          # exit 0 se nome+cor existem
python3 ~/.claude/skills/kit-lancador/marca.py path           # caminho exato do marca.json
python3 ~/.claude/skills/kit-lancador/marca.py resolve        # JSON final p/ as etapas
python3 ~/.claude/skills/kit-lancador/marca.py set --json -   # grava valores via stdin
python3 ~/.claude/skills/kit-lancador/marca.py texto-sobre '#RRGGBB'
```

`marca.py` é o **único** lugar que valida cor, copia logo e decide o texto sobre a cor da marca.
Não reimplementar essa lógica dentro de uma etapa. Se não houver marca, pergunte ao aluno em vez
de assumir: o padrão âmbar da ZX só entra se ele recusar informar a cor, e com aviso explícito.

Prefira `set --json -` (stdin) a flags soltas: evita problemas de aspas e shell.

---

## 7. Artefatos gerados

Tudo em `~/kit-lancador-artefatos/`, organizado por etapa:

```
planejar/blueprint-oferta.md
miniapp/manifest.json              + o mini-app scaffoldado
lp/index.html
checkout/checkout-preview.html     checkout/functions/api/checkout.js     checkout/nota-stub.md
funil/copy-funil.md
entrega/email-credenciais.md
divulgar/email-lancamento.md  email-lancamento.html  post-social-<rede>.md
divulgar/carrossel/carrossel.html  carrossel/copy.txt  build_carrossel.py
```

As etapas seguintes **leem** os artefatos das anteriores. O preço sai sempre do blueprint da
etapa 1 — nunca hardcoded, nunca aceito do browser. A LP e a entrega descrevem só os agentes que
existem de verdade em `miniapp/manifest.json`.

---

## 8. Regras duras

**Segredos.** Este repositório é público. Nenhuma credencial entra aqui nem em git. Conta
Pagar.me, domínio, Pixel e chaves de API vivem **só** em `~/.operacao-ia/config/*.env` na máquina
do aluno. Credenciais são pedidas na hora de usar, nunca "depois". Sem credencial Pagar.me, o
checkout roda em modo STUB/preview — isso é o caminho normal, não um erro.

**Nada dispara sem confirmação explícita.** Email e WhatsApp de divulgação rodam em dry-run até
o aluno dar o OK. A etapa 5 só gera copy e estrutura; não dispara nada.

**Autossuficiência.** Cada skill embute o método completo. Nenhuma etapa invoca skill, template,
projeto ou serviço externo à máquina do aluno. Se você tiver ferramentas internas equivalentes,
pode usá-las para acelerar — opcional; o caminho padrão constrói a partir da anatomia da skill.

**Régua anti-reembolso.** O objetivo é `conversão × (1 − reembolso)`, não conversão pura. Sem
promessa de renda, sem garantia falsa, sem urgência inventada. Benefit stack ancorado em valor
honesto. Toda etapa de copy aplica essa régua.

**Pergunte antes de adivinhar.** Nicho, promessa, número de agentes, cor, logo, preço: tudo vem
das respostas do aluno. Em dúvida, pergunte — não assuma.

---

## 9. Trabalhando no repositório (manutenção)

- Mudança de método é mudança de `SKILL.md`. Mantenha o campo `description` do frontmatter
  cobrindo os gatilhos em português que o aluno realmente digita — é por ele que a skill é
  encontrada.
- Mexeu em `marca.py`? Rode `python3 skills/kit-lancador/test_marca.py`.
- `estado.py` e `marca.py` são stdlib pura, de propósito. Não adicione dependência.
- A ordem dos gates em `estado.py` (`GATES`) e a tabela em `kit-lancador/SKILL.md` precisam bater.
- O aluno roda a cópia **instalada** (`~/.claude/skills/...`), não a do repositório. Depois de
  editar, reinstale com o `cp -R` da seção 3.
