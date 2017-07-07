# Testes

**Teste**: processo de detectar o erro inicial

## Como rodar os testes - pytest e django (backend)

* Para rodar os testes execute: ```python3 -m pytest```

    - **pytest --maxfail=2**: Para a execução no segundo método que falhar
    - **pytest test_mod.py::TestClass::test_method**: Roda um método de teste dentro de uma classe de um arquivo
    - **pytest --pyargs directory**: Roda todos os testes dentro de um diretorio
    - **pytest --tb=line**: Somente uma linha por falha
    - **pytest -x --pdb**: Executa o debugger na primeira falha
    - **pytest.set_trace()**: No código de teste invoca o debbuger com o breakpoint nesse ponto onde foi inserido o código

## Como rodar os testes - Javascript (frontend)

...

## Tipos de testes

#### Teste unitário:

* Foco em uma unidade atômica de código (classe ou função)
* O código a ser testado é isolado – uso de stubs e simuladores

#### Teste de componente:

* Combinação de unidades em um componente

#### Teste de integração:

* Combinação de componentes assegurando que se integram corretamente

#### Teste de regressão:

* Reteste realizado após correção de defeitos ou modificações no código ou no ambiente

#### Teste de carga:

* Testar se o código comporta o volume de dados esperado para a aplicação em produção

#### Teste de stress:

* Analisar o comportamento do código quando do envio de grande volume de dados em curto espaço de tempo
* Utilizado para determinar a capacidade do software

#### Teste de saturação:

* Semelhante ao teste de stress, porém conduzido em intervalo de tempo prolongado
* Objetivo de identificar problemas de performance que ocorrem após execução de um grande número de operações

#### Teste de usabilidade:

* Assegurar que o software pode ser utilizado facilmente pelos usuários finais

## TDD

* Método público só entrada e saída de dados e usa exception

* Métodos privaqdos terá a lógica do problema e assertivas

* Só teste os métodos públicos, se ele estiver funcionando da maneira desejada obviamente os métodos privados também estarão, caso falhe o erro é em algum método privado utilizado.

* **TDD**: Fazer pequenos testes e verificar a falha, com isso implementa a lógica até o teste passar, o TDD é feito em passos de Bebê. Quando o teste passar verifique o teste falhando, modificando o assert

* Todo código atende a um teste, um teste um caso, um método vários casos.

* Verificar sempre o valor 0 ou nulo, os negativos e os casos que você tem certeza que não deve entrar, por exemplo, se é para testar a idade de uma pessoa ser de 18 anos, vamos testar o valor 17, 18 e 19, pois abaixo de 17 é menor que 18, 18 é para passar o teste, e 19 e acima de 18:

    ```py
    teste > 18
    casos: 0, -1, 17, 19 e 18
    ```

* Com os casos acima você consegue pegar 90% dos erros que entrada que pode acontecer

* User técnicas de programação e clean code nos testes também

* Crie teste para amostra de dados, por exemplo, para ter certeza que o método de erastotenes está correto foi criado o teste para valores de 0, -1, 1, 2, 3, 5, 10, e 22, se passar em todos logo podemos dizer que o método está correto.
