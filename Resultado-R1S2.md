# Resultado da sprint 02

## Sumário

1. <a href="#relato">Relato da Sprint.</a>
1. <a href="#fechamento">Fechamento da Sprint.</a>
1. <a href="#burndown">Burndown Chart.</a>
1. <a href="#retro">Retrospectiva da sprint.</a>
1. <a href="#metricas">Métricas Coletadas.</a>
1. <a href="#relatorios">Relatórios</a>

<a name="relato" /></a>
## 1. Relato da Sprint

O foco principal da sprint 02 foi criar todo o sistema de gerenciamento de turmas, e alunos.

<a name="fechamento" /></a>
## 2. Fechamento da Sprint e Revisão

### 2.1 Histórias de usuário fechadas

![sprint02](https://user-images.githubusercontent.com/14116020/33811406-2d1dfc74-ddfa-11e7-8164-93eec316a158.png)

### 2.2 Dívidas técnicas

Não há dívidas técnicas

### 2.3 Pontuação

* **Pontuação total**: 58
* **Pontos Concluídos**: 58

<a name="burndown" /></a>
## 3. Burndown Chart

O burndown indica a frequência de trabalho da equipe durante a sprint.

Na coluna vertical, é indicado o número total de pontos planejados para aquela sprint e na coluna horizontal as datas contidas no intervalo da duração da sprint.

A linha cinza indica os pontos planejados, é decrescente de forma constante e indica que idealmente os pontos devem diminuir gradativamente e constantemente ao passar da sprint.

A linha azul representa o progresso real da equipe, ou seja, a quantidade de pontos concluído e o período da conclusão.

Esse indicador auxilia a equipe à observar a constância dos pontos concluídos e portanto melhorar nas próximas sprints fazendo com que o sistema receba um incremento com uma alta frequência.

![burndown](https://user-images.githubusercontent.com/14116020/33811452-d41f9adc-ddfa-11e7-860d-115c64dc2dbe.png)

#### 3.1 Resultado

Como pode ver houve uma constância maior dos pontos concluidos, porém não tão boa, já que teve uma parte que não teve modificação nenhuma mostrada na linha constante azul do dia 5 ao dia 25

#### 3.2 Pontos a melhorar

Tentar queimar os pontos ao longo da sprint de maneira que a linha azul coincida com a linha cinza que é o ideal.

<a name="retro" /></a>
## 4. Retrospectiva da sprint

|Pontos Positivos|Pontos Negativos|Pontos de melhoria|
|:---------------|:---------------|:-----------------|
|Não houve necessidade de muito modificação na documentação|Falta de tempo para desenvolver devido a faculdade|Aprofundar e melhorar progressivamente a qualidade do código apesar de que de acordo com as métricas ela está ótima|
|Utilização do protótipo para criação das interfaces||Melhorar o diagrama de classe e gerar mais diagramas UML e ferramentas de UX.|
|Facilidade da utilização do Django em contrapartida da utilização do Angular|||

<a name="revisao" /></a>
## 5. Revisão da sprint

Alguns pontos importantes a adicionar ou melhorar:

* Melhorar a qualidade do código e dos testes

<a name="metricas" /></a>
## 6. Métricas coletadas

### 6.1 Quantidade de issues por categoria

Evolução do número de issues ao longo do tempo. Cada linha representa quantas issues Codacy detectou por categoria e como eles se envolveram em commits recentes, as categorias que se mantiverem 100% não aparece no gráfico, pois não há issues nessa categoria. Quanto mais baixo os valores melhores.

* **Erro Prone** - Código que pode se comportar anormalmente na produção
* **Code Complexity** - Código complexo a ser simplificado
* **Code Style**: - Regras para especificar um padrão de codificação
* **Unused Code** - código inoperante que pode ser removido
* **Security**: - Problemas de segurança que devem ser abordados
* **Compatibility**: - Garante compatibilidade com versões anteriores do seu código
* **Documentation**: - Verificações básicas da documentação
* **Performance**: - Problemas que podem ter um impacto no desempenho em seu código

![img](https://user-images.githubusercontent.com/14116020/33811981-00235a06-de00-11e7-8bb4-678f52e7b5d5.png)

#### 6.1.2 Resultado

Melhorou bastante comparado a sprint passada.

#### 6.1.3 Pontos a melhorar

Manter a qualidade estável.

### 6.2 CHURN e Complexidade Ciclomática

Churn representa o número de vezes que cada arquivo foi alterado no git. Quando associamos esse valor à complexidade de um arquivo, podemos detectar **hotspots**(pontos que merecem atenção) nos projetos. Os arquivos que aparecem no canto superior direito (alta complexidade e alta churn) indicam um problema de manutenção e provavelmente precisam ser refatorados.

![img](https://user-images.githubusercontent.com/14116020/33812015-87c55072-de00-11e7-9b91-fc76e100bfbe.png)

#### 6.2.1 Resultado

Como podemos observar tem arquivos com complexidade ainda um pouco elevada, sào os que estão mais a direita e acima do gráfico que precisam ser monitorado com mais frequência (no caso é o arquivo de view das disciplinas).

#### 6.2.2 Pontos a melhorar

Observar e melhorar arquivos localizados mais a direita e acima do gráfico, refatorar o código.

### 6.3 Cobertura de Código

Evolução da cobertura de código do software ao longo do tempo.

![cov1](https://user-images.githubusercontent.com/14116020/33812667-1367b46c-de06-11e7-870e-10a8ac905abb.png)
![cov2](https://user-images.githubusercontent.com/14116020/33812668-13876ae6-de06-11e7-9ae2-aa124eed813c.png)
![cov3](https://user-images.githubusercontent.com/14116020/33812669-13a5e598-de06-11e7-8de7-07239a9239df.png)
![cov4](https://user-images.githubusercontent.com/14116020/33812670-13c56d82-de06-11e7-8bb2-77ed229c2895.png)
![cov5](https://user-images.githubusercontent.com/14116020/33812671-14046de8-de06-11e7-836d-3116fe5dc024.png)

#### 6.3.1 Resultados

Estamos com a cobertura de código ótima, acima de 90%, porém ainda existe arquivos que precisam de testes.

#### 6.3.2 Pontos a melhorar

Manter a cobertura de código estável e aumenta-la a medida do possível.

### 6.4 Qualidade do projeto

Qualidade geral do projeto e sua nota de certificação. Vai de A (ótimo) até F (péssimo)

![img](https://user-images.githubusercontent.com/14116020/33812041-d9f3b65e-de00-11e7-857c-b53163b57abf.png)

#### 6.4.1 Resultado

Como foi observado nas imagens, praticamente todas as categorias de issues estão 100% OK, e a maioria dos arquivos estão com uma qualidade boa, com poucas ou sem issues, complexidade relativamente baixa, e cobertura de código aceitável, logo o projeto tem uma avaliação positiva tendo a certificação de projeto como A.

#### 6.4.2 Pontos a melhorar

Manter a qualidade estável e melhorar principalmente a complexidade de alguns arquivos e sua cobertura de cógigo.

### 6.5 Conhecimento

* :sunglasses: - Tenho domínio sobre a tecnologia.
* :relieved: - Tenho conhecimento da tecnologia e estou confiante.
* :neutral_face: - Tenho conhecimento da tecnologia, mas ainda não estou confiante.
* :confused: - Tenho conhecimento, mas ainda estou tendo muita dificuldade na tecnologia.
* :worried: - Não conheço a tecnologia ainda.
* :trollface: - Desisti da tecnologia.

|Nome/Tecnologia|Python|Django|Pytest|Vagrant|docker|TravisCI|Bootstrap|Gulp|LESS|
|:--------------|------|------|------|-------|------|--------|---------|----|----|
|Victor Arnaud|:relieved:|:relieved:|:relieved:|:relieved:|:relieved:|:neutral_face:|:sunglasses:|:worried:|:worried:|

#### 6.5.1 Resultados

Melhoramos algumas habilidades ao longo da sprint, as tecnologias que o conhecimento melhorou foram:

* Django

Conhecimento que se perdeu na sprint:

* N/A

#### 6.5.2 Pontos a melhorar

Estudar mais algumas tecnologias como o django, LESS, pytest e python para a próxima sprint.

<a name="relatorios" /></a>
## 7. Relatórios

### 7.1 Controle de Riscos

|Riscos ocorridos|Impacto|Estratégia de controle|Resultado|
|:---------------|-------|----------------------|---------|
|Não conseguir mexer no código devido as provas|Alto:Prevenção|Trabalhar no tempo livre|Conseguir finalizar as histórias em alguns dias|

### 7.2 Controle de Verificação e Validação

|Documento|Melhoria|
|---------|--------|
|Home|Melhorar a home page com o conteúdo do artigo|
|Processos de engenharia de requisitos e desenvolvimento|Melhorar o processo|
|Rastreabilidade de requisitos|Criar a rastreabilidade da sprint02 e sprint03|
|MER|Completar as tabelas com as modificações realizadas|
|Código|Refatorar os testes e os códigos com alta complexidade de acordo com o codacy|
