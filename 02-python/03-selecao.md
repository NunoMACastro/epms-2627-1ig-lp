![Cabeçalho](../imagens/cabecalho.png)

# Seleção

Neste guia, os teus programas passam a decidir: fazem uma coisa num caso e outra noutro, conforme os valores que leem. A ideia é a do `Se`, do `Senão se` e do `Senão` da algoritmia, e por isso o guia concentra-se no que muda em Python. O programa ainda não repete instruções: se um valor não serve, avisa e acaba.

Usa as decisões da algoritmia e o `input` do tema 02. Rever: [Seleção encadeada](../01-algoritmos/03-decisoes-e-validacao.md#seleção-encadeada), [Intervalos](../01-algoritmos/03-decisoes-e-validacao.md#intervalos), [Cada valor tem um tipo](02-dados-e-interacao.md#cada-valor-tem-um-tipo) e [Ler do teclado e converter](02-dados-e-interacao.md#ler-do-teclado-e-converter). Para praticar: [laboratório](laboratorios/03-selecao-laboratorio.md) e [ficha de exercícios](exercicios/03-selecao-exercicios.md).

## Neste guia

1. [As comparações dão `True` ou `False`](#as-comparações-dão-true-ou-false)
2. [Decidir com `if`](#decidir-com-if)
3. [Os dois pontos e a indentação são obrigatórios](#os-dois-pontos-e-a-indentação-são-obrigatórios)
4. [Dois caminhos: `if` e `else`](#dois-caminhos-if-e-else)
5. [Mais de dois caminhos: a cadeia com `elif`](#mais-de-dois-caminhos-a-cadeia-com-elif)
6. [Juntar condições com `and`, `or` e `not`](#juntar-condições-com-and-or-e-not)
7. [Validar um valor: dentro e fora de um intervalo](#validar-um-valor-dentro-e-fora-de-um-intervalo)
8. [Uma decisão dentro de outra](#uma-decisão-dentro-de-outra)
9. [Os casos de teste de cada ramo](#os-casos-de-teste-de-cada-ramo)
10. [Escolher entre valores certos com `match`](#escolher-entre-valores-certos-com-match)
11. [Exemplo guiado: a nota do teste, do pseudocódigo ao Python](#exemplo-guiado-a-nota-do-teste-do-pseudocódigo-ao-python)

## As comparações dão `True` ou `False`

No Pokémon GO, um Pidgey gasta 12 doces para evoluir, isto é, para passar a um Pokémon mais forte. O programa tem de saber se os teus chegam, e para isso compara-os com 12. Os operadores de comparação são os seis do pseudocódigo: `==`, `!=`, `<`, `<=`, `>` e `>=`. O resultado é um `bool`, que em Python se escreve `True` ou `False`, com maiúscula:

```text
>>> doces = 24
>>> doces >= 12
True
>>> doces == 36
False
>>> "Pikachu" == "pikachu"
False
```

Um só `=` guarda um valor, e dois, `==`, perguntam se dois valores são iguais. Num texto, as maiúsculas e os espaços contam: `"pikachu "`, com um espaço no fim, também é diferente de `"pikachu"`. Entre números, conta o valor, e não o tipo: `6 / 2 == 3` dá `True`. Rever: [Operadores de comparação](../01-algoritmos/03-decisoes-e-validacao.md#operadores-de-comparação).

## Decidir com `if`

Queres um aviso quando as Poké Balls, as bolas com que se apanham os Pokémon, estão quase a acabar, mas só nesse caso. É a seleção simples do pseudocódigo, com `if`, que quer dizer "se". A linha do `if` acaba em dois pontos, e o bloco fica por baixo, quatro espaços para dentro:

```python
# poucas_bolas.py: avisa quando as Poké Balls estão quase a acabar.
LIMITE_AVISO = 5

poke_balls = int(input("Quantas Poké Balls tens? "))
# O bloco do if só corre quando a condição dá True.
if poke_balls < LIMITE_AVISO:
    print("Atenção: tens poucas Poké Balls.")
print("Mochila verificada.")
```

Com 3 Poké Balls, aparecem `Atenção: tens poucas Poké Balls.` e `Mochila verificada.`. Com 12, aparece só a última frase, que está encostada à margem, fora do bloco. Rever: [Seleção simples](../01-algoritmos/03-decisoes-e-validacao.md#seleção-simples).

### O `=` no lugar do `==`

Numa condição, a pergunta leva dois sinais. Com um só, o Python recusa o programa:

```text
  File "C:\Users\aluno\Documents\lp-python\sem_bolas.py", line 3
    if poke_balls = 0:
       ^^^^^^^^^^^^^^
SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?
```

Quer dizer "escrita inválida: talvez quisesses `==`". É um erro de sintaxe, e nenhuma linha do programa corre.

## Os dois pontos e a indentação são obrigatórios

Como no pseudocódigo, só a indentação diz que linhas estão dentro de um bloco. A diferença é que o Python recusa o programa quando ela está errada. Os dois pontos anunciam que vem um bloco.

Sem os dois pontos no `poucas_bolas.py`, a mensagem é esta, com o `^` a apontar para o fim da linha:

```text
  File "C:\Users\aluno\Documents\lp-python\poucas_bolas.py", line 6
    if poke_balls < LIMITE_AVISO
                                ^
SyntaxError: expected ':'
```

Com o `print` do aviso encostado à margem, sem a indentação, a mensagem é outra:

```text
  File "C:\Users\aluno\Documents\lp-python\poucas_bolas.py", line 7
    print("Atenção: tens poucas Poké Balls.")
    ^^^^^
IndentationError: expected an indented block after 'if' statement on line 6
```

Um **`IndentationError`** é um erro de indentação. Em português: "esperava um bloco indentado depois do `if` da linha 6". Conta como erro de sintaxe: nenhuma linha correu, nem a do `input`.

Há um terceiro caso, sem mensagem nenhuma: o último `print` também com os quatro espaços, dentro do bloco. Com 3 Poké Balls, o programa dá o mesmo de antes. Com 12, não aparece nada depois da pergunta. É um erro de lógica, e só se vê num caso em que a condição dá `False`. Por isso, uma decisão testa-se sempre dos dois lados.

## Dois caminhos: `if` e `else`

Numa equipa cabem no máximo 6 Pokémon, e o programa tem de responder nos dois casos: cabem todos ou não cabem. A seleção composta escolhe entre dois blocos. O `Senão` escreve-se `else`, sem condição e com dois pontos, na mesma coluna do `if`.

```python
# equipa_cheia.py: uma equipa leva no máximo 6 Pokémon.
MAXIMO_NA_EQUIPA = 6

escolhidos = int(input("Quantos Pokémon queres na equipa? "))
if escolhidos <= MAXIMO_NA_EQUIPA:
    print("Cabem todos na equipa.")
else:
    print("Não cabem todos. Deixa alguns de fora.")
print("Fim da escolha.")
```

Com 5 e com 6 Pokémon, aparece `Cabem todos na equipa.`. Com 7, corre o bloco do `else`. Corre sempre um dos dois blocos, e só um, e o último `print` aparece nos dois casos. Rever: [Seleção composta](../01-algoritmos/03-decisoes-e-validacao.md#seleção-composta).

O `else` apanha todos os casos em que a condição do `if` deu `False`, e por isso não precisa de perguntar nada.

## Mais de dois caminhos: a cadeia com `elif`

O programa passa a dar três respostas sobre as Poké Balls: não tens nenhuma, tens poucas ou chegam. A seleção encadeada usava `Senão se`, e em Python escreve-se `elif`, com condição e dois pontos.

```python
# estado_bolas.py: diz se não tens Poké Balls, se tens poucas ou se chegam.
LIMITE_AVISO = 5

poke_balls = int(input("Quantas Poké Balls tens? "))
if poke_balls == 0:
    print("Não tens nenhuma")
elif poke_balls < LIMITE_AVISO:
    print("Tens poucas")
else:
    print("Chegam")
```

A primeira condição verdadeira ganha, como na algoritmia. Com 0, aparece `Não tens nenhuma`, e a segunda pergunta já não se faz. Com 3, aparece `Tens poucas`, e com 9, `Chegam`. Rever: [Seleção encadeada](../01-algoritmos/03-decisoes-e-validacao.md#seleção-encadeada).

O `if`, o `elif` e o `else` ficam na mesma coluna, e é isso que mostra que são a mesma cadeia. Uma cadeia pode ter os `elif` que forem precisos, e o `else` no fim é opcional.

### A ordem conta: o ramo inacessível

A ordem das condições muda o resultado. Com as duas perguntas trocadas, procura um número de Poké Balls que faça aparecer "Não tens nenhuma":

```python fragment a cadeia do estado_bolas.py, com as duas perguntas trocadas
if poke_balls < LIMITE_AVISO:
    print("Tens poucas")
elif poke_balls == 0:
    print("Não tens nenhuma")
else:
    print("Chegam")
```

Esse número não existe. Com 0, a primeira condição já dá `True`. Para chegar ao `elif`, é preciso ter 5 Poké Balls ou mais, e aí `poke_balls == 0` dá sempre `False`.

Um **ramo inacessível** é um ramo que nenhum valor consegue fazer correr. O programa corre sem mensagem, mas um caso do enunciado nunca é tratado. Para o encontrares, pergunta a cada ramo que valor o faz correr. Quando uma condição está contida noutra, como o 0 dentro de `poke_balls < 5`, a mais estreita vem primeiro.

## Juntar condições com `and`, `or` e `not`

Os operadores lógicos são os do pseudocódigo. Só mudam as palavras, escritas em minúsculas:

| Pseudocódigo | Python | Dá `True` quando |
| --- | --- | --- |
| `e` | `and` | as duas partes dão `True` |
| `ou` | `or` | pelo menos uma das partes dá `True` |
| `não` | `not` | a parte a seguir dá `False` |

Neste programa, para apanhar um Pokémon selvagem precisas de uma Poké Ball e de que ele tenha 20 de vida ou menos:

```python
# captura.py: apanhar um Pokémon selvagem pede uma Poké Ball e que ele tenha pouca vida.
VIDA_PARA_APANHAR = 20

tem_poke_ball = True
vida = int(input("Quanta vida tem o Pokémon selvagem? "))
if tem_poke_ball and vida <= VIDA_PARA_APANHAR:
    print("Apanhaste o Pokémon.")
else:
    print("O Pokémon escapou.")
```

Com 20 de vida, aparece `Apanhaste o Pokémon.`. Com 21, aparece a outra frase, e com `tem_poke_ball = False` também. O `tem_poke_ball` entra na condição sozinho, porque já é um `bool`.

O `or` serve, por exemplo, para aceitar uma resposta com maiúscula ou com minúscula:

```python
# guardar.py: aceita a resposta S ou s, porque as duas querem dizer sim.
resposta = input("Queres guardar o jogo (S/N)? ")
if resposta == "S" or resposta == "s":
    print("Jogo guardado.")
else:
    print("O jogo não ficou guardado.")
```

Com `S` ou com `s`, o jogo fica guardado. O erro típico é não repetir a comparação do outro lado. Escrever só `resposta == "S" or "s"` não dá erro, mas o bloco do `if` corre com qualquer resposta. O lado direito não é uma pergunta, e o Python trata-o como `True`.

O `not` serve sobretudo para os `bool`: `if not tem_poke_ball:` lê-se "se não tem uma Poké Ball". Com uma comparação, é melhor escrever a contrária: `vida > 20`, em vez de `not (vida <= 20)`.

Quando misturas `and` com `or`, põe parênteses. Num ginásio, o sítio do jogo onde se combate por medalhas, entras com um convite ou com 3 medalhas, mas só quando está aberto: `(tem_convite or medalhas >= 3) and aberto`. Sem os parênteses, o Python faz o `and` antes do `or`, e com o convite entravas também com o ginásio fechado. Rever: [Misturar `e` e `ou`](../01-algoritmos/03-decisoes-e-validacao.md#misturar-e-e-ou).

## Validar um valor: dentro e fora de um intervalo

No início do jogo, escolhes o teu primeiro Pokémon, o inicial, por um número: 1 é o Bulbasaur, 2 o Charmander e 3 o Squirtle. Um 7 não pode entrar. A validação vem em primeiro lugar, como na algoritmia. Dentro do intervalo, escreve-se `inicial >= 1 and inicial <= 3`. Fora, usa-se `or`, com cada comparação trocada pela contrária. Rever: [O contrário de um intervalo](../01-algoritmos/03-decisoes-e-validacao.md#o-contrário-de-um-intervalo) e [A reta com as regiões](../01-algoritmos/03-decisoes-e-validacao.md#a-reta-com-as-regiões).

```python
# inicial.py: confirma o número do Pokémon inicial, de 1 a 3.
INICIAL_MINIMO = 1
INICIAL_MAXIMO = 3

inicial = int(input("1 Bulbasaur, 2 Charmander, 3 Squirtle. Escolhe: "))
# A validação vem primeiro: um valor fora do intervalo não se usa.
if inicial < INICIAL_MINIMO or inicial > INICIAL_MAXIMO:
    print("Esse inicial não existe.")
else:
    print("Inicial escolhido:", inicial)
```

Com 0 e com 4, aparece `Esse inicial não existe.`. Com 1 e com 3, os próprios limites, a escolha é aceite.

O erro típico é ligar as duas comparações de fora com `and`. Nenhum número é ao mesmo tempo menor do que 1 e maior do que 3, por isso a condição dá sempre `False`. Com 7, aparece `Inicial escolhido: 7`, e o ramo do aviso ficou inacessível. Com valores do meio, como o 2, este erro não se nota.

Se a pessoa escrever `dois`, o programa para antes do `if`, com um `ValueError`, porque o `int` não consegue converter o texto. Por agora, quem usa o programa escreve um número inteiro.

<details>
<summary>Para ires mais longe: uma forma mais curta de escrever um intervalo</summary>

O Python aceita também `1 <= inicial <= 3`, que se lê como na matemática. Vais encontrá-la em programas de outras pessoas. Nas aulas, escrevem-se duas comparações ligadas por `and`, como na algoritmia.

</details>

## Uma decisão dentro de outra

Aparece um Pokémon selvagem, e podes combater ou fugir. Só se combateres faz sentido perguntar a vida dele. A segunda decisão vai para dentro do bloco da primeira, como a decisão aninhada do pseudocódigo.

```python
# selvagem.py: aparece um Pokémon selvagem, e podes combater ou fugir.
VIDA_DE_UM_FORTE = 100

combater = input("Queres combater (S/N)? ")
if combater == "S" or combater == "s":
    print("O combate começou.")
    # Quem foge nem precisa de saber a vida do Pokémon.
    vida = int(input("Quanta vida tem o Pokémon selvagem? "))
    if vida >= VIDA_DE_UM_FORTE:
        print("Cuidado: este é forte.")
    else:
        print("Tens de lhe tirar", vida, "de vida.")
else:
    print("Fugiste.")
```

```text
Queres combater (S/N)? S
O combate começou.
Quanta vida tem o Pokémon selvagem? 150
Cuidado: este é forte.
```

Com `N`, aparece só `Fugiste.`, e o programa nem pergunta a vida. Cada `else` pertence ao `if` que está na mesma coluna, acima dele.

Aqui, uma cadeia com `elif` não chegava, porque há duas linhas a correr entre as duas perguntas. Quando não há nada entre elas, a cadeia diz o mesmo com menos indentação.

## Os casos de teste de cada ramo

Cada execução percorre só um caminho, e um caso que passa não diz nada dos outros. Por isso, os casos escolhem-se com as duas regras da algoritmia:

- cada ramo tem pelo menos um caso que o faz correr;
- cada limite tem três casos: o valor imediatamente abaixo, o próprio limite e o valor imediatamente acima.

O `inicial.py` tem os limites 1 e 3, e por isso testa-se com 0, 1, 2, 3 e 4. O resultado de cada um escreve-se antes de correr. Rever: [Fronteiras e casos de teste](../01-algoritmos/03-decisoes-e-validacao.md#fronteiras-e-casos-de-teste).

O erro típico é testar só valores longe dos limites. Se a condição tivesse `inicial >= INICIAL_MAXIMO`, só o caso do 3 falhava. Testar com 2 e com 10 nunca o mostrava.

## Escolher entre valores certos com `match`

O menu deste combate tem três opções: 1 para lutar, 2 para abrir a mochila e 3 para fugir. Com uma cadeia de `if`, cada condição repete `opcao ==`. Para comparar um só valor com vários valores fixos, o Python tem o **`match`**, que não repete o nome.

```python fragment precisa do Python 3.10 ou mais recente, por causa do match
# menu_combate.py: o menu de um combate, com uma resposta para cada opção.
opcao = int(input("1 Lutar, 2 Mochila, 3 Fugir. Escolhe: "))
match opcao:
    case 1:
        print("Escolhe um dos 4 ataques.")
    case 2:
        print("Abriste a mochila.")
    case 3:
        print("Fugiste do combate.")
    case _:
        print("Essa opção não existe.")
```

O Python compara a `opcao` com cada `case`, de cima para baixo, e corre o bloco do primeiro que for igual. O `case _`, com o traço baixo, apanha qualquer outro valor, como o `else` no fim de uma cadeia, e fica sempre em último lugar.

| `opcao` | O `case` que a apanha | O que aparece |
| ---: | --- | --- |
| 1 | `case 1` | `Escolhe um dos 4 ataques.` |
| 3 | `case 3` | `Fugiste do combate.` |
| 7 | `case _` | `Essa opção não existe.` |

Os valores de um `case` também podem ser textos, entre aspas. Num combate, há tipos de Pokémon que ganham a outros:

```python fragment precisa do Python 3.10 ou mais recente, por causa do match
# tipo.py: diz a que tipo ganha cada um dos três tipos dos iniciais.
tipo = input("De que tipo é o teu Pokémon? ")
match tipo:
    case "fogo":
        print("O fogo ganha à planta.")
    case "água":
        print("A água ganha ao fogo.")
    case "planta":
        print("A planta ganha à água.")
    case _:
        print("Esse tipo não está na lista.")
```

Com `água`, aparece `A água ganha ao fogo.`. Com `Água`, o programa cai no `case _`, porque o `Á` maiúsculo é outro carácter. Sem as aspas, `case fogo:` deixa de ser um texto, e o Python recusa o programa.

Nas aulas, o `match` usa-se só para comparar um valor com valores fixos. Para uma condição como `poke_balls < 5`, ou para juntar condições, usa-se o `if`, e a cadeia de `if` serve sempre.

O `match` precisa do Python 3.10 ou mais recente. Numa versão mais antiga, a linha do `match` dá `SyntaxError: invalid syntax`. Vês a versão com `python --version`, trocando o `python` pelo teu comando.

## Exemplo guiado: a nota do teste, do pseudocódigo ao Python

O programa lê a nota de um teste, de 0 a 20, e escreve "Positiva", "Negativa" ou "Nota inválida". O problema, os nove casos de teste e o pseudocódigo são os do [exemplo guiado da algoritmia](../01-algoritmos/03-decisoes-e-validacao.md#exemplo-guiado-classificar-a-nota-de-um-teste). Aqui, passa-se para Python.

### Passo 1: Partir do pseudocódigo

```text
const NOTA_MINIMA = 0
const NOTA_MAXIMA = 20
const LIMIAR_POSITIVA = 10
Escreve: "Nota do teste (inteiro de 0 a 20)? "
int nota = ler valor
Se nota < NOTA_MINIMA ou nota > NOTA_MAXIMA
    Escreve: "Nota inválida"
Senão se nota >= LIMIAR_POSITIVA
    Escreve: "Positiva"
Senão
    Escreve: "Negativa"
```

### Passo 2: Traduzir linha a linha

| Pseudocódigo | Python | O que mudou |
| --- | --- | --- |
| `const NOTA_MINIMA = 0` | `NOTA_MINIMA = 0` | Sem `const` |
| `Escreve: "..."` e `int nota = ler valor` | `nota = int(input("..."))` | As duas linhas juntam-se, e o `int` converte o texto |
| `Se condição` | `if condição:` | `if`, e os dois pontos no fim |
| `ou` | `or` | A palavra em inglês |
| `Senão se condição` | `elif condição:` | Uma palavra só, e os dois pontos |
| `Senão` | `else:` | Sem condição, com os dois pontos |
| `Escreve: "Positiva"` | `print("Positiva")` | O `print` |

### Passo 3: O programa

```python
# nota.py: classifica a nota de um teste, de 0 a 20, em positiva ou negativa.
NOTA_MINIMA = 0
NOTA_MAXIMA = 20
LIMIAR_POSITIVA = 10

nota = int(input("Nota do teste (inteiro de 0 a 20)? "))
# A validação vem primeiro: uma nota fora da escala não se classifica.
if nota < NOTA_MINIMA or nota > NOTA_MAXIMA:
    print("Nota inválida")
elif nota >= LIMIAR_POSITIVA:
    print("Positiva")
else:
    print("Negativa")
```

O `elif` não pergunta se a nota é menor ou igual a 20, porque uma nota fora da escala já ficou no primeiro ramo. O `else` não tem condição, porque uma nota válida que não é positiva só pode ser negativa.

### Passo 4: Correr os nove casos

São três casos por limite, com os limites 0, 10 e 20. O programa corre-se uma vez por caso:

- com -1 e com 21, aparece `Nota inválida`;
- com 0, 1 e 9, aparece `Negativa`;
- com 10, 11, 19 e 20, aparece `Positiva`.

Se tivesses escrito `elif nota > LIMIAR_POSITIVA:`, sem o igual, só o 10 falhava, com `Negativa`. É por isso que os casos têm o próprio limiar, e não só o 9 e o 11.

## Erros frequentes

### Palavras do pseudocódigo no meio do Python

Numa linha como `if nota >= 0 e nota <= 20:`, aparece `SyntaxError: invalid syntax`. Ficou uma palavra do pseudocódigo no código. Corrige-se trocando cada palavra pela do Python, com a tabela do passo 2 do exemplo guiado.

### Uma condição no `else`

Numa linha como `else nota < 10:`, aparece `SyntaxError: expected ':'`, com o `^` debaixo da condição. Se precisas de uma condição, usa `elif`. Se não precisas, apaga-a e deixa `else:`.

### Dois `if` separados em vez de uma cadeia

Com a nota 21, aparecem duas mensagens, `Nota inválida` e `Positiva`. Acontece quando a classificação começa por outro `if`, encostado à margem, que é uma decisão nova e corre sempre. Corrige-se trocando-o por `elif`. Rever: [Dois `Se` separados em vez de uma cadeia](../01-algoritmos/03-decisoes-e-validacao.md#dois-se-separados-em-vez-de-uma-cadeia).

### O `elif` ou o `else` fora da coluna do seu `if`

Com dois ou três espaços a mais, aparece `IndentationError: unindent does not match any outer indentation level`, que quer dizer "o recuo não corresponde a nenhum nível de fora". Com quatro, aparece `SyntaxError: invalid syntax`, porque o Python vê o `else` dentro do bloco do `if`, sozinho. Corrige-se alinhando o `elif` e o `else` com o `if` a que pertencem.

### O `int` esquecido

Sem o `int`, a resposta do `input` fica um texto, e o `>=` dá erro:

```python
# pedido_sem_int.py: compara a resposta do input com um número, sem a converter.
quantos = input("Quantos Pidgey queres evoluir? ")
if quantos >= 1:
    print("Pedido registado.")
```

```text
Quantos Pidgey queres evoluir? 3
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\pedido_sem_int.py", line 3, in <module>
    if quantos >= 1:
       ^^^^^^^^^^^^
TypeError: '>=' not supported between instances of 'str' and 'int'
```

É um erro de execução, e diz que o `>=` não funciona entre um texto e um inteiro. A causa está na linha 2, onde falta o `int`, e não na linha 3, onde o Python deu pelo problema.

## Palavras novas deste guia

- `IndentationError`: o erro de indentação, quando falta um bloco ou uma linha fica num recuo que não corresponde a nenhum nível.
- Ramo inacessível: um ramo que nenhum valor consegue fazer correr.
- `match` e `case`: a forma de comparar um valor com vários valores fixos, com um `case` para cada um e o `case _` no fim.

## O que vem a seguir

No tema seguinte, [Ciclo while](04-ciclo-while.md), o programa passa a repetir instruções, por exemplo para voltar a pedir um valor até ele ser válido.

## Para saber mais

- [Instruções `if`](https://docs.python.org/3/tutorial/controlflow.html#if-statements): a parte do tutorial oficial do Python, em inglês, sobre o `if`, o `elif` e o `else`.
- [Comparações](https://docs.python.org/3/library/stdtypes.html#comparisons): a tabela oficial dos operadores de comparação, em inglês.

![Rodapé](../imagens/rodape.png)
