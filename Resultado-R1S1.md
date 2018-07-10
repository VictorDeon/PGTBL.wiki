# Resultado da sprint 01

## Sumário

1. <a href="#relato">Relato da Sprint.</a>
1. <a href="#fechamento">Fechamento da Sprint.</a>
1. <a href="#burndown">Burndown Chart.</a>
1. <a href="#velocity">Velocity.</a>
1. <a href="#retro">Retrospectiva da sprint.</a>
1. <a href="#metricas">Métricas Coletadas.</a>
1. <a href="#relatorios">Relatórios</a>

<a name="relato" /></a>
## 1. Relato da Sprint

O foco principal da sprint 01 foi dar o pontapé inicial no projeto e tinha como objetivos principais a documentação do projeto, protótipo de alta fidelidade do sistema de autenticação e o sistema de autenticação.

<a name="fechamento" /></a>
## 2. Fechamento da Sprint e Revisão

### 2.1 Histórias de usuário fechadas

![issues](https://user-images.githubusercontent.com/14116020/31979922-fe46483a-b927-11e7-974e-50144e36affa.png)

### 2.2 Dívidas técnicas

Não há dívidas técnicas

### 2.3 Pontuação

* **Pontuação total**: 99
* **Pontos Concluídos**: 99

<a name="burndown" /></a>
## 3. Burndown Chart

O burndown indica a frequência de trabalho da equipe durante a sprint.

Na coluna vertical, é indicado o número total de pontos planejados para aquela sprint e na coluna horizontal as datas contidas no intervalo da duração da sprint.

A linha cinza indica os pontos planejados, é decrescente de forma constante e indica que idealmente os pontos devem diminuir gradativamente e constantemente ao passar da sprint.

A linha azul representa o progresso real da equipe, ou seja, a quantidade de pontos concluído e o período da conclusão.

Esse indicador auxilia a equipe à observar a constância dos pontos concluídos e portanto melhorar nas próximas sprints fazendo com que o sistema receba um incremento com uma alta frequência.

![burndown](https://user-images.githubusercontent.com/14116020/31979936-14a366a8-b928-11e7-9198-0af953b18770.png)

#### 4.1 Resultado

Como podemos ver não houve constância nos pontos concluidos, a maioria foi queimada em um único dia, apesar da linha real (azul) está abaixo da linha ideal (cinza) a constância não foi alcançada.

#### 4.2 Pontos a melhorar

Tentar queimar os pontos ao longo da sprint de maneira que a linha azul coincida com a linha cinza que é o ideal.

<a name="retro" /></a>
## 5. Retrospectiva da sprint

|Pontos Positivos|Pontos Negativos|Pontos de melhoria|
|:---------------|:---------------|:-----------------|
|Tempo para estudo da tecnologia e desenvolvimento|Não domínio sobre as tecnologias gerando bastante tempo de estudo para realizar o projeto|Estudar a tecnologia django|
|Documentação da release 01 quase completa|Documentação gerou constantes mudanças ao longo da sprint|Aprofundar e melhorar progressivamente a qualidade do código apesar de que de acordo com as métricas ela está ótima|
|Número satisfatório de casos de teste feitos|Reinicio do projeto, eliminando a tecnologia Angular4|Melhorar o diagrama de classe e gerar mais diagramas UML e ferramentas de UX.|
|Protótipo de alta fidelidade da sprint feito e reutilizável|||

<a name="revisao" /></a>
## 6. Revisão da sprint

Alguns pontos importantes a adicionar ou melhorar:

* Especificar a quantidade de grupos e de alunos por grupo.
* Modificar as partes de avaliações iRAT, gRAT e em pares, para que atenda as necessidades dos stakeholders.
* Inserir permissões por grupos (professor, aluno e monitor)

<a name="metricas" /></a>
## 7. Métricas coletadas

### 7.1 Quantidade de issues por categoria

Evolução do número de issues ao longo do tempo. Cada linha representa quantas issues Codacy detectou por categoria e como eles se envolveram em commits recentes, as categorias que se mantiverem 100% não aparece no gráfico, pois não há issues nessa categoria. Quanto mais baixo os valores melhores.

* **Erro Prone** - Código que pode se comportar anormalmente na produção
* **Code Complexity** - Código complexo a ser simplificado
* **Code Style**: - Regras para especificar um padrão de codificação
* **Unused Code** - código inoperante que pode ser removido
* **Security**: - Problemas de segurança que devem ser abordados
* **Compatibility**: - Garante compatibilidade com versões anteriores do seu código
* **Documentation**: - Verificações básicas da documentação
* **Performance**: - Problemas que podem ter um impacto no desempenho em seu código

![img](https://user-images.githubusercontent.com/14116020/31981425-fc53f040-b931-11e7-87eb-55c573a9f88a.png)

### 7.3 CHURN e Complexidade Ciclomática

Churn representa o número de vezes que cada arquivo foi alterado no git. Quando associamos esse valor à complexidade de um arquivo, podemos detectar **hotspots**(pontos que merecem atenção) nos projetos. Os arquivos que aparecem no canto superior direito (alta complexidade e alta churn) indicam um problema de manutenção e provavelmente precisam ser refatorados.

![img](https://user-images.githubusercontent.com/14116020/31981501-8088ed52-b932-11e7-8ae0-2428d82fecc6.png)

#### 7.3.1 Resultado

Como podemos observar tem arquivos com complexidade ainda um pouco elevada, sào os que estão mais a direita e acima do gráfico que precisam ser monitorado com mais frequência.

#### 7.3.2 Pontos a melhorar

Observar e melhorar arquivos localizados mais a direita e acima do gráfico.

### 7.4 Cobertura de Código

Evolução da cobertura de código do software ao longo do tempo.

![img](https://user-images.githubusercontent.com/14116020/31981517-9ae27024-b932-11e7-85a1-18fe5a88f1ed.png)

#### 7.4.1 Resultados

Estamos com a cobertura de código ótima, acima de 90%, porém ainda existe arquivos que precisam de testes.

#### 7.4.2 Pontos a melhorar

Manter a cobertura de código estável e aumenta-la a medida do possível.

### 7.5 Qualidade do projeto

Qualidade geral do projeto e sua nota de certificação. Vai de A (ótimo) até F (péssimo)

![certification](https://user-images.githubusercontent.com/14116020/31981540-ce1b981c-b932-11e7-9835-202031751732.png)

#### 7.5.1 Resultado

Como foi observado nas imagens, praticamente todas as categorias de issues estão 100% OK, e a maioria dos arquivos estão com uma qualidade boa, com poucas ou sem issues, complexidade relativamente baixa, e cobertura de código aceitável, logo o projeto tem uma avaliação positiva tendo a certificação de projeto como A.

#### 7.5.2 Pontos a melhorar

Manter a qualidade estável e melhorar principalmente a complexidade de alguns arquivos e sua cobertura de cógigo.

### 7.6 Conhecimento

* :sunglasses: - Tenho domínio sobre a tecnologia.
* :relieved: - Tenho conhecimento da tecnologia e estou confiante.
* :neutral_face: - Tenho conhecimento da tecnologia, mas ainda não estou confiante.
* :confused: - Tenho conhecimento, mas ainda estou tendo muita dificuldade na tecnologia.
* :worried: - Não conheço a tecnologia ainda.
* :trollface: - Desisti da tecnologia.

|Nome/Tecnologia|Python|Django|Pytest|Vagrant|docker|TravisCI|Bootstrap|Gulp|LESS|
|:--------------|------|------|------|-------|------|--------|---------|----|----|
|Victor Arnaud|:relieved:|:neutral_face:|:neutral_face:|:relieved:|:relieved:|:confused:|:sunglasses:|:worried:|:worried:|

#### 7.6.1 Resultados

Melhoramos algumas habilidades ao longo da sprint, as tecnologias que o conhecimento melhorou foram:

N/A

Conhecimento que se perdeu na sprint:

N/A

#### 7.6.2 Pontos a melhorar

Estudar mais algumas tecnologias como o django, LESS, pytest e python para a próxima sprint.

<a name="relatorios" /></a>
## 8. Relatórios

### 8.1 Controle de mudança

|Mudanças|Requerente|Responsável pela análise|Motivo|Ação tomada|Impacto|
|:-------|----------|------------------------|------|-----------|-------|
|Mudança no sitemap|Stakeholder|Equipe de gestão|Inserir a avaliação em pares dentro das sessões do TBL.|Modificar todo o sitemap para adaptar a avaliação dentro das sessões|Baixo: não havia começado a implementar o sistema ainda|
|Retirar wireframes|Victor Arnaud|Equipe de gestão|Estava dando muito trabalho e não agregava tanto valor.|Fazer wireframes no papel para servir de base para o protótipo de alta fidelidade|Baixo.|

### 8.2 Controle de Riscos

|Riscos ocorridos|Impacto|Estratégia de controle|Resultado|
|:---------------|-------|----------------------|---------|
|Mudança no escopo|Alto:Prevenção|Planejar novamente o projeto|Foi tranquilo, devido que a implementação não tinha começado ainda|
|Baixo domínio sobre a tecnologia|Alto:Prevenção|Treinamentos constantes sobre os diversos aspectos da tecnologia empregada|Cumprimento do escopo da sprint, porém custou um tempo significativo de estudo da tecnologia.|
|Funcionalidades com maior dificuldade que o esperado|Alto:Prevenção|Estudo prévio sobre as tecnologias mais desafiadoras relativas ao projeto|A parte de configuração do software foi mais difícil do que o esperado, levando muito tempo e estudo.|