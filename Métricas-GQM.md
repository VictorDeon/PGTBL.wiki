# Processo de medição GQM

## Planejamento



## Objetivo 01: A qualidade de código

### Questão 01: O software está com uma cobertura de código aceitável?

#### 1. Índice de qualidade (Certification)

#### 2. Quantidade de issues geradas pela ferramenta de análise estática

#### 3. Complexidade ciclomática

### Questão 02: A qualidade do código está aceitável?

#### 1. Cobertura de Testes

O resultado desta métrica será dado em um valor de porcentagem que variará entre 0% e 100%, onde 0% significa que nenhum dos arquivos analisados pela ferramenta foi testado e 100% indica cobertura completa de testes.

**Procedimentos**​: Foi verificado utilizando uma ferramenta de cobertura de teste chamada codacy que rodará dentro do software, ela gera um tracking dos arquivos que necessitam de teste. Esse tracking demonstra uma porcentagem para cada arquivo, que indica a cobertura de testes deste e uma porcentagem total.

![cobertura de teste](https://user-images.githubusercontent.com/14116020/51421628-e4858000-1b87-11e9-8962-a1914155d69c.png)

**Análise**:

* **Valor aceitável**: Maior que 50% de cobertura de código, a medida a ser tomada é manter o nível de cobertura de código, e se possível aumentar o nível para que este alcance o nível ótimo.

* **Valor ótimo**: Maior que 90% de cobertura de código, a medida a ser tomada é manter o nível de cobertura de código e tentar alcançar o 100%.

* **Valor preocupante**: Menor que 50% de cobertura de código, a medida a ser tomada caso não alcance é priorizar cobertura de testes como um fator crítico na equipe, e focar todos os esforços possíveis a fim de aumentar o nível de cobertura

**Resultado**: Cobertura de código final de 80% ou seja **Valor aceitavel**.

## Objetivo 02: O conhecimento da equipe

### Questão 01: A equipe está tendo conhecimento suficiente para desenvolver a aplicação?

#### 1. Quadro de conhecimento

