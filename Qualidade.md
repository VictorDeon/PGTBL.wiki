# Plano de gerenciamento de qualidade

## Histórico de versões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|04/07/2017|0.1.0|Iniciando documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|04/07/2017|1.0.0|Finalizando a primeira versão do documento|[Victor Arnaud](https://github.com/VictorArnaud)|

## Sumário

1. <a href="#objetivos">Objetivos.</a>
1. <a href="#processo">Processo de medição GQM.</a>
1. <a href="#metricas">Métricas de Qualidade.</a>
1. <a href="#criterios">Critérios de Qualidade.</a>
1. <a href="#ferramentas">Ferramentas utilizadas.</a>
1. <a href="#controle">Monitoramento e Controle da Qualidade.</a>

<a name="objetivos" /></a>
## 1. Objetivos

A finalidade deste documento é descrever decisões que dizem respeito ao planejamento, a garantia e o controle de qualidade do produto de software proposto.

<a name="processo" /></a>
## 2. Processo de medição GQM

<a name="metricas" /></a>
## 2. Métricas de Qualidade

Será feito o uso de três métricas de qualidade de código:

* Cobertura de Testes;

* Complexidade Ciclomática;

* Churn: Alterações de arquivo;

O acompanhamento dos valores das métricas será realizado com auxílio das ferramentas discutidas em [Ferramentas Utilizadas](#ferramentas). As métricas são coletadas a partir da branch dev. A coleta é realizada após a finalização de cada funcionalidade e serão utilizadas para avaliar a necessidade de refatoração, conforme deliberado em cada métrica e possivelmente apontar vícios de programação, de forma que a equipe de gerência pode sugerir melhorias antes da codificação de novas funcionalidades e antes de disponibilizar o código na branch master.

### 2.1 Cobertura de Testes

É estabelecido que o projeto deverá ter cobertura de código de, no mínimo, 90%, logo é obrigatório a definição desta métrica. Este acompanhamento será feito através da ferramenta Coveralls. Esta ferramenta computa automaticamente a cobertura de código com base nos arquivos de teste do repositório.

**2.1.1 Indicadores**

|Percentual|Descrição|
|:--------:|:-------:|
|< 90% de cobertura|Insuficiente|
|90% de cobertura|Aceitável|
|> 90% de cobertura|Ótimo|

### 2.2 Complexidade Ciclomática

Esta métrica avalia a quantidade de caminhos de execução independentes a partir de um código fonte. A abordagem de codificação do software que tratará estas informações pode se tornar dependiosa e consequentemente gerar complexidade computacional custosa podendo refletir em tempo de espera em consultas. A complexidade ciclomática será avaliada como métrica através da engine Rudon do Code Climate. O Flake8 fornece uma visualização prévia em tempo de desenvolvimento sobre vícios anti-patterns que possam impactar nesta métrica de forma que será necessário utilizar o Flake8 ao final de cada caso de uso, antes de fazer o merge. O Code Climate vem como complemento validador, é através dele que é avaliada a necessidade de refatoração, conforme indicadores:

**2.2.1 Indicadores**

|Valor (File Rating)|Descrição|
|:-----------------:|:-------:|
|C, D, F|Insuficiente|
|B|Aceitável|
|A|Ótimo|

### 2.3 Churn: Alterações de arquivo

Esta métrica diz respeito ao número de vezes que um arquivo foi alterado nos últimos 90 dias. Através dela a equipe de gerenciamento se encarrega de identificar pontos do projeto que estão demandando maior trabalho da equipe utilizando como base os arquivos que mudam mais frequentemente avaliando quais são as suas qualidades relativas, em outras palavras, esta métrica fornece base técnica para avaliação empírica do direcionamento de esforços no projeto.

Tal métrica é útil para avaliar fragilidades de especificações que podem estar gerando valores altos para esta métrica. Logo ela serve como base para a equipe decidir sobre refatorações em especificações, especialmente arquiteturais.

**2.3.1 Indicadores**

|Valor (Cor do ponto no gráfico)|Descrição|
|:-----------------------------:|:-------:|
|Vermelho, laranja|Insuficiente: Avaliar obrigatoriamente|
|Amarelo|Aceitável: Avaliar de acordo com disponibilidade de tempo|
|Verde|Ótimo: Aceitar.|

<a name="criterios" /></a>
## 3. Critérios de Qualidade

### 3.1 Qualidade de código

O [PEP8 - Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/) estabelece padrões de codificação que devem ser utilizados na implementação do software. A partir do PEP8 foi desenvolvido a Folha de estilo que visa aplicar uniformidade na escrita de código buscando melhorar a qualidade do mesmo em termos de legibilidade e manutenabilidade. Nela constam parâmetros tais como espaçamentos, linhas em branco, nomes de funções, variáveis e afins, e pequenas técnicas simplistas que visam impactar em um código mais eficaz através da identificação de anti-patterns.

[[Folha de estilo]]

### 3.2 Integração Contínua

É uma prática de integração frequente das diversas partes de código de forma a evitar precocemente diversos problemas que possam surgir em uma integração de código tardia. O desenvolvimento do projeto contará com auxílio da ferramenta Travis CI para integração contínua de código.

O Travis apresenta um dashboard com todas as builds feitas. As builds são feitas toda vez que há um novo commit no repositório do projeto.

### 3.3 Usabilidade

O framework Bootstrap será utilizado visando melhorar a experiência de usuário e implementar responsividade nas telas do sistema. Serão feitos protótipos de alta fidelidade e validados com o cliente antes da construção da interface, para que as mesmas sigam o protótipo aprovado pelo cliente sendo ele reutilizavel.

Utilizar de algums ferramentas de UX para que o software possa ter uma boa aceitação no meio social, técnicas com 360 view entre outras...

<a name="ferramentas" /></a>
## 4. Ferramentas Utilizadas

* [Travis CI](https://travis-ci.org/) - Integração contínua.

* [Flake8](https://pypi.python.org/pypi/flake8/) - Adequação a folha de estilo; Análise estática; Prevenção de impacto em Complexidade Ciclomática.

* [Coveralls](https://coveralls.io/) - Contabilidade de cobertura de testes.

* [Selenium](http://www.seleniumhq.org/) - Testes de aceitação automatizados.

* [Code Climate](https://codeclimate.com/) - Avaliação das métricas de complexidade ciclomática e Churn.

* [Bootstrap](http://getbootstrap.com/) - Framework para implementação de interface de usuário responsiva e melhoria da experiência de usuário como um todo.

* [HTML/CSS](https://www.w3schools.com/) - Ferramenta para criação do protótipos de alta fidelidade que será usado no sistema também.

<a name="controle" /></a>
## 5. Monitoramento e Controle da Qualidade

* **Documentação**: A equipe de gerência de projeto deverão realizar uma leitura minuciosa dos planos de gerenciamento após tais serem elaborados, de forma a elucidar eventuais falhas ou melhorias aplicáveis.

* **Métricas**: Ao final de cada iteração da fases de construção e transição realizar a coleta das métricas estabelecidas e avaliar se os padrões de qualidade estão sendo atendidos. Caso não estejam, a equipe deverá tentar alocar tempo para refatoração do código de acordo com os indicadores das métricas.

* **Folha de estilo**: Ao final de cada caso de uso, um desenvolvedor deverá fazer uso da ferramenta Flake8 para checar eventuais incoerências com a folha de estilo identificadas durante o desenvolvimento. Dessa forma, a integração do novo código será aceita somente após a validação com o Flake8.

* **Usabilidade**: Os desenvolvedores deverão se ater previamente a responsividade das telas, conforme requisito não funcional de usabilidade especificado. Ao final de cada iteração serão realizadas rotinas de verificação de responsividade das telas e facilidade de uso.
