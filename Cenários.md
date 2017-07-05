Trata-se de uma estratégia reconhecida para compreender as interações entre ambientes e sistemas, assim como elicitar a parte comportamental do software, sua dinâmica e/ou seu fluxo.

### Cenário 01

|||
|-----|-----|
|**Título**|Registro|
|**Contexto**|Registro do professor e do aluno no sistema|
|**Objetivo**|Descrever como funciona o registro do professor e do aluno no software|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|O professor entra na url do software, cadastra sua conta, utilizando o formulario de professor, com seus dados pessoais como nome, email, identificador único e universidade e o aluno também fará o mesmo processo porém no formulario de aluno, esse formulario terá um campo para escolher qual disciplina o aluno irá cursar qual professor e qual a turma, podendo ter mais de uma, e o identificador único é sua matricula, com isso o sistema irá devolver a conta para que o professor ou o aluno passa logar no sistema, o aluno pode sair ou trocar a disciplina/turma no decorrer dos semestres e o professor poderá editar/criar/deletar novas disciplinas e pode retirar/inserir novos alunos na disciplina/turma|

### Cenário 02

|||
|-----|-----|
|**Título**|Disciplina e turmas|
|**Contexto**|Criação da disciplina e das turmas|
|**Objetivo**|Descrever como funciona a criação da disciplina pelo professor no software e suas turmas|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|O professor autenticado no sistema irá criar a disciplina com suas respectivas turmas que irá ministrar aula e disponibilizar para que os alunos se cadastre e usufruir do TBL|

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

### Cenário 07

|||
|-----|-----|
|**Título**|Relatorio|
|**Contexto**|Professor irá receber um relatorio no seu dashboard|
|**Objetivo**|Descrever como o software gera o relatorio e disponibiliza para o professor|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|Assim que o IRAT e o RAT forem submetidos o professor irá receber um relatorio em forma de gráfico com a quantidade de acertos e erros em cada questão da prova, tendo um feedback para verifica no que os alunos estão tendo dificuldades e tirar suas duvidas em aula para que eles possam realizar a avaliação prática.|

### Cenário 08

|||
|-----|-----|
|**Título**|Recurso|
|**Contexto**|Alunos entraram com recurso em algum questão|
|**Objetivo**|Descreve como é o processo para entrar em recurso|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|Assim que terminar as avaliações IRAT e RAT, os alunos já receberam um feedback das respostas da avaliação, caso algum aluno discorde da resposta ele deve enviar ao professor um recurso com o número da questão, e a justificativa do por que a questão deve ser anulada, o professor irá receber esse recurso e avaliar, se for viavel ele irá mudar a nota dos alunos se não for nada acontece.|

### Cenário 09

|||
|-----|-----|
|**Título**|Avaliação prática|
|**Contexto**|Professor irá criar e disponibilizar a avaliação prática|
|**Objetivo**|Descrever como funciona a criação e disponibilização da avaliação prática em grupo|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|O professor irá criar um pequeno contexto real de aplicação dos conhecimentos adquiridos com a preparação e avaliações para que o grupo possa resolver, o contexto será disponibilizado pelo professor no software durante a aula para os grupos de alunos aplicarem seus conhecimentos, também terá um tempo para mandar o documento com a resposta dos alunos.|

### Cenário 10

|||
|-----|-----|
|**Título**|Avaliação em pares|
|**Contexto**|Professor irá criar e disponibilizar a avaliação em pares|
|**Objetivo**|Descrever como funciona a criação e disponibilização da avaliação em pares ao alunos|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|Assim que os IRAT, RAT e avaliação prática terminar o professor irá disponibilizar uma avaliação para que os alunos do grupo se avaliem, cada aluno irá distribuir uma quantidade de pontos estipulada pelo professor a cada um dos membros do grupo e o por que dos pontos inserido falando o que devem melhorar ou os pontos negativos do aluno avaliado e esses pontos vai somar a nota final de cada um dos alunos, esse feedback será disponibilizado para cada aluno em seu perfil, obviamente sem aparece quem mandou, essa avaliação será disponibilizada somente duas vezes uma no meio do semestre e outra no final.|

### Cenário 11

|||
|-----|-----|
|**Título**|Notas, rank|
|**Contexto**|O software irá disponibilizar as notas de cada aluno, o relatorio para o professor e o rank de grupos|
|**Objetivo**|Descrever como o software irá disponibilizar as notas de cada aluno, o relatorio para o professor e o rank de grupos|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|Duas vezes no semestre o software irá atualizar a planilha de notas de cada aluno com as notas individuais IRAT, notas do grupo RAT, notas do grupo na avaliação prática e as notas do aluno avaliado pelos colegas, com isso ele irá calcular a média da turma e a nota final de cada aluno pela matricula dele, com isso o software irá disponibilizar o rank de grupos na qual o primeiro lugar ao final do semestre ficara no hall da fama para servir de exemplo nos próximos semestres para os próximos alunos|

### Cenário 12

|||
|-----|-----|
|**Título**|Final do semestre|
|**Contexto**|As atividades finais do professor no final do semestre|
|**Objetivo**|Como realizar as atividades ao finalizar o semestre|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|No final do semestre o professor irá retirar os alunos da turma e da disciplina para deixar vago novos alunos no próximo semestre, os alunos irá perder o cadastro na disciplina tendo que se cadastrar em uma nova disciplina pesquisando ela.|