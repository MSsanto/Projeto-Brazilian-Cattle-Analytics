# Brazilian Cattle Analytics — Desafio Sahid

Projeto de consumo e testes de APIs REST com Postman, usando um caso real de dados sobre rebanho bovino brasileiro.

## Objetivo

Consultar a API pública de Agregados do IBGE, interpretar respostas JSON, validar status HTTP, parâmetros e conteúdo com testes automatizados no Postman. O projeto é voltado à demonstração técnica do desafio Sahid, não à reprodução integral de um pipeline de dados.

## Primeira requisição

- Método: `GET`
- Endpoint: `https://servicodados.ibge.gov.br/api/v3/agregados/3939/periodos/2024/variaveis/105`
- Query parameter `localidades`: `N3[all]` (todas as unidades da federação)
- Query parameter `classificacao`: `79[2670]` (categoria bovinos)
- Header: `Accept: application/json`

```http
GET https://servicodados.ibge.gov.br/api/v3/agregados/3939/periodos/2024/variaveis/105?localidades=N3[all]&classificacao=79[2670]
Accept: application/json
```

A disponibilidade do ano e o formato retornado serão confirmados na execução. Não presumimos resultados sem testá-los.

## Etapas

1. Construir a requisição no Postman.
2. Conferir o JSON e documentar o contrato observado.
3. Criar testes automatizados para respostas válidas.
4. Explorar cenários de erro e documentar as respostas reais.
5. Exportar a coleção Postman e preparar a demonstração narrada.

## Origem do caso de uso

Baseado em [Exportacaodegado](https://github.com/MSsanto/Exportacaodegado), particularmente na extração de dados da API do IBGE em `src/extract_ibge.py`. Os dados de exportação do projeto original são obtidos sobretudo de arquivos oficiais do MDIC; não se afirma aqui uma integração de API Comex Stat já implementada.
