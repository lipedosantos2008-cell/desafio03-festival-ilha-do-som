# Desafio 03 – O Mistério do Festival Ilha do Som

## 1. Identificação

## Squad

| Integrante | Trilha |
|---|---|
| _Felipe Oliveira dos Santos_ | Ciência de Dados |
| _Maria Eduarda Silva Parente_ | Ciência de Dados |


**Trilha desenvolvida:** Ciência de Dados

## 2. Ferramenta utilizada

Google Sheets (Google Planilhas). A planilha completa também está baixada aqui em [`analise/Planilha modelo do squad – Desafio 03.xlsx`](analise/Planilha modelo do squad – Desafio 03.xlsx).

## 3. Link da planilha

[ Acessar a planilha do projeto](https://1drv.ms/x/c/532c57b6a950bd53/IQAmSr923jMSRLCdFAF1ODbtAfdImn2hJ3Jfz_l0YYmPSwI?e=fS0Xt7)

**Permissão de acesso:** Qualquer pessoa com o link — Leitor.

## 4. Como desenvolvi a análise

**Tratamento dos dados:** primeiro, organizei os dados de vendas e fiz a limpeza necessária. Padronizei os nomes dos locais e os horários, converti os valores para números e identifiquei as linhas repetidas, para conseguir trabalhar com a base sem perder as informações originais.

**Preparação dos relatos:** depois, organizei os relatos por local, horário e tipo de problema. Considerei como reclamações os relatos classificados como Fila, Estoque e Pagamento, referentes aos quatro pontos de venda.

**Cruzamento dos dados:** comparei as reclamações com os valores vendidos em cada local e faixa horária. Assim, consegui observar onde havia mais problemas e se eles coincidiam com uma queda nas vendas.

**Mapas de calor:** montei dois mapas para facilitar a visualização: um mostra o valor vendido por local e horário, e o outro mostra a quantidade de reclamações em cada faixa.

## 5. Respostas às três perguntas

**1. Em qual horário e setor houve mais reclamação?**

O horário com mais reclamações foi das 20h às 22h, com 22 relatos de problema. A combinação com maior quantidade foi a Praça de Alimentação, nesse mesmo horário, com 10 relatos.

**2. Qual foi o principal motivo das reclamações em cada local?**

- **Bar Central:** Fila, com 5 relatos.
- **Bar Lagoa:** empate entre Fila e Pagamento, com 3 relatos cada.
- **Bar Palco Principal:** Pagamento, com 4 relatos.
- **Praça de Alimentação:** Estoque, com 5 relatos.

No ponto crítico, que foi a Praça de Alimentação entre 20h e 22h, Estoque também foi o motivo mais citado.

**3. Onde e quando as reclamações coincidem com a queda nas vendas?**

O principal ponto foi a Praça de Alimentação, entre 20h e 22h. As vendas passaram de R$ 33.803,26 para R$ 27.538,66 em comparação com a faixa anterior, uma queda de aproximadamente 18,53%. Nesse período também foram registrados 10 relatos de problemas.

## 6. Mapas de calor

### Mapa de calor de vendas

![Mapa de calor de vendas](imagens/mapa_vendas.png)

### Mapa de calor de reclamações

![Mapa de calor de reclamações](imagens/mapa_relatos.png)

## 7. Resumo – Contrato de saída

| Campo | Resultado |
|---|---|
| ponto_critico | Praça de Alimentação, 20h - 22h |
| principal_motivo | Estoque |
| qtd_relatos_ponto_critico | 10 |
| variacao_vendas | -18,53% |
| recomendacoes | Reforçar o controle de estoque; planejar melhor a quantidade de alimentos e bebidas; melhorar a comunicação entre os responsáveis pelos pontos de venda. |

## 8. Recomendações para a diretoria

1. **Reforçar o controle de estoque:** acompanhar a quantidade de produtos disponíveis e organizar reposições antes dos horários de maior movimento, principalmente na Praça de Alimentação.
2. **Melhorar o planejamento:** estimar melhor a quantidade de alimentos e bebidas necessária para cada horário, considerando o aumento do público durante os shows.
3. **Aprimorar a comunicação:** melhorar a comunicação entre os responsáveis pelos pontos de venda para identificar problemas mais rápido e resolver situações de falta de produtos ou dificuldades no atendimento.

## 9. Conclusão

A análise mostrou que a Praça de Alimentação, entre 20h e 22h, foi o principal ponto crítico do festival. Nesse período, foram registrados 10 relatos de problemas, principalmente relacionados ao estoque, e as vendas caíram aproximadamente 18,53% em comparação com a faixa anterior.

Com o cruzamento das duas bases, foi possível perceber que os problemas relatados pelo público apareceram junto com a queda nas vendas. Mesmo assim, como a análise considera apenas dois dias de evento, os resultados indicam uma relação entre esses fatores, mas não permitem afirmar que um único problema causou todo o prejuízo.

O desenvolvimento do projeto ajudou a praticar a organização, a limpeza e a análise de dados, além de transformar os resultados em sugestões que podem melhorar a operação nas próximas edições do festival.
