# Site do LBB — Laboratório de Bioinformática e Biodiversidade (UEG)

Site institucional do laboratório, construído com
[MkDocs Material](https://squidfunk.github.io/mkdocs-material/) e
publicado automaticamente via GitHub Pages.

**Site:** <https://lbb-ueg.github.io/>

## Como editar

Todo o conteúdo fica em arquivos Markdown dentro de `docs/`:

| Arquivo | Página |
| --- | --- |
| `docs/index.md` | Início |
| `docs/pesquisa.md` | Linhas de pesquisa |
| `docs/equipe.md` | Equipe |
| `docs/publicacoes.md` | Publicações |
| `docs/tutoriais/` | Tutoriais (um arquivo por tutorial) |
| `docs/contato.md` | Contato |

Qualquer *push* na branch `main` reconstrói e publica o site
automaticamente (GitHub Actions, ~1 minuto).

## Como adicionar um tutorial

1. Crie `docs/tutoriais/meu-tutorial.md`.
2. Adicione a entrada no `nav:` do `mkdocs.yml`, na seção `Tutoriais`.
3. Adicione um card em `docs/tutoriais/index.md`.
4. Commit e push.

## Rodar localmente (opcional)

```bash
pip install mkdocs-material
mkdocs serve
# abra http://127.0.0.1:8000
```
