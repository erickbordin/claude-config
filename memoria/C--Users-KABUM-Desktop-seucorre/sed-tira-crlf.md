---
name: sed-tira-crlf
description: "No Git Bash do SeuCorre, sed -i converte arquivos CRLF em LF e infla o diff; editar com Edit ou python preservando newline"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 8022e53c-c1f5-4612-b9a1-251cb92dbff5
  modified: 2026-11-29T20:48:16.044Z
---

Muitos arquivos do SeuCorre (Java, JSX, testes) estão em CRLF no repositório. `sed -i` no Git Bash grava LF e o diff vira o arquivo inteiro (aconteceu duas vezes em 29/11/2026).

**Why:** diff inflado esconde a mudança real e polui o commit.

**How to apply:** editar com a ferramenta Edit; em troca mecânica, usar python abrindo com `newline=''`. Depois de qualquer edição por shell, conferir `git diff --stat`. Ao delegar a subagente, avisar no prompt.
