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

<a name="velocity" /></a>
## 4. Velocity

O velocity indica a quantidade de pontos que a equipe consegue concluir em uma sprint.

O gráfico possui uma coluna verde que indica a quantidade de pontos planejados para aquela sprint e a coluna cinza que indica a quantidade de pontos concluídos naquela sprint.

O valor do velocity (em verde) é calculado a partir da divisão entre o número de pontos concluídos até aquela sprint e o número de semanas de desenvolvimento até aquela sprint.

Portanto, este valor indica a média de produtividade da equipe até a sprint indicada.

![velocity](https://user-images.githubusercontent.com/14116020/31980019-80dac6f4-b928-11e7-967d-1d614fa94626.png)

#### 4.1 Resultados

Como é a primeira sprint não há muito o que comparar, mas como pode ver todos os pontos foram queimados.

#### 4.2 Pontos a melhorar

Manter a performace.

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

#### 7.1.1 Nível de gravidade em issues

Evolução da gravidade das issues ao longo do tempo. Cada seção representa a porcentagem de avisos(warning), informações(info) e erros(error) que Codacy detectou.

* **Info** - O tipo de problema mais baixo aparecerá como azul; Documentação e algum estilo de código são mostrados desta maneira;
* **Warning** - Você deve ter cuidado com estes, eles são baseados em padrões de código e convenções;
* **Error** - Tire seu tempo para corrigir isso, embora o código possa ser executado, esses problemas mostram um código que é muito suscetível a problemas. Esses erros são propensos a erros e / ou podem ter problemas sérios em relação à segurança e compatibilidade.

![img](https://user-images.githubusercontent.com/14116020/31981448-1929d9dc-b932-11e7-9c72-06f62365c8f9.png)

#### 7.1.2 Resultado

Tivemos uma variação muito grande de qualidade de código no decorrer da sprint, porém no final se estabilizou.

#### 7.1.3 Pontos a melhorar

Manter a qualidade estável.

### 7.2 Segurança

* **Auth**: A autenticação está presente em quase todos os aplicativos da web hoje em dia.
* **CSRF**: Cross-Site Request Forgery (CSRF) é um ataque que obriga um usuário final a executar ações indesejadas em um aplicativo web no qual eles estão atualmente autenticados.
* **Command Injection**: A injeção de comando é um ataque em que o objetivo é a execução de comandos arbitrários no sistema operacional host.
* **Cookies**: Um cookie HTTP é um pequeno pedaço de dados enviado de um site e armazenado no computador do usuário pelo navegador enquanto o usuário está navegando.
* **Cryptography**: Cryptography é uma técnica de segurança amplamente utilizada e existem várias funções criptográficas, mas nem todas elas são seguras.
* **DoS**: O ataque de Negação de Serviço (DoS) está focado em tornar um recurso (site, aplicativo, servidor) indisponível para o propósito que foi projetado.
* **File Access**: Um invasor pode usar caminhos especiais para acessar arquivos que não devem estar acessíveis.
* **HTTP**: Os cabeçalhos HTTP são um vetor de ataque comum para usuários malignos.
* **Input validation**: A entrada não validada pode originar ataques de Injeção SQL, por exemplo.
* **Insecure modules/libraries**: Considere possíveis implicações de segurança associadas a alguns módulos.
* **Mass assignment**: A atribuição de massa é uma característica do Rails que permite que um aplicativo crie um registro a partir dos valores de um hash.
* **Other**: Outros problemas de segurança específicos da linguagem de programação.
* **Regex**: O Regex pode ser usado em um ataque de Negação de Serviço, que explora o fato de que a maioria das implementações de Expressão Regular podem atingir situações de computação pesada que os fazem funcionar muito devagar (exponencialmente relacionado ao tamanho da entrada).
* **Routes**: Rotas mal configuradas podem dar acesso não desejado a um invasor.
* **SQL Injection**: Um ataque de injeção SQL consiste em inserção ou "injeção" de uma consulta SQL através dos dados de entrada do cliente para o aplicativo.
* **SSL**: Simplesmente usar SSL não é suficiente para garantir que os dados que você está enviando são seguros. Os ataques do homem no meio são bem conhecidos e amplamente utilizados.
* **XSS**: O XSS permite que os invasores injetem scripts do lado do cliente em páginas da Web vistas por outros usuários.

![img](https://user-images.githubusercontent.com/14116020/31981481-54e72204-b932-11e7-99cc-0117513c446d.png)

#### 7.2.1 Resultados

Como podemos observar a segurança do software está estável, só temos um pequeno erro de criptografia.

#### 7.2.2 Pontos a melhorar

Manter o resultado estável e ajustar o erro encontrado.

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

![coverage2](https://user-images.githubusercontent.com/14116020/28757192-ddda7502-7553-11e7-8b66-0815b1446f38.png)

#### 7.4.1 Resultados

Estamos com a cobertura de código ótima, acima de 90%, porém ainda existe arquivos que precisam de testes.

#### 7.4.2 Pontos a melhorar

Manter a cobertura de código estável e aumenta-la a medida do possível.

### 7.5 Qualidade do projeto

Qualidade geral do projeto e sua nota de certificação. Vai de A (ótimo) até F (péssimo)

![certification](https://user-images.githubusercontent.com/14116020/31981540-ce1b981c-b932-11e7-9835-202031751732.png)

Qualidade de cada arquivo ao longo do tempo em cada commit. Vai de A (ótimo) até F (péssimo)

![quality](https://user-images.githubusercontent.com/14116020/31981559-eea0cda0-b932-11e7-898d-502a3b0bfbd7.png)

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

|Mudanças|Requerente|Responsável pela análise|Motivo|Ação tomada|Impacto|Tempo estimado|Custo Estimado|
|:-------|----------|------------------------|------|-----------|-------|--------------|--------------|
|Mudança no sitemap|Stakeholder|Equipe de gestão|Inserir a avaliação em pares dentro das sessões do TBL.|Modificar todo o sitemap para adaptar a avaliação dentro das sessões|Baixo: não havia começado a implementar o sistema ainda|3h|R$ 50,00|
|Retirar wireframes|Victor Arnaud|Equipe de gestão|Estava dando muito trabalho e não agregava tanto valor.|Fazer wireframes no papel para servir de base para o protótipo de alta fidelidade|Baixo.|5 minutos|R$ 0|

### 8.2 Controle de Riscos

|Riscos ocorridos|Impacto|Estratégia de controle|Resultado|Tempo da estratégia|Custo|
|:---------------|-------|----------------------|---------|------------------|-----|
|Mudança no escopo|Alto:Prevenção|Planejar novamente o projeto|Foi tranquilo, devido que a implementação não tinha começado ainda|1h|R$ 15,33|
|Baixo domínio sobre a tecnologia|Alto:Prevenção|Treinamentos constantes sobre os diversos aspectos da tecnologia empregada|Cumprimento do escopo da sprint, porém custou um tempo significativo de estudo da tecnologia.|20h|R$ 306,60|
|Funcionalidades com maior dificuldade que o esperado|Alto:Prevenção|Estudo prévio sobre as tecnologias mais desafiadoras relativas ao projeto|A parte de configuração do software foi mais difícil do que o esperado, levando muito tempo e estudo.|10h|R$ 153,30|

### 8.3 Controle de Aquisição

N/A

### 8.4 Controle de Custo

|Sigla|Significado|Descrição/Fórmula|Valor|Resultado|
|:---:|:----------|:----------------|:----|:--------|
|PC (Points Completed)|Pontos Completados na Sprint|Pontos completos em cada sprint, considerando somente as histórias agregadas ao cliente|104|100% dos pontos foram queimados.|
|PSP (Planned Store Points)|Pontos Planejados na Release|É a soma dos Pontos Planejados Inicialmente para a Release|539||
|SPC (Story Points Completed)|Pontos Completados na Release atualmente|É a soma dos pontos completos na release, de acordo com as sprints.|104||
|EPC (Expected Percent Complete)|Porcentagem de sprints planejada e completada da release|Número de sprints completadas / Total de sprints|16%||
|APC (Actual Percent Complete)|Porcentagem de issues planejadas e completada da release|SPC / PSP|19%||
|CP (Cost Point)|Custo por ponto|Um ponto equivale a uma hora de trabalho, logo equivale ao (Preço do profissional por hora) * (Quantidade de integrantes trabalhando nesse ponto)|R$ 15.33||
|BAC (Budget At Complete)|Custo Total Planejado da Release ou Orçamento da release.|PSP * CP|R$ 8262,87||
|AC (Actual Cost)|Custo Atual da Release|SPC * CP|R$ 1594,32||
|EV (Earned Value)|O valor ganho realizado com base no orçamento, EV tem que ser maior ou igual ao valor do custo atual AC|APC * BAC|R$ 1594,32|Excelente: O valor ganho está acima do custo atual.|
|PV (Planned Value)|O valor planejado para ser realizado com base no orçamento. O EV tem que ser maior ou igual ao PV|EPC * BAC|R$ 1377,14|Excelente: O valor ganho está acima do valor planejado.|
|CV (Cost Variance)|Variação De Custo, É a diferença entre o valor ganho e o custo do projeto atualmente|EV - AC, se tiver positivo você está ganhando acima dos custos do projeto.|0.00|Parabéns você está gerando lucro acima dos custos do projeto.|
|SV (Schedule Variance)|Variação De Planejamento, é a diferença entre o trabalho que você já fez e o trabalho que você planejou fazer, se der positivo quer dizer que você fez tudo que planejou e um pouco mais.|EV - PV|217,18|Parabéns você fez tudo o que planejou fazer e um pouco mais.|
|CPI (Cost Performance Index)|Índice de Performance de Custo, CPI > 1 abaixo do orçamento, CPI = 1 está no orçamento e CPI < 1 está acima do orçamento |EV / AC|1,0|Excelente: Custo abaixo do orçamento.|
|SPI (Schedule Performance Index)|Índice de performance de planejado, SPI > 1 o projeto está a frente do previsto, SPI = 1 o projeto está de acordo com o cronograma, SPI < 1 o projeto está atrás do previsto pelo cronograma.|EV / PV|1,16|Excelente: O projeto está a frente do previsto.|
|EAC (Estimate At Complete)|Estimativa final de custo da release|AC + 1/CPI * (BAC - EV)|R$ 8262,87|Excelente: A estimativa de custo do projeto está de acordo com o orçamento.|

### 8.5 Custo da sprint

|Processo|Custo|
|--------|-----|
|Controle de mudança|R$ 50,00|
|Controle de Riscos|R$ 475,23|
|Controle de Aquisição|R$ 0,00|
|Controle de Custo|R$ 1594,32|
|Custo total|R$ 2119,55|
|Orçamento|R$ 15.636,60|
|Valor final|R$ 13517.05|