## Finalidade

Nesse documento está presente o conjunto de atividades necessárias para a construção da solução proposta. Há um relação direta entre cada História de Usuário e suas respectivas tarefas com o sistema de _issues_ disponibilizado pelo GitHub em conjunto com a poderosa extensão ZenHub, disponível para os navegadores Google Chrome e Mozilla Firefox.

## Ferramenta

A ferramenta utilizada foi o **zenhub**, para instala-la no só baixar o pluguin e instalar no seu navegador, a partir dai já conseguirá ver toda organização das issues projeto a partir da ferramenta.

Link: https://www.zenhub.com/

## Organização
  
Essa extensão permite uma melhor organização das _issues_ em diferentes quadros, dependendo de sua relevância e do estado corrente do projeto. Os seguintes quadros estão disponíveis na ferramenta ([Clique aqui para visualizar o quadro](https://github.com/TeamBasedLearning/Service/wiki/Product-Backlog/_edit#boards?repos=95727668)):

* **Epic**: Épicos criados para ter uma noção da rastreabilidade do software.

* **New issues:** Novas histórias de usuário, _bug reports_ ou qualquer tipo de situações de trabalho relacionadas ao desenvolvimento da aplicação que ainda não foram mapeadas, pontuadas ou priorizadas e consequentemente alocadas nos demais quadros.

* **Ice Box:** Issues congeladas por dependência de outras, por alguma necessidade de reavaliação da necessidade ou do esforço necessário para concluí-la, por dependência de funcionalidades externas que não são disponibilizadas pelos mantenedores, por temporária incapacidade da equipe de solucionar determinado problema, etc.

* **Backlog:** _Board_ para histórias/tarefas ou correções já mapeadas e priorizadas. É importante esclarecer que nesse quadro, a prioridade é definida pela posição da _issue_ na board, sendo que as posições superiores determinam maior relevância para o projeto.

* **Sprint Backlog:** _Issues_ alocadas para os pares na sprint corrente ou _bug fixes_ de alta prioridade.

* **Review:** Tarefas concluídas que necessitam de revisão para entrarem no _Core_.

* **Done:** Código já revisado que pode ser anexado ao _Core_ na próxima release.

* **Closed:** _Issues_ fechadas já anexadas ao _Core_.

### Histórias de Usuário

* :white_check_mark: - História concluida
* :white_medium_square: - História não concluida

| Issue | História de Usuário | Pontos | Estado |
| ----- | ------------------- | ------ | ------ |
|[US01](../issues/32)|Eu como desenvolvedor desejo ter um prótotipo de alta fidelidade reutilizavel, validado com o cliente, que sirva de base para o desenvolvimento do software.|:two::one:||
|US02|Eu como usuário, desejo ter uma documentação detalhada do software.|:one::three:|:white_medium_square:|
|US03|Eu como usuário, desejo visualizar uma página com as informações do software antes de eu me cadastrar|:eight:|:white_medium_square:|
|US04|Eu como usuário, desejo me cadastrar no sistema TBL|:five:|:white_medium_square:|
|US05|Eu como usuário, desejo com as minhas credenciais de cadastro, logar no sistema TBL|:three:|:white_medium_square:|
|US06|Eu como usuário, desejo me deslogar do sistema TBL|:two:|:white_medium_square:|
|US07|Eu como administrador, desejo saber se o usuário é professor ou aluno|:one:|:white_medium_square:|
|US08|Eu como professor, desejo ter permissões de professor|:one::three:|:white_medium_square:|
|US09|Eu como aluno, desejo ter permissões de aluno|:one::three:|:white_medium_square:|
|US10|Eu como administrador, desejo coletar métricas do meus software através de uma ferramenta de análise estática|:one:|:white_medium_square:|
|US11|Eu como administrador, desejo ter um ambiente de deploy para inserção inicial no heroku|:two::one:|:white_medium_square:|
|US12|Eu como administrador, desejo utilizar o banco de dados postgree como banco de dados de deploy|:eight:|:white_medium_square:|
|US13|Eu como administrador, desejo ter um ambiente de deploy para inserção final no AWS|:two::one:|:white_medium_square:|
|US14|Eu como administrador, desejo ter sistema de entrega continua que só fará a build e pull request se o código estiver de acordo com a folha de estilo e passar em todos os testes|:two::one:|:white_medium_square:|
|US15|Eu como administrador, desejo ter sistema de entrega continua que ao passar na build insira automaticamente o pull request na dev/master e no docker de deploy|:two::one:|:white_medium_square:|
|US16|Eu como administrador, desejo ter uma ferramenta para análisar a cobertura de testes|:eight:|:white_medium_square:|
|US17|Eu como professor, desejo criar disciplinas que irei ministrar|:three:|:white_medium_square:|
|US18|Eu como professor, desejo editar disciplinas que irei ministrar|:three:|:white_medium_square:|
|US19|Eu como professor, desejo visualizar disciplinas que irei ministrar|:five:|:white_medium_square:|
|US20|Eu como professor, desejo deletar disciplinas que irei ministrar|:two:|:white_medium_square:|
|US21|Eu como professor, desejo criar turmas de uma determinada disciplina que irei ministrar|:three:|:white_medium_square:|
|US22|Eu como professor, desejo editar turmas de uma determinada disciplina que irei ministrar|:three:|:white_medium_square:|
|US23|Eu como professor, desejo visualizar turmas de uma determinada disciplina que irei ministrar|:five:|:white_medium_square:|
|US24|Eu como professor, desejo deletar turmas de uma determinada disciplina que irei ministrar|:two:|:white_medium_square:|
|US25|Eu como aluno, desejo procurar disciplinas disponibilizadas pelo professor, filtrando por disciplina e turma|:three:|:white_medium_square:|
|US26|Eu como aluno, desejo entrar em uma turma de uma disciplinas disponibilizadas pelo professor, passando a senha que o professor disponibilizar|:five:|:white_medium_square:|
|US27|Eu como aluno, desejo visualizar turma e disciplina que entrei|:five:|:white_medium_square:|
|US28|Eu como professor, desejo visualizar alunos de uma turma de uma disciplinas que criei|:five:|:white_medium_square:|
|US29|Eu como professor, desejo inserir alunos de uma turma de uma disciplinas que criei|:five:|:white_medium_square:|
|US30|Eu como professor, desejo deletar alunos de uma turma de uma disciplinas que criei|:two:|:white_medium_square:|
|US31|Eu como professor deseja ter a opção de fechar a turma sem ela ter sido completada.|:five:|:white_medium_square:|
|US32|Eu como professor, desejo que ao fechar a turma ou atingir o limite seja criado os grupos de alunos de maneira automatica|:eight:|:white_medium_square:|
|US33|Eu como professor, desejo visualizar os grupos criados aleatoriamente|:eight:|:white_medium_square:|
|US34|Eu como professor, desejo editar os grupos criados aleatoriamente|:five:|:white_medium_square:|
|US35|Eu como professor, desejo criar novos grupos de alunos|:five:|:white_medium_square:|
|US36|Eu como professor, desejo deletar os grupos criados aleatoriamente|:three:|:white_medium_square:|
|US37|Eu como professor, desejo criar sessões do TBL|:five:|:white_medium_square:|
|US38|Eu como professor, desejo visualizar as sessões do TBL criadas|:eight:|:white_medium_square:|
|US39|Eu como professor, desejo editar as sessões do TBL.|:five:|:white_medium_square:|
|US40|Eu como professor, desejo deletar as sessões do TBL|:three:|:white_medium_square:|
