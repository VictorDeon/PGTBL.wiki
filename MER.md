# MER - Modelo Entidade Relacionamento

O Modelo Entidade Relacionamento (também chamado Modelo ER, ou simplesmente MER), como o nome sugere, é um modelo conceitual utilizado na Engenharia de Software para descrever os objetos (entidades) envolvidos em um domínio de negócios, com suas características (atributos) e como elas se relacionam entre si (relacionamentos).

Em geral, este modelo representa de forma abstrata a estrutura que possuirá o banco de dados da aplicação. Obviamente, o banco de dados poderá conter várias outras entidades, tais como chaves e tabelas intermediárias, que podem só fazer sentido no contexto de bases de dados relacionais.

A partir das informações obtidas, esse modelo conceitual será utilizado para orientar o desenvolvimento propriamente dito, fornecendo informações sobre os aspectos relacionados ao domínio do projeto em questão. [[devmedia](http://www.devmedia.com.br/modelo-entidade-relacionamento-mer-e-diagrama-entidade-relacionamento-der/14332)]

## Entidades e Atributos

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
|classes|List<[Classes](#classes)>|opcional|Turmas da disciplina que o aluno participa|

<a name="discipline">**Discipline**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatorio|Título da disciplina|
|description|string|opcional|Descrição da disciplina|
|course|string|obrigatorio|Curso na qual pertence a disciplina|
|teacher|[User](#user)<[Teacher](#teacher)>|obrigatorio|Professor que ministra a disciplina|
|classes|[Classes](#classes)|opcional|Turmas da disciplina|

<a name="classeroom">**ClasseRoom**</a>

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatorio|Título da disciplina|
|discipline|[Discipline](#discipline)|obrigatorio|Disciplina na qual a turma pertence|
|groups|List<[Group](#group)>|obrigatorio|Grupos que irá participar do TBL|
|students|[Student](#student)|opcional|Lista de alunos da turma|
|rank|[Rank](#rank)|obrigatorio|Rank de grupos da turma|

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
|group_class|[Group](#group)|obrigatorio|Disciplina na qual o grupo pertence|
|group_tests|List<[GroupTest](#group_test)>|obrigatorio|Lista de provas teoricas em grupo|
|pratical_tests|List<[PraticalTest](#pratical_test)>|obrigatorio|Lista de provas práticas em grupo|
|students|List<[Student](#student)>|obrigatorio|Lista de estudantes que faz parte do grupo|

<a name="rank">**Rank**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|groups|List<[Group](#group)>|obrigatorio|Grupos que irão participar do rank|

<a name="tblsession">**TBLSession**</a>

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|materials|List<[Material](#material)>|obrigatorio|Matérias da sessão de TBL.|
|exercise|[Exercise](#exercise)|obrigatorio|Lista de exercício da sessão de TBL.|
|dashboard|[Dashboard](#dashboard)|obrigatorio|Relatória da sessão de TBL.|
|iRAT|[IndividualTest](#individual_test)|obrigatorio|Teste individual iRAT da sessão de TBL..|
|gRAT|[GroupTest](#group_test)|obrigatorio|Teste em grupo gRAT da sessão de TBL.|
|pratical_test|[PraticalTest](#pratical_test)|obrigatorio|Teste prático da sessão de TBL.|
|peer_review|[PeerReview](#peer_review)|opcional|Avaliação em pares da sessão de TBL.|

<a name="test">**Test**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|TBL_session|[TBLSession](#tblsession)|obrigatorio|Sessão de TBL|
|questions|List<[Question](#question)>|obrigatorio|Lista de perguntas da prova|
|grade|List<[Grade](#grade)>|opcional|Notas da prova|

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
|correct_answers|integer|automatico|Número de respostas corretas da prova|
|wrong_answers|integer|automatico|Número de respostas incorretas da prova|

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

## Relacionamentos entre classes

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

  - Um professor ministra várias disciplinas, porém uma disciplina pode pertencer a um único professor.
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