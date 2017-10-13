# Plano de gerenciamento de verificação e validação

## Histórico de versões

|Data|Versão|Descrição|Responsavel|
|:--:|:----:|:--------|:----------|
|10/10/2017|0.1.0|Iniciando documento|[Victor Arnaud](https://github.com/VictorArnaud)|
|13/10/2017|0.1.0|inserindo ambiente|[Victor Arnaud](https://github.com/VictorArnaud)|

## Sumário

1. <a href="#introducao">Introdução.</a>
1. <a href="#verificacao">Verificação.</a>
1. <a href="#validacao">Validação.</a>
1. <a href="#estaticas">Técnicas Estáticas.</a>
1. <a href="#dinamicas">Técnicas Dinâmicas.</a>

<a name="introducao"></a>
## 1. Introdução

Falar sobre o que é o plano de VeV e seus objetivos.

Definir ambos os conceitos Verificação e Validação.

<a name="verificacao"></a>
## 2. Verificação

Referencial teorico sobre verificação.

### 2.1 Verificação no contexto MPS.Br

Verificação no contexto do MPS.Br

### 2.2 Processo de verificação

Processo de verificação

<a name="validacao"></a>
## 3. Validação

Referencial teorico sobre validação

### 3.1 Validação no contexto do MPS.Br

Validação no contexto do MPS.Br

### 3.2 Processo de validação

Processo de verificação

<a name="estaticas"></a>
## 4. Técnicas estáticas

Contexto sobre as técnicas estáticas que serão aplicadas (Pair Review) e como serão aplicadas

<a name="dinamicas"></a>
## 5. Técnicas dinâmicas (plano de teste)

### 5.1 Introdução

Testes têm como objetivo verificar dinamicamente o comportamento de um programa, usando um conjunto de casos de teste adequadamente selecionados, em relação ao seu comportamento esperado [IEEE, 2004].

Este documento tem como objetivo dar a base para a criação dos casos de teste, definindo conceitos e estabelecendo ferramentas para a criação e execução dos casos de teste. Entre os conceitos temos: níveis de testes, tipos de testes, os recursos necessários e o ambiente.

## 5.2 Níveis de teste

Definem o momento do ciclo de vida do software em que são realizados testes.

* **Teste de unidade**: Cada unidade do programa é testada, isolada das demais unidades. Esse teste, conhecido como teste de unidade, verifica se a unidade funciona de forma adequada aos tipos de entrada esperados. Normalmente na orientação a objeto são as classes ou modelos. Ele a testa de maneira isolada geralmente simulando as prováveis dependências que aquela unidade tem.

* **Teste de Integração**: Quando todas as unidades já tiverem sido testadas, a próxima fase é realizar o teste de integração, para assegurar que as interfaces entre as unidades foram definidas e tratadas adequadamente. É aquele que testa a integração entre duas partes do seu sistema. Os testes das controladora, por exemplo, onde seu teste vai até o banco de dados, é um teste de integração. Afinal, você está testando a integração do seu sistema com o sistema externo, que é o banco de dados. Testes que garantem que suas classes comunicam-se bem com serviços web, escrevem arquivos texto, ou mesmo mandam mensagens via socket são considerados testes de integração.

* **Teste de Sistema**: Funcionamento do sistema como um todo, com todas as unidades trabalhando juntas. De acordo com o MPS.BR o teste do sistema envolve: teste funcional (verifica se o sistema integrado realiza as funções especificadas nos requisitos); teste de desempenho (avalia como o sistema se comporta em relação aos requisitos não-funcionais especificados, tais como tempo de resposta, uso do processador, segurança, dentre outros); teste de aceitação (Verificar a iteração de um usuário com o software, documentação do usuário, treinamento e etc); e teste de instalação (São testes de scripts de instalação para verificar se o software é instalado sem nenhum problema no host dos clientes).

## 5.3 Tipos de testes

Segue abaixo os tipos de testes a serem aplicados ao projeto.

* **Funcional**: Teste baseado em requisitos funcionais, ou seja, funcionalidades do software.

* **Não funcional**: Teste baseado em requisitos não funcionais, no caso, qualidade de código.

Ambos os testes serão automatizados utilizando as ferramentas descritas na [sessão 4.2](#automatizado)

## 5.4 Recursos necessários e Técnicas

Técnica é o processo que vai assegurar perfeito funcionamento de alguns aspectos de software ou de sua unidade.

## 5.4.1 Técnicas

* **Caixa preta**: aborda o software de um ponto de vista macroscópico e estabelece os requisitos de teste a partir da especificação do produto. Esse teste é baseado na analise funcional do software ele garante que os requisitos funcionem conforme o especificado, ele não se preocupa na forma como ele foi implementado, é inseridos alguns dados e espera-se na saída o resultado de como foi projetado os requisitos. Tal tipo de teste é indicado para detectar erros de interface, de comportamento e/ou desempenho, podendo ser aplicada em todas as fases de testes (unidade, integração, sistema e aceitação). Esta técnica também é chamada de “comportamental” ou “funcional”;

* **Caixa branca**: estabelece os requisitos de teste com base na implementação do código. Esse teste tem por objetivo testar o código fonte e elaborando casos de teste que cubram as funcionalidades do componente de software, ele testa cada linha de código possível, testar os fluxos básicos e os alternativos. Esta técnica também é chamada de “caixa-de-vidro” ou “estrutural”;

* **Particionamento de equivalência**: É uma técnica que agrupa e otimiza casos de testes, afim de fazer a maior cobertura possível do sistema, é uma técnica caixa preta. Ela propõe a separação das possíveis entradas em categorias diferentes. O objetivo dessa técnica é eliminar os casos de testes redundante, por exemplo, valores entre 1990 e 2000, podemos pegar um único representante para todos esses casos, 1993 por exemplo e pegamos representantes para dados invalidos, como dados negativos ou fora do intervalor proposto, por exemplo, -10, 1980, 2001 e etc... Os casos de teste devem ser construídos a partir das partições criadas.

* **Análise de valor limite**: Também é uma técnica caixa preta que visa identificar o comportamento nos limites de uma partição de equivalência, ou seja, seus máximus e mínimus, que é onde existe maior probabilidade de estar incorreto. Os limites são áreas onde testes estão mais propensos a indicar defeitos. Análise do valor limite pode ser aplicada em todos os níveis de teste. Por exemplo, os valores limites de 1900 a 2004 são 1899, 1900, 2004, 2005. Ela complementa o particionamento de equivalência.

<a name="automatizado"></a>
## 5.4.2 Ferramentas

|Ferramenta|Definição|Aplicação|
|----------|---------|---------|
|Pytest|O pytest é uma ferramenta que automatiza testes unitários, de integração e de sistema|Requisitos funcionais|
|Codacy|Codacy é uma ferramenta de análise estática de código|Requisitos não funcionais de qualidade de código|

## 5.5 Ambiente de teste

É uma organização específica de configurações de hardware, software e ambiente associadas necessárias à condução de testes precisos que permitam a avaliação dos Itens de Teste-alvo.

* **Ambiente de desenvolvimento**: é o ambiente que os desenvolvedores utilizam para construir o software, pode ser a sua máquina ou uma máquina virtual que você utilize para programar, normalmente executam teste unitarios e de integração.

* **Ambiente de teste**: Normalmente utilizado para testar novas versões do produto, é uma infra-estrutura de testes integrados na qual versões estáveis dos componentes ou rotinas comuns em desenvolvimento ou não são instaladas e testadas. Por exemplo, ao atualizar um componente é necessário ter uma idéia do impacto desta alteração nos produtos dela dependentes.

* **Ambiente de homologação**: É uma replica do ambiente de produção, seu objetivo é oferecer aos futuros usuários do sistema a possibilidade de testar as funcionalidades dos novos produtos de desenvolvimento e encontrar possíveis incorreções de resultados ou comportamentos, usado para testes de performace, estresse e de aceitação, entre outros. Devem esta sob a gestão da equipe de gestão e suporte, os desenvolvedores não devem possuis acesso previlegiado a esse ambiente, isso permite com que os desenvolvedores possar ter a mesma experiência dos usuários finais.

* **Ambiente de produção**: É onde os usuários finais acessarão o software, normalmente é um host na nuvem, como a AWS, Digital Ocean entre outros.

|Nível de teste|Volume de dados|Origem dos dados|Ambiente|
|--------------|---------------|----------------|--------|
|Teste Unitário|Volume pequeno|Criação manual|Ambiente de desenvolvimento|
|Teste de Integração|Volume pequeno|Criação manual|Ambiente de desenvolvimento e Ambiente de teste|
|Teste de Sistema|Volume grande|Criação automatica, dados reais|Ambiente de teste|
|Teste de Aceitação|Volume grande|Criação manual, dados reais|Ambiente de homologação|

Os testes deverão ser feitos utilizando máquinas virtuais para simular os ambientes.

## 5.6 Produtos gerados

* **Documento de casos de teste**: são os roteiros de execução dos testes, usado para a criação dos testes no ambiente de teste automatizado.

