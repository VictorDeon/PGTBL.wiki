# MER - Modelo Entidade Relacionamento

O Modelo Entidade Relacionamento (também chamado Modelo ER, ou simplesmente MER), como o nome sugere, é um modelo conceitual utilizado na Engenharia de Software para descrever os objetos (entidades) envolvidos em um domínio de negócios, com suas características (atributos) e como elas se relacionam entre si (relacionamentos).

Em geral, este modelo representa de forma abstrata a estrutura que possuirá o banco de dados da aplicação. Obviamente, o banco de dados poderá conter várias outras entidades, tais como chaves e tabelas intermediárias, que podem só fazer sentido no contexto de bases de dados relacionais.

A partir das informações obtidas, esse modelo conceitual será utilizado para orientar o desenvolvimento propriamente dito, fornecendo informações sobre os aspectos relacionados ao domínio do projeto em questão. [[devmedia](http://www.devmedia.com.br/modelo-entidade-relacionamento-mer-e-diagrama-entidade-relacionamento-der/14332)]

## Entidades e Atributos

<a name="tags">**Tags**</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatório|Título da tag|
|slug|string|obrigatório|Usado para inserir URLs nomeadas|

<a name="news">**News**</a>

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatório|Título da notícia|
|image|Image|opcional|Imagem da notícia|
|created_at|date|automático|Data de criação da noticia|
|link|string|opcional|Link da notícia|
|content|string|obrigatório|corpo da notícia|
|tags|List<[Tag](#tags)>|opcional|tags da notícia|
|slug|string|obrigatório|Usado para inserir URLs nomeadas|

<a name="user">**User**</a>:

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|username|string|obrigatório, único|Nome de usuário para identificação do mesmo, pode ser usado para logar|
|email|string|obrigatório, único|Email que pode ser usado como username do usuário|
|name|string|obrigatório|Nome completo do usuário|
|institution|string|opcional|Universidade ou Escola que o usuário está inserido|
|course|string|opcional|Curso da universidade ou período escolar|
|photo|image|opcional|Foto do usuário|
|is_teacher|boolean|obrigatório|Verifica se o usuário é professor ou aluno|
|last_login|date|automático|Ultimo momento que o usuário logou|
|is_active|boolean|obrigatório|Verifica se o usuário está ativo no sistema|
|is_staff|boolean|obrigatório|Verifica se o usuário é super administrador|
|created_at|date|automático|Data de criação da conta|
|updated_at|date|automático|Data de modificação da informações da conta|

<a name="discipline">**Discipline**</a>:

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatório|Título da disciplina|
|description|string|opcional|Descrição da disciplina|
|course|string|obrigatório|Curso na qual pertence a disciplina|
|slug|string|obrigatório|Usado para inserir URLs nomeadas|
|classroom|string|obrigatório|Turmas da disciplina|
|password|string|30 caracteres, optativa|Senha para entrar na disciplina|
|students_limit|inteiro positivo|valor máximo 60 e minimo 5, padrão 0 e obrigatório|Limite de estudantes na turma|
|monitors_limit|inteiro positivo|valor máximo 5 e minimo 0, padrão 0 e obrigatório|Limite de monitores na turma|
|is_closed|booleano|padrão falso|Verifica se a disciplina ta fechada ou não|
|was_group_prodived|booleano|padrão falso|Disponibiliza os grupos para os alunos verem|
|teacher|[User](#user)|obrigatório|Professor da disciplina|
|students|List<[User](#user)>|obrigatório|Lista de estudantes da disciplina|
|monitors|List<[User](#user)>|obrigatório|Lista de monitores da disciplina|
|created_at|date|automático|Data de criação da disciplina|
|updated_at|date|automático|Data de modificação da disciplina|

<a name="group">**Group**</a>:

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|title|string|obrigatório|Título do grupo|
|discipline|[Discipline](#discipline)|obrigatório|Disciplina na qual o grupo pertence|
|students|List<[User](#user)>|obrigatório|Lista de estudantes que faz parte do grupo|
|students_limit|inteiro positivo|padrão 0 e obrigatório|Limite de estudantes no grupo|
|created_at|date|automático|Data de criação do grupo|
|updated_at|date|automático|Data de modificação do grupo|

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
