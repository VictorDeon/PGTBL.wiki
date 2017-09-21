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

Este documento relaciona os casos de teste a serem testados, os níveis de testes, tipos de testes, os recursos necessários, ambiente e produtos gerados.

<a name="niveis" /></a>
## 2. Níveis de teste

Definem o momento do ciclo de vida do software em que são realizados testes.

Testes realizada em cada iteração do ciclo de vida do software.

* **Teste de unidade** Testa uma única unidade do sistema, normalmente na orientação a objeto são as classes ou modelos. Ele a testa de maneira isolada geralmente simulando as prováveis dependências que aquela unidade tem.

* **Teste de Integração**: É aquele que testa a integração entre duas partes do seu sistema. Os testes das controladora, por exemplo, onde seu teste vai até o banco de dados, é um teste de integração. Afinal, você está testando a integração do seu sistema com o sistema externo, que é o banco de dados. Testes que garantem que suas classes comunicam-se bem com serviços web, escrevem arquivos texto, ou mesmo mandam mensagens via socket são considerados testes de integração, diferente do teste de sistem que é o funcionamento do sistema como um todo, com todas as unidades trabalhando juntas.
 
Teste realizado a cada release do software

* **Teste de Aceitação ou Homologação**: são os testes finais de execução do sistema, realizados pelos usuários, visando verificar se a solução atende aos objetivos do negócio e a seus requisitos, no que diz respeito à funcionalidade e usabilidade, antes da utilização no ambiente de produção. 

<a name="tipos" /></a>
## 3. Tipos de testes

Segue abaixo os tipos de testes a serem aplicados ao projeto.

* **Funcional**: Grupos de testes que avaliam se o que foi especificado foi implementado.

* **Integridade de dados**: Verificar se os dados do sistema foram incluídos, alterados, excluídos e pesquisados corretamente no banco de dados. Além de validar conteúdos de campos.

* **Usabilidade**: Verificam o nível de facilidade de uso do software pelos usuários.

<a name="recursos" /></a>
## 4. Recursos necessários

#### 4.1 Recursos Humanos

MOTIVO DEFINIR
* Os testes serão automatizados, logo apenas o documento de caso de teste é feitos manualmente.

#### 4.2 Recursos Computacionais

MOTIVO DEFINIR
* Os testes automatizados serão feitos utilizando uma ferramenta chamada pytest para os teste de requisitos funcionais, que irá automatizar a execução dos mesmos.

* Para os requisitos não funcionais, também serão automatizados através da ferramenta codacy.

#### 4.3 Métodos utilizados

FAZER
Caixa preta, branca, particionamento de equivalencia, valor limite, ....

<a name="recursos" /></a>
## 5. Ambiente de teste

#### 5.1 Ambiente

* Quais serão os ambientes onde os testes deverão ser feitos (definir e justificar). 

#### 5.2 Massa de dados

* Defina como será obtida a massa de dados a serem usados nos testes

<a name="produtos" /></a>
## 6. Produtos gerados

* **Documento de casos de teste**: são os roteiros de execução dos testes, usado para a criação dos testes no ambiente de teste automatizado.