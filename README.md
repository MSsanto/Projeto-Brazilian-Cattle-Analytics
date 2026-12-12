# Brazilian Cattle Analytics

Desafio técnico Sahid — consumo e validação de API REST com Postman.

O projeto explora a API pública de Agregados do IBGE para consultar o efetivo bovino brasileiro. A proposta de produto é uma plataforma de inteligência pecuária para cooperativas, consultorias e analistas, usando dados oficiais como base de análise territorial e histórica.

## Resultado

Em 10/12/2026, a coleção executou oito requisições e 57 testes no Postman Runner, todos aprovados, sem environment. Duração: 4,088 s.

O dashboard integrado ao Postman Visualizer apresentou 234.251.041 cabeças em 2025, crescimento de 7,54% desde 2020 e variação anual de -1,66%.

## Execução

Baixe a [coleção Postman](postman/Brazilian_Cattle_Analytics.postman_collection.json) pelo botão Raw do GitHub e importe o JSON no Postman, selecione Run collection e execute as oito requisições na ordem apresentada, com uma iteração e sem environment. O ano principal é configurável na variável ano (2025). A série histórica usa os seis últimos períodos disponíveis. Abra a requisição 05 e selecione Visualize após a execução.

## Documentação

- [API e parâmetros](docs/API.md)
- [Testes e resultados](docs/TESTS.md)
- [Exemplo de resposta histórica](examples/historical-response.json)
- [Roteiro da demonstração](docs/WEBINAR.md)

## Reprodução independente

A execução de referência foi realizada no workspace de desenvolvimento. A reimportação em um workspace limpo e a nova execução ainda precisam ser validadas. Os 57 testes incluem respostas negativas esperadas; aprovação não significa que todos os endpoints retornam HTTP 200.

## Limitações

Os dados são anuais, não preços ou estimativas em tempo real. Tabela e variável inexistentes retornaram HTTP 500; período indisponível retornou HTTP 200 com array vazio. Os testes negativos registram o comportamento observado.

O caso de uso deriva do projeto [Exportacaodegado](https://github.com/MSsanto/Exportacaodegado), que utiliza a API do IBGE e arquivos oficiais do MDIC. Este protótipo concentra-se exclusivamente no IBGE.

Fonte: [API de Agregados v3](https://servicodados.ibge.gov.br/api/docs/agregados?versao=3), [SIDRA 3939](https://sidra.ibge.gov.br/tabela/3939).
