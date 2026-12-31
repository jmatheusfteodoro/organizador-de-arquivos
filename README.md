# Organizador de Arquivos (Shell)

Scripts em **Bash** para praticar Linux: geração de arquivos de teste e organização por extensão.

## O que tem aqui

- `organizar.sh` — cria a pasta `bagunca/` e gera 120 arquivos de teste (30 de cada extensão: `.txt`, `.jpg`, `.pdf` e `.py`), simulando uma pasta desorganizada
- Arquivos de exemplo gerados durante os testes (`.txt`, `.jpg`, `.pdf`, `.py`)

## Como executar

```bash
chmod +x organizar.sh
./organizar.sh
```

Isso cria a pasta `bagunca/` com os arquivos de teste.

## Conceitos praticados

- Scripts `.sh` com `#!/bin/bash`
- Laços `for` aninhados e expansão de intervalos `{1..30}`
- `mkdir -p`, `touch` e navegação pelo terminal
- Versionamento com Git/GitHub

## Próximos passos

- [ ] Script que **move** cada arquivo para uma pasta da sua extensão (`documentos/`, `imagens/`, `pdfs/`, `codigos/`)
- [ ] Receber a pasta-alvo como argumento (`./organizar.sh ~/Downloads`)
- [ ] Gerar um relatório com a contagem de arquivos por extensão usando `find`, `grep` e pipes
- [ ] Registrar as ações em um arquivo de log com data e hora
