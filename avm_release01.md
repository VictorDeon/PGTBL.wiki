# AVM Agile

## Sumário

1. <a href="#introducao">Introdução.</a>
1. <a href="#evm">EVM.</a>

<a name="introducao" /></a>
## Introdução

De acordo com o artigo AgileEVM – Earned Value Management in Scrum Projects a AgileEVM ( Agile Earned Value Management ) é uma adaptação da EVM tradicional, agregando valores de custo, cronograma e escopo, tudo isso relacionado com uma baseline planejada no inicio da release.

### 1.1 Uso do AgileEVM no projeto TBL

Tomando como base o AgileEVM definido no artigo, a equipe construiu uma adaptação que melhor refletisse o valor agredo ao longo das sprints e que auxiliasse no monitoramento e controle do escopo, do custo e do tempo no projeto.

Para isso foi definido o uso das métricas descritas na seção seguinte. Além das métricas proposta pelo artigo, foi usada também uma métrica para redimensionar o escopo inicial do projeto (PR - Pontos Replanejados), uma vez que os pontos atribuídos a uma estoria foram replanejados ao longo do projeto.

### 1.2 Métricas - Siglas, Significados e Fórmulas

|Sigla|Significado|Descrição/Fórmula|
|:---:|:----------|:----------------|
|PC (Points Completed)|Pontos Completados na Sprint|Pontos completos em cada sprint, considerando somente as histórias agregadas ao cliente|
|PSP (Planned Store Points)|Pontos Planejados na Release|É a soma dos Pontos Planejados Inicialmente para a Release|
|SPC (Story Points Completed)|Pontos Completados na Release atualmente|É a soma dos pontos completos na release, de acordo com as sprints.|
|EPC (Expected Percent Complete)|Porcentagem Planejada Concluída da Release|Número de sprints completadas / total de sprints|
|APC (Actual Percent Complete)|Porcentagem Atual da Release|SPC / PSP|
|CP (Cost Point)|Custo por ponto|Um ponto equivale a uma hora de trabalho, logo equivale ao (Preço do profissional por hora) * (Quantidade de integrantes trabalhando nesse ponto)|
|BAC (Budget At Complete)|Custo Total Planejado da Release, orçamento do projeto.|PSP * CP|
|AC (Atual Cost)|Custo Atual da Release|SPC * CP)|
|PV (Planned Value)|O valor do trabalho planejado para ser realizado com base no orçamento AC <= EV|EPC * BAC|
|EV (Earned Value)|O valor real do trabalho realmente realizado com base no orçamento, EV >= AC|APC * BAC|
|CV (Cost Variance)|Variação De Custo|EV - AC|
|SV (Schedule Variance)|Variação De Planejamento|EV - PV|
|CPI (Cost Performance Index)|Índice de Performance de Custo, CPI > 1 abaixo do orçamento, CPI = 1 está no orçamento e CPI < 1 está acima do orçamento |EV / AC|
|SPI (Schedule Performance Index)|Índice de performance de planejado, SPI > 1 o projeto está a frente do previsto, SPI = 1 o projeto está de acordo com o cronograma, SPI < 1 o projeto está atrás do previsto pelo cronograma.|EV / PV|
|EAC (Estimate At Complete)|Estimativa final de custo da release|AC + 1/CPI * (BAC - EV)|

<a name="evm" /></a>
## EVM

|Sprint|PC|PSP|SPC|EPC|APC|CP|BAC|AC|PV|EV|CV|SV|CPI|SPI|EAC|
|:----:|--|---|---|---|---|--|---|--|--|--|--|--|---|---|---|
|Sprint01|96|250|96|38%|16%|R$ 15.33|R$ 3.832,50|R$ 1.471,68|R$ 638.75|R$ 1.471,68|0,00|832,93|1|2.30|
