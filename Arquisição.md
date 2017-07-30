# Plano de gerenciamento de Aquisição

## Histórico de Revisões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|04/07/2017|0.1.0|Iniciando o documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|04/07/2017|0.2.0|Criação do template para o documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|04/07/2017|0.3.0|Criação do processo de aquisição|[Victor Arnaud](https://github.com/VictorArnaud)|

## Sumário

1. <a href="#objetivos">Objetivos.</a>
1. <a href="#descricao">Descrição dos processos e procedimentos de gerenciamento de aquisição.</a>
1. <a href="#registro">Registro de aquisições.</a>
1. <a href="#recursos">Recursos para aquisição</a>

<a name="objetivos" /></a>
## 1. Objetivo

O objetivo deste plano é descrever formalmente o processo de aquisição de recursos, tanto de bens quanto serviços, para o projeto. Contendo planejamento, descrição, evolução e custo, de cada uma das propostas de compra, que se fizerem necessárias, até a sua real aquisição.

<a name="descricao" /></a>
## 2. Descrição dos processos e procedimentos de gerenciamento de aquisição
 
![processo_aquisicao](https://user-images.githubusercontent.com/14116020/27897904-7089770e-61f9-11e7-84c0-6a20625c90fb.png)

### 2.1 Identificação da necessidade de aquisição

Uma vez identificada a necessidade de aquisição de um determinado bem ou serviço para o projeto, o membro que fez esta identificação deve relatar aos demais integrantes a necessidade desta aquisição e justificar a escolha da mesma.

### 2.2 Levantamento de contra proposta

Após receber a solicitação da aquisição necessária para o projeto, os demais membros deverão procurar por recursos concorrentes que atendam à necessidade levantada na etapa anterior além de fornecedores alternativos.

### 2.3 Condução da aquisição

Após ser discutido entre todos os membros do projeto, caso a necessidade de aquisição do recurso não seja viável, descarta-se a possibilidade de aquisição da mesma. Caso contrário será definido um responsável e uma data para a realizar a aquisição.

### 2.4 Controle e acompanhamento da aquisição

Etapa na qual o responsável pela aquisição fará o acompanhamento e monitoramento de eventuais mudanças no decorrer do processo de aquisição, conforme sejam necessárias.

<a name="registro" /></a>
## 3. Registro de aquisições

Etapa de finalização da aquisição dos recursos, garantindo que todo o processo de identificação, levantamento de contraproposta, condução e controle foram efetuados de maneira eficaz e o registro da documentação das aquisições na tabela abaixo:


|Item a ser adquirido|Necessidade/Finalidade|Valor(R$)|Quantidade|Total(R$)|Fornecedor|
|:------------------:|:--------------------:|:-------:|:--------:|:-------:|:--------:|
|Notebook HP Pavilion dm4|Desenvolvimento|R$ 2.199,00 unidade|1|R$ 2.199,00|HP|
|Energia|Desenvolvimento e Planejamento|R$ 0,0452 kW/h|1872 kW/h|R$ 846,144|CEB|
|Internet|Desenvolvimento e Planejamento|R$ 120,00 por mês|20 meses|R$ R$ 2.400,00|GVT|
|Servidor AWS|Deploy|US$0.061 por hora|12 meses|R$ 1.641,60|AWS|

**Observações**:

* O valor do dólar no mês de Julho de 2017 que realizamos o planejamento foi de US$ 1,00 = R$ 3,1341
* R$ média/kWh foi uma média que tiramos dos x meses da conta de energia de acordo com a CEB para o desenvolvimento do projeto.
* Energia: Adotemos um meio termo e assumamos que um computador opera a 130 watts e que ele permanece ligado 6 horas por dia ao longo de um mês, vamos calcular a operação ao longo de 1 ano e meio. Sendo assim, temos a seguinte equação:

```
Consumo = (130 w x 6 horas x 30 dias) / 1.000 = 93,6 kW/h mensais x 20 meses = 1872 kW/h
```

* De acordo com o site: http://www.aneel.gov.br/ranking-das-tarifas o KW/h equivale há R$ 0,452 no DF pela CEB.
* Adotando um meio termo em relação aos preços da internet NET, equivale ao preço mensal de R$ 120,00, com isso temos:

```
Consumo = (120 reais x 20 meses) = R$ 2.400,00 
```

* Para o servidor AWS, de acordo com o site: https://aws.amazon.com/pt/ec2/pricing/on-demand/, adotamos a região para Oeste dos EUA ao norte na California, que tem um preço mais acessivel de $0.061 por hora de uma máquina com 4GB de memória, iremos implementar ele somente daqui 8 meses logo:

```
US$ 1,00 = (R$ 3,1341 x US$0.061) = R$ 0,19 por hora
Consumo = (R$ 0,19 x 24h x 30 dias x 12 meses) = R$ 1.641,60
```

<a name="recursos" /></a>
## 4. Recursos para aquisição

Para cada item registrado na tabela de decisão de compra, deve ser contabilizado o custo total.
