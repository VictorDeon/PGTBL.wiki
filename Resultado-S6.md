# Resultado da sprint 06

## Sumário

1. <a href="#relato">Relato da Sprint.</a>
1. <a href="#fechamento">Fechamento da Sprint.</a>
1. <a href="#burndown">Burndown Chart.</a>
1. <a href="#retro">Retrospectiva da sprint.</a>
1. <a href="#metricas">Métricas Coletadas.</a>
1. <a href="#relatorios">Relatórios</a>

<a name="relato" /></a>
## 1. Relato da Sprint

O foco principal da sprint 06 foi realizar a avaliação em pares e resolver todas as dívidas técnicas da release 01 incluindo testes.

<a name="fechamento" /></a>
## 2. Fechamento da Sprint e Revisão

### 2.1 Histórias de usuário fechadas

![s6](https://user-images.githubusercontent.com/14116020/44301087-c0c3c280-a2e7-11e8-98fc-7521de7c2a96.png)

### 2.2 Dívidas técnicas

Não há dívidas técnicas

### 2.3 Pontuação

* **Pontuação total**: 29
* **Pontos Concluídos**: 29

<a name="burndown" /></a>
## 3. Burndown Chart

O burndown indica a frequência de trabalho da equipe durante a sprint.

Na coluna vertical, é indicado o número total de pontos planejados para aquela sprint e na coluna horizontal as datas contidas no intervalo da duração da sprint.

A linha cinza indica os pontos planejados, é decrescente de forma constante e indica que idealmente os pontos devem diminuir gradativamente e constantemente ao passar da sprint.

A linha azul representa o progresso real da equipe, ou seja, a quantidade de pontos concluído e o período da conclusão.

Esse indicador auxilia a equipe à observar a constância dos pontos concluídos e portanto melhorar nas próximas sprints fazendo com que o sistema receba um incremento com uma alta frequência.

![burns6](https://user-images.githubusercontent.com/14116020/44301110-05e7f480-a2e8-11e8-9070-9f396a587073.png)

#### 3.1 Resultado

Como podemos ver não houve constância nos pontos concluidos, a maioria foi queimada em um único dia, apesar da linha real (azul) está abaixo da linha ideal (cinza) a constância não foi alcançada.

#### 3.2 Pontos a melhorar

Tentar queimar os pontos ao longo da sprint de maneira que a linha azul coincida com a linha cinza que é o ideal.

<a name="retro" /></a>
## 4. Retrospectiva da sprint

|Pontos Positivos|Pontos Negativos|Pontos de melhoria|
|:---------------|:---------------|:-----------------|
|Conhecimento na tecnologia bem estável|Semestre começou||
|Foi arrumado todos os bugs encontrados|||
|Foram realizados todos os testes pendentes|||

<a name="revisao" /></a>
## 5. Revisão da sprint

Futuramente o cálculo das notas o Peer Review será feito assim que o professor finalizar a sessão de TBL.

<a name="metricas" /></a>
## 6. Métricas coletadas

### 6.1 Issues

* **Erro Prone** - Código que pode se comportar anormalmente na produção
* **Code Style**: - Regras para especificar um padrão de codificação
* **Unused Code** - código inoperante que pode ser removido
* **Security**: - Problemas de segurança que devem ser abordados
* **Compatibility**: - Garante compatibilidade com versões anteriores do seu código
* **Performance**: - Problemas que podem ter um impacto no desempenho em seu código

![issues](https://user-images.githubusercontent.com/14116020/44301286-b525cb00-a2ea-11e8-9932-55f4ba19f447.png)

#### 6.1.1 Resultado

Foi acumulado algumas issues que deverão ser resolvidas ao longo da próxima sprint

#### 6.1.2 Pontos a melhorar

Zerar todas as issues

### 6.2 Qualidade do projeto

Qualidade geral do projeto e sua nota de certificação. Vai de A (ótimo) até F (péssimo)

Com a complexidade cíclomática de um arquivo, podemos detectar **hotspots**(pontos que merecem atenção) nos projetos.

![certificacao](https://user-images.githubusercontent.com/14116020/44301409-755fe300-a2ec-11e8-967f-213900902c4c.png)

![cobertura](https://user-images.githubusercontent.com/14116020/44301284-b48d3480-a2ea-11e8-82f7-7f03317eff92.png)

#### 6.2.1 Resultado

Como foi observado o projeto ta com certificação A, ou seja, sua qualidade ta excelente, temos 92% de cobertura de código o que é positivo em relação a métrica de cobertura.

#### 6.2.2 Pontos a melhorar

Manter a qualidade estável e melhorar a complexidade ciclomática que está a 20%

### 6.3 Conhecimento

* :sunglasses: - Tenho domínio sobre a tecnologia.
* :relieved: - Tenho conhecimento da tecnologia e estou confiante.
* :neutral_face: - Tenho conhecimento da tecnologia, mas ainda não estou confiante.
* :confused: - Tenho conhecimento, mas ainda estou tendo muita dificuldade na tecnologia.
* :worried: - Não conheço a tecnologia ainda.
* :trollface: - Desisti da tecnologia.

|Nome/Tecnologia|Python|Django|Pytest|Vagrant|docker|TravisCI|Bootstrap|Gulp|LESS|
|:--------------|------|------|------|-------|------|--------|---------|----|----|
|Victor Arnaud|:sunglasses:|:relieved:|:relieved:|:relieved:|:relieved:|:relieved:|:sunglasses:|:worried:|:worried:|


#### 6.3.1 Resultados

Melhoramos algumas habilidades ao longo da sprint, as tecnologias que o conhecimento melhorou foram:

* Python
* Docker
* TravisCI

Conhecimento que se perdeu na sprint:

N/A

#### 6.3.2 Pontos a melhorar

Estudar mais algumas tecnologias como o django, LESS, pytest para a próxima sprint.

<a name="relatorios" /></a>
## 7. Relatórios

### 7.1 Controle de Verificação e Validação

Foi Revisado e Atualizado toda a documentação de acordo com a Release 01