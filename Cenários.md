Trata-se de uma estratégia reconhecida para compreender as interações entre ambientes e sistemas, assim como elicitar a parte comportamental do software, sua dinâmica e/ou seu fluxo.

### Cenário 01

|||
|-----|-----|
|**Título**|Registro|
|**Contexto**|Registro do professor e do aluno no sistema|
|**Objetivo**|Descrever como funciona o registro do professor e do aluno no software|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|O professor entra na url do software, cadastra sua conta, utilizando o formulario de professor, com seus dados pessoais como nome, email, identificador único e universidade e o aluno também fará o mesmo processo porém no formulario de aluno, esse formulario terá um campo para escolher qual disciplina o aluno irá cursar, podendo ter mais de uma, e o identificador único é sua matricula, com isso o sistema irá devolver a conta para que o professor ou o aluno passa logar no sistema|

### Cenário 02

|||
|-----|-----|
|**Título**|Disciplina|
|**Contexto**|Criação da disciplina|
|**Objetivo**|Descrever como funciona a criação da disciplina pelo professor no software|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|O professor autenticado no sistema irá criar a disciplina que irá ministrar e disponibilizar para que os alunos se cadastre e usufruir do TBL|

### Cenário 03

|||
|-----|-----|
|**Título**|Grupos|
|**Contexto**|Montagem dos grupos de alunos|
|**Objetivo**|Descrever como funciona a montagem dos grupos de alunos no software|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|O professor irá criar uma quantidade **n** de grupos na disciplina com uma quantidade limite de alunos e os alunos irão entrar nesses grupos, formando os grupos que irá realizar as atividades do TBL|

### Cenário 04

|||
|-----|-----|
|**Título**|Preparação|
|**Contexto**|Preparação dos alunos para as avaliações|
|**Objetivo**|Descrever como funciona a etapa de preparação no software|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|O professor irá disponibilizar o material de estudo para que os alunos passam baixar e se preparar para a avaliação IRAT e RAT, esse material pode ser um artigo, livro ou lista de exercicios|

### Cenário 05

|||
|-----|-----|
|**Título**|Criar avaliação|
|**Contexto**|Professor irá criar a avaliação IRAT e RAT|
|**Objetivo**|Descrever como funciona a criação das avaliação individuais IRAT e em grupo RAT|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|Perto do dia da avaliação o professor irá criar a avaliação e adicionar questões a ela com suas respectivas respostas, que obviamente só será mostrar no feedback que o aluno terá ao responde-la na avaliação em grupo, ao finalizar a criação da avaliação o sistema irá criar fazer uma cópia da avaliação e criar automaticamente a avaliação em grupo, com as mesmas perguntas e respostas e o professor terá como disponibilizar essas avaliações aos alunos, caso ele queira editar a avaliação antes de disponibilizar também será possivel|

### Cenário 06

|||
|-----|-----|
|**Título**|Avaliação IRAT e RAT|
|**Contexto**|Avaliação individual IRAT e em grupo RAT|
|**Objetivo**|Descrever como funciona a etapa de avaliação no software|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|No dia da avaliação o professor irá disponibilizar a avaliação individual _IRAT_ para os alunos responderem, a avaliação é de multipla escolha na qual o aluno poderá distribuir pontos entre as 4 opções tendo 4 pontos para isso e terá um tempo limite para responder, o aluno pederá voltar nas perguntas anteriores ou deixar em branco, esgotando esse tempo o professor irá disponibilizar a avaliação em grupo _RAT_ na qual os alunos dos grupos irão se reunir e responder a avaliação, também terá um tempo e somente um aluno do grupo precisa submeter a avaliação, ela será de multipla escolha também e será de raspadinha, porém não há distribuição de ponto, os alunos tem que chegar em um consenso de qual resposta está correta e raspar a opção que eles acham correta, assim que raspar a opção o software irá dar um feedback dizendo se está certo ou errado e porque disso, tendo esse feedback as outras opções serão bloqueadas e o aluno irá para a próxima questão até finalizar. Assim que terminarem as avaliações serão fechadas e só o professor terá acesso a elas.|