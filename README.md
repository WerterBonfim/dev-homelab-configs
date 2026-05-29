# Home Lab Configs

Scripts shell (`.sh`) e documentação (Markdown) para administrar sistemas em **Debian**, **Alpine Linux** e **Fedora** no home lab.

## Estrutura

| Diretório   | Conteúdo                                      |
|-------------|-----------------------------------------------|
| `debian/`   | Scripts e notas específicas para Debian       |
| `alpine/`   | Scripts e notas específicas para Alpine       |
| `fedora/`   | Scripts e notas específicas para Fedora       |
| `scripts/`  | Utilitários compartilhados entre distribuições |
| `docs/`     | Documentação geral (procedimentos, diagramas) |

## Convenções

- Scripts: `set -euo pipefail` quando fizer sentido; comentário no topo com propósito e distro alvo.
- Markdown: um tópico por arquivo; nomes em kebab-case (ex.: `instalar-docker.md`).
- Não commitar segredos (`.env`, chaves, tokens). Use `.gitignore` e variáveis no ambiente.

## Uso

```bash
# Exemplo: tornar script executável e rodar
chmod +x debian/exemplo.sh
./debian/exemplo.sh
```

## Licença

Uso pessoal / home lab. Ajuste conforme necessário.
