# Resultado da sprint 05

## Sumário

1. <a href="#relato">Relato da Sprint.</a>
1. <a href="#fechamento">Fechamento da Sprint.</a>
1. <a href="#burndown">Burndown Chart.</a>
1. <a href="#retro">Retrospectiva da sprint.</a>
1. <a href="#metricas">Métricas Coletadas.</a>
1. <a href="#relatorios">Relatórios</a>

<a name="relato" /></a>
## 1. Relato da Sprint

O foco principal da sprint 05 foi criar as avaliações iRAT, gRAT, pratica e as notas.

<a name="fechamento" /></a>
## 2. Fechamento da Sprint e Revisão

### 2.1 Histórias de usuário fechadas

![sprint5](https://user-images.githubusercontent.com/14116020/36228492-83a6e3c2-11bb-11e8-833f-e5ac15e1cf51.png)

### 2.2 Dívidas técnicas

Não há dívidas técnicas

### 2.3 Pontuação

* **Pontuação total**: 105
* **Pontos Concluídos**: 126

Foram fechadas issues da sprint 06: 

* [Documentação do projeto](../issues/102)

<a name="burndown" /></a>
## 3. Burndown Chart

O burndown indica a frequência de trabalho da equipe durante a sprint.

Na coluna vertical, é indicado o número total de pontos planejados para aquela sprint e na coluna horizontal as datas contidas no intervalo da duração da sprint.

A linha cinza indica os pontos planejados, é decrescente de forma constante e indica que idealmente os pontos devem diminuir gradativamente e constantemente ao passar da sprint.

A linha azul representa o progresso real da equipe, ou seja, a quantidade de pontos concluído e o período da conclusão.

Esse indicador auxilia a equipe à observar a constância dos pontos concluídos e portanto melhorar nas próximas sprints fazendo com que o sistema receba um incremento com uma alta frequência.

![img1](https://user-images.githubusercontent.com/14116020/36228588-b71ecb70-11bb-11e8-9f84-203aec057797.png)

#### 3.1 Resultado

A sprint foi finalizada muito antes do prazo estipulado.

#### 3.2 Pontos a melhorar

Manter a constância para a ultima sprint da release 01

<a name="retro" /></a>
## 4. Retrospectiva da sprint

|Pontos Positivos|Pontos Negativos|Pontos de melhoria|
|:---------------|:---------------|:-----------------|
|Não houve necessidade de modificação na documentação|Não houve testes|Fazer os testes automatizados|
|O desenvolvimento foi mais fácil do que o esperado|A preocupação com a refatoração de código foi deixada um pouco de lado|Refatorar o código|
|Finalização de todas as sprints sem dividas técnicas|Processamento javascript terá que ser realizado|Estudar a utilização de javascript nas avaliações para melhorar o layout|

<a name="revisao" /></a>
## 5. Revisão da sprint

Todas os pontos foram queimados, a sprint foi mais fácil do que o planejado.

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

![issues1](https://user-images.githubusercontent.com/14116020/36228929-bf14f39e-11bc-11e8-8780-93cd7ef90449.png)

#### 6.1.2 Resultado

Essa sprint não teve uma preocupação grande com a qualidade do código devido ao tempo.

#### 6.1.3 Pontos a melhorar

Melhorar a qualidade do código

### 6.2 CHURN e Complexidade Ciclomática

Churn representa o número de vezes que cada arquivo foi alterado no git. Quando associamos esse valor à complexidade de um arquivo, podemos detectar **hotspots**(pontos que merecem atenção) nos projetos. Os arquivos que aparecem no canto superior direito (alta complexidade e alta churn) indicam um problema de manutenção e provavelmente precisam ser refatorados.

![complexity](https://user-images.githubusercontent.com/14116020/36228928-beebb722-11bc-11e8-8666-e80f1ca3df78.png)

#### 6.2.1 Resultado

Como podemos observar temos vários arquivos com complexidade ainda um pouco elevada, sào os que estão mais a direita e acima do gráfico que precisam ser monitorado com mais frequência.

#### 6.2.2 Pontos a melhorar

A maioria dos arquivos com complexidade maior é devido a padronização das views do django (Class Based View) que repete o mesmo nome de funções e a implementação difere em poucas coisas. Porém tem alguns arquivos que necessitam de refatoração.

### 6.3 Cobertura de Código

Essa sprint não houve preocupação com testes.

#### 6.3.1 Resultados

Essa sprint não houve preocupação com testes.

#### 6.3.2 Pontos a melhorar

Focar uma sprint para realização dos testes

### 6.4 Qualidade do projeto

Qualidade geral do projeto e sua nota de certificação. Vai de A (ótimo) até F (péssimo)

![certification](https://user-images.githubusercontent.com/14116020/36228926-bec2b688-11bc-11e8-8f0f-de16d8e37066.png)

#### 6.4.1 Resultado

Como foi observado nas imagens, praticamente todas as categorias de issues estão 100% OK, e a maioria dos arquivos estão com uma qualidade boa, com poucas ou sem issues, porém alguns precisam ser refatorados, complexidade relativamente baixa, e cobertura de código aceitável, logo o projeto tem uma avaliação positiva tendo a certificação de projeto como A.

#### 6.4.2 Pontos a melhorar

Manter a qualidade estável e melhorar principalmente a complexidade de alguns arquivos e sua cobertura de código.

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

* N/A

Conhecimento que se perdeu na sprint:

* N/A

#### 6.5.2 Pontos a melhorar

Manter o conhecimento estável.

<a name="relatorios" /></a>
## 7. Relatórios

### 7.1 Controle de Verificação e Validação

|Documento|Melhoria|
|---------|--------|
|Home|Melhorar a home page com o conteúdo do artigo|
|Rastreabilidade de requisitos|Criar a rastreabilidade da sprint02 até sprint05|
|Product backlog|Colocar as novas sprints no product backlog|
|MER|Completar as tabelas com as modificações realizadas|
|Arquitetua|Atualizar a arquitetura do software|
|Sitemap|Atualizar o sitemap|
|Framework i*|Atualizar o framework i*|