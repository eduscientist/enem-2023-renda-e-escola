# ENEM 2023: quanto pesam a renda e a escola na nota?

Análise dos microdados do ENEM 2023, do INEP, com DuckDB e Matplotlib.

![Média por renda da família e tipo de escola](enem2023_4_renda_escola.png)

## Principais resultados

- **A nota sobe com a renda** em todas as faixas.
- **A renda não explica tudo.** Entre famílias de renda parecida, a rede estadual fica bem abaixo das redes federal e privada.
- **As federais se destacam.** A partir da terceira faixa de renda, a média iguala ou supera a das privadas.

| Escola | Alunos | Média |
|---|---:|---:|
| Privada | 214.740 | 616,7 |
| Federal | 43.946 | 595,0 |
| Municipal | 5.832 | 523,2 |
| Estadual | 456.911 | 510,8 |

## Limitações

Os resultados mostram associação, não causa. Muitas federais selecionam os alunos, e a renda é declarada pelo participante. A lista completa está no notebook.

## Como reproduzir

1. Instale: `pip install duckdb matplotlib jupyterlab`
2. Baixe os [microdados do ENEM 2023](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem).
3. Coloque o notebook e o `MICRODADOS_ENEM_2023.csv` na pasta `bigdata-projetos`, dentro da sua pasta pessoal.
4. Abra o notebook no JupyterLab e execute todas as células.

## Autor

Eduardo dos Santos Souza
