# MER - Modelo Entidade Relacionamento

O Modelo Entidade Relacionamento (também chamado Modelo ER, ou simplesmente MER), como o nome sugere, é um modelo conceitual utilizado na Engenharia de Software para descrever os objetos (entidades) envolvidos em um domínio de negócios, com suas características (atributos) e como elas se relacionam entre si (relacionamentos).

Em geral, este modelo representa de forma abstrata a estrutura que possuirá o banco de dados da aplicação. Obviamente, o banco de dados poderá conter várias outras entidades, tais como chaves e tabelas intermediárias, que podem só fazer sentido no contexto de bases de dados relacionais.

A partir das informações obtidas, esse modelo conceitual será utilizado para orientar o desenvolvimento propriamente dito, fornecendo informações sobre os aspectos relacionados ao domínio do projeto em questão. [[devmedia](http://www.devmedia.com.br/modelo-entidade-relacionamento-mer-e-diagrama-entidade-relacionamento-der/14332)]

## Entidades e Atributos

<a name="feature">**Feature**</a>

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatório|Título da notícia|
|description|string|obrigatório|corpo da notícia|
|link|Link|opcional|Link da notícia|

<a name="news">**News**</a>

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatório|Título da notícia|
|description|string|obrigatório|corpo da notícia|
|link|Link|opcional|Link da notícia|
|tags|List<string>|opcional|tags da notícia|
|image|Image|opcional|Imagem da notícia|

<a name="user">**User**</a>:

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|email|string|obrigatório|Email que será usado como username do usuário|
|name|string|obrigatório|Nome completo do usuário|
|institution|string|obrigatório|Universidade ou Escola que o usuário está inserido|
|photo|image|opcional|Foto do usuário|
|is_active|boolean|obrigatório|Verifica se o usuário está ativo no sistema|
|is_staff|boolean|obrigatório|Verifica se o usuário é super administrador|
|is_teacher|boolean|obrigatório|Verifica se o usuário é professor ou aluno|
|last_login|date|automático|Ultimo momento que o usuário logou|
|created_at|date|automático|Data de criação da conta|
|updated_at|date|automático|Data de modificação da informações da conta|

<a name="teacher">**Teacher -> User**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|disciplines|List<[Discipline](#discipline)>|opcional|Disciplinas que o professor ministra|

<a name="student">**Student -> User**</a>:
 
|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|classes|List<[ClassRoom](#classroom)>|opcional|Turmas da disciplina que o aluno participa|

<a name="discipline">**Discipline**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatório|Título da disciplina|
|description|string|opcional|Descrição da disciplina|
|course|string|obrigatório|Curso na qual pertence a disciplina|
|teacher|[User](#user)<[Teacher](#teacher)>|obrigatório|Professor que ministra a disciplina|
|classes|List<[ClassRoom](#classroom)>|opcional|Turmas da disciplina|
|hall_of_fame|[HallOfFame](#halloffame)|opcional|Hall da fama da disciplina|

<a name="classroom">**ClasseRoom**</a>

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatório|Título da disciplina|
|password|string|obrigatório|Senha de acesso a turma|
|number_of_student|integer|obrigatório|Número máximo de alunos na turma|
|discipline|[Discipline](#discipline)|obrigatório|Disciplina na qual a turma pertence|
|groups|List<[Group](#group)>|obrigatório|Grupos que irá participar do TBL|
|students|List<[Student](#student)>|opcional|Lista de alunos da turma|
|rank|[Rank](#rank)|obrigatório|Rank de grupos da turma|

<a name="group">**Group**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|name|string|obrigatório|Nome do grupo|
|group_class|[Group](#group)|obrigatório|Disciplina na qual o grupo pertence|
|students|List<[Student](#student)>|obrigatório|Lista de estudantes que faz parte do grupo|
|rank_position|integer|opcional|Posição no rank|

<a name="rank">**Rank**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|groups|List<[Group](#group)>|obrigatório|Grupos que irão participar do rank|
|classroom|[ClassRoom](#classroom)|opcional|Turmas da disciplina|

<a name="halloffame">**HALLOFFAME**</a>:

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|groups|List<[Group](#group)>|obrigatório|Grupos 1° colocados dos semestres anteriores|
|discipline|[Discipline](#discipline)|obrigatório|Disciplina na qual o hall of fame pertence|

<a name="tblsession">**TBLSession**</a>

|Atributo|Tipo|Caracteristica|Descrição|
|--------|----|--------------|---------|
|materials|List<[Material](#material)>|obrigatório|Matérias da sessão de TBL.|
|exercise|[Exercise](#exercise)|obrigatório|Lista de exercício da sessão de TBL.|
|dashboard|[Dashboard](#dashboard)|obrigatório|Relatória da sessão de TBL.|
|iRAT|[IndividualTest](#individual_test)|obrigatório|Teste individual iRAT da sessão de TBL..|
|gRAT|[GroupTest](#group_test)|obrigatório|Teste em grupo gRAT da sessão de TBL.|
|pratical_test|[PraticalTest](#pratical_test)|obrigatório|Teste prático da sessão de TBL.|
|peer_review|[PeerReview](#peer_review)|opcional|Avaliação em pares da sessão de TBL.|

## Relacionamentos entre classes

* TEACHER ministra DISCIPLINE:

  - Um professor ministra várias disciplinas, porém uma disciplina pode pertencer a um único professor.
  - **Carnalidade**: 1xn

* DISCIPLINE tem CLASSROOM:

  - Uma disciplina tem várias turmas, porém uma turma só pertence a uma única disciplina.
  - **Cardinalidade**: 1xn

* DISCIPLINE tem HALLOFFAME:

  - Uma disciplina apresenta um hall da fama, e um hall da fama pertence a uma única disciplina
  - **Cardinalidade**: 1x1

* CLASSROOM tem GROUP:

  - Uma turma tem vários grupos de alunos, porém um grupo pertencem apenas a uma turma
  - **Cardinalidade**: 1xn

* CLASSROOM tem STUDENT:

  - Uma turma tem vários estudantes, e um estudante pertencer a várias turmas de disciplinas diferentes.
  - **Cardinalidade**: nxm

* CLASSROOM tem TBLSESSION:

  - Uma turma tem várias sessões de TBL, porém uma sessão de TBL pertence a uma única turma.
  - **Cardinalidade**: 1xn

* GROUP pertence HANK:

  - Um grupo pode esta em um rank, e um rank apresenta vários grupos
  - **Cardinalidade**: nx1

* GROUP pertence HALLOFFAME:

  - Um grupo pode pertencer ao hall da fama de uma disciplina, e um hall da fama pode ter vários grupos.
  - **Cardinalidade**: nx1

* GROUP tem STUDENT:

  - Um grupo tem vários estudantes, porém um estudante pode pertencer a vários grupos de disciplinas diferentes
  - **Cardinalidade**: nxm
