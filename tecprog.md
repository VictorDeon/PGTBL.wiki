## Sumário

1. [Técnicas de programação](#tecprog)
2. [Comentários e Docstrings](#comentarios)

<a name="tecprog"></a>
## 1. Técnicas de programação

Programação defensiva é o reconhecimento de que os programas terão problemas e serão modificados

Oferece um conjunto de técnicas para prevenir potenciais problemas de código e tem como objetivo produzir códigos resilientes que respondam adequadamente em situações inesperadas e que seja compreensivel e fácil de dar manutenção

* **Estilo e Desing**: Comentarios (linhas, paragrafos, funções e estruturas de controle), nomes de variáveis, métodos e classes significativas, [[Folha de Estilo]]

* **Priorizar a clareza ao inves da concisão**: Tornar o código um livro e sempre priorize a simplicidade do código

* **Não deixe os outros mexerem onde não devem**: Abuse de encapsulamentos privados ou publicos e etc...

* **Verifique todos os valores de retorno**: Os testes devem verificar todos os valores possíves de retorno, utilize uma amostragem pequena que engloba praticamente todos os casos

* **Manipule recursos**: Sempre que abrir um arquivo ou conexão ou etc... feche-o

* **Inicialize todas as variáveis ao declarar**: Todas as variáveis devem ser inicializadas

* **Declare as variáveis o mais tarde possível**: Sempre declare elas o mais perto possível de seu uso.

* **Use sempre recursos padrões da linguagem**: Não reinvente a roda, a menos que seja necessário

* **Use um sistema de logging**: Abuse dos logs/prints e etc...

* **Siga o idioma da linguagem**: Códifique em inglês sempre.

* **Verifique os limites númericos**: Faça um código defensivo que não quebre em um determinado limite númerico

* **Use constantes**: Acabe com os números mágicos

* **Decomposição em funções atômicas**: Sempre deixe as funções com o minimo de código possivel realizando apenas o que ela deve realizar.

* **Utilize paragrafos de função**: Dentro de uma função separe-a em paragrafos

* **Utilize tipagem**: Se a linguagem for de tipagem dinâmica tente arranjar um jeito de fazer o usuário usar somente o tipo desejado com código defensivo, exceções por exemplo.

* **Cabeçalhos e docstring**: Documente seu código

* **Tratamente de erros apropriados**: Trate os erros em nível apropriados usando exceptions

* **Assertivas**: Use em partes do código em que o erro não pode ser permitido, tendo que fechar a aplicação caso ocorra.

* **Assuma o pior**: Sempre assuma que o pior pode acontecer no seu código e prepare-o para suportar esses eventos.

* **Composição de método**: Os métodos devem ser simplificados chamando outros métodos dentro dele, cada qual fazendo algo especifico

* **Métodos explicativos**: Os métodos devem encapsula alguma operação dentro de outro método que seja não muito clara, normalmente são operações associadas a um comentario que explique ela.

* **Métodos como condicionais**: Criar um método ou atributo que encapsula uma expressão booleana para obter condicionais mais claros

* **Evitar estruturas encadeadas**: Para cada estrutura de controle (if, switch, laços) crie um método para simplificar e não deixar elas encadeadas

* **Cláusulas guarda**: Criar um **return if condicao(): ...** para que não precise criar um else sem nada

* **Objeto Método**: Criar uma classe que encapsula uma operação complexa simplificando a original (cliente), basicamente toda a implementação ficará nessa classe nova e a classe que o cliente irá usar só tem os métodos necessários para o cliente saber, o padrão de projeto adapter faz isso.

* **Evite flags como argumentos**: Para casos que tenha que passar flags de comparação como argumento para usar no if crie uma função para cada condição do if e retorne o resultado

* **Objeto como parâmetro**: Quando tiver passando vários argumentos passados para o construtor de uma classe, verifique se esses argumentos podem ser transformados em variáveis de instancia de outra classe para ser usado nela.

* **Parâmetros como variáveis de instáncia**: Localizar parâmetros muito utilizados pelos métodos de uma classe e transformá-lo em variável de instância  da propria classe (self.variavel).

* **Maximizar coesão**: Quebrar uma classe que não segue principios da responsabilidade única.

* **Delegação de tarefa**: Transferir um método que utiliza dados de uma classe B para a classe B, se o método da classe A usa muitos dados da classe B, então provavelmente ele deve ser um método da classe B e não da A.

* **Objeto centralizador**: Criar uma classe que encapsula uma operação com alta dependencia entre classes, será um intermediario que fará a relação entre duas classes para diminuir o acoplamento de ambas, essa classe deve centralizar a comunicação dos objetos

<a name="comentarios"></a>
## 2. Comentários e Docstring

Sempre tenha como prioridade manter os comentários atualizados com as mudanças no código, e sempre comente em ingles!

* **Comentar linha individual**:

  - Quando a linha de código é extremamente complicada e não há como simplificar
  - Quando registrar um erro já ocorrido em uma linha

* **Comentar paragrafo de código**:

  - No máximo duas linhas e escreve o por que em vez de como,
  - Utilize o comentário para preparar o leitor para o que vem a seguir,
  - Se for por motivo de performace, deixe claro o beneficio

* **Comentar declaração de variáveis**:

  - Descrever aspectos da variável que o nome não consegue representar,
  - Por exemplo, unidade de medida, o intervalo permitido para valores númericos, documentar variáveis globais
  - Devem ser separados da variável por pelo menos dois espaços.

* **Comentar estruturas de controle**:

    - Para estruturas de decisão como if e case, pode-se comentar o motivo da decisão e um resumo do resultado obtido,
    - No caso de loops, pode ser indicado o seu propósito, inclua sempre antes da estrutura de controle

* **Docstrings**:

  - Escreva docstrings para todo módulo, função, classe e método público.

  - Elas não são necessárias para métodos "privados", mas é recomendável ter um comentário que explique o que ele faz.

  - Este comentário deve estar logo após a declaração do método privado.

* **Exemplo de uso de docstring e comentarios**:

```py
"""
This file is responsible to do something
"""

from package.module import SomeClass


class MyClass(object):
    """
    This class is responsible to do something
    """

    my_class_variable = 0

    # Contructor of class
    def __init__(self, something):
        self.my_object_variable = something

    def my_public_method(self, x, y):
        """
        | Short description
        |
        | Long description
        |
        | Parameters:
        |
        |    @param x: Short description
        |    @type x: integer
        |
        |    @param y: Short description
        |    @type y: string
        |
        | Return:
        |
        |    @return: Short description of return
        |    @rtype: integer
        |
        | Exception:
        |
        |    @expection TypeError: Short description
        |    @expection AssertError: Short description
        |
        | Example:
        |
        |    >>> x = my_class.my_method(10, 20)
        |    30
        |    >>> x = my_class.my_method(30, 40)
        |    70
        """
  
        something = self.__my_private_method(x)
        return something

    def __my_private_method(self, x):
        # This method does something by passing the parameter x and returning y
        return y
```
