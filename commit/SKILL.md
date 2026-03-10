---
name: commit
description: Gera uma mensagem de commit Git seguindo Conventional Commits, analisando as mudanças staged. Use quando o usuário quiser commitar ou pedir ajuda para escrever uma mensagem de commit.
argument-hint: "[contexto opcional ou número da issue]"
allowed-tools: Bash, Read, Grep
---

# Gerar mensagem de commit

Analise as mudanças staged e gere uma mensagem de commit seguindo o padrão **Conventional Commits**.

## Passo 1 — Ver as mudanças

```bash
git diff --cached --stat
git diff --cached
```

Se não houver nada staged, verifique o status geral:

```bash
git status
git diff --stat
```

## Passo 2 — Obter o nome da branch atual

Execute o comando abaixo:

```bash
git rev-parse --abbrev-ref HEAD
```

O nome da branch será usado como prefixo da mensagem, exatamente como retornado.

## Passo 3 — Compor a mensagem

**Formato:**
```
<nome-da-branch>: <assunto imperativo em inglês ou português, ≤72 chars>

[corpo opcional: explica o porquê da mudança]

[rodapé opcional: referencias, breaking changes, closes #issue]
```

**Exemplos:**
- `feat/RW-2178: salvar plano de medicamentos antes de redirecionar ao carrinho`
- `fix/RW-999: corrigir cálculo de total do carrinho`
- `main: atualizar dependências`

**Regras:**
- Assunto em modo imperativo: "adicionar" não "adicionado", "add" não "added"
- Sem ponto final no assunto
- Máximo 72 caracteres no assunto
- Corpo separado do assunto por linha em branco
- Se houver argumento `$ARGUMENTS`, referencie no rodapé como `Refs: $ARGUMENTS`

## Passo 5 — Apresentar resultado

Exiba a mensagem formatada em bloco de código e pergunte ao usuário se deseja executar o commit ou ajustar algo.

Se o usuário confirmar, execute:

```bash
git commit -m "$(cat <<'EOF'
<mensagem gerada>
EOF
)"
```
