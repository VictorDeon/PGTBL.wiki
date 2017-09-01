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

O foco principal da sprint 02 foi dar continuidade no projeto com a diferenciação entre usuários professores e estudantes, e o CRUD de disciplinas e turmas.

<a name="fechamento" /></a>
## 2. Fechamento da Sprint e Revisão

### 2.1 Histórias de usuário fechadas

![img](https://user-images.githubusercontent.com/14116020/29949207-874d980a-8e89-11e7-86e3-88bd208fb57f.png)

### 2.2 Dívidas técnicas

![img](https://user-images.githubusercontent.com/14116020/29949245-c1c99060-8e89-11e7-82e0-bc115f0f5ef2.png)

A divida técnica de 8 pontos foi alocada para a sprint 04.

### 2.3 Pontuação

* **Pontuação total**: 47
* **Pontos Concluídos**: 39

<a name="burndown" /></a>
## 3. Burndown Chart

O burndown indica a frequência de trabalho da equipe durante a sprint.

Na coluna vertical, é indicado o número total de pontos planejados para aquela sprint e na coluna horizontal as datas contidas no intervalo da duração da sprint.

A linha cinza indica os pontos planejados, é decrescente de forma constante e indica que idealmente os pontos devem diminuir gradativamente e constantemente ao passar da sprint.

A linha azul representa o progresso real da equipe, ou seja, a quantidade de pontos concluído e o período da conclusão.

Esse indicador auxilia a equipe à observar a constância dos pontos concluídos e portanto melhorar nas próximas sprints fazendo com que o sistema receba um incremento com uma alta frequência.

![img](https://user-images.githubusercontent.com/14116020/29949273-f6d57e90-8e89-11e7-8daa-06d658c0902a.png)

#### 4.1 Resultado

De acordo com o gráfico acima teve um espaço de tempo ocioso sem trabalhar devido ao inicio do semestre, a carga de máterias prejudicou um pouco o andamento do projeto, porém em alguns dias de trabalho foi finalizado 90% da sprint.

#### 4.2 Pontos a melhorar

Codificar com mais frequências e organizar o tempo para ajustar com a faculdade.

<a name="velocity" /></a>
## 4. Velocity

O velocity indica a quantidade de pontos que a equipe consegue concluir em uma sprint.

O gráfico possui uma coluna azul que indica a quantidade de pontos planejados para aquela sprint e a coluna vermelha que indica a quantidade de pontos concluídos naquela sprint.

O valor do velocity (em verde) é calculado a partir da divisão entre o número de pontos concluídos até aquela sprint e o número de semanas de desenvolvimento até aquela sprint.

Portanto, este valor indica a média de produtividade da equipe até a sprint indicada.

![img](https://user-images.githubusercontent.com/14116020/29949421-fbdc90da-8e8a-11e7-9224-e1864e209e7d.png)

#### 4.1 Resultados

Como a primeira sprint teve praticamente o dobro de story points a média das sprints ficou desproporcional.

#### 4.2 Pontos a melhorar

N/A

<a name="retro" /></a>
## 5. Retrospectiva da sprint

|Pontos Positivos|Pontos Negativos|Pontos de melhoria|
|:---------------|:---------------|:-----------------|
|Dominio maior sobre a tecnologia django rest|Dificuldade de estruturar as rotas|Organizar os estudos para não prejudica-lo|
|Auxilio da documentação|Materia acumulada da faculdade||

<a name="revisao" /></a>
## 6. Revisão da sprint

FAZER FEEDBACK COM OS STAKEHOLDERS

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

![img](https://user-images.githubusercontent.com/14116020/29949733-110593b0-8e8d-11e7-95c8-c361bce53102.png)

#### 7.1.1 Nível de gravidade em issues

Evolução da gravidade das issues ao longo do tempo. Cada seção representa a porcentagem de avisos(warning), informações(info) e erros(error) que Codacy detectou.

* **Info** - O tipo de problema mais baixo aparecerá como azul; Documentação e algum estilo de código são mostrados desta maneira;
* **Warning** - Você deve ter cuidado com estes, eles são baseados em padrões de código e convenções;
* **Error** - Tire seu tempo para corrigir isso, embora o código possa ser executado, esses problemas mostram um código que é muito suscetível a problemas. Esses erros são propensos a erros e/ou podem ter problemas sérios em relação à segurança e compatibilidade.

![img](https://user-images.githubusercontent.com/14116020/29949765-4e8a9ab4-8e8d-11e7-8f72-389f7e58f7f6.png)

#### 7.1.2 Resultado

Houve um crescimento elevado de erros do tipo warning, ao final tivemos 60% dos erros do tipo info e 40% do tipo warning, não houve uma refatoração para correção desses erros ainda.

#### 7.1.3 Pontos a melhorar

Refatorar os erros principalmente do tipo warning.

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

![security](https://user-images.githubusercontent.com/14116020/28757154-58267ee2-7553-11e7-83ab-61af84d128e2.png)

#### 7.2.1 Resultados

Como podemos observar a segurança do software está estável.

#### 7.2.2 Pontos a melhorar

Manter o resultado estável.

### 7.3 CHURN e Complexidade Ciclomática

Churn representa o número de vezes que cada arquivo foi alterado no git. Quando associamos esse valor à complexidade de um arquivo, podemos detectar **hotspots**(pontos que merecem atenção) nos projetos. Os arquivos que aparecem no canto superior direito (alta complexidade e alta churn) indicam um problema de manutenção e provavelmente precisam ser refatorados.

![img](https://user-images.githubusercontent.com/14116020/29949831-d6035f26-8e8d-11e7-80ad-eb1984501752.png)

#### 7.3.1 Resultado

Os arquivos que precisam de maior atenção de acordo com o gráfico acima são os serializers e permissions do app accounts.

#### 7.3.2 Pontos a melhorar

Refatorar os códigos com complexidade alta.

### 7.4 Cobertura de Código

Evolução da cobertura de código do software ao longo do tempo.

![img](https://user-images.githubusercontent.com/14116020/29950001-456ff922-8e8f-11e7-9861-a758b05298af.png)

#### 7.4.1 Resultados

A cobertura de código está bastante satisfatória, cobrindo práticamente todos os pontos críticos da aplicação, principalmente se tratando de permissões de usuários.

#### 7.4.2 Pontos a melhorar

Manter o padrão.

### 7.5 Qualidade do projeto

Qualidade geral do projeto e sua nota de certificação. Vai de A (ótimo) até F (péssimo)

![img](https://user-images.githubusercontent.com/14116020/29949922-97f3ee02-8e8e-11e7-974e-b6636e04d6ac.png)

Qualidade de cada arquivo ao longo do tempo em cada commit. Vai de A (ótimo) até F (péssimo)

![img](https://user-images.githubusercontent.com/14116020/29949831-d6035f26-8e8d-11e7-80ad-eb1984501752.png)

#### 7.5.1 Resultado

A qualidade do projeto está com certificação A, o que é ótimo, porém o número e a percentagem de issues de qualidade aumentaram.

Como podemos perceber alguns arquivos aumentarám sua classificação outros diminuiram, tendo arquivos em nível de qualidade 80% A, 5% B, 5% C, 5% D e 5% F.

#### 7.5.2 Pontos a melhorar

Refatorar os arquivos com indicação C a F com urgência.

Retirar todas as issues de qualidade que foi mapeada.

### 7.6 Conhecimento

* :sunglasses: - Tenho domínio sobre a tecnologia.
* :relieved: - Tenho conhecimento da tecnologia e estou confiante.
* :neutral_face: - Tenho conhecimento da tecnologia, mas ainda não estou confiante.
* :confused: - Tenho conhecimento, mas ainda estou tendo muita dificuldade na tecnologia.
* :worried: - Não conheço a tecnologia ainda.
* :trollface: - Desisti da tecnologia.

|Nome/Tecnologia|Python|Django|Django Rest Framework|Pytest|Angular4|NativeScript|Jasmine|Vagrant|docker|TravisCI|Heroku|AWS|Bootstrap|Gulp|LESS|
|:--------------|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|Victor Arnaud|:sunglasses:|:relieved:|:relieved:|:relieved:|:confused:|:worried:|:worried:|:relieved:|:neutral_face:|:relieved:|:neutral_face:|:worried:|:sunglasses:|:worried:|:worried:|

#### 7.6.1 Resultados

Melhoramos algumas habilidades ao longo da sprint, as tecnologias que o conhecimento melhorou foram:

* Python
* Django
* Django Rest Framework
* Pytest

Conhecimento que se perdeu na sprint:

N/A

#### 7.6.2 Pontos a melhorar

* Angula4
* Jasmine

<a name="relatorios" /></a>
## 8. Relatórios

### 8.1 Controle de mudança

N/A

### 8.2 Controle de Riscos

|Riscos ocorridos|Impacto|Estratégia de controle|Resultado|Tempo da estratégia|Custo|
|:---------------|-------|----------------------|---------|------------------|-----|
|RN06 - Houve tempo ocioso sem codificar|Médio: Mitigação do risco|Tirar dias inteiros para finalizar a sprint|90% da sprint concluida|Soma dos horarios cobre as 20h semanais|R$ 0,00|
|RP03 - Equipe de VeV ira ajudar com o projeto|Médio: Melhorar o risco|Guiar a equipe para criar plano de gerenciamento de VeV e plano de teste, enquanto faço a implementação|Inicio na 3° Sprint|N/A|R$ 0,00|

### 8.3 Controle de Aquisição

N/A

### 8.4 Controle de Custo

|Sigla|Significado|Descrição/Fórmula|Valor|Resultado|
|:---:|:----------|:----------------|:----|:--------|
|PC (Points Completed)|Pontos Completados na Sprint|Pontos completos em cada sprint, considerando somente as histórias agregadas ao cliente|42|90% dos pontos foram queimados|
|PSP (Planned Store Points)|Pontos Planejados na Release|É a soma dos Pontos Planejados Inicialmente para a Release|287||
|SPC (Story Points Completed)|Pontos Completados na Release atualmente|É a soma dos pontos completos na release, de acordo com as sprints.|156||
|EPC (Expected Percent Complete)|Porcentagem de sprints planejada e completada da release|Número de sprints completadas / Total de sprints|33%||
|APC (Actual Percent Complete)|Porcentagem de issues planejadas e completada da release|SPC / PSP|54%||
|CP (Cost Point)|Custo por ponto|Um ponto equivale a uma hora de trabalho, logo equivale ao (Preço do profissional por hora) * (Quantidade de integrantes trabalhando nesse ponto)|R$ 15.33||
|BAC (Budget At Complete)|Custo Total Planejado da Release ou Orçamento da release.|PSP * CP|R$ 4.399,71||
|AC (Actual Cost)|Custo Atual da Release|SPC * CP|R$ 2.391,48||
|EV (Earned Value)|O valor ganho realizado com base no orçamento, EV tem que ser maior ou igual ao valor do custo atual AC|APC * BAC|R$ 2.391,48|Bom: O valor ganho está de acordo com o custo atual|
|PV (Planned Value)|O valor planejado para ser realizado com base no orçamento. O EV tem que ser maior ou igual ao PV|EPC * BAC|R$ 1.466,57|Excelente: O valor ganho está acima do valor planejado|
|CV (Cost Variance)|Variação De Custo, É a diferença entre o valor ganho e o custo do projeto atualmente|EV - AC, se tiver positivo você está ganhando acima dos custos do projeto.|0.00|O projeto está andando alinhado com os custos.|
|SV (Schedule Variance)|Variação De Planejamento, é a diferença entre o trabalho que você já fez e o trabalho que você planejou fazer, se der positivo quer dizer que você fez tudo que planejou e um pouco mais.|EV - PV|924,91|Parabéns você fez tudo o que planejou fazer e um pouco mais.|
|CPI (Cost Performance Index)|Índice de Performance de Custo, CPI > 1 abaixo do orçamento, CPI = 1 está no orçamento e CPI < 1 está acima do orçamento |EV / AC|1.00|Bom: Custo está no orçamento.|
|SPI (Schedule Performance Index)|Índice de performance de planejado, SPI > 1 o projeto está a frente do previsto, SPI = 1 o projeto está de acordo com o cronograma, SPI < 1 o projeto está atrás do previsto pelo cronograma.|EV / PV|1.63|Excelente: O projeto está a frente do previsto.|
|EAC (Estimate At Complete)|Estimativa final de custo da release|AC + 1/CPI * (BAC - EV)|R$ 4.399,71|A estimativa de custo do projeto está acima do orçamento|

### 8.5 Custo da sprint

|Processo|Custo|
|--------|-----|
|Controle de mudança|R$ 0,00|
|Controle de Riscos|R$ 0,00|
|Controle de Aquisição|R$ 0,00|
|Controle de Custo|R$ 2.391,48|
|Custo total|R$ 2.391,48|
|Orçamento|R$ 4.399,71|
|Valor final|R$ 2.008,23|

### 8.6 Conclusão

Apesar da sprint não ter sido boa, o orçamento da sprint ta maior do que o custo total da sprint, logo houve um lucro de R$ 2.008,23.