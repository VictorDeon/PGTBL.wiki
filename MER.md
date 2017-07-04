# MER - Modelo Entidade Relacionamento

O TBL será um software para melhorar a forma de avaliação em disciplinas em universidade/escolas, tendo como foco o trabalho em equipe, o foco é a cada semana o aluno terá uma base de conteúdo para estudar para fazer uma avaliação individual, um em grupo e um trabalho prático em grupo aplicando os conhecimentos adquiridos, o objetivo é o software seja extensivel a qualquer disciplina.

***
### Como funciona
***

* Um professor irá se cadastrar no sistema.

* O professor irá logar no sistemas e irá editar seus dados de perfil.

* O professor irá cadastrar os alunos e montar os grupos de alunos no sistema.

* O professor irá criar as listas com suas respectivas questões o peso de cada lista e inserir as respostas corretas das questões.

* Na hora do prova individual o professor irá disponibilizar a lista (questionario de multipla escolha) para todos os alunos de tal hora até tal hora, 

  - A lista fecha ao submeter ou acabar o tempo.
  - A lista será salva com as respostas do usuário no banco.
  - A pontuação/nota é calculado automaticamente para cada aluno.
  - O relatorio é gerado para o professor no dashboard com as questões mais acertadas e as que mais erraram.

* Com isso, na parte de prova em grupo a professora irá disponibilizar a mesma lista porém com o layout de raspadinhas para a equipe responder (mesma lista formatada de maneira diferente)

  - Só ha uma chance, e ao raspar tudo, aparece se a questão foi acertada ou não.
  - Caso a resposta estiver errada aparece a resposta certa com sua justificativa.
  - Repondida a questão não tem como voltar a trás.
  - A lista é fecha quando submetida ou o tempo acabar.
  - A nota é disponibilizada no final e distribuida para os integrantes do grupo, uma para o grupo.
  - O relatorio é gerado para o professor no dashboard com as questões mais acertadas e as que mais erraram.

* O professor também pode disponibilizar a prova prática que será uma questão voltada ao mercado de trabalho, algo mais prático que os alunos terão que enviar e além disso pode disponibilizar a avaliação do grupo na qual cada aluno irá distribuir uma pontuação de 0 a 100 para cada integrante.

* Ao final os alunos terão acesso a sua pontuação/nota individual e em grupo

  - Também terá um link para entrar com recurso em alguma questão.
  - O recurso será inserido no perfil da professora que dará o feedback podendo mudar a nota, que será calculado automaticamente.

* Quando terminar os alunos além de terem acesso a suas notas terão acesso ao rank dos grupos e o professor terá acesso ao relatorio com graficos do desempenho de cada grupo em cada questão.

***
#### Objetivos
***

* Machine Learning
* Talvez uso de ontologias para deixar a parte de inteligencia artificial
* Data Visualization para gráficos e relatorios de desempenho dos alunos
* Gameficação - Rank, pontuação, level ...
* Sistema totalmente testado
* Documentação
* Sistema de notificação de emails
* Sistema de permissões eficiênte

***
#### Entidades e Atributos
***

<a name="user">**User**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|name|string|obrigatorio|Nome do usuário|
|identify|integer|obrigatorio|Matricula do aluno ou identificador do professor|
|last_login|date|automatico|Ultimo momento que o usuário logou|
|created_at|date|automatico|Data de criação da conta|
|university|string|obrigatorio|Universidade do usuário|
|contact|[Contact](#contact)|obrigatorio|Contato do usuario|
|photo|image|opcional|Imagem do usuario|

<a name="contact">**Contact**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|email|string|obrigatorio|Email do usuário|
|phone|[Phone](#phone)|opcional|Telefone do usuário|
|address|[Address](#address)|opcional|Endereço do usuário|

<a name="phone">**Phone**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|ddd|integer|obrigatorio|DDD do telefone do usuário|
|number|integer|obrigatorio|Número do telefone do usuário|

<a name="address">**Address**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|country|string|opcional|País do usuário|
|state|string|obrigatorio|Estado do usuário|
|city|string|obrigatorio|Cidade do usuário|
|complement|string|opcional|Complemento do endereço, por exemplo, quadra, bloco, apartamento e etc...|

<a name="teacher">**Teacher -> User**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|disciplines|List<[Discipline](#discipline)>|opcional|Disciplinas que o professor ministra|

<a name="student">**Student -> User**</a>:
  
|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|absent_class|integer|obrigatorio|Faltas que o aluno já teve|
|group|[Group](#group)|obrigatorio|Grupo na qual o estudante pertence|
|individual_test|List<[IndividualTest](#individual_test)>|obrigatorio|Lista de provas individuais que o estudante realiza|

<a name="discipline">**Descipline**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatorio|Título da disciplina|
|description|string|opcional|Descrição da disciplina|
|course|string|obrigatorio|Curso na qual pertence a disciplina|
|teacher|[User](#user)<[Teacher](#teacher)>|obrigatorio|Professor que ministra a disciplina|
|materials|List<[Material](#material)>|opcional|Materias de apoio a disciplina|
|groups|List<[Group](#group)>|obrigatorio|Grupos que irá participar do TBL|

<a name="material">**Material**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|name|string|obrigatorio|Nome do material de apoio da disciplina|
|description|string|opcional|Descrição do material de apoio|
|link|string|opcional|Link para algum site que possa ajudar os alunos|
|file|File|obrigatorio|Arquivos (pdf, doc e etc...) que os alunos possam utilizar|

<a name="group">**Group**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|name|string|obrigatorio|Nome do grupo|
|discipline|[Discipline](#discipline)|obrigatorio|Disciplina na qual o grupo pertence|
|group_tests|List<[GroupTest](#group_test)>|obrigatorio|Lista de provas teoricas em grupo|
|pratical_tests|List<[PraticalTest](#pratical_test)>|obrigatorio|Lista de provas práticas em grupo|
|students|List<[Student](#student)>|obrigatorio|Lista de estudantes que faz parte do grupo|

<a name="rank">**Rank**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|groups|List<[Group](#group)>|obrigatorio|Grupos que irão participar do rank|

<a name="test">**Test**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|questions|List<[Question](#question)>|obrigatorio|Lista de perguntas da prova|
|grade|[Grade](#grade)|opcional|Nota da prova|

<a name="individual_test">**IndividualTest -> Test**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|student|[Student](#student)|obrigatorio|Estudante que irá realizar a prova|

<a name="group_test">**GroupTest -> Test**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|group|[Group](#group)|obrigatorio|Grupo na qual a prova pertence|

<a name="pratical_test">**PraticalTest -> Test**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|group|[Group](#group)|obrigatorio|Grupo na qual a prova pertence|

<a name="dashboard">**Dashboard**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|individual_test|[IndividualTest](#individual_test)|obrigatorio|Prova individual|
|group_test|[GroupTest](#group_test)|obrigatorio|Prova em grupo|
|correct_answer|integer|automatico|Número de respostas corretas da prova|
|wrong_answer|integer|automatico|Número de respostas incorretas da prova|

<a name="grade">**Grade**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|grade|float|obrigatorio|Nota da prova|

<a name="question">**Question**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|correct_answer|[Answer](#answer)|obrigatorio|Resposta da questão|
|answer|string|obrigatorio|Resposta que o usuário ou grupo inseriu|
|reviews|List<[Review](#review)>|opcional|Recursos que entraram para aquela questão|

<a name="answer">**Answer**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|correct|integer|obrigatorio|Resposta da questão|
|description|string|obrigatorio|Justificativa da resposta|

<a name="review">**Review**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|description|string|obrigatorio|Justificativa para a entrada do recurso contra a questão|
|answer|string|opcional|Resposta para a justificativa|

***
### Relacionamentos entre classes
***

* USER tem CONTACT:

  - Um usuário tem informações de contato, e uma informação de contato pertence a um único usuário
  - **Cardinalidade**: 1x1

* CONTACT tem ADDRESS:

  - Uma informação de contato tem um único endereço, e um endereço pertence somente a uma informação de contato
  - **Cardinalidade**: 1x1

* CONTACT tem PHONE:

  - Uma informação de contato tem um único telefone, e um telefone pertence somente a uma informação de contato
  - **Cardinalidade**: 1x1

* TEACHER ministra DISCIPLINE:

  - Um professor ministra várias disciplinas, porém uma disciplina pode pertencer a vários professores.
  - **Cadinalidade**: 1xn

* DISCIPLINE tem MATERIAL:

  - Uma disciplina pode ter vários materias de suporte como pdfs, livros e etc..., e um material pode pertencer a várias disciplinas
  - **Cardinalidade**: nxm

* DISCIPLINE tem GROUP:

  - Uma disciplina tem vários grupos de alunos, porém um grupo pertecem apenas a uma disciplina
  - **Cardinalidade**: 1xn

* GROUP tem HANK:

  - Um grupo pode esta em um rank, e um rank apresenta vários grupos
  - **Cardinalidade**: nx1

* GROUP realiza GROUP_TEST:
  
  - Um grupo realiza vários testes em grupo, porém um teste em grupo pertence somente a um único grupo
  - **Cardinalidade**: 1xn

* GROUP_TEST tem DASHBOARD:
  
  - Uma prova em grupo é gerado um relatorio, e um relatorio pertence a uma prova em grupo
  - **Cardinalidade**: 1x1
  
* GROUP realiza PRATICAL_TEST:
  
  - Um grupo realiza várias provas práticas, porém uma prova prática pertence somente a um único grupo
  - **Cardinalidade**: 1xn

* GROUP tem STUDENT:

  - Um grupo tem vários estudantes, porém um estudante pode pertencer a vários grupos de disciplinas diferentes
  - **Cardinalidade**: nxm 

* STUDENT realiza INDIVIDUAL_TEST:

  - Um estudante realiza várias provas individuais na disciplina, porém uma prova pertence a um único estudante da disciplina
  - **Cardinalidade**: 1xn

* INDIVIDUAL_TEST tem DASHBOARD:

  - Uma prova individual é gerado um relatorio, e um relatorio pertence a uma prova individual
  - **Cardinalidade**: 1x1

* TEST tem GRADE:

  - Uma prova tem uma nota, e uma nota pertence somente a uma prova
  - **Cardinalidade**: 1x1

* TEST tem QUESTION:

  - Uma prova pode ter várias questões, porém uma questão pertence somente a uma prova
  - **Cardinalidade**: 1xn

* QUESTION tem ANSWER:

  - Uma questão tem resposta, e uma resposta pertence a uma questão
  - **Cardinalidade**: 1x1

* QUESTION tem REVIEW:

  - Uma questão poder ter várias apelações, e uma apelação pertence a um questão
  - **Cardinalidade**: 1xn