# Resultado da sprint 04

## Sumário

1. <a href="#relato">Relato da Sprint.</a>
1. <a href="#fechamento">Fechamento da Sprint.</a>
1. <a href="#burndown">Burndown Chart.</a>
1. <a href="#retro">Retrospectiva da sprint.</a>
1. <a href="#metricas">Métricas Coletadas.</a>
1. <a href="#relatorios">Relatórios</a>

<a name="relato" /></a>
## 1. Relato da Sprint

O foco principal da sprint 04 foi criar a lista de exercicios e o gerenciamento de suas questões

<a name="fechamento" /></a>
## 2. Fechamento da Sprint e Revisão

### 2.1 Histórias de usuário fechadas

![sprint04](https://user-images.githubusercontent.com/14116020/35710844-e3ad258a-07a0-11e8-8371-ff70eeee84e3.png)

### 2.2 Dívidas técnicas

Não há dívidas técnicas

### 2.3 Pontuação

* **Pontuação total**: 49
* **Pontos Concluídos**: 49

<a name="burndown" /></a>
## 3. Burndown Chart

O burndown indica a frequência de trabalho da equipe durante a sprint.

Na coluna vertical, é indicado o número total de pontos planejados para aquela sprint e na coluna horizontal as datas contidas no intervalo da duração da sprint.

A linha cinza indica os pontos planejados, é decrescente de forma constante e indica que idealmente os pontos devem diminuir gradativamente e constantemente ao passar da sprint.

A linha azul representa o progresso real da equipe, ou seja, a quantidade de pontos concluído e o período da conclusão.

Esse indicador auxilia a equipe à observar a constância dos pontos concluídos e portanto melhorar nas próximas sprints fazendo com que o sistema receba um incremento com uma alta frequência.

![burndown](https://user-images.githubusercontent.com/14116020/34470809-196e5f24-ef21-11e7-9dcc-3bb0dc477e56.png)

#### 3.1 Resultado

Houve uma constância muito maior dos pontos queimados que as sprints anteriores.

#### 3.2 Pontos a melhorar

Manter a constância e tentar sempre melhorar e queimar pontos de maneira mais constante durante a sprint.

<a name="retro" /></a>
## 4. Retrospectiva da sprint

|Pontos Positivos|Pontos Negativos|Pontos de melhoria|
|:---------------|:---------------|:-----------------|
|Não houve necessidade de modificação na documentação|Os testes estão ocupando muito tempo do desenvolvimento|Focar em entregar o produto, devido ao prazo pequeno.|
|Os erros identificados nas sprints anteriores foram solucionados nessa sprint.|Não desenvolvimento de todos os testes||

<a name="revisao" /></a>
## 5. Revisão da sprint

Vários erros foram corrigidos nessa sprint, principalmente os relacionados ao front-end como a exibição da mesma disciplina repetidas vezes no perfil do usuário.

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

![img2](https://user-images.githubusercontent.com/14116020/34470924-2224ae64-ef23-11e7-834d-168e4151d43f.png)

#### 6.1.2 Resultado

Melhorou bastante comparado a sprint passada.

#### 6.1.3 Pontos a melhorar

Manter a qualidade estável e resolver as duas issues novas.

### 6.2 CHURN e Complexidade Ciclomática

Churn representa o número de vezes que cada arquivo foi alterado no git. Quando associamos esse valor à complexidade de um arquivo, podemos detectar **hotspots**(pontos que merecem atenção) nos projetos. Os arquivos que aparecem no canto superior direito (alta complexidade e alta churn) indicam um problema de manutenção e provavelmente precisam ser refatorados.

![img5](https://user-images.githubusercontent.com/14116020/34470926-226a82e0-ef23-11e7-9771-2ba46f07c751.png)

#### 6.2.1 Resultado

Como podemos observar tem arquivos com complexidade ainda um pouco elevada, sào os que estão mais a direita e acima do gráfico que precisam ser monitorado com mais frequência (no caso é o arquivo de view das disciplinas).

#### 6.2.2 Pontos a melhorar

A maioria dos arquivos com complexidade maior é devido a padronização das views do django (Class Based View) que repete o mesmo nome de funções e a implementação difere em poucas coisas. 

### 6.3 Cobertura de Código

Evolução da cobertura de código do software ao longo do tempo.

![img1](https://user-images.githubusercontent.com/14116020/34471098-76bc9c2c-ef26-11e7-9343-72d9e3ea7d7f.png)
![img2](https://user-images.githubusercontent.com/14116020/34471099-76dc5116-ef26-11e7-97c9-fec66b2f7b59.png)
![img3](https://user-images.githubusercontent.com/14116020/34471100-76fcf01a-ef26-11e7-9be1-3ca20357e266.png)
![img4](https://user-images.githubusercontent.com/14116020/34471101-771e48b4-ef26-11e7-9b29-f257767b1df0.png)
![img5](https://user-images.githubusercontent.com/14116020/34471102-773e042e-ef26-11e7-835b-dc274619d43d.png)
![img6](https://user-images.githubusercontent.com/14116020/34471103-775e07b0-ef26-11e7-8656-3a9e1b1bb3b4.png)

#### 6.3.1 Resultados

A cobertura diminui porque essa sprint não foi focado em realizar os testes para adiantar o trabalho, porém,
estamos com a cobertura de código ótima, acima de 90%.

#### 6.3.2 Pontos a melhorar

Manter a cobertura de código estável e aumenta-la a medida do possível.

### 6.4 Qualidade do projeto

Qualidade geral do projeto e sua nota de certificação. Vai de A (ótimo) até F (péssimo)

![img1](https://user-images.githubusercontent.com/14116020/34470923-2203479c-ef23-11e7-9b92-d327077ba1a7.png)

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
|Processos de engenharia de requisitos e desenvolvimento|Melhorar o processo|
|Rastreabilidade de requisitos|Criar a rastreabilidade da sprint02 e sprint03|
|MER|Completar as tabelas com as modificações realizadas|