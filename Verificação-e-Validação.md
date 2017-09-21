# Plano de gerenciamento de verificação e validação (Plano de teste)

## Histórico de versões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|07/09/2017|0.1.0|Iniciando documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|21/09/2017|0.1.0|inserindo ambiente|[Victor Arnaud](https://github.com/VictorArnaud)|

## Sumário

1. <a href="#introducao">Introdução.</a>
1. <a href="#niveis">Níveis de teste.</a>
1. <a href="#tipos">Tipos de teste.</a>
1. <a href="#recursos">Recursos necessários.</a>
1. <a href="#ambiente">Ambiente de testes.</a>
1. <a href="#produtos">Produtos gerados.</a>

<a name="introducao" /></a>
## 1. Introdução

Este documento relaciona os casos de teste a serem testados, os estágios de testes, tipos de testes, os recursos humanos necessários, bem como os produtos que serão gerados.

<a name="niveis" /></a>
## 2. Níveis de teste

Definem o momento do ciclo de vida do software em que são realizados testes.

Os testes são realizada em cada iteração do ciclo de vida do software.

* **Teste de Integração**: são realizados para verificar basicamente se as unidades testadas de forma individual executam corretamente quando colocadas juntas, isto é, quando integradas.
 
* **Teste de Aceitação ou Homologação**: são os testes finais de execução do sistema, realizados pelos usuários, visando verificar se a solução atende aos objetivos do negócio e a seus requisitos, no que diz respeito à funcionalidade e usabilidade, antes da utilização no ambiente de produção. 

<a name="tipos" /></a>
## 3. Tipos de testes

Segue abaixo os tipos de testes a serem aplicados ao projeto.

* **Configuração**: verifica se o software está apto a rodar em diferentes versões ou configurações de ambientes (hardware e software), como, por exemplo, em diferentes browsers.

* **Funcional**: Grupos de testes que avaliam se o que foi especificado foi implementado.

* **Integridade de dados**: verificar se os dados do sistema foram incluídos, alterados, excluídos e pesquisados corretamente no banco de dados. Além de validar conteúdos de campos.

* **Usabilidade**: verificam o nível de facilidade de uso do software pelos usuários.

<a name="recursos" /></a>
## 4. Recursos necessários

#### 4.1 Recursos Humanos

* Os testes serão automatizados, logo apenas o documento de caso de teste é feitos manualmente.

#### 4.2 Recursos Computacionais

* Os testes automatizados serão feitos utilizando uma ferramenta chamada pytest, que irá automatizar a execução dos mesmos.

<a name="recursos" /></a>
## 5. Ambiente de teste

#### 5.1 Ambiente

* Os testes serão automatizados, logo apenas o documento de caso de teste é feitos manualmente.

#### 5.2 Massa de dados

* Os testes automatizados serão feitos utilizando uma ferramenta chamada pytest, que irá automatizar a execução dos mesmos.

<a name="produtos" /></a>
## 6. Produtos gerados
Defina como será obtida a massa de dados a serem usados nos testes

* **Documento de casos de teste**: são os roteiros de execução dos testes, usado para a criação dos testes no ambiente de teste automatizado.