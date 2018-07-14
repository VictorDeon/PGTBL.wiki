# Plano de gerenciamento de configuração de software

## Histórico de versões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|04/07/2017|0.1.0|Iniciando documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|04/07/2017|1.0.0|Finalizando a primeira versão do documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|05/07/2017|1.1.0|Adicionando o estilo dos commits na política de branchs|[Victor Arnaud](https://github.com/VictorArnaud)|
|31/07/2017|1.2.0|Configuração do ambiente de desenvolvimento|[Victor Arnaud](https://github.com/VictorArnaud)|

## Sumário

1. <a href="#objetivos">Objetivos.</a>
1. <a href="#pratica">Práticas de Gerência de Configuração Adotadas.</a>
1. <a href="#ferramentas">Ferramentas Utilizadas.</a>
1. <a href="#branchs">Política de branches.</a>
1. <a href="#devops">Pipeline de Devops.</a>
1. <a href="#dev">Configuração do ambiente de desenvolvimento.</a>

<a name="objetivos"></a>
## 1. Objetivos

Neste documento serão abordados os tópicos relacionados à gerência e configuração da aplicação a ser implementada. Além da política de branches a ser utilizada, serão explanados abaixo informações sobre as ferramentas a serem utilizadas tanto para o versionamento do código quanto para a integração contínua e deploy do projeto.

<a name="pratica"></a>
## 2. Práticas de Gerência de Configuração Adotadas

A principal prática de gerenciamento e configuração de software que será utilizada no decorrer do projeto será a integração contínua. A integração contínua é uma prática que tem como objetivo integrar versões implementadas do software de maneira frequente. Este processo de integração consiste de uma verificação automatizada das funcionalidades implementadas (utilizando os testes realizados para fazer esta verificação).

Ocorrendo essa integração frequente, é possível visualizar problemas na integração das funcionalidades do software de forma mais rápida, sendo possível consertar esses erros o mais cedo possível.

<a name="ferramentas"></a>
## 3. Ferramentas Utilizadas

|Ferramenta|Descrição|
|:--------:|:--------|
|Git|Ferramenta utilizada para o controle e versionamento do código|
|GitHub|Plataforma onde será hospedado o repositório do código da aplicação|
|Zenhub|Plugin para criação do kanban de projeto, e outras ferramentas agil no github|
|Travis CI|Ferramenta responsável por realizar a integração contínua das funcionalidades realizadas|
|Codacy|Ferramenta para cobertura de testes e análise estática de código, usado para coletar métricas e melhorar a qualidade do código|
|Vagrant e Docker|Ferramentas responsáveis por criar um ambientes de desenvolvimento e produção|
|Ansible|Automatização dos ambientes acima.|
|GULP|Ferramenta para automatização de build do frontend|
|LESS|Pré processador de CSS, deixa o css mais organizado e limpo para manutenção|

<a name="branchs"></a>
## 4. Política de branches

![Política de branchs](https://cloud.githubusercontent.com/assets/14116020/21487025/bcc38f2c-cba6-11e6-9447-f392a31a2b2d.png)

A política de branches que será utilizada no decorrer do projeto seguirá o modelo descrito na imagem acima: para cada funcionalidade a ser implementada será criada uma branch a partir da branch devel, que estará em constante atualização com a branch master e vice versa.

Assim que cada funcionalidade for completada, será aberto um pull request (feito pela equipe de desenvolvimento) da branch correspondente à funcionalidade para a branch devel, para que esta seja aprovada.

O servidor de integração contínua estará funcionando em cima da branch master e devel. Ao fim de cada release, será realizado um rebase da branch devel para a branch master e então será realizado o processo de integração contínua do projeto. Tanto a branch master como a devel estarão em constante atualização, para que as próximas funcionalidades a serem implementadas tenham sempre o projeto mais atualizado possível.

### 4.1 Estilo das branches

As branches deverão ser nomeadas de acordo com a issue e sua descrição, seguindo o formato: `issue_<número-da-issue>_nome_descritivo_em_ingles`. Exemplo: `US02_notification`.

### 4.2 Estilo dos commits

Os commits deverão ser feitos em inglês, referenciando a issue de trabalho e o par da dupla responsável se tiver.  

Exemplo:
 
```
Creating a simple user CRUD.

Issue #03
    
Signed-off-by: Luan Guimarães <livreluan@gmail.com>
Signed-off-by: Victor Arnaud <victorhad@gmail.com>
```

### 4.3 Politica de pull request

Para que o "Pull Request" das funcionalidades seja devidamente aceito, esta deve estar devidamente testada e conforme os padrões de commit e estilo de código. Além disso, a build da Integração Contínua deve estar "passando" para tal funcionalidade.

<a name="devops"></a>
## 5. Pipeline de Devops

![devops_tbl](https://user-images.githubusercontent.com/14116020/42727480-e2b04d30-877d-11e8-9c8b-94efbe3be94e.png)

<a name="dev"></a>
## 6. Configuração do ambiente de desenvolvimento

Execute o comando:

```
docker-compose up -d
```

Obs: Se der erro tente com o **sudo** na frente do comando.