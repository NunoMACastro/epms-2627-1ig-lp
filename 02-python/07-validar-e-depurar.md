![Cabeçalho](../imagens/cabecalho.png)

# Validar e depurar

Neste guia, os teus programas deixam de parar quando alguém escreve um texto onde se esperava um número. Apanhas o erro com `try` e `except` e voltas a pedir o valor. Depois, usas o depurador do VS Code para veres as variáveis linha a linha e registas cada erro que encontras.

Usa a conversão do tema 02, a validação repetida do tema 04, as linhas de teste do tema 06 e a rotina da depuração. Rever: [Quando o texto não é um número](02-dados-e-interacao.md#quando-o-texto-não-é-um-número), [A validação repetida](04-ciclo-while.md#a-validação-repetida-pede-o-valor-outra-vez), [Testar cada função sozinha](06-funcoes-e-procedimentos.md#testar-cada-função-sozinha) e [Depurar com método](01-do-algoritmo-ao-programa.md#depurar-com-método-agora-no-computador). Para praticar: [laboratório](laboratorios/07-validar-e-depurar-laboratorio.md) e [ficha de exercícios](exercicios/07-validar-e-depurar-exercicios.md).

## Neste guia

1. [Um erro de execução tem nome: a exceção](#um-erro-de-execução-tem-nome-a-exceção)
2. [Apanhar o `ValueError` com `try` e `except`](#apanhar-o-valueerror-com-try-e-except)
3. [O `except` diz que erro apanha](#o-except-diz-que-erro-apanha)
4. [Perguntar se o texto é um número, antes de converter](#perguntar-se-o-texto-é-um-número-antes-de-converter)
5. [Primeiro o número, depois o intervalo](#primeiro-o-número-depois-o-intervalo)
6. [Os casos inválidos também se testam](#os-casos-inválidos-também-se-testam)
7. [O depurador para num ponto de paragem](#o-depurador-para-num-ponto-de-paragem)
8. [Avançar uma linha de cada vez, com F10 e F11](#avançar-uma-linha-de-cada-vez-com-f10-e-f11)
9. [O registo de depuração, no fim do ficheiro](#o-registo-de-depuração-no-fim-do-ficheiro)
10. [Exemplo guiado: o tabuleiro de 30 casas](#exemplo-guiado-o-tabuleiro-de-30-casas)

## Um erro de execução tem nome: a exceção

No armazém do jogo, quem pede tábuas escreve quantas quer. Se escrever `doze`, por extenso, o programa fecha, e o pedido perde-se:

```python
# pedido.py: um pedido de tábuas ao armazém do jogo.
texto = input("Quantas tábuas queres? ")
tabuas = int(texto)
print("Pedido registado:", tabuas, "tábuas")
```

```text
Quantas tábuas queres? doze
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\pedido.py", line 3, in <module>
    tabuas = int(texto)
ValueError: invalid literal for int() with base 10: 'doze'
```

É um erro de execução: a linha 2 correu, e o programa parou na linha 3. Rever: [Os três tipos de erro](01-do-algoritmo-ao-programa.md#os-três-tipos-de-erro). A última linha começa pelo nome do erro, `ValueError`, "erro de valor": o `int` recebeu um texto que não consegue converter.

Em Python, um erro de execução chama-se **exceção**, e cada uma tem um nome, como o `ValueError`. Quando uma exceção acontece, o programa para, a não ser que ele próprio a apanhe. Já viste estas:

| Exceção | Onde a viste | O que correu mal |
| --- | --- | --- |
| `NameError` | Tema 01, com o `Print` | Um nome que o Python não conhece |
| `ZeroDivisionError` | Tema 02, numa divisão por zero | Uma divisão por zero |
| `ValueError` | Tema 02, com o `int("doze")` | Um valor que a função não consegue usar |
| `TypeError` | Tema 02, com um texto e um número juntos com `+` | Um tipo que a operação não aceita |
| `IndexError` | Tema 02, com um índice a mais num texto | Um índice que o texto ou a lista não tem |
| `UnboundLocalError` | Tema 06, com o `encomendas += 1` | Uma variável local usada antes de ter valor |

Os erros de sintaxe também têm nome, como o `SyntaxError`. Mas aparecem antes de o programa começar, e por isso o programa não os pode apanhar.

## Apanhar o `ValueError` com `try` e `except`

Quem escreve `doze` enganou-se, e o programa devia dizer-lho, em vez de fechar. Para isso, o programa tenta a conversão e prepara o que fazer se ela falhar.

O **`try`**, do inglês *try*, tentar, abre o bloco das linhas que se tentam. O **`except`**, do inglês *except*, exceto, diz a exceção que se apanha e abre o bloco do que se faz quando ela acontece:

```python
# pedido.py: um pedido de tábuas que não para quando o texto não é um número.
texto = input("Quantas tábuas queres? ")
try:
    tabuas = int(texto)
    print("Pedido registado:", tabuas, "tábuas")
except ValueError:
    print("Pedido recusado:", texto, "não é um número inteiro.")
print("O armazém continua aberto.")
```

A tabela segue o programa com `12` e com `doze`:

| Linha | Com `12` | Com `doze` |
| --- | --- | --- |
| 4, `tabuas = int(texto)` | dá 12, e `tabuas` fica com 12 | dá `ValueError`, e o programa salta para o `except` |
| 5, o `print` do pedido registado | escreve `Pedido registado: 12 tábuas` | não corre |
| 7, o `print` do pedido recusado | não corre | escreve `Pedido recusado: doze não é um número inteiro.` |
| 8, o último `print` | escreve `O armazém continua aberto.` | escreve `O armazém continua aberto.` |

Imagina que uma linha do `try` dá a exceção que o `except` apanha. As linhas seguintes do `try` já não correm, e corre o bloco do `except`. Quando nenhuma linha a dá, o bloco do `except` não corre. Nos dois casos, o programa continua na primeira linha depois do bloco do `except`, a linha 8, e acaba normalmente.

O `try` e o `except` acabam com dois pontos e ficam na mesma coluna. Os seus blocos levam quatro espaços, como no `if` e no `else`. Dentro do `try` fica a conversão e o que só faz sentido se ela correr bem, como o `print` do pedido registado.

## O `except` diz que erro apanha

Um `except` também se escreve sem nome, só `except:`, e então apanha qualquer exceção. Parece mais seguro, mas este programa tem um nome mal escrito na linha 5, `tabua` em vez de `tabuas`:

```python
# pedido_tudo.py: um except sem nome, que apanha qualquer exceção.
texto = input("Quantas tábuas queres? ")
try:
    tabuas = int(texto)
    print("Pedido registado:", tabua, "tábuas")
except:
    print("Pedido recusado:", texto, "não é um número inteiro.")
print("O armazém continua aberto.")
```

```text
Quantas tábuas queres? 12
Pedido recusado: 12 não é um número inteiro.
O armazém continua aberto.
```

O programa diz uma coisa falsa: 12 é um número inteiro. A linha 5 deu `NameError`, e o `except:` apanhou-o como se fosse um engano de quem usa o programa. O erro do código ficou escondido. Com `except ValueError:` na linha 6, o mesmo programa mostra o erro verdadeiro:

```text
Quantas tábuas queres? 12
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\pedido_tudo.py", line 5, in <module>
    print("Pedido registado:", tabua, "tábuas")
                               ^^^^^
NameError: name 'tabua' is not defined. Did you mean: 'tabuas'?
```

Agora sabes onde está o erro, e corriges `tabua` para `tabuas`.

A regra das aulas é esta: o `except` apanha só a exceção que se espera. É a que nasce do que a pessoa escreve, como o `ValueError` de um `int`. Um erro do teu código, como um nome mal escrito, não se apanha: corrige-se. O `except:` sem nome, e o `except Exception:`, que vais encontrar na internet, apanham também esses erros e escondem-nos.

## Perguntar se o texto é um número, antes de converter

No tema 04, a validação repetida pedia o valor outra vez enquanto ele fosse inválido. Mas a condição do `while` usava o número, e com `doze` o `int` parava o programa antes de lá chegar. Falta uma pergunta que se faz ao texto: "isto é um número inteiro?".

A função `e_inteiro` responde a essa pergunta com o `try` e o `except`. O nome lê-se "é inteiro", sem o acento, como todos os nomes do código.

```python
# e_inteiro.py: diz se um texto se pode converter num número inteiro.


def e_inteiro(texto):
    """Diz se um texto é um número inteiro.

    Recebe um texto, como o que o input devolve. Devolve True se o int
    consegue converter o texto num inteiro, e False se não consegue.
    """
    try:
        # Só interessa saber se a conversão dá erro: o número não se guarda.
        int(texto)
        return True
    except ValueError:
        return False


# Testes da função sozinha: o valor devolvido e o que se esperava.
print(e_inteiro("12"), "esperado: True")
print(e_inteiro("-3"), "esperado: True")
print(e_inteiro("doze"), "esperado: False")
print(e_inteiro(""), "esperado: False")
print(e_inteiro("2.5"), "esperado: False")
```

As cinco linhas de teste batem certo. Se o `int(texto)` correr bem, a linha seguinte devolve `True`. Se der `ValueError`, o `return True` não chega a correr, e o `except` devolve `False`. Como a função não tem `input`, testa-se sozinha, com linhas de teste. Até o Enter sem nada se testa, com o texto vazio.

Com a função, o `while` da validação repetida do tema 04 passa a fazer a pergunta ao texto. Na parte principal do `pedido_repetido.py`, a seguir à função `e_inteiro`:

```python
texto = input("Quantas tábuas queres? ")
while not e_inteiro(texto):
    texto = input("Isso não é um número inteiro. Quantas tábuas queres? ")
tabuas = int(texto)
print("Pedido registado:", tabuas, "tábuas")
```

Com `doze`, depois um Enter sem nada e depois `12`, o ecrã fica assim:

```text
Quantas tábuas queres? doze
Isso não é um número inteiro. Quantas tábuas queres? 
Isso não é um número inteiro. Quantas tábuas queres? 12
Pedido registado: 12 tábuas
```

O `while` só acaba quando `e_inteiro` devolve `True`. Por isso, o `int(texto)` de depois do ciclo já não falha.

<details>
<summary>Para ires mais longe: o <code>eval</code></summary>

Na internet, vais encontrar `eval(input())` para ler um número. Nas aulas, nunca se usa. O `eval` executa como código Python o que a pessoa escreve. Com `doze`, dá na mesma um erro, e quem usa o programa pode escrever código Python que o teu programa corre sem saberes. Para converter, usa-se o `int`, ou o `float`, com a validação deste guia.

</details>

## Primeiro o número, depois o intervalo

O armazém só aceita pedidos de 1 a 50 tábuas. Um texto pode estar errado de duas maneiras: não ser um número, como `doze`, ou ser um número fora do intervalo, como `0` ou `51`.

A função `e_inteiro_entre` faz as duas perguntas, por esta ordem: primeiro se o texto é um número, depois se o número está no intervalo.

```python
# pedido_intervalo.py: pede as tábuas até haver um número de 1 a 50.
MINIMO_TABUAS = 1
MAXIMO_TABUAS = 50


def e_inteiro(texto):
    """Diz se um texto é um número inteiro.

    Recebe um texto, como o que o input devolve. Devolve True se o int
    consegue converter o texto num inteiro, e False se não consegue.
    """
    try:
        # Só interessa saber se a conversão dá erro: o número não se guarda.
        int(texto)
        return True
    except ValueError:
        return False


def e_inteiro_entre(texto, minimo, maximo):
    """Diz se um texto é um número inteiro de minimo a maximo.

    Recebe um texto e os dois limites, inteiros, com minimo menor ou igual
    a maximo. Devolve True se o texto for um inteiro dentro dos limites,
    incluídos, e False se não for um inteiro ou se estiver fora deles.
    """
    # Primeiro o número: sem esta pergunta, o int(texto) parava o programa.
    if not e_inteiro(texto):
        return False
    numero = int(texto)
    return numero >= minimo and numero <= maximo


texto = input("Quantas tábuas queres (1 a 50)? ")
while not e_inteiro_entre(texto, MINIMO_TABUAS, MAXIMO_TABUAS):
    texto = input("Pedido inválido. Escreve um número de 1 a 50: ")
tabuas = int(texto)
print("Pedido registado:", tabuas, "tábuas")
```

Com `doze`, `0`, `51` e `7`, o programa volta a pedir três vezes e regista 7 tábuas. Com `doze`, o primeiro `return False` acaba a função, e o `int(texto)` nunca chega a correr. É o `return` que termina a função, do tema 06.

A ordem conta. Se o `numero = int(texto)` passar para antes do `if`, logo a seguir ao comentário, o `doze` volta a parar o programa:

```text
Quantas tábuas queres (1 a 50)? doze
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\pedido_intervalo.py", line 35, in <module>
    while not e_inteiro_entre(texto, MINIMO_TABUAS, MAXIMO_TABUAS):
              ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\Users\aluno\Documents\lp-python\pedido_intervalo.py", line 28, in e_inteiro_entre
    numero = int(texto)
ValueError: invalid literal for int() with base 10: 'doze'
```

A mensagem aponta duas linhas: a chamada, na linha 35, e a linha 28, dentro da função, onde a conversão falhou antes da pergunta.

<details>
<summary>Para ires mais longe: uma função que lê</summary>

A leitura e o ciclo também podem passar para uma função. O trabalho dela é ler, como o trabalho de um procedimento é escrever:

```python
def ler_inteiro_entre(pergunta, minimo, maximo):
    """Pergunta um número inteiro de minimo a maximo, até a resposta servir.

    Recebe a pergunta, um texto, e os dois limites, inteiros. Devolve o
    número lido, um inteiro dentro dos limites. Lê do teclado, por isso
    testa-se a correr o programa, e não com linhas de teste.
    """
    texto = input(pergunta)
    while not e_inteiro_entre(texto, minimo, maximo):
        texto = input("Inválido. " + pergunta)
    return int(texto)
```

A parte principal fica com uma linha: `tabuas = ler_inteiro_entre("Quantas tábuas queres (1 a 50)? ", MINIMO_TABUAS, MAXIMO_TABUAS)`. Nas aulas, a leitura fica na parte principal, e as funções que se testam com linhas de teste não leem do teclado.

</details>

## Os casos inválidos também se testam

Na algoritmia, os casos de teste eram de três tipos: normais, de fronteira e inválidos. Rever: [Casos normais, de fronteira e inválidos](../01-algoritmos/05-testar-depurar-e-melhorar.md#casos-normais-de-fronteira-e-inválidos). Lá, um caso inválido era um número fora do contrato, porque se assumia que a leitura dava sempre um número. Em Python, há também o texto que não é um número.

Para a função `e_inteiro_entre(texto, 1, 50)`, os casos escolhem-se assim:

| Tipo | Texto | Esperado | Porque se escolheu |
| --- | --- | --- | --- |
| normal | `"20"` | `True` | Um pedido típico |
| inválido | `"0"` | `False` | Logo abaixo do limite 1 |
| fronteira | `"1"` | `True` | O limite 1 |
| fronteira | `"2"` | `True` | Logo acima do limite 1 |
| fronteira | `"49"` | `True` | Logo abaixo do limite 50 |
| fronteira | `"50"` | `True` | O limite 50 |
| inválido | `"51"` | `False` | Logo acima do limite 50 |
| inválido | `"-4"` | `False` | Um número negativo |
| inválido | `"doze"` | `False` | Um número por extenso |
| inválido | `""` | `False` | O Enter sem nada |
| inválido | `"2.5"` | `False` | Um número com parte decimal |
| inválido | `"7 tábuas"` | `False` | Um número com mais texto à frente |

Cada linha da tabela passa a uma linha de teste, depois das funções e antes da parte principal:

```python
# Testes das funções sozinhas: o valor devolvido e o que se esperava.
print(e_inteiro_entre("20", 1, 50), "esperado: True")
print(e_inteiro_entre("0", 1, 50), "esperado: False")
print(e_inteiro_entre("1", 1, 50), "esperado: True")
print(e_inteiro_entre("2", 1, 50), "esperado: True")
print(e_inteiro_entre("49", 1, 50), "esperado: True")
print(e_inteiro_entre("50", 1, 50), "esperado: True")
print(e_inteiro_entre("51", 1, 50), "esperado: False")
print(e_inteiro_entre("-4", 1, 50), "esperado: False")
print(e_inteiro_entre("doze", 1, 50), "esperado: False")
print(e_inteiro_entre("", 1, 50), "esperado: False")
print(e_inteiro_entre("2.5", 1, 50), "esperado: False")
print(e_inteiro_entre("7 tábuas", 1, 50), "esperado: False")
```

As doze linhas batem certo. Prevê agora o que dá `e_inteiro_entre(" 7 ", 1, 50)`, com um espaço antes e outro depois do 7. Dá `True`: o `int` ignora os espaços no princípio e no fim do texto, e converte `" 7 "` em 7.

A parte principal lê do teclado, e por isso não tem linhas de teste. Testa-se a correr o programa, com uma tabela do que escreves e do que deves ver:

| O que escreves | O que deves ver no fim |
| --- | --- |
| `7` | `Pedido registado: 7 tábuas` |
| `doze`, depois `7` | Uma vez `Pedido inválido`, e `Pedido registado: 7 tábuas` |
| `0`, depois `51`, depois `50` | Duas vezes `Pedido inválido`, e `Pedido registado: 50 tábuas` |

## O depurador para num ponto de paragem

Um erro de lógica não tem mensagem: o programa corre e dá o resultado errado. No tema 04, punhas linhas de observação, `print` provisórios que mostravam as variáveis. Rever: [Ver as voltas com linhas de observação](04-ciclo-while.md#ver-as-voltas-com-linhas-de-observação). O VS Code mostra as variáveis sem mudares o programa.

Um **depurador** é uma ferramenta que corre o programa e o deixa parar onde quiseres, para veres o valor de cada variável. O programa para num **ponto de paragem**, em inglês *breakpoint*: uma linha que marcas, onde ele para antes de a executar. O depurador de Python do VS Code vem com a extensão Python, que já tens instalada.

| O que queres | Tecla | No menu Run | No editor |
| --- | --- | --- | --- |
| Pôr ou tirar um ponto de paragem | F9, na linha do cursor | `Toggle Breakpoint` | Um clique à esquerda do número da linha, onde aparece um ponto vermelho |
| Começar a depurar | F5 | `Start Debugging` | |
| Continuar até ao ponto de paragem seguinte, ou até ao fim | F5, com o programa parado | `Continue` | |
| Parar a depuração | Shift+F5 | `Stop Debugging` | |

Antes do primeiro F5, há três coisas a saber:

- Em portáteis e no Mac, as teclas F5, F9, F10 e F11 podem precisar da tecla Fn.
- Na primeira vez, o F5 pode perguntar que depurador usar: escolhe `Python Debugger` e, a seguir, `Python File`, o ficheiro que está aberto.

No `pedido_intervalo.py` da secção 5, a linha do `while` é a 35. Com um ponto de paragem nela, o F5 corre o programa, e a pergunta aparece no terminal, como sempre. Depois da resposta `doze`, o programa para na linha 35, marcada a amarelo, e essa linha ainda não correu.

Na barra lateral, o painel `Variables` mostra as variáveis e os seus valores. Lá aparecem `MINIMO_TABUAS` com 1, `MAXIMO_TABUAS` com 50 e `texto` com `'doze'`, entre aspas simples, porque é um texto. Outro F5, e o programa continua: pede outra vez, e para outra vez na linha 35 depois da resposta. A linha do `while` corre uma vez em cada volta, e por isso o programa para lá em cada volta. Com `7`, o F5 seguinte leva o programa até ao fim.

## Avançar uma linha de cada vez, com F10 e F11

Com o programa parado, também se pode avançar uma só linha, e ver o que ela muda:

| O que queres | Tecla | No menu Run |
| --- | --- | --- |
| Avançar uma linha, sem entrar nas funções que ela chama | F10 | `Step Over` |
| Entrar na função que a linha chama, e parar na primeira linha dela | F11 | `Step Into` |

No Mac, o F11 pode mostrar a secretária em vez de entrar na função. Nesse caso, usa o botão `Step Into` da barra de depuração, que aparece em cima, a meio, com o programa parado.

Este programa devia escrever `Troncos recolhidos: 27`, e escreve `Troncos recolhidos: 10`:

```python
# viagens.py: soma os troncos das viagens à floresta com uma função.


def total_de_troncos(viagens):
    """Devolve a soma dos troncos de todas as viagens.

    Recebe a lista dos troncos de cada viagem, inteiros. Devolve um inteiro:
    a soma, ou 0 se a lista estiver vazia.
    """
    for troncos in viagens:
        total = 0
        total += troncos
    return total


print("Troncos recolhidos:", total_de_troncos([12, 5, 10]))
```

Com um ponto de paragem na linha 16, a da chamada, o F5 para o programa antes de ela correr. O F11 entra na função e para na linha 10. A partir daí, cada F10 avança uma linha, e o painel `Variables` mostra o que muda:

| Depois de | Linha amarela | `troncos` | `total` |
| --- | --- | ---: | ---: |
| F11 | 10, `for troncos in viagens:` | ainda não existe | ainda não existe |
| F10 | 11, `total = 0` | 12 | ainda não existe |
| F10 | 12, `total += troncos` | 12 | 0 |
| F10 | 10, `for troncos in viagens:` | 12 | 12 |
| F10 | 11, `total = 0` | 5 | 12 |
| F10 | 12, `total += troncos` | 5 | 0 |
| F10 | 10, `for troncos in viagens:` | 5 | 5 |

Na segunda volta, o `total` volta a 0 antes de somar o 5, e os 12 da primeira viagem perdem-se. O `total = 0` está dentro do ciclo, e devia estar antes dele. O Shift+F5 para a depuração.

Usa o F10 para passar por cima do que sabes que funciona, e o F11 para entrar na função que queres investigar.

## O registo de depuração, no fim do ficheiro

Na algoritmia, cada depuração ficava escrita num registo de depuração, com uma linha por passo da rotina. Rever: [O registo de depuração](../01-algoritmos/05-testar-depurar-e-melhorar.md#o-registo-de-depuração). Em Python, o registo é um comentário no fim do ficheiro, para as linhas do programa não mudarem de número.

No passo 3, verificar a hipótese, o depurador é a forma de ver os valores. No passo 5, voltar a testar tudo, o novo teste é correr outra vez todos os casos, como o teste de regressão da algoritmia. Se o caso que falhou não estava nas linhas de teste, passa a estar. Assim, se o erro voltar um dia, uma linha de teste dá por ele.

O `viagens.py` corrigido, com as linhas de teste e o registo:

```python
# viagens.py: soma os troncos das viagens à floresta com uma função.


def total_de_troncos(viagens):
    """Devolve a soma dos troncos de todas as viagens.

    Recebe a lista dos troncos de cada viagem, inteiros. Devolve um inteiro:
    a soma, ou 0 se a lista estiver vazia.
    """
    total = 0
    for troncos in viagens:
        total += troncos
    return total


# Testes da função sozinha: o valor devolvido e o que se esperava.
# print(total_de_troncos([]), "esperado: 0")
# print(total_de_troncos([12, 5]), "esperado: 17")
# print(total_de_troncos([12, 5, 10]), "esperado: 27")


print("Troncos recolhidos:", total_de_troncos([12, 5, 10]))

# Registo de depuração
# Erro observado: total_de_troncos([12, 5, 10]) devia dar 27 e deu 10.
#   É um erro de lógica: o programa correu até ao fim, sem mensagem.
#   Caso mínimo: total_de_troncos([12, 5]) devia dar 17 e deu 5.
# Hipótese: o total volta a 0 em cada volta do ciclo.
# Verificação: com o depurador, F11 na chamada e F10 no ciclo. No painel
#   Variables, o total passou de 12 para 0 no início da segunda volta.
# Correção: o total = 0 passou para antes do for, com quatro espaços.
# Novo teste: o programa escreve 27. Juntei três linhas de teste, com o
#   caso que falhou e o caso mínimo, e batem certo.
```

Agora aparece `Troncos recolhidos: 27`.

## Exemplo guiado: o tabuleiro de 30 casas

### Passo 1: O enunciado

> Num jogo de tabuleiro, o peão começa na casa 0 e tem de chegar exatamente à casa 30. Em cada jogada, o jogador lança um dado a sério e escreve o número que saiu, de 1 a 6. O peão avança esse número de casas. Se passar da casa 30, recua as casas que sobraram. Na casa 28, com um 5, avança 2 até à 30 e recua 3, para a 27. O jogo acaba quando o peão chega à casa 30, e o programa diz quantas jogadas foram precisas. Um texto que não seja um número de 1 a 6 não conta como jogada, e o programa pede outra vez.

```mermaid
graph LR
    A["casa 28"] -- "avança 2" --> B["casa 30"]
    B -- "recua 3" --> C["casa 27"]
```

O diagrama mostra a jogada do enunciado. Com um 5 na casa 28, o peão chega à 30 e ainda tem 3 casas por andar, que recua.

### Passo 2: As funções que fazem falta

A leitura do dado é a deste guia: a parte principal pergunta até `e_inteiro_entre(texto, 1, 6)` devolver `True`. As duas funções copiam-se tal como estão nas secções anteriores. A conta da casa nova passa para uma função que devolve, `nova_casa(casa, dado)`, para se testar sozinha. A parte principal repete as jogadas até a casa ser a 30 e conta-as.

### Passo 3: Os casos de teste, antes das funções

Os casos saem do enunciado. A fronteira é a casa 30: chegar lá exatamente, ou passar dela.

| Chamada | Esperado | Porque se escolheu |
| --- | ---: | --- |
| `nova_casa(0, 4)` | 4 | Uma jogada normal |
| `nova_casa(24, 6)` | 30 | Chega exatamente à 30 com o maior dado |
| `nova_casa(28, 2)` | 30 | Chega exatamente à 30 de perto |
| `nova_casa(28, 3)` | 29 | Passa uma casa além da 30, e recua uma |
| `nova_casa(28, 5)` | 27 | A jogada do enunciado |
| `nova_casa(29, 6)` | 25 | O maior recuo possível |

A `e_inteiro_entre` já se testou na secção 6, e para o dado chegam os casos dos limites. O `"3"` é normal, e o `"1"` e o `"6"` são os limites. O `"0"` e o `"7"`, logo fora deles, são inválidos, como o `"seis"` e o texto vazio.

### Passo 4: A função `nova_casa`, primeira versão

O `tabuleiro.py` começa pelas constantes, pelas duas funções do dado, copiadas das secções anteriores, e pela função nova:

```python
# tabuleiro.py: um peão que tem de chegar exatamente à casa 30 de um tabuleiro.
CASA_FINAL = 30
DADO_MINIMO = 1
DADO_MAXIMO = 6
```

```python
def nova_casa(casa, dado):
    """Devolve a casa onde o peão fica depois de andar o que o dado deu.

    Recebe a casa onde o peão está, um inteiro de 0 a 29, e o dado, um
    inteiro de 1 a 6. Devolve um inteiro: a casa nova. Se o peão passar
    da casa 30, recua as casas que sobraram, a contar da casa 30.
    """
    destino = casa + dado
    if destino > CASA_FINAL:
        sobra = destino - CASA_FINAL
        destino = casa - sobra
    return destino


# Testes das funções sozinhas: o valor devolvido e o que se esperava.
print(nova_casa(0, 4), "esperado: 4")
print(nova_casa(24, 6), "esperado: 30")
print(nova_casa(28, 2), "esperado: 30")
print(nova_casa(28, 3), "esperado: 29")
print(nova_casa(28, 5), "esperado: 27")
print(nova_casa(29, 6), "esperado: 25")
```

As linhas de teste do `e_inteiro_entre` com o dado também entram, e batem certo. As do `nova_casa` dão isto:

```text
4 esperado: 4
30 esperado: 30
30 esperado: 30
27 esperado: 29
25 esperado: 27
24 esperado: 25
```

Os três primeiros casos batem certo, e os três em que o peão passa da 30 falham.

### Passo 5: Depurar com método

1. Observar e reproduzir. Esperava-se 27 com `nova_casa(28, 5)`, e deu 25. É um erro de lógica, sem mensagem. O caso mínimo é `nova_casa(28, 3)`, com uma só casa a mais: esperava-se 29, e deu 27.
2. Hipótese. O recuo conta a partir da casa onde o peão estava, e não da casa 30.
3. Verificar. Com um ponto de paragem na linha de teste de `nova_casa(28, 3)`, o F5 para antes dela, e o F11 entra na função. Cada F10 avança uma linha, e o painel `Variables` mostra isto:

   | Depois de | Linha amarela | `destino` | `sobra` |
   | --- | --- | ---: | ---: |
   | F11 | `destino = casa + dado` | ainda não existe | ainda não existe |
   | F10 | `if destino > CASA_FINAL:` | 31 | ainda não existe |
   | F10 | `sobra = destino - CASA_FINAL` | 31 | ainda não existe |
   | F10 | `destino = casa - sobra` | 31 | 1 |
   | F10 | `return destino` | 27 | 1 |

   A sobra está certa, 1. É o recuo que parte do 28, a casa onde o peão estava: 28 menos 1 dá 27. A hipótese confirma-se.
4. Corrigir a causa. A linha `destino = casa - sobra` passa a `destino = CASA_FINAL - sobra`.
5. Novo teste. As seis linhas de teste batem certo, e as do `e_inteiro_entre` também. Já incluíam o caso mínimo, e por isso não há linha nova.

O registo fica no fim do ficheiro:

```python
# Registo de depuração
# Erro observado: nova_casa(28, 5) devia dar 27 e deu 25. Erro de lógica.
#   Caso mínimo: nova_casa(28, 3) devia dar 29 e deu 27.
# Hipótese: o recuo conta a partir da casa onde o peão estava, e não da 30.
# Verificação: com o depurador, na linha de teste de nova_casa(28, 3), a
#   sobra era 1, e o destino passou a 27, que é 28 menos 1.
# Correção: destino = casa - sobra passou a destino = CASA_FINAL - sobra.
# Novo teste: as seis linhas de teste da nova_casa batem certo.
```

### Passo 6: A parte principal

As linhas de teste desligam-se com `#`, e entra a parte principal. O programa completo, sem o registo do fim, fica assim:

```python
# tabuleiro.py: um peão que tem de chegar exatamente à casa 30 de um tabuleiro.
CASA_FINAL = 30
DADO_MINIMO = 1
DADO_MAXIMO = 6


def e_inteiro(texto):
    """Diz se um texto é um número inteiro.

    Recebe um texto, como o que o input devolve. Devolve True se o int
    consegue converter o texto num inteiro, e False se não consegue.
    """
    try:
        # Só interessa saber se a conversão dá erro: o número não se guarda.
        int(texto)
        return True
    except ValueError:
        return False


def e_inteiro_entre(texto, minimo, maximo):
    """Diz se um texto é um número inteiro de minimo a maximo.

    Recebe um texto e os dois limites, inteiros, com minimo menor ou igual
    a maximo. Devolve True se o texto for um inteiro dentro dos limites,
    incluídos, e False se não for um inteiro ou se estiver fora deles.
    """
    # Primeiro o número: sem esta pergunta, o int(texto) parava o programa.
    if not e_inteiro(texto):
        return False
    numero = int(texto)
    return numero >= minimo and numero <= maximo


def nova_casa(casa, dado):
    """Devolve a casa onde o peão fica depois de andar o que o dado deu.

    Recebe a casa onde o peão está, um inteiro de 0 a 29, e o dado, um
    inteiro de 1 a 6. Devolve um inteiro: a casa nova. Se o peão passar
    da casa 30, recua as casas que sobraram, a contar da casa 30.
    """
    destino = casa + dado
    if destino > CASA_FINAL:
        sobra = destino - CASA_FINAL
        destino = CASA_FINAL - sobra
    return destino


# Testes das funções sozinhas: o valor devolvido e o que se esperava.
# print(e_inteiro_entre("3", 1, 6), "esperado: True")
# print(e_inteiro_entre("0", 1, 6), "esperado: False")
# print(e_inteiro_entre("1", 1, 6), "esperado: True")
# print(e_inteiro_entre("6", 1, 6), "esperado: True")
# print(e_inteiro_entre("7", 1, 6), "esperado: False")
# print(e_inteiro_entre("seis", 1, 6), "esperado: False")
# print(e_inteiro_entre("", 1, 6), "esperado: False")
# print(nova_casa(0, 4), "esperado: 4")
# print(nova_casa(24, 6), "esperado: 30")
# print(nova_casa(28, 2), "esperado: 30")
# print(nova_casa(28, 3), "esperado: 29")
# print(nova_casa(28, 5), "esperado: 27")
# print(nova_casa(29, 6), "esperado: 25")


# A parte principal: o peão anda até chegar exatamente à casa 30.
casa = 0
jogadas = 0
while casa != CASA_FINAL:
    texto = input("Dado (1 a 6)? ")
    # Um texto que não é um dado não conta como jogada: pede-se outra vez.
    while not e_inteiro_entre(texto, DADO_MINIMO, DADO_MAXIMO):
        texto = input("Isso não é um dado. Escreve de 1 a 6: ")
    casa = nova_casa(casa, int(texto))
    jogadas += 1
    print("O peão está na casa", casa)
print("Chegaste à casa 30 em", jogadas, "jogadas.")
```

Lê o programa a partir da parte principal, no fim. O ciclo de fora dá uma volta por jogada, até o peão estar na casa 30. O ciclo de dentro só deixa passar um dado de 1 a 6, e por isso uma jogada recusada não chega ao `jogadas += 1`. As contas estão no `nova_casa`, testado no passo 4 e corrigido no passo 5.

### Passo 7: Correr os casos

Com os dados 6, 6, 6, 6, 4, 5 e 3, o ecrã fica assim:

```text
Dado (1 a 6)? 6
O peão está na casa 6
Dado (1 a 6)? 6
O peão está na casa 12
Dado (1 a 6)? 6
O peão está na casa 18
Dado (1 a 6)? 6
O peão está na casa 24
Dado (1 a 6)? 4
O peão está na casa 28
Dado (1 a 6)? 5
O peão está na casa 27
Dado (1 a 6)? 3
O peão está na casa 30
Chegaste à casa 30 em 7 jogadas.
```

Na sexta jogada, o peão passou da 30 e recuou para a 27, como no enunciado. Mais dois casos:

| O que escreves | O que deves ver |
| --- | --- |
| `6`, `seis`, `7`, `6`, `6`, `6`, `6` | Duas vezes `Isso não é um dado`, e `Chegaste à casa 30 em 5 jogadas.` |
| `5`, `5`, `5`, `5`, `5`, `6`, `6`, `6`, `1` | O peão passa da 30 em três jogadas seguidas, e chega em 9 jogadas |

Os dois casos dão o que a tabela diz. No primeiro, o `seis` e o `7` não contaram como jogadas.

## Erros frequentes

### A variável do `try` usada depois do `except`

```python
# pedido_fora.py: usa as tábuas depois do try, mesmo quando a conversão falhou.
texto = input("Quantas tábuas queres? ")
try:
    tabuas = int(texto)
except ValueError:
    print("Isso não é um número inteiro.")
print("Pedido registado:", tabuas, "tábuas")
```

Com `doze`, o programa escreve `Isso não é um número inteiro.` e para com `NameError: name 'tabuas' is not defined`. A conversão falhou, e `tabuas` nunca chegou a ter valor. Corrige-se pondo o que usa o número dentro do `try`, ou validando antes de converter, com o `while not e_inteiro(texto):`.

### O `except` dentro do bloco do `try`

Com o `except` quatro espaços para dentro, alinhado com as linhas do `try`, o programa nem começa: dá `SyntaxError: invalid syntax`, a apontar o `except`. O `except` fica na coluna do `try`, e só o bloco dele leva os quatro espaços.

### O programa não para no ponto de paragem

Corre-se o programa com o botão de correr, o triângulo do canto de cima, e o depurador não para. Esse botão corre sem o depurador: usa o F5, ou `Start Debugging`, no menu Run. Se mesmo assim não parar, o programa não passou pela linha marcada. Põe o ponto de paragem numa linha que corre sempre, como a primeira da parte principal.

## Palavras novas deste guia

- Exceção: em Python, um erro de execução, com o seu nome, como o `ValueError`; para o programa, a não ser que o programa a apanhe.
- `try`: a palavra que abre o bloco das linhas que se tentam executar.
- `except`: a palavra que diz a exceção que se apanha e abre o bloco do que se faz quando ela acontece.
- Depurador: a ferramenta que corre o programa e o deixa parar onde quiseres, para veres o valor de cada variável.
- Ponto de paragem: em inglês *breakpoint*, a linha marcada onde o depurador para o programa, antes de a executar.

## O que vem a seguir

No tema seguinte, Decompor e documentar, planeias um programa pequeno em funções, antes de o escreveres, e preparas o manual de quem o vai usar.

## Para saber mais

- [Erros e exceções](https://docs.python.org/3/tutorial/errors.html): a parte do tutorial oficial do Python, em inglês, sobre as mensagens de erro, o `try` e o `except`.
- [Depurar Python no VS Code](https://code.visualstudio.com/docs/python/debugging): a página oficial do VS Code, em inglês, sobre o depurador de Python.

![Rodapé](../imagens/rodape.png)
