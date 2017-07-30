## 1 Objetivos

O objetivo desse tópico é apresentar e detalhar a arquitetura que será utilizada na plataforma TBL. Dessa maneira, visa-se atingir um entendimento mútuo entre os desenvolvedores do projeto, de forma que seja entendida a estrutura utilizada para desenvolver o software, além das consequências que a escolha de tal arquitetura implica.

Este tópico visa estabelecer de forma clara as especificidades sobre as decisões arquiteturais para que as consequências diminuam os riscos e que qualquer pessoa consiga evoluir e manter o software. O desenvolvedor que ler esse documento obterá uma visão geral de como esse software está estruturado.

## 2 Representação Arquitetural

A arquitetura utilizada no projeto será o estilo arquitetural **cliente servidor**.

### 2.1 Cliente

A camada cliente será nosso [Frontend](https://github.com/TeamBasedLearning/Frontend) implementado utilizando o framework [Angular4](https://angular.io/) da google e utilizando o framework [Bootstrap](http://getbootstrap.com/) criando pelo twitter para melhorar o layout das aplicações.

#### 2.1.1 Pacotes Significativos do Ponto de Vista da Arquitetura

![frontend_package](https://user-images.githubusercontent.com/14116020/27895828-fde3491c-61eb-11e7-8be9-d3725dd6a2ad.png)

Os pacotes do frontend significativos estão dentro da pasta src/app e são:

* **app.component**: É o componente principal do app, o angular é _single page aplication_ ou _SPA_, logo ele precisa do component que irá ser sua página principal.
* **app.module**: Aqui vai ser a comunicação entre os módulos ou apps do angular, podendo liberar a visualização para outros apps ou deixar privado entre outros recursos, ele que monta o aplicativo e seus componentes, cada app irá ter seu módulo e o módulo global iŕa juntar tudo.
* **main**: É o ponto de entrada principal do seu aplicativo, na qual irá compilar o aplicativo.
* **app.routes**: É onde é mapeado as rotas do aplicativo, o angular é SPA, logo ele irá carregar uma única vez todo o css e etc..
* **Components**: na pasta principal é inserido os componentes globais do sistema, como botão, formulários e etc...
* **pipes**: são como se fosse helpers ou filtros que serão utilizados em variáveis de template com o caracter | ele ajuda a fazer algo, como filtrar um campo, e etc...
* **services**: É como se fosse as controllers do mvc, ela é responsável pela comunicação dos componentes com a API
* **components do app1 e app2**: são os componentes de um determinado app ou módulo
* **app.config**: Aqui ficam algumas variáveis globais para o componente usar, por exemplo, a rota da API, ou alguma string e etc...

### 2.2 Servidor

A camada de servidor será nosso [Backend](https://github.com/TeamBasedLearning/Backend), será implementado utilizando o framework [Django](https://www.djangoproject.com/) na versão 1.11 que no momento é a mais atual, porém usaremos o [Django Rest Framework](http://www.django-rest-framework.org/) que é um conjunto de ferramentas poderoso e flexível para a construção de APIs da Web criadas com o Django, essa API será a comunicação entre o cliente e o servidor, na qual o servidor irá criá-lo e o cliente irá consumi-lo.

#### 2.2.1 Pacotes Significativos do Ponto de Vista da Arquitetura

![backend_package](https://user-images.githubusercontent.com/14116020/28756659-0bc58d4a-7549-11e7-823e-0532df6f953e.png)

Os pacotes dos apps:

* **model**: faz interface com o banco de dados, é responsável por leitura, validação e escrita de dados no banco de dados.
* **view**: contém a camada lógica do sistema e a comunicação com a API por meio de rotas.
* **serializers**: contém a transformação dos dados da model em objetos serializáveis pela API, no caso JSON
* **urls**: São as rotas onde ficará disponível cada modela da API no navegador
* **admin**: contém a instância da modelo que fará parte do sistema de administração do django, lá pode-se fazer CRUD das models.
* **app**: arquivo que contém informações da aplicação do django.
* **tests**: contém os testes unitários feitos no sistema.
* **__init__**: É o arquivo que define que sua pasta é um pacote python.
* **migrations**: pasta com todas as migrações das modelos para o banco, são os SQLs.
* **locale**: Pasta que irá ter toda a tradução do software para pt-BR.
* **permissions**: Arquivo de implementação de permissões do aplicativo.

Os pacotes do projeto settings:

* **settings**: São as configurações gerais do software com implementação para produção.
* **local_settings**: São configurações do software para ambiente de desenvolvimento, sobrescrevendo algumas configurações do settings quando usando para desenvolvimento.
* **urls**: Arquivo que terá o mapeamento de rotas de todo o projeto com todas as aplicações.
* **wsgi**: Arquivo usado para deploy do projeto.

Os pacotes gerais do projeto tbl:

* **Vagrantfile**: Arquivo que gerencia a máquina virtual de desenvolvimento, criado para desenvolvedores que queiram desenvolver em sistemas operacionais diferentes do Linux, como Windows ou Mac, precisa ter o [Vagrant](https://www.vagrantup.com/docs/installation/) instalado.
* **Dockerfile**: Arquivo que gerencia o container de deploy da aplicação tbl.
* **docker-compose**: Arquivo que gerencia todos os containers de deploy da aplicação.
* **.travis**: Arquivo que gerencia a entrega continua da aplicação através da ferramenta Travis CI no github.
* **conftest**: Arquivo que faz o django utilizar o pytest para rodar seus testes.
* **Makefile**: Arquivo de atalhos para comandos muito usados pelos desenvolvedores.
* **requirements**: Arquivos para instalar dependências da aplicação através do comando ```pip3 install -r requirements.txt``` para ambiente de deploy e ```pip3 install -r requirements-dev.txt``` para ambiente de desenvolvimento.
* **manage**: Arquivo de configuração geral do django.

### 2.3 Modelo

![arquitetura](https://user-images.githubusercontent.com/14116020/27890244-cdb9fd22-61c7-11e7-9b1d-2c3f2827e531.png)

## 3 Qualidade

A arquitetura utilizada no sistema afeta diretamente sua capacidade de manutenção, facilitando-a, já que sua implementação estará devidamente organizada, separando o que é lógica de negócio, ou backend, do que é interface, frontend.
