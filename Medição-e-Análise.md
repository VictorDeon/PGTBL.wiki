# Plano de gerenciamento de qualidade

## Histórico de versões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|04/07/2017|0.1.0|Iniciando documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|04/07/2017|1.0.0|Finalizando a primeira versão do documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|06/07/2017|1.1.0|Finalizando o processo, objetivos e questões|[Victor Arnaud](https://github.com/VictorArnaud)|
|06/07/2017|1.2.0|Finalizando as métricas e detalhamento delas|[Victor Arnaud](https://github.com/VictorArnaud)|
|07/07/2017|1.3.0|Finalizando a rastreabilidade|[Victor Arnaud](https://github.com/VictorArnaud)|
|07/07/2017|1.3.0|Inserindo o diagrama de processo finalizando o documento|[Victor Arnaud](https://github.com/VictorArnaud)|

## Sumário

1. <a href="#objetivos">Objetivos.</a>
1. <a href="#processo">Processo de medição GQM.</a>
1. <a href="#estrategicos">Objetivos estratégicos.</a>
1. <a href="#questoes">Questões.</a>
1. <a href="#metricas">Métricas de Qualidade.</a>
1. <a href="#detalhamento">Detalhamento das Métricas.</a>
1. <a href="#criterios">Critérios de Qualidade.</a>
1. <a href="#rastreabilidade">Rastreabilidade.</a>
1. <a href="#ferramentas">Ferramentas utilizadas.</a>
1. <a href="#controle">Monitoramento e Controle da Qualidade.</a>

<a name="objetivos" /></a>
## 1. Objetivos

A finalidade deste documento é descrever decisões que dizem respeito ao planejamento, a garantia e o controle de qualidade do produto de software proposto. Elaborando um programa de medição visando responder as perguntas em relação às métricas que visa avaliar a qualidade do código e do conhecimento do programador ao longo das sprints e releases.

<a name="processo" /></a>
## 2. Processo de medição GQM

![processo_gqm](https://user-images.githubusercontent.com/14116020/27945080-4e1f117e-62c1-11e7-919f-1e6d71582f00.png)

O processo de medição deve ser estabelecido durante o projeto para assegurar que dados úteis e relevantes sejam coletados, e esse processo segue o padrão ISO/IEC/IEEE 15939:2008 que é o padrão internacional que define um processo de medição aplicável às disciplinas de gestão e engenharia de software e sistemas.

O processo utilizado será o GQM já que o GQM é uma abordagem mais específica, pois define questões para um objetivo específico e a partir das questões são definidas as métricas. A ideia base desta abordagem é, para cada meta estabelecida dentro da organização, identificar questões possíveis de serem respondidas com a análise de medidas coletadas para métricas, sendo a Medição então fundamentada em metas que a organização visa alcançar. O modelo de medida proposto por este método contém três níveis: **conceitual** (objetivos), **operacional** (questões) e **quantitativo** (métricas).

Um processo de medição de software direcionado aos objetivos produz medidas que provêem informações para importantes questões de negócio previamente identificadas. Uma vez que as medidas podem ser rastreadas de volta aos objetivos da organização, as atividades de coleta de dados não são executadas apenas pelo ato de coletar medidas, e sim com o propósito de que os dados coletados sejam analisados de forma a manter o foco nestes objetivos.

O GQM é composto das seguintes fases:

* **Planejamento**​: Envolve a seleção da aplicação a ser mensurada, e a definição, caracterização e planejamento do projeto;

* **Definição**​: Onde os objetivos, questões, métricas e hipóteses são definidas e documentadas;

* **Coleta de dados**​: Coletar os dados para atender as métricas definidas;

* **Interpretação​**: Na qual os dados coletados são analisados para identificar as respostas às questões e realizar o feedback a equipe.

<a name="estrategicos"></a>
## 3. Objetivos estratégicos

Foi definido dois objetivos estratégicos para a coleta de métricas:

<table>
  <tr>
    <td colspan="2"><b>O1: A qualidade de código</b></td>
  </tr>
  <tr>
    <td>Objeto</td>
    <td>Software TBL</td>
  </tr>
  <tr>
    <td>Propósito</td>
    <td>Melhorar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Qualidade do código</td>
  </tr>
  <tr>
    <td>Ponto de vista</td>
    <td>Da equipe de desenvolvimento e gerência.</td>
  </tr>
  <tr>
    <td>Contexto</td>
    <td>Team Based Learning</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>O2: O conhecimento da equipe.</b></td>
  </tr>
  <tr>
    <td>Objeto</td>
    <td>Equipe de desenvolvimento</td>
  </tr>
  <tr>
    <td>Propósito</td>
    <td>Melhorar</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Conhecimento da equipe em relação as tecnologias</td>
  </tr>
  <tr>
    <td>Ponto de vista</td>
    <td>Da equipe de desenvolvimento.</td>
  </tr>
  <tr>
    <td>Contexto</td>
    <td>Team Based Learning</td>
  </tr>
</table>

<a name="questoes"></a>
## 3. Questões

As questões são o foco de qualidade que deve ser respondido através das métricas coletadas para alcançar o objetivo estratégico proposto.

|Tópico|Descrição|
|------|---------|
|**Foco na qualidade**|São as questões focadas na qualidade|
|**Fontes de variáção**|É o que pode variar no decorrer da coleta das métricas para responder as questões|
|**Hipótese de Baseline**|Como a equipe no momento responderia essas questões|
|**Impactos nas hipóteses de Baseline**|São os impactos que as fontes de variação causam nas hipóteses de baseline.|

### 3.1 Abstraction sheet da qualidade de código

#### 3.1.1 Foco na qualidade:

* Q1.1 O software está com uma cobertura de código aceitável?

* Q1.2 A qualidade do codigo está aceitavel?

#### 3.1.2 Fontes de variáção

* Complexidade de código

* Conhecimento da equipe em relação a tecnologia

#### 3.1.3 Hipótese de Baseline

* No momento não há cobertura de código

* O código está com uma qualidade aceitavel

#### 3.1.4 Impactos nas hipóteses de Baseline

* Caso a complexidade do código esteja fácil o esforço da equipe tende a diminuir, conseguindo ser mais produtivo e agregando mais qualidade e segurança ao cliente, além de diminuir o custo de manutenção, caso contrário, o esforço da equipe tende a aumentar, podendo ocasionar uma baixa qualidade na solução desenvolvida e a manutenção tende a ser muito cara.

* Caso a equipe tenha dificuldade em aprender a tecnologia, ocasiona um atraso na entrega do produto e gera um produto com qualidade ruim e inseguro, consequentemente a insatisfação do cliente, porém se a equipe se adapta bem a tecnologia isso torna o desenvolvimento bem mais rápido e eficiente, gerando códigos com boa qualidade e seguros, consequentemente o usuário ficará satisfeito.

### 3.2 Abstraction sheet do conhecimento da equipe

#### 3.2.1 Foco na qualidade:

* Q2.1 A equipe está tendo conhecimento suficiente para desenvolver a aplicação?

#### 3.2.2 Fontes de variáção

* Conhecimento da equipe em relação a tecnologia.

#### 3.2.3 Hipótese de Baseline

* No momento a equipe tem um conhecimento prévio da tecnologia.

* A técnologia que causa mais dificuldade no momento são os testes em javascript, e o deploy continuo.

#### 3.2.4 Impactos nas hipóteses de Baseline

* Caso a equipe tenha dificuldade em aprender a tecnologia, ocasiona um atraso na entrega do produto e gera um produto com qualidade ruim e inseguro, consequentemente a insatisfação do cliente, porém se a equipe se adapta bem a tecnologia isso torna o desenvolvimento bem mais rápido e eficiente, gerando códigos com boa qualidade e seguros, consequentemente o usuário ficará satisfeito.

<a name="metricas" /></a>
## 4. Métricas de Qualidade

Durante a construção do escopo do plano de projeto, as métricas que são levantadas e dadas como candidatas, devem ser consideradas e analisadas no contexto em que vão ser coletadas, assim como é necessário verificar qual a validade e a importância da informação inserida no ambiente, para que os dados coletados sobres as entidades estabelecidas possam ser ratificadas e façam sentido completo, tanto para a equipe de medição quanto para os atores presentes no processo analisado. Deste modo, então, é possível, com os dados coletados, quantificar e/ou qualificar apropriadamente a fim de corroborar para os objetivos da organização. As métricas devem ser confiáveis, ou seja, devem produzir resultados coerentes com a realidade, sendo autônomo de condições externas de aplicação. Deve buscar, igualmente, ser prático, com a finalidade de manter um esforço de execução que vise a excelência, ser de fácil interpretação e de aplicação simples.

Será feito o uso de cinco métricas de qualidade de código e uma de conhecimento:

* Cobertura de Testes;

* indice de qualidade GPA;

* Complexidade Ciclomática dos arquivos;

* Quantidade de issues geradas pela ferramenta de análise estática;

* Churn: Alterações de arquivo;

* Quadro de conhecimento

O acompanhamento dos valores das métricas será realizado com auxílio das ferramentas discutidas em [Ferramentas Utilizadas](#ferramentas). As métricas são coletadas a partir da branch dev. A coleta é realizada após a finalização de cada funcionalidade e serão utilizadas para avaliar a necessidade de refatoração, conforme deliberado em cada métrica e possivelmente apontar vícios de programação, de forma que a equipe de gerência pode sugerir melhorias antes da codificação de novas funcionalidades e antes de disponibilizar o código na branch master.

### 4.1 Indicadores

Os indicadores são as bases as quais buscam auxiliar na interpretação e verificação das métricas definidas, pois os mesmo buscam, quando possível, representar numericamente os dados das métricas, ou representar de uma forma mais palpável para a compreensão, interpretação, análise, conclusão e agregação de outras métricas para a confecção de um relatório de resultados. Os indicadores estão apresentados incorporados às métricas.

<a name="detalhamento"></a>
## 5. Detalhamento das métricas

**Tipos de métricas**: Métrica é uma definição matemática, algorítmica ou função usada para obter uma avaliação quantitativa de um produto, processo ou recurso (ISO-9126-1, 1991).

|Tipo de métrica|Descrição|Exemplos|
|---------------|---------|--------|
|**Métrica Objetiva**|A medida relacionada independe do autor que a coleta|Normalmente são expressões numéricas ou representações gráficas de expressões numéricas que podem ser computadas de documentos de software|
|**Métrica Subjetivas**|Uma mesma métrica pode receber medidas diferentes para um mesmo alvo de coleta, instância de uma entidade, quando mensurada por autores distintos|Medidas relativas, baseada em estimativas pessoais ou de grupo (ex: bom, ruim, etc)|
|**Métrica Direta**|Caso a medida de uma métrica a ser coletada não depende da medida de outras métricas para compor o seu valor.|Por exemplo conhecimento da equipe|
|**Métrica Indireta**|Caso a medida de uma métrica a ser coletada depende da medida de outras métricas para compor o seu valor|Tamanho do software, depende da quantidade de linhas, arquivos e etc...|
|**Métrica Interna**|Aplicadas a um produto não-executável que permite avaliar os produtos de software antes do produto ser executável, também mede atributos internos de uma entidade ou indica atributos externos.|Especificações, código fonte, e etc...|
|**Métrica Externa**|Obtidas a partir do comportamento do sistema através de testes, operação ou observando sua execução em um ambiente e permite avaliar durante o teste e operação.|Número de bugs, erros, e etc...|

**Tipos de escala**: Definem proporções entre medidas de mesma unidade, variam em significado dos valores admitidos e operações sobre esses valores, pode ser ordinal, nominal, intervalo, racional ou absoluta

|Tipo de escala|Descrição|Exemplos|
|--------------|---------|--------|
|**Nominal**|Classes ou categorias para organizar as entidades, sem ordem definida|Cor dos olhos de pessoas, classes de defeitos, nomes de linguagens, classes de custos (custos diretos, custos indiretos), etc.|
|**Ordinal**|Classes ou categorias com noção de ordem entre elas. Números, se utilizados, significam apenas classificações e não é possível efetuar operações matemáticas com eles|Os níveis de maturidade do CMM (níveis de 1 a 5); Complexidade de uma função de um sistema (baixa, média, alta).|
|**Intervalo**|Preserva a importância da ordem dos resultados da escala ordinal, e ainda possui informações sobre o tamanho dos intervalos que separam seus pontos. Permite realizar adições e subtrações, mas não permite multiplicações e divisões. Possuem o “zero relativo”, o que não significa ausência do atributo|Temperatura; Intervalos de: datas, horários, etc.|
|**Racional**|Preserva a ordem, o tamanho dos intervalos entre entidades, mas apresenta também as razões entre elas. Incorpora o elemento zero absoluto (representando a total falta do atributo). Todas as funções aritméticas podem ser utilizadas aplicadas em cada intervalo do mapeamento, gerando resultados significativos|Tamanho, peso, altura, tempo entre falhas, valores de custos, prazos, esforços, etc.|
|**Absoluta**|Consiste em um tipo especial de escala racional, onde somente são admissíveis multiplicadores unitários, isto é, a medição é realizada por meio da contagem do número (quantidade) de elementos de uma determinada entidade. A grande diferença está no fato que a escala absoluta fixa a unidade de medida, não tem como ser representado por mais de uma unidade de medida|Número de defeitos encontrados no software, número de pessoas trabalhando em uma equipe, número de ocorrências de um determinado tipo etc.|

**Medidas**: Valores propriamente ditos

**Unidade**: Uma medida representa um valor de uma métrica em uma dada unidade.

QUALIDADE ARTIGO

### 5.1 Cobertura de código

<table>
  <tr>
    <td colspan="2"><b>Questão 1.1: O software está com uma cobertura de código aceitável?</b></td>
  </tr>
  <tr>
    <td><b>Objetivo da medição</b></td>
    <td>Verificar a cobertura de código</td>
  </tr>
  <tr>
    <td><b>Entidade</b></td>
    <td>Produto</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Métrica objetiva, direta e externa</td>
  </tr>
  <tr>
    <td><b>Escala da Medição</b></td>
    <td>Racional</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Periodicidade ou Evento</b>​: por sprint</li>
            <li><b>Procedimentos​</b>: Será verificado utilizando uma ferramenta de cobertura de teste chamada coverage ou codeclimate que rodará dentro do software, ela gera um tracking dos arquivos que necessitam de teste. Esse tracking demonstra uma porcentagem para cada arquivo, que indica a cobertura de testes deste.</li>
            <li><b>Armazenamento</b>: ​ Resultados da sprint - Wiki</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Valor aceitavel</b>: Maior que 50% de cobertura de código, a medida a ser tomada caso não alcance é manter o nível de cobertura de código, e se possível aumentar o nível para que este alcance o nível ótimo.</li>
            <li><b>Valor ótimo</b>: Maior que 90% de cobertura de código, a medida a ser tomada caso não alcance é manter o nível de cobertura de código e tentar alcançar o 100%.</li>
            <li><b>Valor preocupante</b>: Menor que 50% de cobertura de código, a medida a ser tomada caso não alcance é priorizar cobertura de testes como um fator crítico na equipe, e focar todos os esforços possíveis a fim de aumentar o nível de cobertura</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Indicadores</b></td>
    <td>O resultado desta métrica será dado em um valor de porcentagem que variará entre 0% e 100%, onde 0% significa que nenhum dos arquivos analisados pela ferramenta foi testado e 100% indica cobertura completa de testes.</td>
  </tr>
  <tr>
    <td><b>Qualidade de Produto de Software</b></td>
    <td>
        <ul>
            <li><b>Dimensão</b>: Segurança e Manutenibilidade na produção e evolução de software</li>
            <li><b>Característica</b>: Segurança</li>
            <li><b>Subcaracterística</b>: Integridade - Verifica a integridade do sistema em relação ao código construído.</li>
            <li><b>Característica</b>​: Manutenibilidade</li>
            <li><b>Subcaracterística</b>: Testabilidade - Verifica se os testes do código construído estão cobrindo as linhas de código necessárias.</li>
        </ul>
    </td>
  </tr>
</table>

### 5.2 Indice GPA

<table>
  <tr>
    <td colspan="2"><b>Questão 1.2 A qualidade do codigo está aceitavel?</b></td>
  </tr>
  <tr>
    <td><b>Objetivo da medição</b></td>
    <td>Verificar o índice de qualidade GPA (Grade Point Avarage) do codeclimate</td>
  </tr>
  <tr>
    <td><b>Entidade</b></td>
    <td>Produto</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Métrica objetiva, direta e interna</td>
  </tr>
  <tr>
    <td><b>Escala da Medição</b></td>
    <td>Ordinal</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Periodicidade ou Evento</b>: por sprint</li>
            <li><b>Procedimentos​</b>: Verificar o índice de qualidade GPA disponibilizado pela ferramenta codeclimate que indicar a qualidade de código total de um repositório.</li>
            <li><b>Armazenamento</b>: ​ Resultados da sprint - Wiki</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Valor aceitavel</b>: Acima de 3.0, refatorar sempre que possível o código até atingir o valor ótimo.</li>
            <li><b>Valor ótimo</b>: 4.0, manter a qualidade do código estável..</li>
            <li><b>Valor preocupante</b>: Abaixo de 3.0, priorizar a refatoração do código com urgência, e focar todos os esforços possíveis a fim de aumentar o GPA.</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Indicadores</b></td>
    <td>O resultado desta métrica será dado em um valor entre 0.0 e 4.0, onde 0.0 significa que o código pode ir para o lixo, 1.0 significa que o código está ruim, 2.0 significa nota que o código está na média, 3.0 o código está bom e 4.0 o código está com uma qualidade excelente.</td>
  </tr>
  <tr>
    <td><b>Qualidade de Produto de Software</b></td>
    <td>
        <ul>
            <li><b>Dimensão</b>: Qualidade interna de código</li>
            <li><b>Característica</b>​: Manutenibilidade</li>
            <li><b>Subcaracterística</b>: Modificabilidade - Verificar a modificabilidade medindo a qualidade interna de código.</li>
            <li><b>Característica</b>: Segurança</li>
            <li><b>Subcaracterística</b>: Integridade - Verifica a integridade do sistema em relação a produção do software</li>
        </ul>
    </td>
  </tr>
</table>

### 5.3 Complexidade ciclomática

<table>
  <tr>
    <td colspan="2"><b>Questão 1.2 A qualidade do codigo está aceitavel?</b></td>
  </tr>
  <tr>
    <td><b>Objetivo da medição</b></td>
    <td>Esta métrica avalia a quantidade de caminhos de execução independentes a partir de um código fonte.</td>
  </tr>
  <tr>
    <td><b>Entidade</b></td>
    <td>Produto</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Métrica objetiva, direta e interna</td>
  </tr>
  <tr>
    <td><b>Escala da Medição</b></td>
    <td>Ordinal</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Periodicidade ou Evento</b>​: por sprint</li>
            <li><b>Procedimentos​</b>: A complexidade ciclomática será avaliada como métrica através da engine Rudon do Code Climate, ela é análisada por arquivo. O Flake8 fornece uma visualização prévia em tempo de desenvolvimento sobre vícios anti-patterns que possam impactar nesta métrica de forma que será necessário utilizar o Flake8 ao final de cada caso de uso, antes de fazer o merge. O Code Climate vem como complemento validador, é através dele que é avaliada a necessidade de refatoração</li>
            <li><b>Armazenamento</b>: ​ Resultados da sprint - Wiki</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Valor aceitavel</b>: B, refatorar sempre que possível o código do arquivo até atingir o valor ótimo.</li>
            <li><b>Valor ótimo</b>: A, manter a qualidade do código do arquivo estável..</li>
            <li><b>Valor preocupante</b>: C, D e F, priorizar a refatoração do código do arquivo com urgência, e focar todos os esforços possíveis a fim de aumenta-lo para o valor ótimo.</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Indicadores</b></td>
    <td>O resultado desta métrica será dado em um valor entre F e A, onde F, D e C significa que a uma complexidade está muito grande, consequentemente gera complexidade computacional custosa podendo refletir em tempo de espera em consultas, B significa que o código do arquivo não está ruim, A significa que o código do arquivo está com uma complexidade baixa o que é excelente.</td>
  </tr>
  <tr>
    <td><b>Qualidade de Produto de Software</b></td>
    <td>
        <ul>
            <li><b>Dimensão</b>: Qualidade interna de código</li>
            <li><b>Característica</b>​: Manutenibilidade</li>
            <li><b>Subcaracterística</b>: Modificabilidade - Verificar a modificabilidade medindo a qualidade interna de código.</li>
            <li><b>Característica</b>​: Segurança</li>
            <li><b>Subcaracterística</b>: Integridade - Verifica a integridade do sistema em relação a produção do software</li>
        </ul>
    </td>
  </tr>
</table>

### 5.4 Churn: Alterações de arquivo

<table>
  <tr>
    <td colspan="2"><b>Questão 1.2 A qualidade do codigo está aceitavel?</b></td>
  </tr>
  <tr>
    <td><b>Objetivo da medição</b></td>
    <td>Esta métrica diz respeito ao número de vezes que um arquivo foi alterado nos últimos 90 dias. Através dela a equipe de gerenciamento se encarrega de identificar pontos do projeto que estão demandando maior trabalho da equipe utilizando como base os arquivos que mudam mais frequentemente avaliando quais são as suas qualidades relativas, em outras palavras, esta métrica fornece base técnica para avaliação empírica do direcionamento de esforços no projeto. Tal métrica é útil para avaliar fragilidades de especificações que podem estar gerando valores altos para esta métrica. Logo ela serve como base para a equipe decidir sobre refatorações em especificações, especialmente arquiteturais.</td>
  </tr>
  <tr>
    <td><b>Entidade</b></td>
    <td>Produto</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Métrica objetiva, direta e interna</td>
  </tr>
  <tr>
    <td><b>Escala da Medição</b></td>
    <td>Nominal</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Periodicidade ou Evento</b>​: por sprint</li>
            <li><b>Procedimentos</b>: A ferramenta codeclimate gera um gráfico chamado Churn onde terá vários pontos coloridos em diferentes posições do gráfico, é nesse gráfico que iremos coletar as informações.</li>
            <li><b>Armazenamento</b>: ​ Resultados da sprint - Wiki</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Valor aceitavel</b>: Amarelo, Avaliar de acordo com disponibilidade de tempo.</li>
            <li><b>Valor ótimo</b>: Verde, aceitar e manter.</li>
            <li><b>Valor preocupante</b>: Vermelho, laranja, avaliar obrigatoriamente</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Indicadores</b></td>
    <td>O resultado desta métrica será dado um gráfico com pontos coloridos separados em posições distintas, os arquivos que tiverem mais a esquerda e abaixo no gráfico terá uma cor normalmente verde a amarela, é um valor de ótimo para aceitavel, o os pontos/arquivos que tiverem a direita e a cima do gráfico téra corers laranja para vermelho que são valores preocupantes que necessitam ser observados. Pode ser útil para identificar churn alto, arquivos de baixa qualidade dentro de um repositório. O eixo x deste gráfico é o churn do arquivo, quanto mais a esquerda, é melhor. O eixo y é a qualidade, plotada pelo custo de remediação (quanto tempo levará para melhorar o arquivo), quanto mais abaixo é melhor.</td>
  </tr>
  <tr>
    <td><b>Qualidade de Produto de Software</b></td>
    <td>
        <ul>
            <li><b>Dimensão</b>: Qualidade interna de código</li>
            <li><b>Característica</b>​: Manutenibilidade</li>
            <li><b>Subcaracterística</b>: Modificabilidade - Verificar a modificabilidade medindo a qualidade interna de código.</li>
            <li><b>Característica</b>: Segurança</li>
            <li><b>Subcaracterística</b>: Integridade - Verifica a integridade do sistema em relação a produção do software</li>
        </ul>
    </td>
  </tr>
</table>

### 5.5 Quantidade de issues

<table>
  <tr>
    <td colspan="2"><b>Questão 1.2 A qualidade do codigo está aceitavel?</b></td>
  </tr>
  <tr>
    <td><b>Objetivo da medição</b></td>
    <td>Verificar a quantidade de issues geradas pela ferramenta de análise estática</td>
  </tr>
  <tr>
    <td><b>Entidade</b></td>
    <td>Produto</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Métrica objetiva, direta e interna</td>
  </tr>
  <tr>
    <td><b>Escala da Medição</b></td>
    <td>Racional</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Periodicidade ou Evento</b>: por sprint</li>
            <li><b>Procedimentos</b>: Verificar a quantidade de issues geradas pela ferramenta de análise estática Code Climate.</li>
            <li><b>Armazenamento</b>: ​ Resultados da sprint - Wiki</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Valor aceitavel</b>: Menor que 100 issues, Refatorar sempre que possível o código até atingir o valor aconselhado.</li>
            <li><b>Valor ótimo</b>: Nenhuma issue, Manter a qualidade do código estável.</li>
            <li><b>Valor preocupante</b>: Maior que 100 issues, Priorizar a refatoração do código com urgência utilizando de preferência folhas de estilo, e focar todos os esforços possíveis a fim de diminuir a quantidade de issues.</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Indicadores</b></td>
    <td>O resultado desta métrica será dado em um valor que é a quantidade de issues que a ferramenta de análise estática de código encontrou, a ferramenta utiliza folhas de estilos normalmente adotadas para padronizar as linguagens, por exemplo a pep8 que é uma folha de estilo para a linguagem python padronizando seu código.</td>
  </tr>
  <tr>
    <td><b>Qualidade de Produto de Software</b></td>
    <td>
        <ul>
            <li><b>Dimensão</b>: Qualidade interna de código</li>
            <li><b>Característica</b>​: Manutenibilidade</li>
            <li><b>Subcaracterística</b>: Modificabilidade - Verificar a modificabilidade medindo a qualidade interna de código.</li>
            <li><b>Característica</b>​: Segurança</li>
            <li><b>Subcaracterística</b>: Integridade - Verifica a integridade do sistema em relação a produção do software</li>
        </ul>
    </td>
  </tr>
</table>

### 5.6 Quadro de conhecimento

<table>
  <tr>
    <td colspan="2"><b>Questão 2.1 A equipe está tendo conhecimento suficiente para desenvolver a aplicação?</b></td>
  </tr>
  <tr>
    <td><b>Objetivo da medição</b></td>
    <td>Verificar o quadro de conhecimento e ver quais técnologias precisa ser estudada com mais intensidade pela equipe de desenvolvimento, fazendo dojos, e tutoriais.</td>
  </tr>
  <tr>
    <td><b>Entidade</b></td>
    <td>Produto</td>
  </tr>
  <tr>
    <td><b>Tipo</b></td>
    <td>Métrica subjetiva, direta e externa</td>
  </tr>
  <tr>
    <td><b>Escala da Medição</b></td>
    <td>Nominal</td>
  </tr>
  <tr>
    <td><b>Coleta</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Periodicidade ou Evento</b>​: por sprint</li>
            <li><b>Procedimentos</b>: Verificar como está o quadro de conhecimento a cada sprint e identificar as tecnologias que os desenvolvedores estão tendo mais dificuldade de aprender.</li>
            <li><b>Armazenamento</b>: ​ Resultados da sprint - Wiki</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Análise</b></td>
    <td>
        <ul>
            <li><b>Responsável</b>: Equipe de Gerência</li>
            <li><b>Valor aceitavel</b>: Rostinho amarelo e sem expressão, Estudar a tecnologia sempre que houver tempo.</li>
            <li><b>Valor ótimo</b>: Rostinho verde e feliz, Tem dominio sobre a tecnologia.</li>
            <li><b>Valor preocupante</b>: Rostinho vermelho e triste, Criar dojos e estudar a tecnologia mais a fundo com a equipe.</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td><b>Indicadores</b></td>
    <td>O resultado desta métrica será dado no quadro de conhecimento, na qual o eixo x será as técnologias empregadas no projeto e o eixo y será o nome dos integrantes da equipe, teŕa três rostos que dirá se o integrante tem dóminio da tecnologia (rosto verde e feliz), está aprendendo e consegue se virar sozinho (rosto amarelo e sem expressão), está tendo dificuldades na tecnologia (rosto vermelho e triste)</td>
  </tr>
  <tr>
    <td><b>Qualidade de Produto de Software</b></td>
    <td>
        <ul>
            <li><b>Dimensão</b>: </li>
            <li><b>Característica</b>​: </li>
            <li><b>Subcaracterística</b>: </li>
        </ul>
    </td>
  </tr>
</table>

<a name="rastreabilidade" /></a>
## 6. Rastreabilidade

Junto com o processo de GQM que foi o paradigma que norteou a equipe durante as fases de concepção e planejamento do projeto, a rastreabilidade seguiu com a visão, onde a definição do plano seguiu no formato ​ top-down ​ de objetivos, questões e métricas, então foi elaborado uma matriz de rastreabilidade que auxiliará a interpretação dos dados coletados, este que se dá na forma de ​ bottom-up ​ para melhor percepção dos resultados gerados pela medição. No topo da matriz estão os objetivos, abaixo são mostradas as questões e na sua base são apresentadas as métricas abstraídas. Lembrando que cada métrica está conectada a questão que deu origem a ela, e as matrizes estão organizadas por objetivo.

![rastreabilidade](https://user-images.githubusercontent.com/14116020/27944268-2f4f06f0-62bc-11e7-9652-8edb1ba800a9.png)


<table>
  <tr>
    <th>Objetivos</th>
    <th>Questões</th>
    <th>Métricas</th>
  </tr>
  <tr>
    <td rowspan="5">O1: A qualidade de código</td>
    <td>Q1.1 O software está com uma cobertura de código aceitável?</td>
    <td>M1.1.1 Cobertura de Testes</td>
  </tr>
  <tr>
    <td rowspan="4">Q1.2 A qualidade do codigo está aceitavel?</td>
    <td>M1.2.1 Indice de qualidade GPA</td>
  </tr>
  <tr>
    <td>M1.2.2 Complexidade Ciclomática dos arquivos</td>
  </tr>
  <tr>
    <td>M1.2.3 Quantidade de issues geradas pela ferramenta de análise estática</td>
  </tr>
  <tr>    
    <td>M1.2.4 Churn: Alterações de arquivo</td>
  </tr>
  <tr>
    <td>O2: O conhecimento da equipe.</td>
    <td>Q2.1 A equipe está tendo conhecimento suficiente para desenvolver a aplicação?</td>
    <td>M2.1.1 Quadro de conhecimento</td>
  </tr>
</table>

<a name="criterios" /></a>
## 7. Critérios de Qualidade

### 7.1 Qualidade de código

O [PEP8 - Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/) estabelece padrões de codificação que devem ser utilizados na implementação do software. A partir do PEP8 foi desenvolvido a Folha de estilo que visa aplicar uniformidade na escrita de código buscando melhorar a qualidade do mesmo em termos de legibilidade e manutenabilidade. Nela constam parâmetros tais como espaçamentos, linhas em branco, nomes de funções, variáveis e afins, e pequenas técnicas simplistas que visam impactar em um código mais eficaz através da identificação de anti-patterns.

### 7.2 Integração Contínua

É uma prática de integração frequente das diversas partes de código de forma a evitar precocemente diversos problemas que possam surgir em uma integração de código tardia. O desenvolvimento do projeto contará com auxílio da ferramenta Travis CI para integração contínua de código.

O Travis apresenta um dashboard com todas as builds feitas. As builds são feitas toda vez que há um novo commit no repositório do projeto na branch dev, o travis irá travar qualquer pull request que não passe na build, testes e que esteja com a qualidade de código ruim.

### 7.3 Usabilidade

O framework Bootstrap será utilizado visando melhorar a experiência de usuário e implementar responsividade nas telas do sistema. Serão feitos protótipos de alta fidelidade e validados com o cliente antes da construção da interface, para que as mesmas sigam o protótipo aprovado pelo cliente sendo ele reutilizavel.

Utilizar de algums ferramentas de UX para que o software possa ter uma boa aceitação no meio social, técnicas com 360 view entre outras...

<a name="ferramentas" /></a>
## 8. Ferramentas Utilizadas

* [Travis CI](https://travis-ci.org/) - Integração contínua.

* [Flake8](https://pypi.python.org/pypi/flake8/) - Adequação a folha de estilo; Análise estática; Prevenção de impacto em Complexidade Ciclomática.

* [Coveralls](https://coveralls.io/) - Contabilidade de cobertura de testes.

* [Selenium](http://www.seleniumhq.org/) - Testes de aceitação automatizados.

* [Code Climate](https://codeclimate.com/) - Avaliação das métricas de complexidade ciclomática e Churn.

* [Bootstrap](http://getbootstrap.com/) - Framework para implementação de interface de usuário responsiva e melhoria da experiência de usuário como um todo.

* [HTML/CSS](https://www.w3schools.com/) - Ferramenta para criação do protótipos de alta fidelidade que será usado no sistema também.

<a name="controle" /></a>
## 5. Monitoramento e Controle da Qualidade

* **Documentação**: A equipe de gerência de projeto deverão realizar uma leitura minuciosa dos planos de gerenciamento após tais serem elaborados, de forma a elucidar eventuais falhas ou melhorias aplicáveis.

* **Métricas**: Ao final de cada iteração da fases de construção e transição realizar a coleta das métricas estabelecidas e avaliar se os padrões de qualidade estão sendo atendidos. Caso não estejam, a equipe deverá tentar alocar tempo para refatoração do código de acordo com os indicadores das métricas, essas métricas serão apresentadas a equipe de desenvolvimento sempre nas retrospectiva da sprint.

* **Folha de estilo**: Ao final de cada caso de uso, um desenvolvedor deverá fazer uso da ferramenta Flake8 para checar eventuais incoerências com a folha de estilo identificadas durante o desenvolvimento. Dessa forma, a integração do novo código será aceita somente após a validação com o Flake8.

* **Usabilidade**: Os desenvolvedores deverão se ater previamente a responsividade das telas, conforme requisito não funcional de usabilidade especificado. Ao final de cada iteração serão realizadas rotinas de verificação de responsividade das telas e facilidade de uso.
