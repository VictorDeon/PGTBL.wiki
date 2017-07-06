# Depuração de código.

Depuração é o processo de identificar a causa raiz de um erro e corrigi-lo.

## Processo

1. **Estabilizar a falha**: 

    - Simplificar ao máximo o caso de teste, eliminando fatores que não influencia na geração da falha

2. **Localizar a fonte da falha (defeito)**

    - Levantar as informações que produziram a falha

    - Analisar as informações e formular uma hipótese sobre o defeito

    - Determinar como confirmar ou invalidar a hipótese (através de teste ou inspeção do código)

    - Confirmar ou invalidar a hipótese

3. **Corrigir o defeito**

4. **Testar a correção**

5. **Procurar por erros similares**

## Ferramenta pdb

Você pode utilizar de alguma IDE, porém não é necessário com o pdb

**pdb** é python debbuger que serve para debugar seus códigos

**bugs**: são problemas na lógica de programação, não levanta exceção, são os problemas mais dificeis de arruma e é culpa do programador que fez a lógica errada, o a variavel fez algo diferente

#### Comandos do pdb

|Comando|Descrição|
|-------|---------|
|help ou ?|Mostra a lista de comandos disponiveis|
|n ou next|Passa para a proxima linha de execução|
|l linha ou list linha|Se não passar o número da linha como parâmetro, ele irá pegar a linha na qual a gente está no modo debug e vai imprimir 11 linha para cima e para baixo, caso passe o número da linha ele irá da linha passada como parâmetro até a atual|
|valor das variaveis|A qualquer momento do modo debug você pode perguntar o valor de alguma variável só escrevendo o nome da variavel|
|s ou step|Se a linha que tiver executando tiver uma função e você precise entrar nela use esse comando para entrar dentro da função|
|b linha ou break linha|Breakpoint é um ponto especial do nosso programa onde ele vai interromper uma determinada execução em uma determinada linha, muito usado para pular loops gigantes no modo debug|
|c ou continue|Ele irá executar o programa da linha atual que ta o debug até o breakpoint estipulado|
|r ou return|Sai da função que está e vai para a função que a chama, por exemplo se você ta na função x que é chamado na main, se der return volta para a main.|
|quit|Sai do modo debug|

## Exemplo

```py
# Import the pdb debugger module
import pdb

def module(number):
    """
    Returns the number module entered
    """
    
    if number < 0:
        number *= -1
    return number

def main():
    """
    The debugger (pdb)
    
    Shows the file path
    Function that is running
    Command that is running
    """
    
    # Program point that will start the debug
    pdb.set_trace()
    
    number = int(input("Enter the number value: "))
    
    number = module(n)
    
    print(number)
```