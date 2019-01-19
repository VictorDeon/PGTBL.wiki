# Processo de medição GQM

## Planejamento e Build

![pontos planejados x pontos concluidos](https://user-images.githubusercontent.com/14116020/51421748-3d561800-1b8a-11e9-888e-1c42d133b78a.png)

![img](https://user-images.githubusercontent.com/14116020/51421674-d84df280-1b88-11e9-8832-9000ead39ff1.png)

**Resultado**: Como podemos ver, a build está funcionando perfeitamente e foi executado todos os pontos definidos no planejamento do projeto.

## Objetivo 01: A qualidade de código

### Questão 01: A qualidade do código está aceitável?

#### 1. Índice de qualidade (Certification)

O resultado desta métrica será dado em um índice entre F e A, onde F significa que o código está horrível, D significa que o código está ruim, C significa nota que o código está na média, B o código está bom e A o código está com uma qualidade excelente.

**Procedimentos**​: Verificar o índice de qualidade disponibilizado pela ferramenta codacy que indica a qualidade de código total de um projeto.

![pj](https://user-images.githubusercontent.com/14116020/51421112-a6d12900-1b80-11e9-8e87-97ef08b1ee0e.png)

**Análise**:

* **Valor aceitável**: B e C, refatorar sempre que possível o código até atingir o valor ótimo.
* **Valor ótimo**: A, manter a qualidade do código estável.
* **Valor preocupante**: D e F, priorizar a refatoração do código com urgência, e focar todos os esforços possíveis a fim de aumentar esse índice.

**Resultado**: A qualidade do código sempre se manteve estável em nível ótimo.

#### 2. Quantidade de issues geradas pela ferramenta de análise estática.

O resultado desta métrica será dado pela quantidade de issues que a ferramenta de análise estática de código encontrou, a ferramenta utiliza folhas de estilos normalmente adotadas para padronizar as linguagens, por exemplo a pep8 que é uma folha de estilo para a linguagem python padronizando seu código. Além disso cada issue é separado em categorias, entre elas as mais importantes são Style, Error Prone, Unused code, security.

**Procedimentos**: Verificar a quantidade de issues por categoria geradas pela ferramenta de análise estática Codacy e o nível de gravidade de cada uma.

![issues por categoria](https://user-images.githubusercontent.com/14116020/51421749-3fb87200-1b8a-11e9-9b84-07b0192f9e9c.png)

**Análise**:

* **Valor aceitável**: Menos de 50 issues, Refatorar sempre que possível o código até atingir o valor ótimo.

* **Valor ótimo**: Nenhuma issue, Manter a qualidade do código estável.

* **Valor preocupante**: Mais que 50 issues, Priorizar a refatoração do código com urgência utilizando de preferência folhas de estilo, e focar todos os esforços possíveis a fim de diminuir a quantidade de issues.

**Resultado**: Tivemos ao final do projeto apenas 40 Issues divididas em suas categorias, o que de acordo com a métrica é um valor aceitável.

#### 3. Complexidade ciclomática

O resultado desta métrica é realizado por meio de porcentagens, complexidade entre 0% e 20%, é um valor de ótimo para aceitável, complexidades acima de 20%, gera complexidade computacional custosa podendo refletir em tempo de espera em consultas.

**Procedimentos**: Na nova versão do Codacy a complexidade ciclomática do projeto vem em porcentagem.

![complexidade ciclomatica](https://user-images.githubusercontent.com/14116020/51421715-a7ba8880-1b89-11e9-9745-4718d3e06215.png)

**Análise**:

* **Valor aceitável**: Complexidade entre 5% a 20%, refatorar sempre que possível o código até atingir o valor ótimo.

* **Valor ótimo**: Complexidade abaixo de 5%, manter a qualidade do código estável.

* **Valor preocupante**: Complexidade acima de 20%, priorizar a refatoração do código com urgência, e focar todos os esforços possíveis a fim de aumentá-lo para o valor ótimo.

**Resultado**: Como podemos observar a complexidade ficou em torno de 10%, ou seja, está com um valor de aceitável para ótimo.

### Questão 02: O software está com uma cobertura de código aceitável?

#### 1. Cobertura de Testes

O resultado desta métrica será dado em um valor de porcentagem que variará entre 0% e 100%, onde 0% significa que nenhum dos arquivos analisados pela ferramenta foi testado e 100% indica que todas as linhas de códigos forám testadas, mas não quer dizer que há uma cobertura completa de testes do software, ou seja, que testa todos os possíveis casos.

**Procedimentos**​: Foi verificado utilizando uma ferramenta de cobertura de teste chamada Codacy que rodará dentro do software, ela gera um tracking dos arquivos que necessitam de teste. Esse tracking demonstra uma porcentagem para cada arquivo, que indica a cobertura de testes deste e além disso indica a porcentagem total de cobertura do projeto.

![cobertura de teste](https://user-images.githubusercontent.com/14116020/51421628-e4858000-1b87-11e9-8962-a1914155d69c.png)

**Análise**:

* **Valor aceitável**: Maior que 50% de cobertura de código, a medida a ser tomada é manter o nível de cobertura, e se possível aumentar o nível para que este alcance o valor ótimo.

* **Valor ótimo**: Maior que 90% de cobertura de código, a medida a ser tomada é manter o nível de cobertura e tentar alcançar o 100%.

* **Valor preocupante**: Menor que 50% de cobertura de código, a medida a ser tomada é priorizar cobertura de testes como um fator crítico na equipe, e focar todos os esforços possíveis a fim de aumentar o nível de cobertura

**Resultado**: Cobertura de código final é de 80% ou seja um valor aceitável. Com isso podemos concluir que a qualidade do código está boa.

## Objetivo 02: O conhecimento da equipe

### Questão 01: A equipe está tendo conhecimento suficiente para desenvolver a aplicação?

#### 1. Quadro de conhecimento

O resultado desta métrica será dado no quadro de conhecimento, na qual o eixo x será as tecnologias empregadas no projeto e o eixo y será o nome dos integrantes da equipe, terá seis rostos que dirá se o integrante tem domínio da tecnologia, está aprendendo e consegue se virar sozinho, está tendo dificuldades na tecnologia ou se desistiu da tecnologia.

![conhecimento_lista](https://user-images.githubusercontent.com/14116020/51422240-8316de80-1b92-11e9-85e9-92bef84b3d55.png)

**Procedimentos**: Verificar como está o quadro de conhecimento a cada sprint e identificar as tecnologias que os desenvolvedores estão tendo mais dificuldade de aprender.

Inicio do projeto:

![conhecimento_inicio](https://user-images.githubusercontent.com/14116020/51422239-8316de80-1b92-11e9-92b8-f35e3e141eff.png)

Final do projeto:

![conhecimento_final](https://user-images.githubusercontent.com/14116020/51422238-827e4800-1b92-11e9-8b39-888ffe39e8a7.png)

**Análise**:

* **Valor aceitável**: :neutral_face:, Estudar a tecnologia sempre que houver tempo.
* **Valor ótimo**: :sunglasses: e :relieved:, Tem domínio sobre a tecnologia.
* **Valor preocupante**: :confused: e :worried:, Criar dojos e estudar a tecnologia mais a fundo com a equipe.
* **Desistência**: :trollface:, Encontrar outra tecnologia para substituí-la na função que ela ia desempenhar.

**Resultado**: Ao final do projeto o desenvolvedor teve um valor ótimo de domínio das tecnologias utilizadas, ocasionando na finalização do software.