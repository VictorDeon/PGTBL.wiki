# Plano de gerenciamento de custos

## Histórico de versões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|04/07/2017|0.1.0|Iniciando documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|04/07/2017|0.2.0|Criando template de custo|[Victor Arnaud](https://github.com/VictorArnaud)|
|30/07/2017|1.0.0|Finalizando primeira versão dos custos|[Victor Arnaud](https://github.com/VictorArnaud)|

***

## Sumário

1. <a href="#objetivos">Objetivos.</a>
1. <a href="#estimativa">Estimativa de custo para o software.</a>
1. <a href="#orcamento">Orçamento do projeto.</a>
1. <a href="#controle">Controle de custo.</a>

***

<a name="objetivos" /></a>
## 1. Objetivos

O objetivo principal deste documento é estabelecer como os custos do projeto, foi planejados e controlados durante todo o projeto que equivale a 1 ano e meio ou 20 meses, e fornecendo de maneira clara todos os processos e ferramentas utilizadas.

O PMBOK® Guide - Fifth Edition, define três processos para o gerenciamento de custos de um projeto, sendo esses: Estimar os custos; Definir orçamentos; Controlar custos;

<a name="estimativa" /></a>
## 2. Estimativa de custo para o software

A estimativa do custo para o software se da pela seguinte formula:

```
Orçamento = Custo de recursos humanos + Custo de serviços e equipamentos + Custo de Ferramentas.
```

Como pode ser observado na formula acima, as estimativas de custo foram divididas em três partes e o cálculo de cada um desses recursos são detalhados nas seções abaixo.

### 2.1 Recursos humanos

O custo dos recursos humanos para o software pode ser estimado baseando-se na quantidade de horas trabalhadas por semana pelo custo médio do valor/hora da equipe que irá trabalhar no produto. De acordo com o relatório de Gestão no Exercício de 2015, divulgado pelo Decanato de Planejamento e Orçamento da UnB, o custo anual de um aluno de engenharias da FGA é de R$ 11.040,00 em um ano. Sendo o custo do aluno por hora equivalente ao resultado dos cálculos abaixo:

```
Custo de um aluno da FGA por hora em um semestre = (Custo de um aluno da FGA por ano/2 semestres)/((Carga horária da engenharia de software/5 anos) / 2 semestres)
```

O custo de um aluno da FGA em um semestre é de R$ 11.040,00/2, que equivale a R$ 5.520,00. Logo:

```
projeto = R$ 11.040,00 + R$ 5.520,00 = R$ 16.560,00 em 3 semestres ou 1 ano e meio
```

De acordo com o guia do calouro, um crédito equivale a 15 horas-aula, logo por uma regra de três simples podemos chegar a conclusão de que 240 crédito para a conclusão do curso de engenharia de software da UnB-FGA estipulados pelo Matricula Web, equivale a 3600 horas-aula em 5 anos.

Como o software precisa ta pronto em 1 ano e meio o equivalente a 20 meses, vamos ter 1080 horas aulas para trabalhar.

```
5 anos = 3600 horas aulas
1 ano = 3600/5 = 720 horas aulas
1 semestre = 720/2 = 360 horas aulas
projeto = 720 + 360 = 1080 horas aulas
```

```
Custo de um aluno da FGA por hora = 16560/1080 = R$ 15,33 por hora de trabalho
```

De acordo com experiência de concepção, elaboração, construção e transição de um software podemos estimar que 20 horas semanais é o suficiente para a construção completa do produto, podendo haver variações devido a dificuldades em requisitos do software e de sua documentação.

Média de trabalho por semana: 20 horas (4 horas por dia da semana). Logo:

```
Custo por aluno de engenharia de software: R$ 15,33
Custo por semana: Média de trabalho x Custo = 20 x 15,33 = R$ 306,60
```

Já que o projeto tem duração de três semestre em que cada semestre tem duração de dezessete semanas, de acordo com o semestre estipulado no guia do calouro, o custo total levando em consideração apenas a hora aluno é:

```
projeto = 3 x 17 semanas = 51 semanas x 306,60 = 15.636,6
```

```
R$ 15.636,6 por integrante da engenharia de software
R$ 15.636,6 custo do time (1 integrante)
 ```
	 	
Esse é o custo para o projeto do software, na qual teremos um gerentes de projeto e um desenvolvedor:

|Papel|Quantidade de membros|Custo por hora de trabalho de cada membro|Horas trabalhadas na semana por cada membro|Custo total na semana|Duração do projeto em semanas|Custo total no projeto|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|Gerente de projeto|1|R$ 15,33|10|R$ 153,3|51|R$ 7.818,3|
|Desenvolvedor|1|R$ 15,33|10|R$ 153,3|51|R$ 7.818,3|
|Total|1|R$ 15,33|20|R$ 306,60|13|R$ 15.636,6|

**Observação**: Como tanto o desenvolvedor como o gerente é um estudante, o preço dos dois não irá variar, porém o preço por hora de trabalho de um desenvolvedor e de um gerente é completamente diferente.

### 2.2 Equipamentos e serviços

Os custos de equipamentos e serviços forma definidos no [plano de gerenciamento de aquisição](https://github.com/TeamBasedLearning/Service/wiki/Arquisi%C3%A7%C3%A3o) do projeto.

| |Total|
|:-:|:-:|
|Equipamentos|R$ 2.199,00|
|Serviço|R$ 4.887,744|
|Total|R$ 7.086,744|

### 2.3 Ferramentas

Todas as ferramentas utilizadas no projeto são gratuitas. Abaixo consta a lista de ferramentas utilizadas durante o projeto

|Ferramenta|Finalidade|Preço|
|:--------:|:--------:|:---:|
|Gantter|Gerenciamento do cronograma utilizado no projeto|R$ 0,00|
|RealtimeBoard|Criação de diagramas com o uso de boards|R$ 0,00|
|draw.io|Criação de diagramas|R$ 0,00|
|Google Drive|Armazenamento e edição colaborativa dos artefatos e documentos do projeto|R$ 0,00|
|Git e GitHub|Controle de versão do código para um bom gerenciamento do mesmo|R$ 0,00|
|Linux|Ambiente de desenvolvimento|R$ 0,00|
|Trello|Gestão de tarefas|R$ 0,00|

<a name="orcamento"></a>
## 3. Definir orçamentos

O orçamento do software encontra-se na tabela abaixo:

|Tipo de recurso|Custo|
|:-------------:|:----|
|Recursos humanos|R$ R$ 15.636,6|
|Equipamentos e serviços|R$ 7.086,744|
|Ferramentas|R$ 0,00|
|Total|R$ 22.723,344|

<a name="controle"></a>
## 4. Controlar Custos

Para controlar os custos será utilizado como base: o **AVM** que é uma adaptação da EVM tradicional, agregando valores de custo, cronograma e escopo, tudo isso relacionado com uma baseline planejada no inicio da release, os EVM estão localizados em cada release do projeto.