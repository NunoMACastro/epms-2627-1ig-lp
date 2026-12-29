![Cabeçalho](../imagens/cabecalho.png)

# Ciclo while

Neste guia, os teus programas passam a repetir instruções, e é o computador que dá as voltas do `Enquanto`. Vês o `while`, as três peças de um ciclo, a validação repetida, a sentinela, o contador e o acumulador. E confirmas as voltas no computador, com linhas de observação.

Usa os ciclos da algoritmia e os blocos do tema 03. Rever: [Enquanto](../01-algoritmos/04-repeticao-e-padroes.md#enquanto-repetir-enquanto-a-condição-for-verdadeira), [A tabela de iterações](../01-algoritmos/04-repeticao-e-padroes.md#a-tabela-de-iterações), [Padrão sentinela](../01-algoritmos/04-repeticao-e-padroes.md#padrão-sentinela) e [Os dois pontos e a indentação são obrigatórios](03-selecao.md#os-dois-pontos-e-a-indentação-são-obrigatórios). Para praticar: [laboratório](laboratorios/04-ciclo-while-laboratorio.md) e [ficha de exercícios](exercicios/04-ciclo-while-exercicios.md).

## Neste guia

1. [Repetir com `while`](#repetir-com-while)
2. [As três peças de um ciclo](#as-três-peças-de-um-ciclo)
3. [Ver as voltas com linhas de observação](#ver-as-voltas-com-linhas-de-observação)
4. [O ciclo que nunca acaba, e o Ctrl+C](#o-ciclo-que-nunca-acaba-e-o-ctrlc)
5. [A validação repetida pede o valor outra vez](#a-validação-repetida-pede-o-valor-outra-vez)
6. [Ler até à sentinela](#ler-até-à-sentinela)
7. [O contador e o acumulador](#o-contador-e-o-acumulador)
8. [Contar só algumas voltas](#contar-só-algumas-voltas)
9. [A média, só quando há valores](#a-média-só-quando-há-valores)
10. [Exemplo guiado: contar compras válidas e somar Poké Balls](#exemplo-guiado-contar-compras-válidas-e-somar-poké-balls)

## Repetir com `while`

Nos jogos de Pokémon, um ginásio é um sítio onde combates contra outros treinadores, os teus adversários. Este tem 3, e vences um de cada vez. O `while` é o `Enquanto` do pseudocódigo: repete o corpo enquanto a condição dá `True`. A linha do `while` acaba em dois pontos, como a do `if`, e o corpo fica quatro espaços para dentro.

```python
# ginasio.py: vence os 3 treinadores de um ginásio, um de cada vez.
TREINADORES = 3

treinador = 1
while treinador <= TREINADORES:
    print("Venceste o treinador", treinador)
    treinador = treinador + 1
print("O ginásio está vencido")
```

```text
Venceste o treinador 1
Venceste o treinador 2
Venceste o treinador 3
O ginásio está vencido
```

Depois da última linha do corpo, o Python volta à linha do `while` e testa outra vez a condição. Quando `treinador` chega a 4, a condição dá `False`, e o programa continua na linha encostada à margem. Rever: [Enquanto](../01-algoritmos/04-repeticao-e-padroes.md#enquanto-repetir-enquanto-a-condição-for-verdadeira).

## As três peças de um ciclo

As três peças são as da algoritmia. No ginásio, a inicialização é `treinador = 1`, a condição é `treinador <= TREINADORES`, e a atualização é `treinador = treinador + 1`. Quando um ciclo falha, a causa está quase sempre numa delas. Rever: [As três peças de um ciclo](../01-algoritmos/04-repeticao-e-padroes.md#as-três-peças-de-um-ciclo).

O erro típico é trocar a condição. Com `while treinador > TREINADORES:`, o ciclo dá zero voltas, porque `1 > 3` dá `False` logo no primeiro teste. Aparece só `O ginásio está vencido`.

### A forma curta da atualização: `+=`

A atualização soma quase sempre um número à própria variável, e o Python tem uma forma curta para isso. `treinador += 1` faz o mesmo que `treinador = treinador + 1`: soma 1 ao valor que `treinador` já tinha. O número da direita pode ser outro, e `doces += 3` soma 3 aos doces. Para subtrair, há o `-=`: `vida -= 5` tira 5 à vida. No ginásio, a última linha do corpo passa a `treinador += 1`, e o ecrã não muda.

## Ver as voltas com linhas de observação

No papel, a tabela de iterações mostrava o valor de cada variável. No computador, as variáveis ficam escondidas, e uma volta a mais pode passar sem ninguém dar por ela.

Antes de correres, escreves a tabela de iterações que esperas, a tabela prevista. A do ginásio é esta, com uma linha por cada teste da condição:

| Teste | `treinador` | Condição | Durante a volta |
| --- | ---: | --- | --- |
| 1.º | 1 | `1 <= 3` dá `True` | escreve `Venceste o treinador 1` |
| 2.º | 2 | `2 <= 3` dá `True` | escreve `Venceste o treinador 2` |
| 3.º | 3 | `3 <= 3` dá `True` | escreve `Venceste o treinador 3` |
| 4.º | 4 | `4 <= 3` dá `False` | o ciclo termina |

Depois, pões o programa a mostrar as variáveis, com **linhas de observação**. Uma linha de observação é um `print` provisório, cujo texto começa por `(observação)`, e que tiras quando acabares de ver.

```python
# ginasio_observar.py: os 3 treinadores do ginásio, com linhas de observação.
TREINADORES = 3

treinador = 1
while treinador <= TREINADORES:
    # Linha de observação: o valor de treinador no início de cada volta.
    print("(observação) treinador =", treinador)
    print("Venceste o treinador", treinador)
    treinador += 1
# Linha de observação: o valor com que o ciclo terminou.
print("(observação) depois do ciclo, treinador =", treinador)
print("O ginásio está vencido")
```

```text
(observação) treinador = 1
Venceste o treinador 1
(observação) treinador = 2
Venceste o treinador 2
(observação) treinador = 3
Venceste o treinador 3
(observação) depois do ciclo, treinador = 4
O ginásio está vencido
```

As quatro linhas de observação são a **tabela observada**: a tabela de iterações, escrita pelo computador. Compara-a com a prevista, linha a linha. A primeira linha diferente diz-te em que volta o programa se afastou do que esperavas.

## O ciclo que nunca acaba, e o Ctrl+C

Sem a linha `treinador += 1`, a variável fica sempre a 1, e a condição dá sempre `True`. É um ciclo infinito: o ecrã enche-se de `Venceste o treinador 1`, e `O ginásio está vencido` nunca aparece.

Para parar o programa, clica dentro do terminal e carrega em Ctrl+C. No macOS também é Ctrl+C, com a tecla Control, e não com a Cmd. O fim do ecrã fica parecido com isto:

```text
Venceste o treinador 1
Venceste o treinador 1
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\ginasio.py", line 6, in <module>
    print("Venceste o treinador", treinador)
    ~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
KeyboardInterrupt
```

Em alguns terminais, aparece antes de `Traceback` um `^C`, que é o Ctrl+C em que carregaste. Um **`KeyboardInterrupt`** é uma interrupção pelo teclado: foste tu que paraste o programa. A mensagem não aponta um erro, e só diz em que linha o programa ia. Depois, procura a peça que falha, com a pergunta da atualização: o que muda em cada volta, e essa mudança aproxima o ciclo do fim?

## A validação repetida pede o valor outra vez

No guia 03, o `inicial.py` pedia o número do inicial, o Pokémon com que começas o jogo. Se o número não servia, escrevia `Esse inicial não existe.` e acabava, e quem queria jogar tinha de o correr outra vez. Com um ciclo, o programa pede o valor outra vez, até ele ser válido. É o padrão da algoritmia: a condição do `while` diz que o valor é inválido, e o corpo lê um valor novo. Rever: [Padrão validação repetida](../01-algoritmos/04-repeticao-e-padroes.md#padrão-validação-repetida).

```python
# escolher_inicial.py: pede o número do Pokémon inicial até ele ser de 1 a 3.
INICIAL_MINIMO = 1
INICIAL_MAXIMO = 3

inicial = int(input("1 Bulbasaur, 2 Charmander, 3 Squirtle. Escolhe: "))
while inicial < INICIAL_MINIMO or inicial > INICIAL_MAXIMO:
    # Lê um valor novo, que o while volta a testar.
    inicial = int(input("Esse inicial não existe. Escolhe de 1 a 3: "))
print("Inicial escolhido:", inicial)
```

```text
1 Bulbasaur, 2 Charmander, 3 Squirtle. Escolhe: 0
Esse inicial não existe. Escolhe de 1 a 3: 7
Esse inicial não existe. Escolhe de 1 a 3: 2
Inicial escolhido: 2
```

A pergunta repetida diz o que está mal, e por isso faz também de aviso. Testa também um valor válido à primeira: o ciclo dá zero voltas.

As duas leituras levam o `int`. Sem ele na leitura do corpo, o primeiro valor inválido faz o corpo guardar um texto, e o programa para no teste seguinte:

```text
1 Bulbasaur, 2 Charmander, 3 Squirtle. Escolhe: 0
Esse inicial não existe. Escolhe de 1 a 3: 2
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\escolher_inicial.py", line 6, in <module>
    while inicial < INICIAL_MINIMO or inicial > INICIAL_MAXIMO:
          ^^^^^^^^^^^^^^^^^^^^^^^^
TypeError: '<' not supported between instances of 'str' and 'int'
```

Quer dizer que o `<` não funciona entre um texto e um inteiro. A mensagem aponta a linha 6, a do `while`, mas a causa está na linha 8, a leitura do corpo.

<details>
<summary>Para ires mais longe: um ciclo dentro de outro</summary>

Uma validação repetida pode ficar dentro do corpo de outro ciclo. Aqui, cada um dos dois jogadores escolhe o seu inicial, e o `while` de dentro volta a pedi-lo a quem se enganar. O corpo do ciclo de dentro fica com oito espaços.

```python
# dois_jogadores.py: pede o inicial de cada um dos dois jogadores, até ser de 1 a 3.
JOGADORES = 2
INICIAL_MINIMO = 1
INICIAL_MAXIMO = 3

jogador = 1
while jogador <= JOGADORES:
    inicial = int(input("Inicial do jogador " + str(jogador) + " (1 a 3)? "))
    # O ciclo de dentro dá todas as suas voltas antes de o de fora continuar.
    while inicial < INICIAL_MINIMO or inicial > INICIAL_MAXIMO:
        inicial = int(input("Esse inicial não existe. Escolhe de 1 a 3: "))
    print("O jogador", jogador, "escolheu o inicial", inicial)
    jogador += 1
```

```text
Inicial do jogador 1 (1 a 3)? 2
O jogador 1 escolheu o inicial 2
Inicial do jogador 2 (1 a 3)? 5
Esse inicial não existe. Escolhe de 1 a 3: 0
Esse inicial não existe. Escolhe de 1 a 3: 3
O jogador 2 escolheu o inicial 3
```

O ciclo de fora deu duas voltas. Na segunda, o de dentro deu duas, com o 5 e com o 0.

</details>

## Ler até à sentinela

O programa regista quantos Pokémon apanhas em cada dia, e ninguém sabe quantos dias vão ser. Combina-se um valor que quer dizer "acabou", a sentinela, que nenhum dado verdadeiro pode ter. Há dias em que não apanhas nenhum, e por isso o 0 não serve: aqui, a sentinela é o -1.

O primeiro valor lê-se antes do ciclo, e o seguinte na última linha do corpo, como na algoritmia. Rever: [Padrão sentinela](../01-algoritmos/04-repeticao-e-padroes.md#padrão-sentinela).

```python
# dias.py: conta os dias em que jogaste Pokémon, até aparecer a sentinela -1.
SENTINELA = -1

dias = 0
apanhados = int(input("Pokémon apanhados neste dia (-1 para terminar)? "))
while apanhados != SENTINELA:
    dias += 1
    # O valor seguinte lê-se no fim do corpo, para ir direto ao teste.
    apanhados = int(input("Pokémon apanhados neste dia (-1 para terminar)? "))
print("Dias:", dias)
```

```text
Pokémon apanhados neste dia (-1 para terminar)? 12
Pokémon apanhados neste dia (-1 para terminar)? 0
Pokémon apanhados neste dia (-1 para terminar)? 8
Pokémon apanhados neste dia (-1 para terminar)? -1
Dias: 3
```

O valor lido vai sempre direto ao teste do `while`. O dia com 0 Pokémon conta, e a sentinela faz a condição dar `False` sem ser contada. Com o -1 logo à primeira, o ciclo dá zero voltas e escreve `Dias: 0`.

O erro típico é ler no princípio do corpo, com um valor inventado para entrar no ciclo, como `apanhados = 0`. O -1 é contado antes de ser testado, e com os mesmos valores aparece `Dias: 4`.

As três peças estão em todos os ciclos deste guia, mas em sítios diferentes:

| Peça | Ginásio | Validação | Sentinela |
| --- | --- | --- | --- |
| Inicialização | `treinador = 1` | a primeira leitura, antes do ciclo | a leitura antecipada, antes do ciclo |
| Condição | `treinador <= TREINADORES` | o valor é inválido | o valor não é a sentinela |
| Atualização | `treinador += 1` | a leitura do corpo | a leitura na última linha do corpo |

## O contador e o acumulador

A variável `dias` é um contador: começa em 0, antes do ciclo, e aumenta 1 em cada volta. Falta saber quantos Pokémon apanhaste ao todo, e para isso é preciso um acumulador, que soma o valor de cada volta. Na algoritmia, chamava-se totalizador.

```python
# dias_total.py: conta os dias e soma os Pokémon apanhados, até aparecer a sentinela -1.
SENTINELA = -1

dias = 0
total_apanhados = 0
apanhados = int(input("Pokémon apanhados neste dia (-1 para terminar)? "))
while apanhados != SENTINELA:
    dias += 1
    total_apanhados += apanhados
    apanhados = int(input("Pokémon apanhados neste dia (-1 para terminar)? "))
print("Dias:", dias)
print("Apanhados ao todo:", total_apanhados)
```

Com 12, 0, 8 e o -1, o fim do ecrã é `Dias: 3` e `Apanhados ao todo: 20`. Rever: [Padrão contador](../01-algoritmos/04-repeticao-e-padroes.md#padrão-contador) e [Padrão totalizador](../01-algoritmos/04-repeticao-e-padroes.md#padrão-totalizador).

O contador soma sempre 1, com `dias += 1`, e o acumulador soma o próprio valor, com `total_apanhados += apanhados`. Os dois começam antes do ciclo. O erro típico é pôr `total_apanhados = 0` dentro do corpo: o total recomeça em cada volta, e o programa escreve `Apanhados ao todo: 8`, só os do último dia.

## Contar só algumas voltas

Um dia com 10 Pokémon ou mais é um dia bom, e queres saber quantos dias bons tiveste. A linha que aumenta este contador vai para dentro de um `if`, e só corre nas voltas em que a condição dá `True`.

```python
# dias_bons.py: conta os dias, os dias bons e os Pokémon apanhados, até à sentinela -1.
SENTINELA = -1
DIA_BOM = 10

dias = 0
dias_bons = 0
total_apanhados = 0
apanhados = int(input("Pokémon apanhados neste dia (-1 para terminar)? "))
while apanhados != SENTINELA:
    dias += 1
    total_apanhados += apanhados
    # Um dia é bom com DIA_BOM Pokémon ou mais.
    if apanhados >= DIA_BOM:
        dias_bons += 1
    apanhados = int(input("Pokémon apanhados neste dia (-1 para terminar)? "))
print("Dias:", dias)
print("Dias bons:", dias_bons)
print("Apanhados ao todo:", total_apanhados)
```

Com 12, 0, 8, 10 e o -1, aparecem `Dias: 4`, `Dias bons: 2` e `Apanhados ao todo: 30`. O dia com 10 conta, porque a condição usa `>=`.

A margem de cada linha decide quantas vezes ela corre. Com estes valores, as linhas com quatro espaços correm 4 vezes, uma por dia. A que tem oito espaços corre 2, só quando o `if` dá `True`.

O erro típico é pôr a leitura do valor seguinte dentro do `if`, com oito espaços. Se lá ficasse, num dia que não fosse bom não se lia nenhum valor novo, e o ciclo nunca acabava.

## A média, só quando há valores

Com o contador e o acumulador, calcula-se a média de Pokémon por dia. A conta fica dentro de um `if`, depois do ciclo, e só se faz quando houve dias.

```python
# dias_media.py: conta os dias e os Pokémon até à sentinela -1, e mostra a média.
SENTINELA = -1

dias = 0
total_apanhados = 0
apanhados = int(input("Pokémon apanhados neste dia (-1 para terminar)? "))
while apanhados != SENTINELA:
    dias += 1
    total_apanhados += apanhados
    apanhados = int(input("Pokémon apanhados neste dia (-1 para terminar)? "))
print("Dias:", dias)
print("Apanhados ao todo:", total_apanhados)
# Sem este if, sem dias, a conta seria 0 / 0, e o programa parava.
if dias > 0:
    media = total_apanhados / dias
    print("Pokémon por dia, em média:", media)
else:
    print("Sem dias, não há média.")
```

Com 12, 0, 9 e o -1, a média é `7.0`, com o ponto zero, porque a divisão com `/` dá sempre um `float`. Com 12, 0, 8 e o -1, aparece `6.666666666666667`: quando a conta não é certa, o Python escreve muitas casas decimais. Com o -1 logo à primeira, aparece `Sem dias, não há média.`, sem chegar à divisão. Sem o `if`, o programa escrevia as duas primeiras linhas e parava com `ZeroDivisionError: division by zero`, o erro de divisão por zero do tema 02.

## Exemplo guiado: contar compras válidas e somar Poké Balls

As Poké Balls, as bolas com que se apanham os Pokémon, compram-se na loja do jogo. O programa lê a quantidade de cada compra, até se escrever 0. Conta as compras de 1 a 50 bolas, soma as bolas delas e recusa as outras, com um aviso. O enunciado, os quatro casos de teste e o pseudocódigo são os do [exemplo guiado da algoritmia](../01-algoritmos/04-repeticao-e-padroes.md#exemplo-guiado-contar-compras-válidas-e-somar-poké-balls). Aqui, passa-se para Python.

### Passo 1: Partir do pseudocódigo

```text
const SENTINELA = 0
const QUANTIDADE_MINIMA = 1
const QUANTIDADE_MAXIMA = 50
int comprasValidas = 0
int comprasRecusadas = 0
int totalBolas = 0
Escreve: "Quantidade da compra (0 para terminar)?"
int quantidade = ler valor
Enquanto quantidade != SENTINELA
    Se quantidade >= QUANTIDADE_MINIMA e quantidade <= QUANTIDADE_MAXIMA
        comprasValidas = comprasValidas + 1
        totalBolas = totalBolas + quantidade
    Senão
        comprasRecusadas = comprasRecusadas + 1
        Escreve: "Compra recusada: ", quantidade, " Poké Balls"
    Escreve: "Quantidade da compra (0 para terminar)?"
    quantidade = ler valor
Escreve: "Compras válidas: ", comprasValidas
Escreve: "Total de Poké Balls: ", totalBolas
Escreve: "Compras recusadas: ", comprasRecusadas
```

### Passo 2: Traduzir linha a linha

| Pseudocódigo | Python | O que mudou |
| --- | --- | --- |
| `const SENTINELA = 0` | `SENTINELA = 0` | Sem `const` |
| `int comprasValidas = 0` | `compras_validas = 0` | Sem o tipo, e o nome com traço baixo |
| `Escreve: "..."` e `int quantidade = ler valor` | `quantidade = int(input("..."))` | As duas linhas juntam-se, antes do ciclo e no fim do corpo |
| `Enquanto condição` | `while condição:` | `while`, e os dois pontos no fim |
| `Se ... e ...` | `if ... and ...:` | `if` e `and`, com os dois pontos |
| `comprasValidas = comprasValidas + 1` | `compras_validas += 1` | A forma curta |
| `totalBolas = totalBolas + quantidade` | `total_bolas += quantidade` | A forma curta, que soma o valor |
| `Senão` | `else:` | Com os dois pontos |
| `Escreve: "Compra recusada: ", quantidade, " Poké Balls"` | `print("Compra recusada:", quantidade, "Poké Balls")` | Sem os espaços dentro das aspas, que o `print` já põe |

### Passo 3: O programa

```python
# compras.py: conta as compras válidas da loja e soma as Poké Balls, até ao 0.
SENTINELA = 0
QUANTIDADE_MINIMA = 1
QUANTIDADE_MAXIMA = 50

compras_validas = 0
compras_recusadas = 0
total_bolas = 0
quantidade = int(input("Quantidade da compra (0 para terminar)? "))
while quantidade != SENTINELA:
    # Cada compra vai para um só ramo: ou é válida, ou é recusada.
    if quantidade >= QUANTIDADE_MINIMA and quantidade <= QUANTIDADE_MAXIMA:
        compras_validas += 1
        total_bolas += quantidade
    else:
        compras_recusadas += 1
        print("Compra recusada:", quantidade, "Poké Balls")
    quantidade = int(input("Quantidade da compra (0 para terminar)? "))
print("Compras válidas:", compras_validas)
print("Total de Poké Balls:", total_bolas)
print("Compras recusadas:", compras_recusadas)
```

Lê-se de cima para baixo como o pseudocódigo. As linhas dentro do `if` e do `else` têm oito espaços, porque o `if` está dentro do `while`. A leitura do fim do corpo volta aos quatro espaços, e por isso corre em todas as voltas.

### Passo 4: Correr os quatro casos

Com 12, 60, 30, -4, 50 e o 0, o ecrã fica assim:

```text
Quantidade da compra (0 para terminar)? 12
Quantidade da compra (0 para terminar)? 60
Compra recusada: 60 Poké Balls
Quantidade da compra (0 para terminar)? 30
Quantidade da compra (0 para terminar)? -4
Compra recusada: -4 Poké Balls
Quantidade da compra (0 para terminar)? 50
Quantidade da compra (0 para terminar)? 0
Compras válidas: 3
Total de Poké Balls: 92
Compras recusadas: 2
```

Os outros três casos confirmam o resto:

- com 0 logo à primeira, os três resultados são 0, e não aparece nenhum aviso;
- com 1, 50, 51 e o 0, há 2 válidas, 51 bolas e 1 recusada;
- com 75 e o 0, há 0 válidas, 0 bolas e 1 recusada.

### Passo 5: O caso que apanha o contador fora do `if`

Imagina que `compras_validas += 1` tinha ficado com quatro espaços, antes do `if`. O programa corria sem mensagem. Com 75 e o 0, dava 1 válida e 1 recusada, e só houve uma compra. A hipótese é "o contador das válidas conta todas as compras".

Confirma-se com uma linha de observação, `print("(observação) válidas =", compras_validas)`, posta em dois sítios. Uma fica logo a seguir à linha do `while`, com quatro espaços. A outra fica logo a seguir ao ciclo, encostada à margem. As válidas sobem em todas as voltas. A correção é pôr o contador dentro do `if`, com oito espaços. No fim, tiram-se as linhas de observação e voltam a correr-se os quatro casos.

## Erros frequentes

### O `++` do pseudocódigo

Numa linha como `treinador++`, o Python recusa o programa, com o `^` a apontar para o fim da linha:

```text
  File "C:\Users\aluno\Documents\lp-python\ginasio.py", line 7
    treinador++
               ^
SyntaxError: invalid syntax
```

Como é um erro de sintaxe, o programa não chega a começar. Corrige-se com `treinador += 1`.

### Um `if` no lugar do `while`, na validação

Com um `if`, o programa pede o valor outra vez uma só vez, e aceita o segundo valor sem o testar:

```text
1 Bulbasaur, 2 Charmander, 3 Squirtle. Escolhe: 0
Esse inicial não existe. Escolhe de 1 a 3: 7
Inicial escolhido: 7
```

O `if` decide uma vez, e não volta a perguntar. Corrige-se trocando o `if` por `while`, sem mudar a condição.

### O resultado escrito dentro do ciclo

Com o `print("Dias:", dias)` quatro espaços para dentro, o resultado aparece em todas as voltas:

```text
Pokémon apanhados neste dia (-1 para terminar)? 12
Pokémon apanhados neste dia (-1 para terminar)? 0
Dias: 1
Pokémon apanhados neste dia (-1 para terminar)? 8
Dias: 2
Pokémon apanhados neste dia (-1 para terminar)? -1
Dias: 3
```

O `print` passou a fazer parte do corpo. Corrige-se encostando-o à margem, para correr uma vez, depois do ciclo, com a contagem completa.

## Palavras novas deste guia

- `+=`: a forma curta de somar um valor a uma variável; `treinador += 1` faz o mesmo que `treinador = treinador + 1`.
- Linha de observação: um `print` provisório que mostra o valor das variáveis num sítio do programa.
- Tabela prevista: a tabela de iterações que escreves antes de correr.
- Tabela observada: a mesma tabela, escrita pelo computador, com as linhas de observação.
- `KeyboardInterrupt`: a última linha da mensagem de um programa parado com Ctrl+C.

## O que vem a seguir

No tema seguinte, [Ciclo for e listas simples](05-ciclo-for-e-listas-simples.md), guardas uma série de valores numa lista e percorre-la com o `for`.

## Para saber mais

- [Primeiros passos na programação](https://docs.python.org/3/tutorial/introduction.html#first-steps-towards-programming): a parte do tutorial oficial do Python, em inglês, com o primeiro ciclo `while`.
- [A instrução `while`](https://docs.python.org/3/reference/compound_stmts.html#the-while-statement): a descrição oficial do `while`, em inglês.

![Rodapé](../imagens/rodape.png)
