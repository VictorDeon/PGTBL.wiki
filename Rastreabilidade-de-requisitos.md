## Sumário

1. <a href="#introducao">Introdução.</a>
1. <a href="#portifolio">Nível de portifolio.</a>
1. <a href="#programa">Nível de programa.</a>
1. <a href="#time">Nível de time</a>

<a name="introducao" /></a>
## 1. Introdução

O processo utilizado foi baseado no SAFe com várias adaptações pessoais.

<a name="portifolio" /></a>
## 2. Nível de Portifolio

O Portfolio é o mais alto nível nível no SAFe, nesta etapa do trabalho o nível de portfólio é evidenciado pelas seguintes atividades, que são as etapas básicas da engenharia de requisitos:

* Elicitação
* Modelagem
* Análise

### 2.1 Técnicas de elicitação

Para realizar as atividades de aprendizado do contexto, definição dos temas estratégicos, épicos e enablers, decidimos utilizar a técnica Brainstorm, devido ao fato dela não ser muito complexa de se realizar e ser muito boa para dar início as primeiras ideias sobre o software. O Brainstorm foi realizado pela equipe de gestão do projeto e validado pelos product owners.

### 2.2 Requisitos elicitados

Dado que um dos objetivos dos stakeholders é a implantação do TBL (Team Based Learning) em suas disciplinas, o tema de investimento foi uma plataforma educacional para aplicação do TBL

**2.2.1 Tema de investimento**: Plataforma educacional para aplicação do TBL

**2.2.2 Épicos**:

|ID|Épico|
|:---:|:--------|
|EP01|Autenticação e autorização|
|EP02|Administração de Disciplinas e alunos|
|EP03|Preparação|
|EP04|Garantia de preparo individual ou iRAT|
|EP05|Garantia de preparo em grupo ou gRAT|
|EP06|Apelação|
|EP07|Aplicação de conceitos|
|EP08|Avaliação em pares|
|EP09|Relatorio|
|EP10|Gameficação|

**[2.2.3 Enables](https://github.com/TeamBasedLearning/Backend/wiki/Framework-NFR)**

* **EN01. Sistema**: O sistema deve seguir a arquitetura cliente servidor definida no documento de [[Arquitetura]] e as ferramentas de desenvolvimento será o Python (versão 3.5) e o framework Django Rest Framework (versão 1.11) para a criação da API do backend e Angular4 para a criação do frontend, e NativeScript para a criação mobile multiplataforma.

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
|EN01|FE00|O usuário deve ter a suas mãos uma documentação detalhada do software.|Alta|
|EP01|FE01|O sistema deve permitir que usuário crie uma conta.|Alta|
|EP01|FE02|O sistema deve permitir que usuário efetue login.|Alta|
|EP01|FE03|O sistema deve permitir que usuário efetue logout.|Alta|
|EP01|FE04|O sistema deve identificar se o usuário é professor ou aluno.|Alta|
|EP01|FE05|O sistema deve dar permissões de professor para usuários professor e de aluno para usuários aluno.|Alta|
|EN03|FE06|O sistema deve ter uma ferramenta de análise estática de código para coletar métricas.|Intermediária|
|EN06|FE07|O sistema deve ter um ambiente de produção para deploy utilizando o docker.|Intermediária|
|EN06|FE08|O sistema deve ter uma ferramenta de integração continua, automatizando build, e limitando pull requests invalidos.|Alta|
|EN06|FE09|O sistema deve ter uma ferramenta de cobertura de testes para realização dos testes unitarios e de integração.|Alta|
|EN06|FE10|O sistema deve ter uma ferramenta de automatização de testes de usabilidade no frontend.|Intermediária|
|EP02|FE11|O professor deve conseguir realizar o CRUD de disciplinas/turmas que ele irá ministrar.|Alta|
|EP02|FE12|O sistema deve permitir a busca por disciplinas pelos alunos.|Alta|
|EP02|FE13|O sistema deve permitir inserir alunos nas disciplinas até o limite estipulado na turma.|Alta|
|EP02|FE14|O professor deve conseguir inserir, visualizar ou retirar alunos de determinada disciplina/turma.|Alta|
|EP02|FE15|O sistema deve conseguir calcular a quantidade de alunos na turma e criar grupos de alunos dessa turma de maneira randomica.|Alta|
|EN01|FE16|A equipe deve ter em mãos um prototipo de alta fidelidade reutilizavel para o desenvolvimento do projeto.|Intermediária|
|EP01|FE17|O sistema deve ter uma página principal para quem não está logado, com informações e noticias importantes do sofware|Alta|

<a name="programa" /></a>
## 3. Nível de Programa

O nível de programa é o nível intermediário no SAFe, nesta etapa do trabalho o nível de programa é evidenciado pelas seguintes atividades:

* Gerar documentação e ferramentas UX
* Propor e definir arquitetura
* Definir e pontuar product backlog

### 3.1 Técnicas de elicitação

Na atividade para validar as histórias levantadas, utilizamos da técnica prototipação, com o intuito de verificar se o que o Time estava imaginando, era realmente o que os stakeholders queriam.

**3.1.1 Prototipação**

[[Protótipos]]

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
|US00|FE00|Eu como usuário, desejo ter uma documentação detalhada do software.|Essencial|:one::three:|
|US01|FE01|Eu como usuário, desejo me cadastrar no sistema TBL|Essencial|:five:|
|US02|FE02|Eu como usuário, desejo com as minhas credenciais de cadastro, logar no sistema TBL|Essencial|:three:|
|US03|FE03|Eu como usuário, desejo me deslogar do sistema TBL|Essencial|:two:|
|US04|FE04|Eu como administrador, desejo saber se o usuário é professor ou aluno|Essencial|:one:|
|US05|FE05|Eu como administrador, desejo dar permissões de professor a usuários que se cadastrem como professor|Essencial|:one::three:|
|US06|FE05|Eu como administrador, desejo dar permissões de aluno a usuários que se cadastrem como aluno|Essencial|:one::three:|
|US06|FE06|Eu como administrador, desejo coletar métricas do meus software através de uma ferramenta de análise estática|Essencial|:one:|
|US07|FE07|Eu como administrador, desejo ter um ambiente de deploy para inserção inicial no heroku|Essencial|:two::one:|
|US08|FE07|Eu como administrador, desejo utilizar o banco de dados postgree como banco de dados de deploy|Essencial|:eight:|
|US09|FE07|Eu como administrador, desejo ter um ambiente de deploy para inserção final no AWS|Importante|:two::one:|
|US10|FE08|Eu como administrador, desejo ter sistema de entrega continua que só fará a build e pull request se o código estiver de acordo com a folha de estilo e passar em todos os testes|Essencial|:two::one:|
|US11|FE08|Eu como administrador, desejo ter sistema de entrega continua que ao passar na build insira automaticamente o pull request na dev/master e no docker de deploy|Útil|:two::one:|
|US12|FE09|Eu como administrador, desejo ter uma ferramenta para análisar a cobertura de testes|Essencial|:eight:|
|US13|FE09|Eu como administrador, desejo ter uma ferramenta para automatizar testes no frontend, unitario e de integração|Essencial|:eight:|
|US14|FE10|Eu como administrador, desejo ter uma ferramenta para automatizar testes no frontend de usabilidade|Importante|:eight:|
|US15|FE11|Eu como professor, desejo criar disciplinas que irei ministrar|Essencial|:three:|
|US16|FE11|Eu como professor, desejo editar disciplinas que irei ministrar|Essencial|:three:|
|US17|FE11|Eu como professor, desejo visualizar disciplinas que irei ministrar|Essencial|:five:|
|US18|FE11|Eu como professor, desejo deletar disciplinas que irei ministrar|Essencial|:two:|
|US19|FE11|Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar, e estipular o limite de alunos que irá entrar na turma e a senha|Essencial|:three:|
|US20|FE11|Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar|Essencial|:three:|
|US21|FE11|Eu como professor, desejo visualizar turmas de uma determinada disciplina que irei ministrar|Essencial|:five:|
|US22|FE11|Eu como professor, desejo deletar turmas de uma determinada disciplina que irei ministrar|Essencial|:two:|
|US23|FE12|Eu como aluno, desejo procurar disciplinas disponibilizadas pelo professor, filtrando por disciplina e turma|Essencial|:three:|
|US24|FE13|Eu como aluno, desejo entrar em uma turma de uma disciplinas disponibilizadas pelo professor, passando a senha que o professor disponibilizar|Essencial|:five:|
|US25|FE13|Eu como aluno, desejo visualizar turma e disciplina que entrei|Essencial|:five:|
|US26|FE14|Eu como professor, desejo visualizar alunos de uma turma de uma disciplinas que criei|Essencial|:five:|
|US27|FE14|Eu como professor, desejo inserir alunos de uma turma de uma disciplinas que criei|Essencial|:five:|
|US28|FE14|Eu como professor, desejo deletar alunos de uma turma de uma disciplinas que criei|Essencial|:two:|
|US29|FE15|Eu como professor, desejo que ao fechar a turma ou atingir o limite seja criado os grupos de alunos de maneira automatica|Essencial|:eight:|
|US30|FE15|Eu como professor, desejo visualizar os grupos criados aleatoriamente|Essencial|:eight:|
|US31|FE15|Eu como professor, desejo editar os grupos criados aleatoriamente|Essencial|:five:|
|US32|FE15|Eu como professor, desejo criar novos grupos de alunos|Essencial|:five:|
|US33|FE15|Eu como professor, desejo deletar os grupos criados aleatoriamente|Essencial|:three:|
|US34|FE16|Eu como desenvolvedor desejo ter um prótotipo de alta fidelidade reutilizavel, validado com o cliente, que sirva de base para o desenvolvimento do software.|Essencial|:three:|
|US35|FE17|Eu como usuário, desejo visualizar uma página com as informações do software antes de eu me cadastrar|Essencial|:two::one:|

<a name="time" /></a>
## 4. Nível de Time

O Team é o último nível do SAFe, nesta etapa do trabalho o nível de time é evidenciado pelas seguintes atividades:

* Planejar sprint
* Executar sprint
* Gerenciar sprint
