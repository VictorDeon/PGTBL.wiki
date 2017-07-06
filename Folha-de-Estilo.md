## Sumário

1. [Particularidades do python](#particularidades)
2. [Boas práticas de programação](#praticas)
3. [SOLID](#solid)

## 1. Formatação do Código

#### 1.1 Indentação

* 4 espaços por nível de identação.

#### 1.2 Tabulações ou espaços

* Nunca misture tabulações e espaços.

* A forma mais popular de indentar código em Python é somente com espaços.

#### 1.3 Comprimento máximo de linhas:

* Limite de linhas de 79 colunas ou caracteres.

* Caso algo passe de 80, quebre com uma barra invertida **\** e continue na linha de baixo no mesmo nível de identação.

```py
    class Rectangle(Blob):

        def __init__(self, width, height, color='black',
                     emphasis=None, highlight=0):

            
            if width == 0 and height == 0 and \
               color == 'red' and emphasis == 'strong' or \
               highlight > 100:

                raise ValueError, "sorry, you lose"

            if width == 0 and height == 0 and (color == 'red' or
                                               emphasis is None):

                raise ValueError, "I don't think so"

            Blob.__init__(self, width, height,
                          color, emphasis, highlight)
```

* Tente ao máximo armazenar condicionais complexos ou fluxos complexos em variáveis ou métodos para simplifica-lá.

#### 1.4 Linhas em branco

* Separe funções e definições de classe com duas linhas em branco.

* Métodos dentro de uma classe devem ser separados com uma única linha em branco.

* Quando linhas em branco são usadas para separar métodos, deve haver também uma linha em branco entre a linha 'class' e o primeiro método da classe ou seus atributos.

* Use linhas em branco para separar blocos lógicos dentro de métodos e funções.

#### 1.5 Import

* Imports devem sempre ser feitos em linhas separadas, por exemplo: 

```py
# incorreto
import sys, os

# correto
import sys
import os
from types import StringType, ListType
```

* Imports devem ser sempre colocados no topo do arquivo, logo depois de quaisquer comentários ou docstrings, e antes de constantes ou globais. Eles devem ser agrupados seguindo a ordem:

  1. módulos da biblioteca padrão
  2. módulos grandes relacionados entre si (por exemplo, todos os módulos de e-mail usados pela aplicação)
  3. módulos específicos da aplicação 

* Quando importar uma classe de um módulo de mesmo nome, não há problemas em usar:

```py
from MyClass import MyClass
from foo.bar.YourClass import YourClass
```

* No entanto, se isso causar conflitos com nomes, use, mas somente se tiver conflito: 

```py
import MyClass
import foo.bar.YourClass
```

#### 1.6 Espaços em expressões e instruções

```py
# Errado:
food_list( meat[ 1 ], { eggs: 2 } )
if x == 4 :
if(x == 4):
food_list (1)
dictionary ['key'] = my_list [index]
x             = 2
long_variable = 3

# Certo:
food_list(meat[1], {eggs: 2})
if x == 4:
if x == 4:
food_list(1)
dictionary['key'] = my_list[index]
x = 2
long_variable = 3
```

#### 1.7 Expressões

* Sempre circunde os seguintes operadores binários com um único espaço de cada lado: $=, ==, <, >, !=, <>, <=, >=, in, not in, is, and, or, not$

* Para qualquer operação de $+, -, /, *, //, %, ...$ use espaços entre os operadores.

* Não use espaços entre o parentese  e a operação ou entre parenteses aninhados: $((x * y) + (x + y))$

* Para expressões com parenteses $((x - y) * (x * y)) / (x + y)$ use espaço entre um parente e outro.

* Use sempre variáveis em minúsculo (x) evite misturar x com X.

* Exemplo de uma boa expressão:

```py
x = ((x + y) * (x * z)) / ((x // 2 - x % 2) + y)
```

#### 1.8 Argumentos

* Não use espaços ao redor do sinal de igual (=) quando usado para indicar um valor padrão de um argumento. 

* Use espaço entre uma virgula e o próximo argumento

```py
# Errado:
def subtration(x,y = 0):
    return x - y

# Certo:
def subtration(x, y=0):
    return x - y
```

### 1.9 Múltiplos comandos:

* Não use múltiplos comandos na mesma linha

```py
# Errado:
if name == 'joao': do_something()
do_one(); do_two(); do_three()

# Certo:
if name == 'joao':
    do_something()

do_one()
do_two()
do_three()
```

* Para inserir uma função em outra função, evite usar o lambda a menos que seja uma expressão muito simples e se usar armazene em uma variável antes.

```py
# Certo:
def subtration(x, y):
    return x - y

sum = (lambda x, y: x + y)

def math(subtration(x, y), sum(x, y), ...):
   # Implementação
```

* Para casos do range(inicio, fim, incremento) use uma variável para armazenar o fluxo e use constantes para armazenar os número mágicos:

```py
INITIAL = 0
END = 20
INCREMENT = 2
numbers = range(INITIAL, END, INCREMENT)
for number in numbers:
    print(number, end=' ')
```

<a name="comentarios"></a>
## 2. Comentários

```py
# Correct
# wrong
#Wrong
#wrong
```
* **Comentar linha individual**:

  - Quando a linha de código é extremamente complicada e não há como simplificar
  - Quando registrar um erro já ocorrido em uma linha

```py
# This line do this...
```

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

* Sempre tenha como prioridade manter os comentários atualizados com as mudanças no código, e sempre comente em ingles!

<a name="docstring"></a>
## 3. Docstrings

* Escreva docstrings para todo módulo, função, classe e método público. Elas não são necessárias para métodos "privados", mas é recomendável ter um comentário que explique o que ele faz. Este comentário deve estar logo após a declaração.

* A **PEP 257** descreve as convenções usadas para docstrings. As mais importantes a lembrar são que deve sempre usar aspas triplas (string multiline) mesmo que a dosctring ocupe apenas uma linha (facilita uma possível expansão posterior) e que as aspas triplas que finalizam uma dosctring em múltiplas linhas deve estar em uma linha separada.

```py
def function(x, y):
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
    |    Short description of return
    |
    | Exception:
    |
    |    @expection TypeError: Short description
    |    @expection AssertError: Short description
    |
    | Example:
    |
    |    >>> x = function(10, 20)
    |    30
    |    >>> x = function(30, 40)
    |    70
    """
    return something
```

<a name="nomes"></a>
## 4. Nomes e Identificadores

As convenções usadas em nomes na biblioteca padrão são um pouco bagunçadas e díficilmente vamos conseguir torná-las consistentes. Mesmo assim, vamos a algumas regras.

### 4.1 Estilos de nomes

Há uma série de diferentes estilos usados para identificadores. É bom saber reconhecer qual estilo está sendo usado, independentemente do que está sendo feito. Os estilos mais comuns são:

```
"minúsculas_separadas_com_underscore"
"MAIÚSCULAS_SEPARADAS_COM_UNDERSCORE"
"PalavrasComeçandoPorMaíusculas"
"nome!ComeçandoPorMinúscula"
"Palavras_Começando_Por_Maiúsculas_E_Underscore" (horrível!)
```

Há ainda o costume de usar um prefixo curto para agrupar nomes relacionados. Por exemplo, a função os.stat() retorna uma tupla cujos ítens têm nomes como st_mode, st_size, st_mtime e assim port diante. A biblioteca X11 usa um X como prefixo para todas suas funções públicas. Este estilo não é muito comum em Python, porque, geralmente, atributos e nomes de métodos já são prefixados por um objeto, e funções, por um módulo.

Adicionalmente, as seguintes formas de usar underscores antes ou depois do identificador são reconhecidas.

* **\_underscore_no_inicio**: costuma indicar que o atributo é de uso interno. ("from M import *" não importa objetos cujos nomes comecem com \_ )

* **underscore_no_fim\_**: usado para evitar conflitos com palavras-chave.por exemplo: "Tkinter.Toplevel(master, class\_='ClassName')".

* **\_\_dois_underscores_no_início**: atributo privado da classe ( classe.__atributo é convertido para classe.__classe__atributo ).

* **\_\_dois_underscores_no_início_e_no_fim\_\_**: atributos ou objetos especiais, como \_\_init\_\_ , \_\_import\_\_ ou \_\_file\_\_ . As vezes estes podem ser definidos pelo usuário para disparar alguma ação especial (sobrecarga de operadores, por exemplo). 

### 4.2 Convenções para Nomes:
        
Nomes a evitar Nunca use os caracteres 'l' (L minúsculo), 'O' (o maiúsculo) ou 'I' (i maiúsculo) sozinhos como nomes de variáveis. Em algumas fontes, esses caracteres são indistinguíveis dos números um e zero. Quando tentado a usar somente 'l', use 'L'.

#### Nomes de Módulos

* Módulos devem ter nomes ou em PalavrasComeçandoPorMaíusculas ou totalmente_em_minúsculas. Módulos que contenham uma única classe podem ter o mesmo nome da classe (como no módulo StringIO, por exemplo). Módulos que exportam apenas funções são normalmente nomeados em minúsculas. Como nomes de módulos são mapeados para nomes de arquivos, e alguns sistemas de arquivo não apenas desprezam maiúsculas e minúsculas como também reduzem o comprimento do nome, é importante que eles sejam escolhidos de forma a serem curtos e não entrar em conflito com outros módulos. Isso não é um problema em sistemas Unix ou Linux, mas pode ser um problema se o código for usado em Mac ou Windows.

* Há uma convenção surgindo de que quando uma extensão escrita em C ou C++ tem um módulo em Python que ofereça uma interface de alto nível, este módulo deve ter o nome em PalavrasComeçandoPorMaiúsculas, enquanto o módulo em C/C++ deve ter o nome todo em minúsculas, começando por um underscore (_socket, por exemplo).

#### Nomes de Classes

* Quase sem exceção, nomes de classe devem usar o padrão de PalavrasComeçandoPorMaiúscula, exceto no caso de classes para uso interno, que devem começar com um underscore.

#### Nomes de Exceptions

* Se um módulo define uma única exception usada para todos os tipos de erro, ela é geralmente chamada "error" ou "Error".
        
#### Nomes de Funções

* Funções globais, exportadas por um módulo podem usar tanto o padrão PalavrasComeçandoPorMaiúscula, quanto totalmente em minúsculas ou minúsculas_separadas_por_underscore). Não há nenhuma preferência clara, mas o primeiro estilo costuma ser mais usado para funções que provêm mais funcionalidade, enquanto o segundo é usado por funções mais simples.
        
* Variáveis Globais Variáveis globais devem ser usadas somente dentro do módulo. As convenções são as mesmas para funções. Módulos que são projetados para ser usados com 'from M import *' devem ter suas globais com um underscore como prefixo, para evitar que sejam exportadas.
        
#### Nomes de Métodos

* Vale o mesmo para as funções. Use dois underscores quando for importante que apenas a classe atual acesse um atributo. (mas tenha em mente que isso não torna o método realmente privado. Um usuário insistente ainda pode acessá-lo de diversas formas, através do atributo \_\_dict\_\_ por exemplo). 

### 4.3 Herança

Decida sempre se os métodos de uma classe e as variáveis de uma instância serão públicos ou não. Em geral, nunca torne variáveis públicas, a menos que você esteja implementando algum tipo de registro. Decida ainda se os atributos serão privados ou não. A diferença entre eles é que atributos privados são aqueles que jamais terão utilidade para uma subclasse, enquanto os públicos podem ter. É prudente projetar suas classes tendo a possibilidade de herança em mente. 

### 4.4 Atributos privados e publicos

Atributos privados devem ter dois underscores no começo e nenhum no fim. Atributos não-públicos devem ter um underscore no começo e nenhum no fim.

Atributos públicos não devem ter underscores nem no começo, nem no fim, a menos que eles entrem em conflito com palavras reservadas, caso em que um único underscore no fim é preferível a um no começo, ou a uma pronúncia diferente, como class_ ao invés de klass. 

<a name="recomendacoes"></a>
## 5. Recomendações ao Programar

Comparações com singletons, como None, False e True devem sempre ser feitas com "is" ou "is not". Além disso, cuidado para não escrever "if x" quando o que você deseja é "if x is not None", como ao testar se uma variável ou argumento que tem um valor padrão de None, teve outro valor atribuído.

Classes são sempre preferidas à strings, como em exceptions. Módulos ou pacotes devem definir sua própria classe-exception base, que deve ser uma subclasse da classe Exception. Sempre inclua uma docstring. Exemplo:

```py
class MessageError(Exception):
    """Base class for errors in the email package."""
```

Use métodos do objeto string ao invés do módulo string, a menos que seja exigida compatibilidade com versões de Python anteriores à 2.0. Os métodos são muito mais rápidos e têm a mesma API de strings Unicode.

Evite fatiar strings quando verificando prefixos ou sufixos. Use os métodos startswith() e endswith(), que são mais eficientes e menos sujeitos a erro. Por exemplo:

Não use:

```py
if foo[:3] == 'bar':
```

E sim:

```py
if foo.startswith('bar'):
```

A exceção é se existir a necessidade do seu código de funcionar com versões de Python anteriores à 1.5.2.

Comparações de tipo de objetos devem sempre usar isinstance() ao invés de comparar tipos diretamente. Exemplo:

Não use:

```py
if type(obj) is type(1):
```

E sim:

```py
if isinstance(obj, int):
```

Quando estiver verificando se o objeto é uma string, lembre-se que ele também pode ser uma string unicode! Em Python 2.3, str e unicode têm uma classe base em comum, basestring, então você pode simplesmente escrever:

```py
if isinstance(obj, basestring):
```

Em Python 2.2 o módulo types tem o tipo StringTypes para o mesmo propósito:

```py
from types import StringTypes
if isinstance(obj, StringTypes):
```

Com seqüências (strings, listas, tuples), tenha em mente o fato de que, quando vazias, elas são falsas em um contexto booleano, portanto, "if not seq" ou "if seq" são preferíveis a "if len(seq)" ou "if not len(seq)".

Não use strings que dependam de uma quantia significativa de espaços no começo ou no fim. A quantidade desses espaços é visualmente indistinguível e alguns editores até mesmo a ajustam.

Não compare valores booleanos com True e False usando == (o tipo Bool é novo em Python 2.3)

Não use

```py
if greeting == True:
```

E sim

```py
if greeting:
```
