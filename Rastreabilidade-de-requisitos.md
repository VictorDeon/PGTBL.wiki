## Sumário

1. <a href="#introducao">Introdução.</a>
1. <a href="#portifolio">Nível de portifolio.</a>
1. <a href="#programa">Nível de programa.</a>
1. <a href="#time">Nível de time</a>
1. <a href="#rastreabilidade">Rastreabilidade</a>

<a name="introducao" /></a>
## 1. Introdução

O processo utilizado foi baseado no SAFe com várias adaptações pessoais, o SAFe é separado em 3 níveis: Portifolio, Programa e Time.

<a name="portifolio" /></a>
## 2. Nível de Portifolio

O Portfolio é o mais alto nível nível no SAFe, nesta etapa do trabalho o nível de portfólio é evidenciado pelas seguintes atividades, que são as etapas básicas da engenharia de requisitos:

* Elicitação
* Modelagem
* Análise

Nessa etapa é coletado o **tema de investimento**, **épicos e enables** e as features

Dado que um dos objetivos dos stakeholders é a implantação do TBL (Team Based Learning) em suas disciplinas, o tema de investimento foi uma plataforma educacional para aplicação do TBL

**Tema de investimento**: Plataforma educacional para aplicação do TBL

### 2.1 Técnicas de elicitação

Para realizar as atividades de aprendizado do contexto, definição dos temas estratégicos, épicos e enablers, decidimos utilizar a técnica Brainstorm, devido ao fato dela não ser muito complexa de se realizar e ser muito boa para dar início as primeiras ideias sobre o software. O Brainstorm foi realizado pela equipe de gestão do projeto e validado pelos product owners.

<a name="programa" /></a>
## 3. Nível de Programa

O nível de programa é o nível intermediário no SAFe, nesta etapa do trabalho o nível de programa é evidenciado pelas seguintes atividades:

* Gerar documentação e ferramentas UX
* Propor e definir arquitetura
* Definir e pontuar product backlog

Nessa etapa foi criado as **histórias de usuário** e as **tarefas** de cada história, que são os critérios de aceitação

### 3.1 Técnicas de elicitação

Na atividade para validar as histórias levantadas, utilizamos da técnica prototipação, com o intuito de verificar se o que o Time estava imaginando, era realmente o que os stakeholders queriam.

**3.1.1 Prototipação**

[[Protótipo]]

<a name="time" /></a>
## 4. Nível de Time

O Team é o último nível do SAFe, nesta etapa do trabalho o nível de time é evidenciado pelas seguintes atividades:

* Planejar sprint
* Executar sprint
* Gerenciar sprint

<a name="rastreabilidade"></a>
## 5. Rastreabilidade

### [EP01: Autenticação e autorização](../issues/20)

![1](https://user-images.githubusercontent.com/14116020/28046054-452dbec8-65b7-11e7-9fe8-d66117ebca53.png)
![2](https://user-images.githubusercontent.com/14116020/28046055-46b68a04-65b7-11e7-828a-435af1fd6a6f.png)
![3](https://user-images.githubusercontent.com/14116020/28046056-47fa06c0-65b7-11e7-944e-d439bc035254.png)

### [EP02: Administração de Disciplinas e turmas]


### [EP03: Administração de alunos e grupos]


### [EP04: Administração de sessões do TBL]


### [EP05: Preparação]


### [EP06: Garantia de preparo individual ou iRAT]


### [EP07: Garantia de preparo em grupo ou gRAT]


### [EP08: Apelação]


### [EP09: Aplicação de conceitos]


### [EP10: Avaliação em pares]


### [EP11: Relatorio]


### [EP12: Gameficação]

**[2.2.3 Enables](https://github.com/TeamBasedLearning/Backend/wiki/Framework-NFR)**

* **EN01. Sistema**: O sistema deve seguir a arquitetura cliente servidor definida no documento de [[Arquitetura]] e as ferramentas de desenvolvimento será o Python (versão 3.5) e o framework Django Rest Framework (versão 1.11) para a criação da API do backend e Angular4 para a criação do frontend, e NativeScript para a criação mobile multiplataforma, além de ter uma documentação completa.

* **EN02. Suportabilidade**: O sistema poderá ser acessado em computadores pessoais - notebook, desktop – utilizando-se de um serviço de internet. Sendo uma aplicação Web compatível com os principais sistemas operacionais (Linux, Mac, Windows), acessada através do navegador Google Chrome e/ou Firefox de um dispositivo móvel ou fixo.
 
* **EN03. Qualidade**: O sistema deve seguir uma folha de estilo a ponto de o código ser legivel e de fácil manutenção, tendo como base boas práticas de programação, o sistema deve ter baixo acoplamento e alta coesão além de ser modularizado focando na flexibilidade e manutenção do mesmo.

* **EN04. Usabilidade**: O sistema deve ser responsivo, adaptando-se à plataforma que o usuário estiver utilizando e o design deve ser fácil de usar e aprender e seguir todos as heurísticas de usabilidade e principios definidos nos documentos de [[UX]].

* **EN05. Desempenho**:  Por ser um sistema web o software necessita de uma conexão estável com a internet para seu funcionamento. A velocidade da internet tem impacto direto no desempenho da aplicação, sendo necessário uma velocidade suficiente para processar as informações e executar as funcionalidades do sistema.
 
* **EN06. Segurança**: O sistema deve apresentar uma boa percentagem de cobertura de testes e bastante encapsulamento de código, além de um sistema de log eficiênte e ter confiabilidade..

* **EN07. Confiabilidade**:  O sistema deve se comprometer em apresentar informações confiáveis para o usuário do sistema, entretanto dependerá diretamente dos demais usuários, uma vez que o conteúdo apresentado será de autoria destes e deve apresentar um sistema de autenticação, autorização e recuperação seguro e eficiente.

**2.2.4 Features**:

|Prioridades|Descrição|
|:---------:|:--------|
|Alta|Características indispensáveis para o funcionamento do sistema|
|Intermediária|Características importantes para o sistema, mas caso não sejam implementados não resultará em um mal funcionamento do sistema|
|Útil|Características que não são usados com tanta frequência e não são tão significativos na satisfação que o usuário tem sobre o sistema|

|Épico|Feature|Requisito|Prioridade|
|:---:|:-----:|:--------|:---------|
|EN01|FE01|A equipe deve ter em mãos um prototipo de alta fidelidade reutilizavel para o desenvolvimento do projeto.|Intermediária|
|EN01|FE02|O usuário deve ter a suas mãos uma documentação detalhada do software.|Alta|
|EN01|FE03|O sistema deve ter uma página principal para quem não está logado, com informações e noticias importantes do sofware|Alta|
|EP01|FE04|O sistema deve permitir que usuário crie uma conta.|Alta|
|EP01|FE05|O sistema deve permitir que usuário efetue login.|Alta|
|EP01|FE06|O sistema deve permitir que usuário efetue logout.|Alta|
|EP01|FE07|O sistema deve identificar se o usuário é professor ou aluno.|Alta|
|EP01|FE08|O sistema deve dar permissões de professor para usuários professor e de aluno para usuários aluno.|Alta|
|EN03|FE09|O sistema deve ter uma ferramenta de análise estática de código para coletar métricas.|Intermediária|
|EN06|FE10|O sistema deve ter um ambiente de produção para deploy utilizando o docker.|Intermediária|
|EN06|FE11|O sistema deve ter uma ferramenta de integração continua, automatizando build, e limitando pull requests invalidos.|Alta|
|EN06|FE12|O sistema deve ter uma ferramenta de cobertura de testes para realização dos testes unitarios e de integração.|Alta|
|EP02|FE13|O professor deve conseguir realizar o CRUD de disciplinas e turmas que ele irá ministrar.|Alta|
|EP02|FE14|O sistema deve permitir a busca por disciplinas pelos alunos.|Alta|
|EP02|FE15|O sistema deve permitir inserir alunos nas turmas até o limite estipulado.|Alta|
|EP03|FE16|O professor deve conseguir inserir, visualizar ou retirar alunos de determinada turma.|Alta|
|EP03|FE17|O sistema deve conseguir calcular a quantidade de alunos na turma e criar grupos de alunos dessa turma de maneira randomica.|Alta|
|EP04|FE18|O sistema deve permitir criar, visualizar, editar ou retirar sessões do TBL da turma|Alta|

<a name="programa" /></a>
## 3. Nível de Programa

O nível de programa é o nível intermediário no SAFe, nesta etapa do trabalho o nível de programa é evidenciado pelas seguintes atividades:

* Gerar documentação e ferramentas UX
* Propor e definir arquitetura
* Definir e pontuar product backlog

### 3.1 Técnicas de elicitação

Na atividade para validar as histórias levantadas, utilizamos da técnica prototipação, com o intuito de verificar se o que o Time estava imaginando, era realmente o que os stakeholders queriam.

**3.1.1 Prototipação**

[[Protótipo]]

### 3.2 Requisitos elicitados

As histórias de usuário possuem três tipos de prioridades, são elas:

* **Essencial**: São aqueles que são indispensáveis para o sistema.

* **Importante**: São recursos necessários para o cliente mas o sistema pode funcionar sem eles.

* **Desejável**: Sem estes recursos o sistema já atende as necessidades do cliente, podem ser adicionados posteriormente.

As dificuldades segue o planningpoker, cada nível equivale a dias de trabalho e US pronta equivale a backend, frontend e testes prontos, temos níveis de dificuldade entre: 

* :one: Equivale a um dia de trabalho.
* :two: Equivale a dois dias de trabalho.
* :three: Equivale a três dias de trabalho.
* :five: Equivale a cinco dias de trabalho.
* :eight: Equivale a mais ou menos uma semana de trabalho.
* :one::three: Equivale mais ou menos duas semanas de trabalho.
* :two::one: Desconhecido.

|ID |Feature|História de usuário|Prioridade|Dificuldade|
|:-:|:-----:|:------------------|:--------:|:---------:|
|US01|FE01|Eu como desenvolvedor desejo ter um prótotipo de alta fidelidade reutilizavel, validado com o cliente, que sirva de base para o desenvolvimento do software.|Essencial|:two::one:|
|US02|FE02|Eu como usuário, desejo ter uma documentação detalhada do software.|Essencial|:one::three:|
|US03|FE03|Eu como usuário, desejo visualizar uma página com as informações do software antes de eu me cadastrar|Essencial|:eight:|
|US04|FE04|Eu como usuário, desejo me cadastrar no sistema TBL|Essencial|:five:|
|US05|FE05|Eu como usuário, desejo com as minhas credenciais de cadastro, logar no sistema TBL|Essencial|:three:|
|US06|FE06|Eu como usuário, desejo me deslogar do sistema TBL|Essencial|:two:|
|US07|FE07|Eu como administrador, desejo saber se o usuário é professor ou aluno|Essencial|:one:|
|US08|FE08|Eu como professor, desejo ter permissões de professor|Essencial|:one::three:|
|US09|FE08|Eu como aluno, desejo ter permissões de aluno|Essencial|:one::three:|
|US10|FE09|Eu como administrador, desejo coletar métricas do meus software através de uma ferramenta de análise estática|Essencial|:one:|
|US11|FE10|Eu como administrador, desejo ter um ambiente de deploy para inserção inicial no heroku|Essencial|:two::one:|
|US12|FE10|Eu como administrador, desejo utilizar o banco de dados postgree como banco de dados de deploy|Essencial|:eight:|
|US13|FE10|Eu como administrador, desejo ter um ambiente de deploy para inserção final no AWS|Importante|:two::one:|
|US14|FE11|Eu como administrador, desejo ter sistema de entrega continua que só fará a build e pull request se o código estiver de acordo com a folha de estilo e passar em todos os testes|Essencial|:two::one:|
|US15|FE11|Eu como administrador, desejo ter sistema de entrega continua que ao passar na build insira automaticamente o pull request na dev/master e no docker de deploy|Útil|:two::one:|
|US16|FE12|Eu como administrador, desejo ter uma ferramenta para análisar a cobertura de testes|Essencial|:eight:|
|US17|FE13|Eu como professor, desejo criar disciplinas que irei ministrar|Essencial|:three:|
|US18|FE13|Eu como professor, desejo editar disciplinas que irei ministrar|Essencial|:three:|
|US19|FE13|Eu como professor, desejo visualizar disciplinas que irei ministrar|Essencial|:five:|
|US20|FE13|Eu como professor, desejo deletar disciplinas que irei ministrar|Essencial|:two:|
|US21|FE13|Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar|Essencial|:three:|
|US22|FE13|Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar|Essencial|:three:|
|US23|FE13|Eu como professor, desejo visualizar turmas de uma determinada disciplina que irei ministrar|Essencial|:five:|
|US24|FE13|Eu como professor, desejo deletar turmas de uma determinada disciplina que irei ministrar|Essencial|:two:|
|US25|FE14|Eu como aluno, desejo procurar disciplinas disponibilizadas pelo professor, filtrando por disciplina e turma|Essencial|:three:|
|US26|FE15|Eu como aluno, desejo entrar em uma turma de uma disciplinas disponibilizadas pelo professor, passando a senha que o professor disponibilizar|Essencial|:five:|
|US27|FE15|Eu como aluno, desejo visualizar turma e disciplina que entrei|Essencial|:five:|
|US28|FE16|Eu como professor, desejo visualizar alunos de uma turma de uma disciplinas que criei|Essencial|:five:|
|US29|FE16|Eu como professor, desejo inserir alunos de uma turma de uma disciplinas que criei|Essencial|:five:|
|US30|FE16|Eu como professor, desejo deletar alunos de uma turma de uma disciplinas que criei|Essencial|:two:|
|US31|FE15|Eu como professor deseja ter a opção de fechar a turma sem ela ter sido completada.|Alta|:five:|
|US32|FE17|Eu como professor, desejo que ao fechar a turma ou atingir o limite seja criado os grupos de alunos de maneira automatica|Essencial|:eight:|
|US33|FE17|Eu como professor, desejo visualizar os grupos criados aleatoriamente|Essencial|:eight:|
|US34|FE17|Eu como professor, desejo editar os grupos criados aleatoriamente|Essencial|:five:|
|US35|FE17|Eu como professor, desejo criar novos grupos de alunos|Essencial|:five:|
|US36|FE17|Eu como professor, desejo deletar os grupos criados aleatoriamente|Essencial|:three:|
|US37|FE18|Eu como professor, desejo criar sessões do TBL|Essencial|:five:|
|US38|FE18|Eu como professor, desejo visualizar as sessões do TBL criadas|Essencial|:eight:|
|US39|FE18|Eu como professor, desejo editar as sessões do TBL.|Essencial|:five:|
|US40|FE18|Eu como professor, desejo deletar as sessões do TBL|Essencial|:three:|

<a name="time" /></a>
## 4. Nível de Time

O Team é o último nível do SAFe, nesta etapa do trabalho o nível de time é evidenciado pelas seguintes atividades:

* Planejar sprint
* Executar sprint
* Gerenciar sprint
