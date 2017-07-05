# Visão do produto TBL
 
## Sumário
 
1. <a href="#introducao">Introdução</a>
1. <a href="#posicionamento">Posicionamento</a>
1. <a href="#stakeholders">Descrição dos Envolvidos e dos Usuários</a>
1. <a href="#produto">Visão Geral do Produto</a>
1. <a href="#restricoes">Restrições</a>
 
<a name="introducao"></a>
## 1. Introdução
 
Este documento tem como objetivo definir o que é a plataforma TBL, bem como suas aplicações e funcionalidades. Para isso, será feito um detalhamento do projeto, citando as inovações que a plataforma oferece.
 
Dessa maneira, visa-se que o leitor, seja ele usuário do sistema ou um investidor, consiga entender a proposta da plataforma, além das funcionalidades oferecidas.
 
[[Canvas de projeto]]
 
### 1.1 Finalidade
 
O projeto TBL ou Team Based Learning é um modelo educacional já empregado em várias universidades que modifica a forma de aprendizado e avaliação tradicional, que ainda é empregado em muitas universidade e escolas. A finalidade do software é que a aplicação do TBL se torne algo mais fácil e constante, tornando o processo mais prazeroso, tanto para o aluno quanto para o professor através dessa tecnologia.
 
### 1.2 Escopo
 
O objetivo inicial do projeto é a aplicação do software em disciplinas da UnB de medição e análise e Requisito de Software, substituído o método tradicional de ensino e avaliação, tornando o processo mais prazeroso, tanto para o aluno quanto para o professor através dessa tecnologia.
 
O sistema terá um design atrativo e será responsável por todo o processo do TBL desde a preparação até a avaliação em pares. Futuramente a aplicação terá um sistema de machine learning e Gamificação além de ser extensível a qualquer disciplina ou curso tanto superior como ensino médio.
 
### 1.3 Visão Geral
 
O documento está organizado de maneira que o leitor consiga extrair o máximo de informações possíveis, de forma coesa. Para isso, primeiramente são mostradas as necessidades e motivações que levaram à criação do software. Após isso, são detalhados os aspectos referentes aos envolvidos no projeto, definindo a equipe de desenvolvimento e a de gestão, além de apresentar como o software afetará os usuários. Concluindo, são apresentados os recursos e as funcionalidades que o software possuirá além de sua arquitetura, assim como os requisitos necessários para a documentação de tal software.
 
### 1.4 Definições, Acrônimos e Abreviações
 
A maioria das definições relacionadas ao software se encontra na página: [[Léxico]]
 
* **TBL**: Team-based Learning.
* **UnB**: Universidade de Brasília, Brasil.
* **RAT**: Radiness Assurance Test ou Garantia de preparo
* **iRAT**: Individual Readiness Assurance Test
* **gRAT**: Group Readiness Assurance Test
* **FGA:** Faculdade do Gama, campus de engenharia da UnB.
 
<a name="posicionamento"></a>
## 2. Posicionamento
 
### 2.1 Oportunidade de negócio
 
Inicialmente o software vai ser voltado para fins educacionais, sendo implantado em universidades e colégios públicos, pois o TBL cria um barreira que deve ser quebrada que é sair do comodismo da avaliação e ensino tradicional, ou seja, provas, na qual o aluno tende a estudar na véspera da prova e consegue passar na matéria sem aprender o conteúdo, e substituir pelo modelo de ensino baseado em equipes ou Team Based Learning. Futuramente talvez possa haver algum retorno financeiro.
 
### 2.2 Descrição do problema
 
IMAGEM DO FISHBONE
 
<table>
  <tr>
    <td colspan="2"><b>Descrição do problema</b></td>
  </tr>
  <tr>
    <td>O problema seria:</td>
    <td>forma ineficiente de ensino e avaliação do conhecimento do aluno.</td>
  </tr>
  <tr>
    <td>que afeta</td>
    <td>futuros profissionais ou alunos.</td>
  </tr>
  <tr>
    <td>cujo impacto é</td>
    <td>Devido o baixo investimento em educação de qualidade por parte do governo, os alunos não se motivam a aprender, eles apenas buscam um diploma, aumentando o índice de desigualdade social e gerando profissionais pouco preparados para o mercado de trabalho.</td>
  </tr>
  <tr>
    <td>e uma boa solução seria</td>
    <td>de forma simples e com um design atrativo e gamificado, criar uma plataforma para que as escolas e universidades possa modificar a forma de ensino e avaliação tendo a participação ativa dos alunos, gerando profissionais capacitados e que saibam trabalhar em equipe.</td>
  </tr>
</table>
 
### 2.3 Declaração da Posição do Produto
 
<table>
  <tr>
    <td colspan="2"><b>Declaração da Posição do Produto</b></td>
  </tr>
  <tr>
    <td>Para</td>
    <td>professores</td>
  </tr>
  <tr>
    <td>que</td>
    <td>desejam melhorar a forma de ensino e aprendizado, motivando os alunos a participarem mais das aulas, estudarem com mais constância e aprenderem a trabalhar em equipe</td>
  </tr>
  <tr>
    <td>O TBL</td>
    <td>é um sistema web</td>
  </tr>
  <tr>
    <td>Que</td>
    <td>torna possível a aplicação do modelo de Team Based Learning em universidade e escolas que desejam melhorar a educação de seus alunos.</td>
  </tr>
  <tr>
    <td>Diferente de</td>
    <td>outras formas de avaliação como provas e trabalhos</td>
  </tr>
  <tr>
    <td>Nosso produto</td>
    <td>Visa tornar o ensino algo mais prazeroso para o professor e para o aluno, preparando ele para o mercado de trabalho.</td>
  </tr>
</table>
 
<a name="stakeholders"></a>
## 3. Descrição dos Envolvidos e dos Usuários
 
### 3.1 Resumo dos Envolvidos
 
|Nome|Descrição|Responsabilidade|Representante|
|:---|:-------|:----------------|:------------|
|Scrum master|Gerenciam o projeto e a equipe|Elaboram os planos de projeto, Monitoram o andamento do projeto, Revisam o projeto, Auxiliam a equipe de desenvolvimento a seguir a metodologia|Victor Arnaud|
|Time|Desenvolvem o sistema|Documentação e código|Victor Arnaud|
|Product owner|Requisitou o sistema|Fornece e valida os requisitos do sistema, avalia o andamento do produto a cada release e tem um acompanhamento constante do projeto.|Elaine Venson, Cristiane Soares Ramos|
 
### 3.2 Resumo dos Usuários
 
|Nome|Descrição|
|:---|:-------|
|Professores|Pessoas que procuram um meio para melhorar o ensino e preparar seus alunos para o mercado.|
|Alunos|Pessoas que procurar aperfeiçoar seus conhecimento e se preparar para o mercado|
 
### 3.3 Ambiente do Usuário
 
O software poderá ser utilizado por meio de navegadores como:
 
* Google Chrome;
* Mozilla Firefox;
 
Pode ser usado tanto em dispositivos móveis como em desktops.
 
Futuramente terá aplicativos tanto em IOS quanto em Android do TBL.
 
### 3.4 Perfis dos Usuários
 
<table>
  <tr>
    <td colspan="2"><b>Professores.</b></td>
  </tr>
  <tr>
    <td>Representantes:</td>
    <td>Professores</td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Pessoas que busca melhorar o ensino e a forma de avaliação das escolas e universidades.</td>
  </tr>
  <tr>
    <td>Responsabilidades:</td>
    <td>gerenciamento das disciplinas e alunos usando o sistema. O professor também é responsável por criar e gerenciar listas e avaliações.</td>
  </tr>
  <tr>
    <td>Critérios de Sucesso:</td>
    <td>Permite que os alunos possam aprender de uma maneira mais ativa e colaborativa</td>
  </tr>
  <tr>
    <td>Envolvimento:</td>
    <td>Alto</td>
  </tr>
</table>
 
<table>
  <tr>
    <td colspan="2"><b>Alunos.</b></td>
  </tr>
  <tr>
    <td>Representantes:</td>
    <td>Alunos</td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Pessoas que queiram aprender e se preparar para o mercado de trabalho de forma colaborativa e não competitiva</td>
  </tr>
  <tr>
    <td>Responsabilidades:</td>
    <td>Fazer todas as atividades relacionadas ao TBL.</td>
  </tr>
  <tr>
    <td>Critérios de Sucesso:</td>
    <td>Aprender as disciplinas e se sentir preparado para atuar no mercado.</td>
  </tr>
  <tr>
    <td>Envolvimento:</td>
    <td>Alto</td>
  </tr>
</table>
 
### 3.5 Principais necessidades dos usuários ou dos envolvidos
 
|Necessidade|Prioridade|Preocupações|Solução Proposta|Solução Atual|
|:----------|:--------:|:-----------|:---------------|:------------|
|Gerenciar as aulas|Alta|Consegui gerenciar as aulas através do TBL|Software que ajude na aplicação da metodologia|Ensino com pouca participação do aluno e avaliação ineficiente do conhecimento dos alunos.|
|Aprender disciplinas|Alta|Os alunos devem sair das universidades preparados para o mercado de trabalho e das escolas preparados para a universidade|Software que faça o aluno ser mais ativo nas aulas e aprenda a trabalhar em equipe|Alunos pouco preparados para o mercado de trabalho|
 
###  3.6 Alternativas e concorrência
 
Não foi encontrada nenhum site que automatiza as tarefas do Team Based Learning, apenas artigos, livros e sites ensinando como aplicar o TBL dentro das universidades e escolas usando apenas papel e caneta.
