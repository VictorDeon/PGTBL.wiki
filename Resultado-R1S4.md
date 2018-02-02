# Resultado da sprint 04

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

#### 4.1 Resultado

Houve uma constância muito maior dos pontos queimados que as sprints anteriores.

#### 4.2 Pontos a melhorar

Manter a constância e tentar sempre melhorar e queimar pontos de maneira mais constante durante a sprint.

<a name="velocity" /></a>
## 4. Velocity

O velocity indica a quantidade de pontos que a equipe consegue concluir em uma sprint.

O gráfico possui uma coluna verde que indica a quantidade de pontos planejados para aquela sprint e a coluna cinza que indica a quantidade de pontos concluídos naquela sprint.

O valor do velocity (em verde) é calculado a partir da divisão entre o número de pontos concluídos até aquela sprint e o número de semanas de desenvolvimento até aquela sprint.

Portanto, este valor indica a média de produtividade da equipe até a sprint indicada.

![velocity](https://user-images.githubusercontent.com/14116020/34470810-198de1d2-ef21-11e7-83e7-27c90847efe5.png)

#### 4.1 Resultados

A terceira sprint já pode ser comparada a média da segunda já que tinha um número de pontos relativamente parecido, ficando acima da média.

#### 4.2 Pontos a melhorar

Manter o desempenho acima da média.

<a name="retro" /></a>
## 5. Retrospectiva da sprint

|Pontos Positivos|Pontos Negativos|Pontos de melhoria|
|:---------------|:---------------|:-----------------|
|Não houve necessidade de modificação na documentação|Os testes estão ocupando muito tempo do desenvolvimento|Focar em entregar o produto, devido ao prazo pequeno.|
|Os erros identificados nas sprints anteriores foram solucionados nessa sprint.|Não desenvolvimento de todos os testes||

<a name="revisao" /></a>
## 6. Revisão da sprint

Vários erros foram corrigidos nessa sprint, principalmente os relacionados ao front-end como a exibição da mesma disciplina repetidas vezes no perfil do usuário.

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

![img2](https://user-images.githubusercontent.com/14116020/34470924-2224ae64-ef23-11e7-834d-168e4151d43f.png)

#### 7.1.2 Resultado

Melhorou bastante comparado a sprint passada.

#### 7.1.3 Pontos a melhorar

Manter a qualidade estável e resolver as duas issues novas.

#### 7.1.1 Nível de gravidade em issues

Evolução da gravidade das issues ao longo do tempo. Cada seção representa a porcentagem de avisos(warning), informações(info) e erros(error) que Codacy detectou.

* **Info** - O tipo de problema mais baixo aparecerá como azul; Documentação e algum estilo de código são mostrados desta maneira;
* **Warning** - Você deve ter cuidado com estes, eles são baseados em padrões de código e convenções;
* **Error** - Tire seu tempo para corrigir isso, embora o código possa ser executado, esses problemas mostram um código que é muito suscetível a problemas. Esses erros são propensos a erros e / ou podem ter problemas sérios em relação à segurança e compatibilidade.

![img3](https://user-images.githubusercontent.com/14116020/34470925-22453a1c-ef23-11e7-836a-db458255d877.png)

#### 7.1.2 Resultado

Manteve a estabilidade.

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

![img](https://user-images.githubusercontent.com/14116020/33812005-575119b2-de00-11e7-8d68-b02e7a015cd6.png)

#### 7.2.1 Resultados

Como podemos observar a segurança do software está estável, só temos um pequeno erro de XSS devido a uma função chamada safe.

#### 7.2.2 Pontos a melhorar

Manter o resultado estável o safe como é em código não ocasiona muita insegurança já que o usuário
não terá acesso ao mesmo.

### 7.3 CHURN e Complexidade Ciclomática

Churn representa o número de vezes que cada arquivo foi alterado no git. Quando associamos esse valor à complexidade de um arquivo, podemos detectar **hotspots**(pontos que merecem atenção) nos projetos. Os arquivos que aparecem no canto superior direito (alta complexidade e alta churn) indicam um problema de manutenção e provavelmente precisam ser refatorados.

![img5](https://user-images.githubusercontent.com/14116020/34470926-226a82e0-ef23-11e7-9771-2ba46f07c751.png)

#### 7.3.1 Resultado

Como podemos observar tem arquivos com complexidade ainda um pouco elevada, sào os que estão mais a direita e acima do gráfico que precisam ser monitorado com mais frequência (no caso é o arquivo de view das disciplinas).

#### 7.3.2 Pontos a melhorar

A maioria dos arquivos com complexidade maior é devido a padronização das views do django (Class Based View) que repete o mesmo nome de funções e a implementação difere em poucas coisas. 

### 7.4 Cobertura de Código

Evolução da cobertura de código do software ao longo do tempo.

![img1](https://user-images.githubusercontent.com/14116020/34471098-76bc9c2c-ef26-11e7-9343-72d9e3ea7d7f.png)
![img2](https://user-images.githubusercontent.com/14116020/34471099-76dc5116-ef26-11e7-97c9-fec66b2f7b59.png)
![img3](https://user-images.githubusercontent.com/14116020/34471100-76fcf01a-ef26-11e7-9be1-3ca20357e266.png)
![img4](https://user-images.githubusercontent.com/14116020/34471101-771e48b4-ef26-11e7-9b29-f257767b1df0.png)
![img5](https://user-images.githubusercontent.com/14116020/34471102-773e042e-ef26-11e7-835b-dc274619d43d.png)
![img6](https://user-images.githubusercontent.com/14116020/34471103-775e07b0-ef26-11e7-8656-3a9e1b1bb3b4.png)

#### 7.4.1 Resultados

A cobertura diminui porque essa sprint não foi focado em realizar os testes para adiantar o trabalho, porém,
estamos com a cobertura de código ótima, acima de 90%.

#### 7.4.2 Pontos a melhorar

Manter a cobertura de código estável e aumenta-la a medida do possível.

### 7.5 Qualidade do projeto

Qualidade geral do projeto e sua nota de certificação. Vai de A (ótimo) até F (péssimo)

![img1](https://user-images.githubusercontent.com/14116020/34470923-2203479c-ef23-11e7-9b92-d327077ba1a7.png)

Qualidade de cada arquivo ao longo do tempo em cada commit. Vai de A (ótimo) até F (péssimo)

![img6](https://user-images.githubusercontent.com/14116020/34470927-228acd8e-ef23-11e7-8970-56d1ac11e5c3.png)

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
|Victor Arnaud|:relieved:|:relieved:|:relieved:|:relieved:|:relieved:|:neutral_face:|:sunglasses:|:worried:|:worried:|

#### 7.6.1 Resultados

Melhoramos algumas habilidades ao longo da sprint, as tecnologias que o conhecimento melhorou foram:

* N/A

Conhecimento que se perdeu na sprint:

* N/A

#### 7.6.2 Pontos a melhorar

Manter o conhecimento estável.

<a name="relatorios" /></a>
## 8. Relatórios

### 8.1 Controle de Riscos

N/A

### 8.2 Controle de Verificação e Validação

|Documento|Melhoria|
|---------|--------|
|Home|Melhorar a home page com o conteúdo do artigo|
|Processos de engenharia de requisitos e desenvolvimento|Melhorar o processo|
|Rastreabilidade de requisitos|Criar a rastreabilidade da sprint02 e sprint03|
|MER|Completar as tabelas com as modificações realizadas|

### 8.3 Controle de Custo

|Sigla|Significado|Descrição/Fórmula|Valor|Resultado|
|:---:|:----------|:----------------|:----|:--------|
|PC (Points Completed)|Pontos Completados na Sprint|Pontos completos em cada sprint, considerando somente as histórias agregadas ao cliente|93|100% dos pontos foram queimados.|
|PSP (Planned Store Points)|Pontos Planejados na Release|É a soma dos Pontos Planejados Inicialmente para a Release|||
|SPC (Story Points Completed)|Pontos Completados na Release atualmente|É a soma dos pontos completos na release, de acordo com as sprints.|242||
|EPC (Expected Percent Complete)|Porcentagem de sprints planejada e completada da release|Número de sprints completadas / Total de sprints|||
|APC (Actual Percent Complete)|Porcentagem de issues planejadas e completada da release|SPC / PSP|||
|CP (Cost Point)|Custo por ponto|Um ponto equivale a uma hora de trabalho, logo equivale ao (Preço do profissional por hora) * (Quantidade de integrantes trabalhando nesse ponto)|R$ 15.33||
|BAC (Budget At Complete)|Custo Total Planejado da Release ou Orçamento da release.|PSP * CP|R$ ||
|AC (Actual Cost)|Custo Atual da Release|SPC * CP|R$ ||
|EV (Earned Value)|O valor ganho realizado com base no orçamento, EV tem que ser maior ou igual ao valor do custo atual AC|APC * BAC|R$ ||
|PV (Planned Value)|O valor planejado para ser realizado com base no orçamento. O EV tem que ser maior ou igual ao PV|EPC * BAC|R$ ||
|CV (Cost Variance)|Variação De Custo, É a diferença entre o valor ganho e o custo do projeto atualmente|EV - AC, se tiver positivo você está ganhando acima dos custos do projeto.|||
|SV (Schedule Variance)|Variação De Planejamento, é a diferença entre o trabalho que você já fez e o trabalho que você planejou fazer, se der positivo quer dizer que você fez tudo que planejou e um pouco mais.|EV - PV|||
|CPI (Cost Performance Index)|Índice de Performance de Custo, CPI > 1 abaixo do orçamento, CPI = 1 está no orçamento e CPI < 1 está acima do orçamento |EV / AC|||
|SPI (Schedule Performance Index)|Índice de performance de planejado, SPI > 1 o projeto está a frente do previsto, SPI = 1 o projeto está de acordo com o cronograma, SPI < 1 o projeto está atrás do previsto pelo cronograma.|EV / PV|||
|EAC (Estimate At Complete)|Estimativa final de custo da release|AC + 1/CPI * (BAC - EV)|R$ ||

### 8.4 Custo da sprint

|Processo|Custo|
|--------|-----|
|Controle de mudança|R$ 0,00|
|Controle de Riscos|R$ 0,00|
|Controle de Aquisição|R$ 0,00|
|Controle de Custo|R$ |
|Custo total|R$ |
|Orçamento|R$ |
|Valor final|R$ |