# MER - Modelo Entidade Relacionamento

O Modelo Entidade Relacionamento (também chamado Modelo ER, ou simplesmente MER), como o nome sugere, é um modelo conceitual utilizado na Engenharia de Software para descrever os objetos (entidades) envolvidos em um domínio de negócios, com suas características (atributos) e como elas se relacionam entre si (relacionamentos).

Em geral, este modelo representa de forma abstrata a estrutura que possuirá o banco de dados da aplicação. Obviamente, o banco de dados poderá conter várias outras entidades, tais como chaves e tabelas intermediárias, que podem só fazer sentido no contexto de bases de dados relacionais.

A partir das informações obtidas, esse modelo conceitual será utilizado para orientar o desenvolvimento propriamente dito, fornecendo informações sobre os aspectos relacionados ao domínio do projeto em questão. [[devmedia](http://www.devmedia.com.br/modelo-entidade-relacionamento-mer-e-diagrama-entidade-relacionamento-der/14332)]

## Entidades e Atributos

<a name="news">**News**</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatório|Título da notícia|
|description|string|obrigatório|corpo da notícia|
|link|Link|opcional|Link da notícia|
|tags|List<string>|opcional|tags da notícia|
|image|Image|opcional|Imagem da notícia|
|created_at|date|automático|Data de criação da noticia|

<a name="user">**User**</a>:

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|email|string|obrigatório|Email que será usado como username do usuário|
|name|string|obrigatório|Nome completo do usuário|
|institution|string|opcional|Universidade ou Escola que o usuário está inserido|
|course|string|opcional|Curso da universidade ou período escolar|
|photo|image|opcional|Foto do usuário|
|is_active|boolean|obrigatório|Verifica se o usuário está ativo no sistema|
|is_staff|boolean|obrigatório|Verifica se o usuário é super administrador|
|is_teacher|boolean|obrigatório|Verifica se o usuário é professor ou aluno|
|last_login|date|automático|Ultimo momento que o usuário logou|
|created_at|date|automático|Data de criação da conta|
|updated_at|date|automático|Data de modificação da informações da conta|
|notifications|[Notification](#notification)|automático|Notificações que o usuário irá receber em seu perfil.|

<a name="teacher">**Teacher -> User**</a>:

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|disciplines|List<[Discipline](#discipline)>|opcional|Disciplinas que o professor ministra.|

<a name="student">**Student -> User**</a>:
 
|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|classes|List<[ClassRoom](#classroom)>|opcional|Turmas da disciplina que o aluno participa.|
|register_number|int|obrigatorio|Mátricula de identificação do aluno.|

<a name="notification">**Notification**</a>:
 
|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatorio|Título da notificação.|
|body|text|obrigatorio|Corpo da notificação.|
|date|date|obrigatorio|Data da notificação.|
|link|link|opcional|Link da notificação.|

<a name="discipline">**Discipline**</a>:

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatório|Título da disciplina|
|description|string|opcional|Descrição da disciplina|
|course|string|obrigatório|Curso na qual pertence a disciplina|
|teacher|[User](#user)<[Teacher](#teacher)>|obrigatório|Professor que ministra a disciplina|
|classes|List<[ClassRoom](#classroom)>|opcional|Turmas da disciplina|
|hall_of_fame|[HallOfFame](#halloffame)|opcional|Hall da fama da disciplina|
|materials|List<[Material](#material)>|opcional|Livros, apostilas e outros materias de referência para a disciplina.|

<a name="classroom">**ClassRoom**</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatório|Título da disciplina|
|password|string|obrigatório|Senha de acesso a turma|
|student_limit|integer|obrigatório|Número máximo de alunos na turma|
|is_closed|boolean|obrigatório|Verifica se a turma está fechada, padrão é False|
|discipline|[Discipline](#discipline)|obrigatório|Disciplina na qual a turma pertence|
|groups|List<[Group](#group)>|obrigatório|Grupos que irá participar do TBL|
|students|List<[Student](#student)>|opcional|Lista de alunos da turma|
|tbls|List<[TBLSession](#tblsession)>|opcional|Lista de alunos da turma|
|grades|List<[Grade](#grade)>|opcional|Notas dos alunos da turma.|
|rank|[Rank](#rank)|obrigatório|Rank de grupos da turma|

<a name="group">**Group**</a>:

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|name|string|obrigatório|Nome do grupo|
|group_class|[ClassRoom](#classroom)|obrigatório|Disciplina na qual o grupo pertence|
|students|List<[Student](#student)>|obrigatório|Lista de estudantes que faz parte do grupo|
|rank_position|integer|opcional|Posição no rank|
|student_limit|integer|obrigatorio|Quantidade de alunos máxima do grupo.|
|visible|boolean|obrigatorio|Visibilidade dos grupos, valor padrão é Falso|

<a name="grade">**Grade**</a>:

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|student|[Student](#student)>|obrigatório|Aluno dono da nota.|
|student_group|[Group](#group)|obrigatorio|Grupo a qual o estudante pertence.|
|classroom|[ClassRoom](#classroom)|obrigatório|Nota do aluno pertencente a turma.|
|iRAT|float|automático|Nota da avaliação individual do aluno|
|gRAT|float|automático|Nota da avaliação em grupo do aluno|
|APP|float|automático|Nota da avaliação prática|
|pair_test|float|automático|Nota da avaliação em pares|
|final_grade|float|automático|Menção final do aluno.|

<a name="halloffame">**HALLOFFAME**</a>:

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|groups|List<[Group](#group)>|obrigatório|Grupos 1° colocados dos semestres anteriores|
|discipline|[Discipline](#discipline)|obrigatório|Disciplina na qual o hall of fame pertence|
|date|date|obrigatorio|Data na qual foi realizado a disciplina.|

<a name="tblsession">**TBLSession**</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|class|[ClassRoom](#classroom)|obrigatorio|Turma na qual o TBL pertence.|
|materials|List<[Material](#material)>|obrigatório|Matérias da sessão de TBL.|
|exercise|[Exercise](#exercise)|obrigatório|Lista de exercício da sessão de TBL.|
|dashboard|[Dashboard](#dashboard)|obrigatório|Relatória da sessão de TBL.|
|iRAT|[IndividualTest](#individual_test)|obrigatório|Teste individual iRAT da sessão de TBL..|
|gRAT|[GroupTest](#group_test)|obrigatório|Teste em grupo gRAT da sessão de TBL.|
|pratical_test|[PraticalTest](#pratical_test)|obrigatório|Teste prático da sessão de TBL.|
|peer_review|[PeerReview](#peer_review)|opcional|Avaliação em pares da sessão de TBL.|
|appellation|[Appellation](#appellation)|opcional|Apelações da sessão de TBL.|

## Relacionamentos entre classes

* TEACHER ministra DISCIPLINE:

  - Um professor ministra várias disciplinas, porém uma disciplina pode pertencer a um único professor.
  - **Carnalidade**: 1xn

* DISCIPLINE tem HALLOFFAME:

  - Uma disciplina apresenta um hall da fama, e um hall da fama pertence a uma única disciplina
  - **Cardinalidade**: 1x1

* DISCIPLINE tem CLASSROOM:

  - Uma disciplina tem várias turmas, porém uma turma só pertence a uma única disciplina.
  - **Cardinalidade**: 1xn

* CLASSROOM tem STUDENT:

  - Uma turma tem vários estudantes, e um estudante pode pertencer a várias turmas de disciplinas diferentes.
  - **Cardinalidade**: nxm

* CLASSROOM tem GRADE:

  - Um turma tem várias notas de alunos, e essa planilha pertencem apenas a uma turma.
  - **Cardinalidade**: 1xn

* CLASSROOM tem TBLSESSION:

  - Uma turma tem várias sessões de TBL, porém uma sessão de TBL pertence a uma única turma.
  - **Cardinalidade**: 1xn

* CLASSROOM tem GROUP:

  - Uma turma tem vários grupos de alunos, porém um grupo pertencem apenas a uma turma
  - **Cardinalidade**: 1xn

* CLASSROOM tem RANK:

  - Uma turma de um rank de grupos, e um rank de grupos pertence a apenas uma turma.
  - **Cardinalidade**: 1x1

* GROUP pertence HANK:

  - Um grupo pode esta em um rank, e um rank apresenta vários grupos
  - **Cardinalidade**: nx1

* GROUP pertence HALLOFFAME:

  - Um grupo pode pertencer ao hall da fama de uma disciplina, e um hall da fama pode ter vários grupos.
  - **Cardinalidade**: nx1

* GROUP tem STUDENT:

  - Um grupo tem vários estudantes, porém um estudante pode pertencer a vários grupos de disciplinas diferentes
  - **Cardinalidade**: nxm
