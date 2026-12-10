# Validação

Execução no Postman Collection Runner em 10/12/2026: uma iteração, sem environment, 57 testes aprovados, zero reprovados, ignorados ou erros de execução. Duração 4,088 s; resposta média 453 ms.

| Requisição | Testes | HTTP observado |
|---|---:|---:|
| Metadados | 9 | 200 |
| Períodos | 8 | 200 |
| Rebanho por UF | 9 | 200 |
| Rebanho nacional | 11 | 200 |
| Série histórica | 8 | 200 |
| Tabela inexistente | 4 | 500 |
| Período inválido (1900) | 4 | 200 |
| Variável inexistente | 4 | 500 |

As consultas funcionais verificam status, JSON, dimensões, cobertura territorial, valores e consistência entre a soma das 27 UFs e o total nacional. A série histórica verifica os seis períodos selecionados dinamicamente.

Tabela e variável 999999 retornaram um objeto com statusCode 500 e message "Internal server error". Os testes registram esse comportamento, não o consideram ideal. Uma alteração futura no tratamento de erros poderá exigir revisão das expectativas.

O ano 1900 retornou HTTP 200 com array vazio. O consumidor deve verificar o conteúdo, além do status HTTP.

A validação foi feita na coleção original no Runner. Uma nova importação independente do arquivo exportado ainda não foi executada.
