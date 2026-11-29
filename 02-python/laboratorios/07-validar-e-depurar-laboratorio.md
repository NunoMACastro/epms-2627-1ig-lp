![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Validar e depurar

## O que vais construir

Vais fazer a bancada do laboratório 03 aguentar enganos, no ficheiro `bancada_segura.py`. Um texto que não é um número, ou um número fora de 1 a 5, já não fecha o programa: a bancada pede outra vez. Pelo caminho, segues o programa com o depurador do VS Code e registas um erro. No fim, o ecrã fica assim:

```text
Quantos baús queres construir (1 a 5)? três
Pedido inválido. Escreve um número de 1 a 5: 9
Pedido inválido. Escreve um número de 1 a 5: 2
Pedido aceite. Baús construídos: 2
Tábuas no inventário: 8
```

1. [Fase 1: Um erro de execução tem nome: a exceção](#fase-1-um-erro-de-execução-tem-nome-a-exceção)
2. [Fase 2: Apanhar o `ValueError` com `try` e `except`](#fase-2-apanhar-o-valueerror-com-try-e-except)
3. [Fase 3: O `except` diz que erro apanha](#fase-3-o-except-diz-que-erro-apanha)
4. [Fase 4: Perguntar se o texto é um número, antes de converter](#fase-4-perguntar-se-o-texto-é-um-número-antes-de-converter)
5. [Fase 5: Primeiro o número, depois o intervalo](#fase-5-primeiro-o-número-depois-o-intervalo)
6. [Fase 6: Os casos inválidos também se testam](#fase-6-os-casos-inválidos-também-se-testam)
7. [Fase 7: O depurador para num ponto de paragem](#fase-7-o-depurador-para-num-ponto-de-paragem)
8. [Fase 8: Avançar uma linha de cada vez, com F10 e F11](#fase-8-avançar-uma-linha-de-cada-vez-com-f10-e-f11)
9. [Fase 9: O registo de depuração, no fim do ficheiro](#fase-9-o-registo-de-depuração-no-fim-do-ficheiro)

## O que precisas

- A pasta `lp-python`, aberta no VS Code, e o terminal do VS Code a trabalhar nessa pasta.
- O comando com que corres os teus programas: `python`, `py` ou `python3`. Neste laboratório aparece `python`, e trocas pelo teu, se for outro.
- A extensão Python, da Microsoft, que instalaste no tema 01. É ela que traz o depurador.
- O ficheiro completo da [Paragem 5 do laboratório 03](03-selecao-laboratorio.md#paragem-5), que é o ponto de partida. Toda a gente parte dele, mesmo quem não acabou o laboratório 03, e o teu `bancada.py` fica como está.

## Preparar o projeto

1. Cria o ficheiro novo. No painel Explorer, passa o rato por cima de `LP-PYTHON`, carrega no ícone `New File...`, escreve `bancada_segura.py` e carrega em Enter.

2. Abre a [Paragem 5 do laboratório 03](03-selecao-laboratorio.md#paragem-5) e copia o ficheiro completo que lá está, da primeira à última linha, para o `bancada_segura.py`.

3. A primeira linha diz o nome e o papel do ficheiro. Troca-a por esta:

   ```python
   # bancada_segura.py: a bancada de construção do inventário, que aguenta enganos.
   ```

4. Guarda, corre e escreve `3`:

   ```bash
   python bancada_segura.py
   ```

   O que deves ver:

   ```text
   Quantos baús queres construir (1 a 5)? 3
   Pedido aceite. Baús construídos: 3
   Tábuas no inventário: 0
   ```

   É o ecrã do laboratório 03, com o mesmo pedido. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

## Fase 1: Um erro de execução tem nome: a exceção

Escreves de propósito textos que não são números, e lês o nome da exceção na última linha da mensagem. Rever: [Um erro de execução tem nome: a exceção](../07-validar-e-depurar.md#um-erro-de-execução-tem-nome-a-exceção).

1. Corre o programa e escreve `três`, por extenso. O que deves ver:

   ```text
   Quantos baús queres construir (1 a 5)? três
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\bancada_segura.py", line 10, in <module>
       baus = int(input("Quantos baús queres construir (1 a 5)? "))
              ~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   ValueError: invalid literal for int() with base 10: 'três'
   ```

   O programa parou na linha 10, a da leitura, antes de escrever qualquer resposta. A exceção é o `ValueError`: o `int` recebeu um texto que não consegue converter.

2. Corre mais duas vezes: carrega só em Enter, e depois escreve `2.5`. O que deves ver, na última linha: `ValueError: invalid literal for int() with base 10: ''` e `ValueError: invalid literal for int() with base 10: '2.5'`. Três enganos diferentes dão a mesma exceção, com o texto escrito entre aspas simples no fim.

### Paragem 1

O programa ainda para com os três textos, e sabes o nome da exceção.

Pensa antes de continuares: a linha 9, `tabuas = 24`, chegou a correr? A resposta: sim. É um erro de execução, e as linhas antes da 10 correram. Só não se vê, porque a linha 9 não escreve nada.

## Fase 2: Apanhar o `ValueError` com `try` e `except`

Escreves a função `e_inteiro`, que tenta converter o texto dentro de um `try` e devolve `True` ou `False`. O `except ValueError` apanha a exceção da conversão. Rever: [Apanhar o `ValueError` com `try` e `except`](../07-validar-e-depurar.md#apanhar-o-valueerror-com-try-e-except).

1. Escreve a função. Entre `MAXIMO_BAUS = 5` e `tabuas = 24` já há uma linha em branco. Acrescenta lá a função e, por baixo dela, um comentário para a parte principal. Ficam duas linhas em branco antes do `def` e duas antes do comentário:

   ```python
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


   # A parte principal: um pedido de baús na bancada.
   ```

   A linha do comentário fica logo por cima de `tabuas = 24`. Guarda, corre e escreve `3`. O que deves ver: o ecrã da preparação. A função ainda não é chamada, e por isso nada muda.

2. Testa a função sozinha. Entre a função e o comentário da parte principal, acrescenta estas linhas de teste, com duas linhas em branco antes e duas depois:

   ```python
   # Testes das funções sozinhas: o valor devolvido e o que se esperava.
   print(e_inteiro("3"), "esperado: True")
   print(e_inteiro("três"), "esperado: False")
   print(e_inteiro(""), "esperado: False")
   print(e_inteiro("2.5"), "esperado: False")
   ```

   Guarda, corre e escreve `3`. O que deves ver no início, antes da pergunta:

   ```text
   True esperado: True
   False esperado: False
   False esperado: False
   False esperado: False
   ```

   As quatro linhas batem certo. Com `"três"`, o `int` deu `ValueError` dentro do `try`, e o `except` devolveu `False` sem parar o programa.

3. Desliga as linhas de teste. Seleciona as quatro linhas que começam por `print(e_inteiro` e escolhe `Toggle Line Comment`, no menu Edit. Guarda, corre e escreve `3`. O que deves ver: o ecrã da preparação, sem as linhas de teste.

### Paragem 2

O ficheiro tem a função `e_inteiro`, com as quatro linhas de teste desligadas, e o ecrã é o da preparação.

Pensa antes de continuares: com `três`, o programa ainda para na leitura? A resposta: sim. A função já existe, mas a leitura continua a ser `int(input(...))`, e a parte principal ainda não pergunta nada à função.

## Fase 3: O `except` diz que erro apanha

Estragas a função de propósito, com um nome mal escrito, e vês o que acontece com um `except` sem nome e com o `except ValueError`. Rever: [O `except` diz que erro apanha](../07-validar-e-depurar.md#o-except-diz-que-erro-apanha).

1. Provoca dois erros de propósito. Na função, troca `int(texto)` por `int(textp)`, com um `p`, e troca `except ValueError:` por `except:`. Liga outra vez as quatro linhas de teste, com `Toggle Line Comment`. Guarda, corre e escreve `3`. O que deves ver no início:

   ```text
   False esperado: True
   False esperado: False
   False esperado: False
   False esperado: False
   ```

   O primeiro teste falha, sem nenhuma mensagem. O `textp` deu `NameError`, e o `except:` sem nome apanhou-o como se o texto não fosse um número. Assim, a função diz `False` a tudo.

2. Volta a pôr `except ValueError:`, e deixa o `textp`. Guarda e corre. O que deves ver:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\bancada_segura.py", line 25, in <module>
       print(e_inteiro("3"), "esperado: True")
             ~~~~~~~~~^^^^^
     File "C:\Users\aluno\Documents\lp-python\bancada_segura.py", line 18, in e_inteiro
       int(textp)
           ^^^^^
   NameError: name 'textp' is not defined. Did you mean: 'texto'?
   ```

   O `except ValueError` não apanha o `NameError`, e o erro do código aparece, com a linha 18. A mensagem aponta duas linhas: a linha de teste que chamou a função e a linha dentro dela onde o programa parou.

3. Corrige a causa: troca `textp` por `texto`. Guarda, corre e escreve `3`. As quatro linhas de teste voltam a bater certo. Desliga-as outra vez e guarda.

### Paragem 3

A função está como no fim da fase 2, com o `except ValueError` e as linhas de teste desligadas.

Pensa antes de continuares: com o `except:` sem nome, porque é que os testes de `"três"`, `""` e `"2.5"` passaram, se a função estava errada? A resposta: esperavam `False`, e a função dava `False` a tudo. Só o teste com um número verdadeiro, o `"3"`, mostrou o erro.

## Fase 4: Perguntar se o texto é um número, antes de converter

A leitura passa a guardar o texto e a pedi-lo outra vez enquanto `e_inteiro` disser que não é um número. É a validação repetida do tema 04, com a pergunta feita ao texto. Rever: [Perguntar se o texto é um número, antes de converter](../07-validar-e-depurar.md#perguntar-se-o-texto-é-um-número-antes-de-converter).

1. Na parte principal, troca a linha da leitura, `baus = int(input("Quantos baús queres construir (1 a 5)? "))`, por estas cinco:

   ```python
   texto = input("Quantos baús queres construir (1 a 5)? ")
   # Enquanto o texto não for um número inteiro, pede-se outra vez.
   while not e_inteiro(texto):
       texto = input("Isso não é um número inteiro. Quantos baús (1 a 5)? ")
   baus = int(texto)
   ```

2. Guarda e corre. Escreve `três`, depois carrega só em Enter, e depois escreve `3`. O que deves ver:

   ```text
   Quantos baús queres construir (1 a 5)? três
   Isso não é um número inteiro. Quantos baús (1 a 5)? 
   Isso não é um número inteiro. Quantos baús (1 a 5)? 3
   Pedido aceite. Baús construídos: 3
   Tábuas no inventário: 0
   ```

   O programa pediu mais duas vezes, e o `3` passou. Os enganos já não fecham a bancada.

3. Corre outra vez e escreve `9`. O que deves ver: `Pedido inválido: pede de 1 a 5 baús.` e `Tábuas no inventário: 24`. O 9 é um número inteiro, e passou pelo `while`. É o `if` do laboratório 03 que o recusa, sem pedir outra vez.

### Paragem 4

Um texto que não é um número faz a bancada pedir outra vez. Um número fora de 1 a 5 ainda é recusado de uma só vez.

Pensa antes de continuares: porque é que o `baus = int(texto)`, a seguir ao ciclo, já não dá `ValueError`? A resposta: o `while` só acaba quando `e_inteiro(texto)` devolve `True`. Quando o programa chega a essa linha, o texto converte-se de certeza.

## Fase 5: Primeiro o número, depois o intervalo

A função `e_inteiro_entre` junta as duas perguntas: primeiro se o texto é um número, depois se está de 1 a 5. Com ela, um número fora do intervalo também faz pedir outra vez. Rever: [Primeiro o número, depois o intervalo](../07-validar-e-depurar.md#primeiro-o-número-depois-o-intervalo).

1. Escreve a função a seguir à `e_inteiro`, com duas linhas em branco antes e duas depois:

   ```python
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
   ```

2. Na parte principal, troca o comentário, o `while` e a linha do corpo dele por estas três:

   ```python
   # Enquanto o texto não for um número de 1 a 5, pede-se outra vez.
   while not e_inteiro_entre(texto, MINIMO_BAUS, MAXIMO_BAUS):
       texto = input("Pedido inválido. Escreve um número de 1 a 5: ")
   ```

3. Tira o ramo que já não corre. Depois do ciclo, o número está sempre de 1 a 5, e o `if` do pedido inválido nunca dá `True`. Troca o comentário da validação, esse `if` e o seu `print`, e a linha do `elif`, por estas duas:

   ```python fragment o início da cadeia: o bloco do pedido aceite fica como estava
   # O pedido já é um número de 1 a 5: falta ver se as tábuas chegam.
   if precisas <= tabuas:
   ```

   O resto da cadeia, o bloco do pedido aceite e o `else` do pedido recusado, fica como estava.

4. Guarda e corre. Escreve `três`, `9`, `0` e `2`. O que deves ver:

   ```text
   Quantos baús queres construir (1 a 5)? três
   Pedido inválido. Escreve um número de 1 a 5: 9
   Pedido inválido. Escreve um número de 1 a 5: 0
   Pedido inválido. Escreve um número de 1 a 5: 2
   Pedido aceite. Baús construídos: 2
   Tábuas no inventário: 8
   ```

   Os dois tipos de engano fazem pedir outra vez, e só o 2 chega à conta das tábuas.

5. Provoca um erro de propósito. Na `e_inteiro_entre`, passa a linha `numero = int(texto)` para logo a seguir ao comentário, antes do `if`. Guarda, corre e escreve `três`. O que deves ver:

   ```text
   Quantos baús queres construir (1 a 5)? três
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\bancada_segura.py", line 49, in <module>
       while not e_inteiro_entre(texto, MINIMO_BAUS, MAXIMO_BAUS):
                 ~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     File "C:\Users\aluno\Documents\lp-python\bancada_segura.py", line 32, in e_inteiro_entre
       numero = int(texto)
   ValueError: invalid literal for int() with base 10: 'três'
   ```

   A conversão correu antes da pergunta, e o `ValueError` voltou. Põe a linha outra vez a seguir ao `return False` e guarda.

### Paragem 5

A bancada pede outra vez até haver um número de 1 a 5. O ficheiro `bancada_segura.py` completo, como deve estar agora:

```python
# bancada_segura.py: a bancada de construção do inventário, que aguenta enganos.
# O jogador pede baús, e o programa aceita ou recusa o pedido.

# As regras do jogo, que não mudam enquanto o programa corre.
TABUAS_POR_BAU = 8
MINIMO_BAUS = 1
MAXIMO_BAUS = 5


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


# Testes das funções sozinhas: o valor devolvido e o que se esperava.
# print(e_inteiro("3"), "esperado: True")
# print(e_inteiro("três"), "esperado: False")
# print(e_inteiro(""), "esperado: False")
# print(e_inteiro("2.5"), "esperado: False")


# A parte principal: um pedido de baús na bancada.
tabuas = 24
texto = input("Quantos baús queres construir (1 a 5)? ")
# Enquanto o texto não for um número de 1 a 5, pede-se outra vez.
while not e_inteiro_entre(texto, MINIMO_BAUS, MAXIMO_BAUS):
    texto = input("Pedido inválido. Escreve um número de 1 a 5: ")
baus = int(texto)
precisas = baus * TABUAS_POR_BAU

# O pedido já é um número de 1 a 5: falta ver se as tábuas chegam.
if precisas <= tabuas:
    tabuas = tabuas - precisas
    print("Pedido aceite. Baús construídos:", baus)
else:
    # Esta conta só se faz quando o pedido é recusado.
    faltam = precisas - tabuas
    print("Pedido recusado. Faltam", faltam, "tábuas.")
print("Tábuas no inventário:", tabuas)
```

As duas funções estão em cima, por baixo das constantes, e só a `e_inteiro_entre` é chamada na parte principal. É ela que chama a `e_inteiro`, antes de converter.

Pensa antes de continuares: a constante `MINIMO_BAUS` ainda serve para alguma coisa? A resposta: sim. É o argumento `minimo` da chamada no `while`. Se o mínimo mudar, muda-se só a constante.

## Fase 6: Os casos inválidos também se testam

Testas a `e_inteiro_entre` com casos normais, de fronteira e inválidos, e corres a parte principal com uma tabela de casos. Rever: [Os casos inválidos também se testam](../07-validar-e-depurar.md#os-casos-inválidos-também-se-testam).

1. Escreve as linhas de teste. Logo a seguir às linhas de teste desligadas, sem linha em branco, acrescenta:

   ```python
   print(e_inteiro_entre("3", 1, 5), "esperado: True")
   print(e_inteiro_entre("0", 1, 5), "esperado: False")
   print(e_inteiro_entre("1", 1, 5), "esperado: True")
   print(e_inteiro_entre("2", 1, 5), "esperado: True")
   print(e_inteiro_entre("4", 1, 5), "esperado: True")
   print(e_inteiro_entre("5", 1, 5), "esperado: True")
   print(e_inteiro_entre("6", 1, 5), "esperado: False")
   print(e_inteiro_entre("-2", 1, 5), "esperado: False")
   print(e_inteiro_entre("três", 1, 5), "esperado: False")
   print(e_inteiro_entre("", 1, 5), "esperado: False")
   print(e_inteiro_entre("3 baús", 1, 5), "esperado: False")
   ```

   O `"3"` é o caso normal. Do `"0"` ao `"6"`, são os três casos de cada limite. Os quatro últimos são inválidos de tipos diferentes: um negativo, um número por extenso, o Enter sem nada e um número com mais texto.

2. Guarda, corre e escreve `3`. As onze linhas do início batem certo, todas com o devolvido igual ao esperado.

3. Antes de correres, prevê o que dá `e_inteiro_entre("4.0", 1, 5)`. Acrescenta esta linha provisória a seguir às linhas de teste, guarda, corre e escreve `3`:

   ```python
   print(e_inteiro_entre("4.0", 1, 5))
   ```

   O que deves ver, a seguir às onze linhas: `False`. O 4.0 vale o mesmo que o 4, mas o `int` só converte textos escritos como inteiros, sem ponto. Apaga a linha provisória e desliga as onze linhas de teste.

4. Corre a parte principal com os casos desta tabela, um de cada vez, e compara o fim do ecrã com a tabela:

   | O que escreves | O que deves ver no fim |
   | --- | --- |
   | `3` | `Pedido aceite. Baús construídos: 3` e `Tábuas no inventário: 0` |
   | `três`, depois `2` | Um `Pedido inválido`, e `Pedido aceite. Baús construídos: 2` e `Tábuas no inventário: 8` |
   | `6`, depois `4` | Um `Pedido inválido`, e `Pedido recusado. Faltam 8 tábuas.` e `Tábuas no inventário: 24` |
   | Enter, depois `0`, depois `1` | Dois `Pedido inválido`, e `Pedido aceite. Baús construídos: 1` e `Tábuas no inventário: 16` |
   | `5` | `Pedido recusado. Faltam 16 tábuas.` e `Tábuas no inventário: 24` |

### Paragem 6

As linhas de teste das duas funções estão no ficheiro, desligadas, e os cinco casos da tabela dão o que ela diz.

Pensa antes de continuares: porque é que a parte principal se testa com uma tabela, a correr, e não com linhas de teste? A resposta: a parte principal lê do teclado. Uma linha de teste ficava parada à espera de que escrevesses. As funções não leem, e por isso testam-se sozinhas.

## Fase 7: O depurador para num ponto de paragem

Pões um ponto de paragem na linha do `while` e vês, no painel `Variables`, o texto de cada volta. Rever: [O depurador para num ponto de paragem](../07-validar-e-depurar.md#o-depurador-para-num-ponto-de-paragem).

1. Põe o ponto de paragem. A linha 60 é a do `while not e_inteiro_entre(...)`. Clica à esquerda do número 60, na margem do editor. O que deves ver: um ponto vermelho à esquerda do 60. Um segundo clique tira-o.

2. Começa a depurar: carrega em F5. Num portátil ou no Mac, pode ser Fn+F5. Se o VS Code perguntar que depurador usar, escolhe `Python Debugger` e, a seguir, `Python File`. O que deves ver: o terminal faz a pergunta dos baús, como sempre.

3. Clica no terminal, escreve `três` e carrega em Enter. O que deves ver: a linha 60 marcada a amarelo, e uma barra pequena de botões em cima, a meio. O programa parou antes de correr a linha 60. Na barra lateral, o painel `Variables` abre na parte `Locals`: procura `texto`, que tem `'três'`. Os grupos fechados, como `special variables`, não fazem falta.

4. Carrega em F5 para continuar. O programa corre a linha 60, e o terminal pede outra vez: `Pedido inválido. Escreve um número de 1 a 5:`. Sempre que o programa para, o VS Code põe o cursor no editor. Clica no terminal antes de escreveres, senão o que escreves vai parar ao código. Escreve `9`. O que deves ver: o programa parado outra vez na linha 60, e `texto` com `'9'`. A linha do `while` corre em cada volta, e o programa para lá em todas.

5. Carrega em F5, clica no terminal, escreve `2` e carrega outra vez em F5. O que deves ver no terminal: `Pedido aceite. Baús construídos: 2` e `Tábuas no inventário: 8`. Com o 2, o ciclo acabou, e o programa correu até ao fim.

### Paragem 7

Sabes pôr um ponto de paragem, começar com F5 e ver uma variável no painel `Variables`. O ponto de paragem da linha 60 fica, para a fase seguinte.

Pensa antes de continuares: no passo 3, o painel mostrava `baus`? A resposta: não. A linha 62, `baus = int(texto)`, ainda não tinha corrido, e a variável ainda não existia.

## Fase 8: Avançar uma linha de cada vez, com F10 e F11

Avanças uma linha de cada vez com F10 e entras na função `e_inteiro_entre` com F11, para veres as variáveis dela. Rever: [Avançar uma linha de cada vez, com F10 e F11](../07-validar-e-depurar.md#avançar-uma-linha-de-cada-vez-com-f10-e-f11).

1. Carrega em F5, clica no terminal e escreve `9`. O que deves ver: o programa parado na linha 60, com `texto` a `'9'`.

2. Carrega em F10. A linha 60 corre inteira, com a chamada da função, e a condição dá `True`. O que deves ver: a linha 61 a amarelo, a do `input` do corpo.

3. Carrega em F10 outra vez. O terminal pede outra vez o número. Clica no terminal, escreve `2` e carrega em Enter. O que deves ver: a linha 60 a amarelo outra vez, e `texto` com `'2'`.

4. Carrega em F11, para entrares na função que a linha 60 chama. O que deves ver: a linha 32, `if not e_inteiro(texto):`, a amarelo, dentro da `e_inteiro_entre`. No painel `Variables`, aparecem as variáveis da função: `texto` com `'2'`, `minimo` com 1 e `maximo` com 5. No Mac, se o F11 mostrar a secretária, usa o botão `Step Into` da barra de depuração.

5. Carrega em F10 duas vezes. O que deves ver: primeiro a linha 34, `numero = int(texto)`, e depois a linha 35, a do `return`, com `numero` a 2 no painel. O F10 da linha 32 correu a `e_inteiro` inteira, sem entrar nela, e deu `True`.

6. Carrega em F5. O que deves ver: o programa corre até ao fim, com `Pedido aceite. Baús construídos: 2`. A linha 60 não volta a parar, porque o ciclo acabou.

### Paragem 8

Sabes avançar uma linha com F10 e entrar numa função com F11. O ponto de paragem da linha 60 continua lá.

Pensa antes de continuares: no passo 4, porque é que a parte `Locals` do painel deixou de mostrar `tabuas`? A resposta: `Locals` mostra as variáveis do sítio onde o programa está parado, e dentro da função são os parâmetros e as variáveis locais dela. As da parte principal, como `tabuas`, passam para a parte `Globals`, que está fechada.

## Fase 9: O registo de depuração, no fim do ficheiro

Provocas um erro de lógica e encontras a causa com a rotina da depuração e com o depurador. Depois, escreves o registo num comentário no fim do ficheiro. Rever: [O registo de depuração, no fim do ficheiro](../07-validar-e-depurar.md#o-registo-de-depuração-no-fim-do-ficheiro).

1. Provoca o erro. Na linha 61, apaga `texto = `, e deixa os quatro espaços e o `input`:

   ```python fragment fica dentro do while, com os quatro espaços
       input("Pedido inválido. Escreve um número de 1 a 5: ")
   ```

2. Observa e reproduz. Corre o programa no terminal, sem o depurador, com `python bancada_segura.py`. Escreve `9` e depois `2`. O que deves ver: o programa pede outra vez, mesmo com o 2, e não para de pedir. Clica no terminal e carrega em Ctrl+C. O fim do ecrã é parecido com isto:

   ```text
   Pedido inválido. Escreve um número de 1 a 5: 2
   Pedido inválido. Escreve um número de 1 a 5: ^CTraceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\bancada_segura.py", line 61, in <module>
       input("Pedido inválido. Escreve um número de 1 a 5: ")
       ~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   KeyboardInterrupt
   ```

   O `KeyboardInterrupt` é a exceção do Ctrl+C, que tu provocaste, e não o erro. É um erro de lógica: o programa corria sem mensagem, mas não fazia o que devia. O caso mínimo é o `9` e depois o `2`.

3. Formula uma hipótese: o texto escrito no corpo do `while` não fica guardado em `texto`, e o `while` volta a testar o 9.

4. Verifica a hipótese com o depurador. O ponto de paragem da linha 60 ainda lá está. Carrega em F5 e responde `9` no terminal, depois de clicares nele. Carrega duas vezes em F10 e, de novo no terminal, responde `2`. O que deves ver: a linha 60 outra vez a amarelo, e `texto` ainda com `'9'`. O 2 foi lido, mas não ficou em lado nenhum. A hipótese confirma-se. Carrega em Shift+F5 para parar.

5. Corrige a causa: volta a escrever `texto = ` no início da linha 61, depois dos quatro espaços.

6. Faz o novo teste. Corre os cinco casos da tabela da fase 6, e confirma que dão o que ela diz. Liga as linhas de teste das duas funções, confirma que batem certo e desliga-as outra vez. A correção não mexeu nas funções, mas o novo teste corre tudo.

7. Escreve o registo. No fim do ficheiro, depois de uma linha em branco, acrescenta:

   ```python
   # Registo de depuração
   # Erro observado: com 9 e depois 2, esperava-se "Pedido aceite. Baús
   #   construídos: 2", e o programa pedia outra vez, sem parar.
   #   É um erro de lógica: o programa corria sem mensagem.
   # Hipótese: o texto escrito no corpo do while não ficava guardado em texto,
   #   e o while voltava a testar o 9.
   # Verificação: com o depurador, ponto de paragem na linha 60 e F10 duas
   #   vezes. Depois de escrever 2, o painel Variables mostrava texto com '9'.
   # Correção: na linha 61, o input voltou a ter texto = à frente.
   # Novo teste: os cinco casos da fase 6 e as linhas de teste batem certo.
   ```

   Guarda e corre com `três`, `9` e `2`. O que deves ver: o ecrã de [O que vais construir](#o-que-vais-construir). O registo é só comentários, e não muda o que o programa faz. No fim, tira o ponto de paragem da linha 60 com um clique, para o F5 seguinte não parar lá.

### Paragem 9

O `bancada_segura.py` está completo. O ficheiro, como deve estar no fim:

```python
# bancada_segura.py: a bancada de construção do inventário, que aguenta enganos.
# O jogador pede baús, e o programa aceita ou recusa o pedido.

# As regras do jogo, que não mudam enquanto o programa corre.
TABUAS_POR_BAU = 8
MINIMO_BAUS = 1
MAXIMO_BAUS = 5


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


# Testes das funções sozinhas: o valor devolvido e o que se esperava.
# print(e_inteiro("3"), "esperado: True")
# print(e_inteiro("três"), "esperado: False")
# print(e_inteiro(""), "esperado: False")
# print(e_inteiro("2.5"), "esperado: False")
# print(e_inteiro_entre("3", 1, 5), "esperado: True")
# print(e_inteiro_entre("0", 1, 5), "esperado: False")
# print(e_inteiro_entre("1", 1, 5), "esperado: True")
# print(e_inteiro_entre("2", 1, 5), "esperado: True")
# print(e_inteiro_entre("4", 1, 5), "esperado: True")
# print(e_inteiro_entre("5", 1, 5), "esperado: True")
# print(e_inteiro_entre("6", 1, 5), "esperado: False")
# print(e_inteiro_entre("-2", 1, 5), "esperado: False")
# print(e_inteiro_entre("três", 1, 5), "esperado: False")
# print(e_inteiro_entre("", 1, 5), "esperado: False")
# print(e_inteiro_entre("3 baús", 1, 5), "esperado: False")


# A parte principal: um pedido de baús na bancada.
tabuas = 24
texto = input("Quantos baús queres construir (1 a 5)? ")
# Enquanto o texto não for um número de 1 a 5, pede-se outra vez.
while not e_inteiro_entre(texto, MINIMO_BAUS, MAXIMO_BAUS):
    texto = input("Pedido inválido. Escreve um número de 1 a 5: ")
baus = int(texto)
precisas = baus * TABUAS_POR_BAU

# O pedido já é um número de 1 a 5: falta ver se as tábuas chegam.
if precisas <= tabuas:
    tabuas = tabuas - precisas
    print("Pedido aceite. Baús construídos:", baus)
else:
    # Esta conta só se faz quando o pedido é recusado.
    faltam = precisas - tabuas
    print("Pedido recusado. Faltam", faltam, "tábuas.")
print("Tábuas no inventário:", tabuas)

# Registo de depuração
# Erro observado: com 9 e depois 2, esperava-se "Pedido aceite. Baús
#   construídos: 2", e o programa pedia outra vez, sem parar.
#   É um erro de lógica: o programa corria sem mensagem.
# Hipótese: o texto escrito no corpo do while não ficava guardado em texto,
#   e o while voltava a testar o 9.
# Verificação: com o depurador, ponto de paragem na linha 60 e F10 duas
#   vezes. Depois de escrever 2, o painel Variables mostrava texto com '9'.
# Correção: na linha 61, o input voltou a ter texto = à frente.
# Novo teste: os cinco casos da fase 6 e as linhas de teste batem certo.
```

As funções fazem as perguntas ao texto, e as suas linhas de teste ficam desligadas por baixo delas. A parte principal só lê, pede outra vez e faz a conta das tábuas. O registo fica no fim, sem mudar o número de nenhuma linha.

Pensa antes de terminares: o ponto de paragem da linha 60 fica guardado no ficheiro? A resposta: não. O ponto vermelho é do VS Code, e não do programa. Quem abrir o `bancada_segura.py` noutro computador não o vê.

## Se alguma coisa falhar

1. Guardaste as alterações? Só corre o que está guardado, também com o depurador.
2. O terminal está na pasta certa? O caminho escrito antes do `>` ou do `%` tem de acabar em `lp-python`.
3. Estás a correr o `bancada_segura.py`, e não o `bancada.py` do laboratório 03?
4. A tua mensagem tem outras palavras, ou não tem os sinais por baixo da linha? Noutras versões do Python, o nome do erro é o mesmo. Se o número da linha for outro, procura a linha pelo texto que a mensagem mostra.

### A lista do F5 não tem `Python Debugger`

Se a lista não tiver `Python Debugger`, a extensão Python não está instalada: no painel Extensions, procura Python, da Microsoft, e instala-a.

### O programa corre até ao fim sem parar no ponto de paragem

Correste com o botão de correr, o triângulo do canto de cima, que corre sem o depurador. Usa o F5, ou `Start Debugging`, no menu Run. Confirma também que o ponto vermelho está na linha do `while`.

### O que escrevi apareceu no código

Com o programa parado, o cursor fica no editor, e o que escreveste entrou no ficheiro. Desfaz com Ctrl+Z, ou Cmd+Z no Mac, até o código voltar ao que era, e guarda. Depois, clica no terminal antes de escreveres a resposta.

### O F5, o F10 ou o F11 não fazem nada, ou mudam o volume

Num portátil ou no Mac, as teclas de cima podem ter outras funções. Carrega na tecla Fn ao mesmo tempo, ou usa os botões da barra de depuração.

### `SyntaxError: invalid syntax` na linha do `except`

O `except` está na coluna errada. Fica alinhado com o `try`, com quatro espaços, e só o `return False` leva oito.

### `NameError: name 'e_inteiro_entre' is not defined`

A função não está escrita, ou está depois da parte principal. As duas funções ficam em cima, por baixo das constantes.

### Aparecem linhas com `esperado` antes da pergunta

Ficou uma linha de teste ligada. Seleciona as linhas que começam por `print(` e têm `esperado`, e desliga-as com `Toggle Line Comment`, no menu Edit.

### O programa pede outra vez, mesmo com um número de 1 a 5

Confirma que a linha 61 começa por `texto = `, depois dos quatro espaços, e que o `while` chama a `e_inteiro_entre` com `MINIMO_BAUS` e `MAXIMO_BAUS`. Para parar o programa, clica no terminal e carrega em Ctrl+C.

## Desafios

1. Vários pedidos. A bancada atende pedidos até se escrever 0, e as tábuas vão baixando de pedido para pedido. Um 0 acaba, um número de 1 a 5 é um pedido, e o resto faz pedir outra vez. Testa-o com 2, 2 e 0: o segundo pedido é recusado, porque só ficam 8 tábuas. Pista: o 0 passa a ser um número válido na pergunta, e há um ciclo à volta do pedido inteiro.

2. As tábuas do início. Antes do pedido, o programa pergunta quantas tábuas há no inventário, de 0 a 200, e pede outra vez enquanto a resposta não servir. Testa-o com `cem`, `300` e `40`, e depois com 5 baús. Pista: a `e_inteiro_entre` serve para as duas perguntas.

3. A confirmação. Antes de fazer a conta das tábuas, o programa pergunta `Confirmas o pedido (s/n)?` e só aceita `s` ou `n`. Com `n`, aparece `Pedido cancelado.`, e as tábuas não mudam. Testa-o também com `talvez`. Pista: para validar um texto que não é um número, não é preciso `try`.

## Antes de terminares

- [ ] O `bancada_segura.py` pede outra vez com um texto que não é um número e com um número fora de 1 a 5.
- [ ] As duas funções têm a sua docstring e as suas linhas de teste, desligadas com `#`.
- [ ] O registo de depuração da fase 9 está no fim do ficheiro.
- [ ] Sabes pôr um ponto de paragem, começar com F5, avançar com F10 e entrar numa função com F11.

![Rodapé](../../imagens/rodape.png)
