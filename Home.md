Visão do produto TBL
=================================

## Controle de versão

|Data|Versão|Descrição|Autor|
|:--:|:----:|:--------|:----------|
|04/07/2017|0.1.0|Versão Inicial|[Victor Arnaud](https://github.com/VictorArnaud)|

***

## Summary

1. <a href="#intro">Introdução</a>
1. <a href="#glossary">Glossário</a>
1. <a href="#overview">Visão Geral</a>
1. <a href="#profiles">Perfil do usuário</a>
1. <a href="#features">Funcionalidades</a>
***

<a name="intro"></a>
## 1. Introdução

Aprendizagem baseada em equipe ou TBL é uma estratégia de ensino de aprendizagem colaborativa que se concentra em um ciclo de três passos:
 
* **Preparação**: Basicamente a professora irá disponibilizar de artigos e livros para estudo que será a preparação para a próxima avaliação;
 
* **Avaliações em classe**: A primeira avaliação é individual e a segunda em grupo para testar o conhecimento adquirido na preparação;
 
* **Pequeno projeto centrado na aplicação**: Aplicar todo o conhecimento adquirido em um contexto real do tópico proposto.
 
No primeiro passo, os alunos devem completar os materiais preparatórios antes de uma aula, que pode ser artigos, textos, imagens, exercícios e muitos outros. Na segunda etapa, os alunos devem fazer dois testes, teste de garantia de prontidão individual (IRAT) e teste de segurança de prontidão. Finalmente, o último passo é para os alunos usando o conhecimento adquirido resolver um problema ou desafio e chegar a um consenso para escolher a melhor solução das opções disponíveis.
 
Este software foi produzido por um estudante da Universidade de brasília UnB do curso de Engenharia de Software no campus FGA do gama.

<a name="glossary"></a>
## 2. Glossário

* **TBL*:* Team-based Learning.
* **UnB**: Universidade de Brasília, Brasil.
* **IRAT**: Individual Readiness Assurance Test
* **RAT**: Readiness Assurance Test
* **FGA:** Faculdade do Gama, campus de engenharia da UnB.

<a name="overview"></a>
## 3. Visão Geral

A solução de software que será desenvolvida concentra-se em praticamente todos os passos do TBL, porém a ênfase maior é no segundo passo. Isso significa que está focado em simplificando IRAT e RAT e fornecendo maneiras para o cliente medir o desempenho das classes e gerenciar as classes.
 
Usando uma abordagem de alto nível, o cliente gerenciará estudantes, criará novas listas de exercícios, criará novas perguntas para cada lista, gerenciará a disponibilidade das listas e verá as estatísticas de cada lista. A maioria dos usuários, os estudantes, poderá responder as listas disponíveis em dois modos diferentes: individual e colaborativo (em grupo).
 
O sistema terá dois tipos de usuário, professor e aluno, quando um usuário cria uma conta terá um campo que irá perguntar ao usuário se ele quer uma conta de professor ou uma de aluno, ambos terão permissões/funcionalidades diferentes, o professor por exemplo, é responsável por criar as disciplinas para que quando o aluno for cadastrar no sistema ele possa se cadastrar em uma determinada disciplina, o professor também será responsável por criar avaliações IRAT/RAT e as avaliações práticas e irá disponibilizar ou não os alunos matriculados em uma determinada disciplina. Já os alunos matriculados nessa disciplina irá receber a notificação do teste e terá um tempo para resolvê-lo, o primeiro teste é o IRAT que é o teste individual, assim que o tempo acabar irá ser disponibilizado o teste RAT que é o mesmo teste em forma de raspadinha na qual os alunos em grupo irão respondê-lo tendo apenas uma única chance assim que responder já terá o feedback da resposta e o por que dela, assim que as duas avaliações acabarem o aluno terá sua nota gerada e a nota do grupo também além de acesso ao rank de grupos, e o professor teŕa acesso no seu dashboard ao relatório em forma de gráfico do desempenho dos alunos e das questões mais acertadas e erradas pelos alunos para que ele possa reforçar o conteúdo nelas.

<a name="profiles"></a>
## 4. Usuários do sistema

* **Professor**: Responsável pelo gerenciamento das disciplinas e alunos usando o sistema. O professor também é responsável por criar e gerenciar listas.

* **Estudantes**: Responsável por responder IRATs e RATs e fazer a prova prática.

<a name="features"></a>
## 5. Funcionalidades

Nesta seção, os recursos do sistema serão descritos usando uma abordagem de alto nível. Esta seção não está focada em descrever o design.
 
* **Administrar alunos**: O professor pode confirmar os alunos que solicitaram o acesso ao sistema, remover estudantes do sistema, gerenciar notas e dados dos alunos, para cada classe. Isso estará disponível em uma única página, visível apenas para o professor.
 
* **Criar conta**: O aluno pode criar uma conta no sistema usando como entrada a matrícula da UnB, senha e disciplina disponibilizada pelos professores. Caso um aluno se cadastre, o professor pode ou não aceitar o aluno no sistema. O professor ao se cadastrar não precisa especificar a disciplina, já que é ele quem cria.
 
* **Gerenciar dados pessoais**: O usuário poderá editar sua senha e dados pessoais do usuário conforme necessário.
 
* **Criar avaliação IRAT/RAT**: O professor pode criar uma avaliação para um problema que está sendo discutido nas aulas. Cada avaliação pode ter um número considerável de perguntas a serem respondidas, dependendo de cada situação. Então, o professor pode mudar a disponibilidade da lista, permitindo que os alunos vejam ou não a lista. A avaliação terá dois modos e um tempo para resolver cada um, o primeiro modo será o IRAT que será de múltipla escolha tendo 4 opções e teŕa distribuição de pontos de 1 até 4, podendo distribuir em cada elemento da questão, porém só terá um item certo dos 4, o resultado será a somatória de pontos dos itens corretos da avaliação, acabando o tempo irá ter o segundo modo que é a avaliação em grupo RAT que somente um dos membros do grupo irá responder, será também múltipla escolha porém de raspadinhas quando uma opção for raspada irá mostrar o feedback se acertou ou errou e o porque disso, não podera voltar atrás em alguma questão já que quando raspado o sistema bloqueia as outras opções.
 
* **Responder avaliação**: Os alunos podem selecionar a avaliação a ser respondida. Cada aluno então responderá a uma avaliação em um modo IRAT com caixa de tempo. Uma vez que deu a  hora, todas as questões restantes serão invalidadas e a lista mudará seu modo para RAT. Neste modo, apenas um de cada grupo de alunos responderá à lista usando o sistema. Cada grupo irá colaborar para encontrar uma resposta para escolher do sistema.
 
* **Mostrar estatísticas**: O professor terá acesso a uma lista de estatísticas de cada lista que foi publicada e respondida, como um gráfico das perguntas acertadas e falhadas para que o professor tenha uma ideia de onde ele deve focar mais, a média de notas dos alunos no IRAT, a média de notas dos grupos no RAT.
 
* **Mostrar notas**: Os alunos assim que terminar as avaliações terá suas notas publicadas automaticamente pelo sistema, que contabiliza a pontuação de cada avaliação, o RAT será uma para o grupo todo e o IRAT. Já o trabalho prático a nota será inserida pela professora devido ao trabalho entregue, a nota final será calculado automaticamente e disponibilizado em uma tabela para os alunos mostrando somente a matrícula.
 
* **Ranking**: Cada usuário no sistema pode ver uma página de ranking, que apresenta o desempenho geral da classe usando um método de classificação. Então, esta página pode ser filtrada para mostrar uma classificação para cada lista, o rank será apena para os grupos tendo uma competição entre eles, assim que terminar o semestre o grupo primeiro do rank será inserido no hall da fama da disciplina, que todo semestre vai ter um grupo inserido para servir de exemplo.
