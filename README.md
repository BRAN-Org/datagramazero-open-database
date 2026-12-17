# DataGramaZero Open Database

<p align="left">
  <a href="https://doi.org/10.5281/zenodo.23593504"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.23593504.svg" alt="Zenodo DOI"></a> <a href="#resumo-técnico"><img src="https://img.shields.io/badge/Status-Completo-brightgreen" alt="Status"></a> <img src="https://img.shields.io/badge/Registros-487-blue" alt="Registros"> <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-CC_BY--NC--SA_4.0-lightgrey" alt="CC BY-NC-SA 4.0"></a>
</p>

Base bibliométrica completa dos 487 artigos e ensaios publicados na DataGramaZero — Revista de Ciência da Informação (1999–2015), estruturada a partir do acervo do CEDAP/UFRGS e reconciliada com a Base ABCDM (FCI/UnB).

---

## Resumo Técnico

| Atributo | Valor |
| :--- | :--- |
| **Fonte primária** | Repositório Lume/CEDAP UFRGS (`hdl:20.500.11959/1269`) e Base ABCDM/UnB |
| **Cobertura** | `1999–2015` — `17/17` edições/anos |
| **Registros** | `487` artigos (`100.0%` com PDF/arquivo, `99.6%` com resumo) |
| **Status** | 🟢 **Completo** (`CI: OK`, 0 duplicados, SHA-256 verificado) |
| **Completude** | Autores `100.0%` · Resumos `99.6%` · Keywords `98.2%` · PDF `100.0%` |
| **Paridade de formatos** | 100% sincronizado (JSON, CSV e SQLite + FTS5) |
| **Preservação** | Hash SHA-256 em [`provenance.json`](provenance.json) · Zenodo: [`10.5281/zenodo.23593504`](https://doi.org/10.5281/zenodo.23593504) |

---

## Cobertura por Ano / Edição

- **Edições / anos catalogados:** `17/17` (`100.0%`)  
- **Lacunas identificadas:** Nenhuma lacuna no período.

`🟢 Presente` · `🔴 Lacuna na fonte` · `⚪ Ano sem edição`

```text
1999–2007 | 🟢 1999(6) 🟢 2000(23) 🟢 2001(26) 🟢 2002(29) 🟢 2003(27) 🟢 2004(30) 🟢 2005(23) 🟢 2006(27) 🟢 2007(27)
2008–2015 | 🟢 2008(31) 🟢 2009(34) 🟢 2010(35) 🟢 2011(39) 🟢 2012(43) 🟢 2013(39) 🟢 2014(25) 🟢 2015(23)
```

---

## Estrutura dos Dados

Arquivos prontos para uso em `data/`:
- `data/datagramazero_articles.json` — Matriz completa conforme [`schemas/article.v1.schema.json`](schemas/article.v1.schema.json).
- `data/datagramazero_articles.csv` — Tabela UTF-8 com BOM (compatível com Excel, R e pandas).
- `data/datagramazero_articles.sqlite` — Banco SQLite3 com tabela `articles` e índice full-text `articles_fts`.

**Campos principais:** `id`, `doi`, `title`, `authors`, `year`, `abstract`, `keywords`, `url`, `pdf_url`, além de `title_en`, `abstract_en`, `keywords_en`, `volume`, `number`, `issue`, `month`, `section`, `source_file`.

---

## Uso Rápido

```python
import pandas as pd
df = pd.read_json("data/datagramazero_articles.json")
print(len(df), df["year"].min(), df["year"].max())
```

```bash
sqlite3 data/datagramazero_articles.sqlite "SELECT year, COUNT(*) FROM articles GROUP BY year ORDER BY year;"
```

---

## Notas e Limitações

- Cobre integralmente os 16 volumes / 96 fascículos até o encerramento do periódico em 2015.
- Inclui recuperação das edições de junho/2007 e outubro/2015 a partir da Base ABCDM/UnB; apenas 2 registros não possuíam resumo na origem (`99,6%` de cobertura).
- A revista não adotou DOIs nativos; cada artigo é identificado por slug canônico determinístico (`dgz-vXX-nXX-aXX`).

---

## Citação e Licença

```bibtex
@misc{datagramazero_open_database_2026,
  author       = {BRAN Org},
  title        = {DataGramaZero Open Database},
  year         = {2026},
  publisher    = {BRAN Org},
  doi          = {10.5281/zenodo.23593504},
  url          = {https://doi.org/10.5281/zenodo.23593504}
}
```

**ABNT:** BRAN ORG. **DataGramaZero Open Database**. 2026. DOI: 10.5281/zenodo.23593504. Disponível em: `<https://doi.org/10.5281/zenodo.23593504>`.

Dados sob [CC BY-NC-SA 4.0](LICENSE) (uso acadêmico e científico com atribuição); scripts em `scripts/` sob GPL-3.0.
