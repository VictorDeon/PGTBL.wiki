Trata-se de uma estratégia reconhecida para compreender as interações entre ambientes e sistemas, assim como elicitar a parte comportamental do software, sua dinâmica e/ou seu fluxo.
 
### Cenário 01
 
|||
|-----|-----|
|**Título**|Registro|
|**Contexto**|Registro do professor e do aluno no sistema|
|**Objetivo**|Descrever como funciona o registro do professor e do aluno no software|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|O professor e o aluno entra na url do software, cadastra sua conta, com seus dados pessoais como nome, email, identificador único, no caso do aluno é a matrícula e universidade, com isso o sistema irá devolver a conta para que o professor ou o aluno passa logar no sistema, podendo atualizar seus dados pessoais ou mudar a senha.|
 
### Cenário 02
 
|||
|-----|-----|
|**Título**|Disciplina e turmas|
|**Contexto**|Criação da disciplina e das turmas|
|**Objetivo**|Descrever como funciona a criação da disciplina pelo professor no software e suas turmas|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|O professor autenticado no sistema irá criar a disciplina com suas respectivas turmas que irá ministrar aula e disponibilizar para que os alunos se cadastre para usufruir do TBL|
 
### Cenário 03
 
|||
|-----|-----|
|**Título**|Aluno entrando na turma|
|**Contexto**|Alunos entrando em disciplina/turma|
|**Objetivo**|Descrever como funciona desde a pesquisa até a inserção do aluno na turma de um disciplina|
|**Atores**|Aluno|
|**Recursos**|Software|
|**Episódios**|O professor ao criar a disciplina irá criar as turmas desta disciplina com o limite máximo de alunos, o aluno terá um campo de pesquisa na qual ele irá pesquisar uma disciplina, podendo filtrar por professor ou universidade, clicar nela e irá mostrar as informações da disciplina e todas as turmas desta disciplina, com isso ele poderá ter acesso a turma através de uma senha que será disponibilizado pelo professor que criou a turma|
 
### Cenário 04
 
|||
|-----|-----|
|**Título**|Grupos|
|**Contexto**|Montagem dos grupos de alunos de cada turma|
|**Objetivo**|Descrever como funciona a montagem dos grupos de alunos no software|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|O professor irá fechar a turma caso não tenha batido o limite de alunos, ou se bater fechará automaticamente, com isso o professor disponibilizará uma enquete para os alunos responderem, e através dessa enquete os grupos serão montados automaticamente pelo software com os alunos dessa turma de maneira randômica e organizado através das respostas dessa enquete, assim que for criado os grupos o professor irá validar, podendo editar os grupos antes de o software disponibilizar a lista para os alunos olharem quem são os membros do seu grupo.|

### Cenário 05
 
|||
|-----|-----|
|**Título**|Criar sessões do TBL|
|**Contexto**|Professor criará as sessões do TBL|
|**Objetivo**|Descrever como funciona a criação das sessões do TBL.|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|O professor irá criar as sessões de TBL na qual poderá ter uma quantidade n de sessões no semestre, uma sessão terá as 3 atividades básicas do TBL que é Preparação, RAT e Avaliação prática, e opcionalmente terá a avaliação em pares que o professor pode disponibilizar em uma sessão ou não, na criação das sessões o professor irá definir o número de sessões e o peso de cada uma delas, ao final de cada sessão o software cria uma planilha com as notas dos alunos e atualiza o rank de grupos|


### Cenário 06
 
|||
|-----|-----|
|**Título**|Preparação - material|
|**Contexto**|Preparação dos alunos para as avaliações da sessão|
|**Objetivo**|Descrever como funciona a etapa de preparação no software através dos materiais disponibilizados|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|O professor irá disponibilizar o material de estudo para que os alunos passam baixar e se preparar para a avaliação iRAT e gRAT, esse material pode ser um artigo, livro, etc..|

### Cenário 07
 
|||
|-----|-----|
|**Título**|Preparação - Lista de exercicios|
|**Contexto**|Lista de exercícios para o aluno estudar|
|**Objetivo**|Descrever como funciona a etapa de criação e disponibilização da lista de exercícios na etapa de preparação|
|**Atores**|Professor e aluno|
|**Recursos**|Software|
|**Episódios**|Quando o professor disponibilizar o material para os alunos estudarem ele fará uma lista com uma quantidade grande de exercícios com sua respectiva resposta categorizada em níveis de dificuldade, essa lista pode ser armazenada e utilizada em outros semestres, aconselhado 100 ou mais, para que o aluno possa usar para praticar o que ele estudou, as questões criadas na lista será de múltipla escolha e ao ser respondida dará o feedback ao aluno da resposta correta e o porque dela, para que o aluno possa saber o porque da resposta, essa lista de questões criadas servirá de base para criar as avaliações, no caso será por sorteio das questões, as questões criada deve ser categorizada em níveis de dificuldade, na qual o aluno vai subindo de nível até chegar no último na medida que responde a lista de exercícios, o professor poderá definir na criação da avaliação quantas questões fáceis, médias e difíceis irá ter na prova, a lista pode ser editada quando quiser pelo professor.|
 
### Cenário 08
 
|||
|-----|-----|
|**Título**|Criar avaliação RAT|
|**Contexto**|Professor irá criar a avaliação iRAT e gRAT|
|**Objetivo**|Descrever como funciona a criação das avaliação individuais iRAT e em grupo gRAT|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|Assim que a lista de exercício for criada e categorizada em níveis de dificuldade, o professor iŕa definir quantas questões vai querer em cada nível de dificuldade e o software automaticamente sorteia essas questões no para criar a avaliação iRAT e disponibiliza a avaliação para o professor. Como será sorteado às questões da lista de exercício é aconselhado ter muita questão na lista de exercício em cada nível, ao finalizar a criação da avaliação iRAT o sistema irá fazer uma cópia da avaliação e criar automaticamente a avaliação em grupo gRAT, com as mesmas perguntas e respostas, porém com um layout de raspadinha e lógica de acerto diferente, tendo feedbacks em tempo de prova quando o aluno acertar ou raspar todas as respostas recebendo zero na questão. O professor terá um campo para inserir os pesos das avaliações iRAT, gRAT e avaliação prática, ela definirão a nota da sessão e ele terá como disponibilizar essas avaliações aos alunos no dia da prova.|

 
### Cenário 09
 
|||
|-----|-----|
|**Título**|Avaliação iRAT e gRAT|
|**Contexto**|Avaliação individual iRAT e em grupo gRAT|
|**Objetivo**|Descrever como funciona a etapa de avaliação no software|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|No dia da avaliação o professor irá disponibilizar a avaliação individual _iRAT_ para os alunos responderem, a avaliação é de múltipla escolha na qual o aluno poderá distribuir pontos entre as 4 opções tendo 4 pontos para isso e terá um tempo limite para responder, a quantidade de pontos é de acordo com a quantidade de opções de múltipla escolha da questão, o aluno poderá voltar nas perguntas anteriores ou deixar em branco, esgotando esse tempo o professor irá disponibilizar a avaliação em grupo _gRAT_ na qual os alunos dos grupos irão se reunir e responder a avaliação, também terá um tempo e somente um aluno do grupo precisa submeter à avaliação, ela será de múltipla escolha e terá o layout de raspadinha, os alunos têm que chegar em um consenso de qual resposta está correta e raspar a opção que eles acham correta, também terá 4 pontos se acertar a resposta de primeira, e vai diminuindo à medida que erra, se todas as opções estiverem raspada o grupo não ganha pontos naquela questão, assim que raspar a opção correta o software irá dar um feedback dizendo o porquê da questão está correta, para caso o aluno discorde ele possa entrar com uma apelação, ao finalizar a prova, com isso os alunos irão para a próxima questão até finalizar. Assim que terminarem as avaliações serão fechadas e só o professor terá acesso a elas.|
 
### Cenário 10
 
|||
|-----|-----|
|**Título**|Relatorio|
|**Contexto**|Professor irá receber um relatório no seu dashboard|
|**Objetivo**|Descrever como o software gera o relatorio e disponibiliza para o professor|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|Assim que o iRAT e o gRAT forem submetidos o professor irá receber um relatório em forma de gráfico com a quantidade de acertos e erros em cada questão da prova, tendo um feedback para verificar o que os alunos estão tendo dificuldades e tirar suas dúvidas em aula para que eles possam realizar a avaliação prática e aprender o conteúdo, além desses gráficos de acerto e erro o professor irá poder baixar um arquivo contendo as respostas de cada aluno nessas avaliações para gerar um log das avaliações, caso o aluno pessa revisão de nota.|
 
### Cenário 11
 
|||
|-----|-----|
|**Título**|Recurso|
|**Contexto**|Alunos entraram com recurso em algum questão|
|**Objetivo**|Descreve como é o processo para entrar em recurso|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|Assim que terminar as avaliações iRAT e gRAT, os alunos já receberam um feedback das respostas da avaliação, caso algum aluno discorde da resposta ele deve enviar ao professor um recurso com o número da questão, e a justificativa do porque a questão deve ser anulada, o professor irá receber esse recurso e avaliar, se for viável ele poderá mudar a nota dos alunos se não for nada acontece.|
 
### Cenário 12
 
|||
|-----|-----|
|**Título**|Avaliação prática|
|**Contexto**|Professor irá criar e disponibilizar a avaliação prática|
|**Objetivo**|Descrever como funciona a criação e disponibilização da avaliação prática em grupo|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|O professor irá criar um pequeno contexto real de aplicação dos conhecimentos adquiridos com a preparação e avaliações para que o grupo possa resolver, o contexto será disponibilizado pelo professor no software durante a aula para os grupos de alunos aplicarem seus conhecimentos, também terá um tempo para mandar o documento com a resposta dos alunos.|
 
### Cenário 13
 
|||
|-----|-----|
|**Título**|Avaliação em pares|
|**Contexto**|Professor irá criar e disponibilizar a avaliação em pares|
|**Objetivo**|Descrever como funciona a criação e disponibilização da avaliação em pares aos alunos|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|Durante o semestre nas sessões do TBL o professor poderá disponibilizar uma avaliação em pares para que os alunos do grupo se avaliem, cada aluno irá distribuir uma quantidade de pontos estipulada pelo professor a cada um dos membros do grupo e o porque dos pontos inseridos e falando o que devem melhorar, esses pontos vai somar a nota final de cada um dos alunos, esse feedback será disponibilizado para cada aluno em seu perfil, obviamente sem aparece quem mandou, o professor irá definir na criação da sessão se ele irá fazer essa avaliação e qual a porcentagem da nota ela terá.|
 
### Cenário 14
 
|||
|-----|-----|
|**Título**|Notas, rank|
|**Contexto**|O software irá disponibilizar as notas de cada aluno e o rank de grupos|
|**Objetivo**|Descrever como o software irá disponibilizar as notas de cada aluno e o rank de grupos|
|**Atores**|Professor e Aluno|
|**Recursos**|Software|
|**Episódios**|A cada sessão o software irá atualizar a planilha de notas de cada aluno com as notas (iRAT, gRAT, avaliação prática) e as notas do aluno avaliado pelos colegas se tiver, com isso ele irá calcular a média da turma e a nota da sessão do TBL de cada aluno pela matrícula dele, com isso o software irá disponibilizar o rank de grupos na qual o primeiro lugar ao final do semestre ficará no **hall da fama** para servir de exemplo nos próximos semestres para os próximos alunos, o rank de grupo será calculado pela média de notas das sessões de TBL de cada aluno do grupo, o grupo que tiver a maior média é o ganhador.|
 
### Cenário 15
 
|||
|-----|-----|
|**Título**|Final do semestre|
|**Contexto**|As atividades finais do professor no final do semestre|
|**Objetivo**|Como realizar as atividades ao finalizar o semestre|
|**Atores**|Professor|
|**Recursos**|Software|
|**Episódios**|No final do semestre o professor irá retirar os alunos da turma para deixar vago novos alunos no próximo semestre, os alunos poderá entrar novamente na turma no próximo semestre se for o caso.|

