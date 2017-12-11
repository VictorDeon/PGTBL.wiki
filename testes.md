# Testes

**Teste**: processo de detectar o erro inicial

## Como rodar os testes - pytest e django

* Para rodar os testes execute: ```python3 -m pytest```

    - **pytest --maxfail=2**: Para a execução no segundo método que falhar
    - **pytest app/tests/test_algo.py**: Roda um arquivo de teste
    - **pytest --tb=line**: Somente uma linha por falha
    - **pytest -x --pdb**: Executa o debugger na primeira falha
    - **pytest.set_trace()**: No código de teste invoca o debbuger com o breakpoint nesse ponto onde foi inserido o código