# API de Agregados do IBGE

[Documentação oficial](https://servicodados.ibge.gov.br/api/docs/agregados?versao=3) | [Tabela SIDRA 3939](https://sidra.ibge.gov.br/tabela/3939)

API REST pública, sem autenticação nas consultas utilizadas. Base: https://servicodados.ibge.gov.br/api/v3.

## Configuração

| Variável | Valor |
|---|---|
| baseUrl | https://servicodados.ibge.gov.br/api/v3 |
| tabela | 3939 |
| ano | 2025 |
| variavel | 105 |
| localidades | N3[all] |
| classificacao | 79[2670] |

N1[all] representa o Brasil; N3[all], as UFs. A unidade é cabeças. A classificação 79, categoria 2670, seleciona bovinos.

## Consultas GET

- /agregados/3939/metadados
- /agregados/3939/periodos
- /agregados/3939/periodos/2025/variaveis/105?localidades=N3[all]&classificacao=79[2670]
- Mesmo endpoint com localidades=N1[all] para o total nacional.
- Mesmo endpoint com os seis períodos mais recentes separados por | para a série histórica.

Os metadados identificam a pesquisa e as dimensões. Os períodos retornam uma lista de anos. As consultas de dados retornam um array de variáveis, com resultados, classificações e séries por localidade. Os valores anuais são strings numéricas nas respostas verificadas.

A primeira requisição limpa as variáveis dinâmicas. A segunda define primeiroAnoDisponivel, ultimoAnoDisponivel e periodosHistoricos. A terceira grava totalUFs e anoTotalUFs, utilizados pela quarta. Execute em ordem.

Os dados são anuais e sujeitos a revisões. Não representam preços, estoques em tempo real ou previsões.
