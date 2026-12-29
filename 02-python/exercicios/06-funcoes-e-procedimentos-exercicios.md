![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Funções e procedimentos

Praticas as funções que devolvem um valor com `return`, os procedimentos, a docstring e as linhas de teste. Os exercícios 1 a 10 são obrigatórios. Os ficheiros ficam na tua pasta `lp-python`, e as respostas por palavras vão em comentários, nos próprios ficheiros. Cada função que escreveres leva a sua docstring. As que devolvem um valor levam também linhas de teste, que desligas com `#` quando batem certo. Para rever: o [guia do tema](../06-funcoes-e-procedimentos.md) e o [laboratório](../laboratorios/06-funcoes-e-procedimentos-laboratorio.md).

## Exercício 1: O combate

Num combate de Pokémon, cada ataque tira vida ao adversário. A vida que tira é o dano, que cresce com o nível de quem ataca, o número que diz quão forte ele é. Este programa calcula o dano dos ataques e a vida que sobra:

```python
# combate.py: o dano dos ataques e a vida dos Pokémon, num combate.
DANO_BASE = 10


def dano(nivel):
    """Devolve o dano de um ataque, que cresce com o nível de quem ataca.

    Recebe o nível, um inteiro igual ou maior do que zero. Devolve um
    inteiro: o dano base mais 5 por cada nível.
    """
    return DANO_BASE + 5 * nivel


def mostrar_vida(nome, vida):
    """Escreve a vida de um Pokémon.

    Recebe o nome, um texto, e a vida, um inteiro. Não devolve nada:
    escreve uma linha.
    """
    print(nome, "tem", vida, "de vida")


def vida_depois(vida, ataque):
    """Devolve a vida de um Pokémon depois de um ataque.

    Recebe a vida e o dano do ataque, dois inteiros. Devolve um inteiro:
    a vida que sobra, ou 0 se o ataque for igual ou maior do que a vida.
    """
    if ataque >= vida:
        return 0
    return vida - ataque


print(dano(1))
print(dano(0) + dano(2))
mostrar_vida("Charizard", 50)
print(vida_depois(50, dano(4)))
print(vida_depois(20, dano(3)))
resultado = mostrar_vida("Rattata", 8)
print(resultado)
```

Copia o programa para o ficheiro `combate.py`. Antes de o correres, escreve num comentário, no fim do ficheiro, as linhas que esperas ver no ecrã, pela ordem. Depois, corre-o e confere. Para cada linha em que te enganaste, explica no mesmo comentário o que aconteceu.

Rever: [O `return` devolve um valor a quem chamou](../06-funcoes-e-procedimentos.md#o-return-devolve-um-valor-a-quem-chamou), [O `return` termina a função](../06-funcoes-e-procedimentos.md#o-return-termina-a-função) e [Os procedimentos devolvem `None`](../06-funcoes-e-procedimentos.md#os-procedimentos-devolvem-none).

<details>
<summary>Pista</summary>

Uma chamada que está dentro dos parênteses de outra calcula-se primeiro. Para cada linha do programa, pergunta-te se escreve alguma coisa no ecrã, e o quê.

</details>

## Exercício 2: Os pontos a dobrar

Na última ronda de um jogo de perguntas, os pontos valem a dobrar. Escreve o programa `ultima_ronda.py`, com uma função `pontos_a_dobrar(pontos)` que devolve o dobro dos pontos. Com 40, devolve 80. Com 0, devolve 0.

A parte principal pergunta os pontos e escreve quanto valem:

```text
Pontos da última ronda? 35
Valem 70 pontos.
```

Rever: [O `return` devolve um valor a quem chamou](../06-funcoes-e-procedimentos.md#o-return-devolve-um-valor-a-quem-chamou).

## Exercício 3: A montanha-russa

Para andar na montanha-russa é preciso ter 140 cm ou mais. Escreve o programa `montanha_russa.py`, com duas funções:

a) `pode_entrar(altura)` devolve `True` se a altura chegar, e `False` se não chegar. Testa-a com 139, 140 e 141.

b) `mostrar_entrada(nome, altura)` é um procedimento: usa a `pode_entrar` e escreve uma linha no ecrã. Com estas três chamadas na parte principal:

```python fragment as chamadas da parte principal: as funções são o trabalho do aluno
mostrar_entrada("Rita", 152)
mostrar_entrada("Tiago", 139)
mostrar_entrada("Inês", 140)
```

o programa escreve:

```text
Rita pode entrar.
Tiago não pode entrar.
Inês pode entrar.
```

Rever: [Uma função que devolve `True` ou `False`](../06-funcoes-e-procedimentos.md#uma-função-que-devolve-true-ou-false) e [Os procedimentos devolvem `None`](../06-funcoes-e-procedimentos.md#os-procedimentos-devolvem-none).

## Exercício 4: A medalha do nível

Num jogo de puzzles, cada nível dá uma medalha pelos pontos:

| Pontos | Medalha |
| --- | --- |
| menos de 100 | sem medalha |
| 100 a 249 | bronze |
| 250 a 399 | prata |
| 400 ou mais | ouro |

Escreve o programa `medalha.py`, com uma função `medalha_do_nivel(pontos)` que devolve o texto da medalha: `"sem medalha"`, `"bronze"`, `"prata"` ou `"ouro"`. A parte principal pergunta os pontos e escreve a medalha:

```text
Pontos do nível? 250
Medalha: prata
```

As linhas de teste da função experimentam os dois lados de cada limite e também o 0.

Rever: [O `return` devolve um valor a quem chamou](../06-funcoes-e-procedimentos.md#o-return-devolve-um-valor-a-quem-chamou), [O `return` termina a função](../06-funcoes-e-procedimentos.md#o-return-termina-a-função) e [Testar cada função sozinha](../06-funcoes-e-procedimentos.md#testar-cada-função-sozinha).

## Exercício 5: A loja de poções

Na loja do jogo, cada poção custa 15 moedas. Este programa mostra o custo de uma compra:

```python
# pocoes.py: uma compra de poções na loja do jogo.
PRECO_POCAO = 15


def mostrar_custo(pocoes):
    """Escreve o custo de uma compra de poções, em moedas.

    Recebe o número de poções, um inteiro igual ou maior do que zero.
    Não devolve nada: escreve uma linha com o custo.
    """
    print("Custo:", pocoes * PRECO_POCAO, "moedas")


mostrar_custo(3)
```

Copia-o para o ficheiro `pocoes.py` e muda-o. O programa passa a perguntar quantas poções queres e quantas moedas tens. Mostra o custo e diz se a compra se faz, com as moedas que sobram, ou quantas moedas faltam. A conta do custo continua a fazer-se só na função. Com 3 poções e 50 moedas, o ecrã fica assim:

```text
Quantas poções? 3
Quantas moedas tens? 50
Custo: 45 moedas
Compra feita. Ficas com 5 moedas.
```

Experimenta-o também com 4 poções e 50 moedas, que dá `Faltam 10 moedas.`, e com 10 poções e 150 moedas. Com 0 poções e 20 moedas, dá `Compra feita. Ficas com 20 moedas.`.

Rever: [As funções calculam, e a parte principal escreve](../06-funcoes-e-procedimentos.md#as-funções-calculam-e-a-parte-principal-escreve).

<details>
<summary>Pista</summary>

Na parte principal, experimenta `print(mostrar_custo(3))`. O que aparece por baixo do custo, e serve para fazer contas?

</details>

## Exercício 6: Os Pokémon desmaiados

Um Pokémon com a vida a 0 está desmaiado, e não pode combater. Escreve o programa `desmaiados.py`, com uma função `desmaiados(vidas)`, que recebe a lista com a vida de cada Pokémon e devolve quantos estão desmaiados. Com `[40, 0, 25, 0]`, devolve 2. Com `[]`, devolve 0.

A parte principal escreve o resultado da primeira lista: `Desmaiados: 2`.

Rever: [O `return` devolve um valor a quem chamou](../06-funcoes-e-procedimentos.md#o-return-devolve-um-valor-a-quem-chamou) e [Percorrer a lista pelo valor, com `for`](../05-ciclo-for-e-listas-simples.md#percorrer-a-lista-pelo-valor-com-for).

## Exercício 7: O primeiro mais forte

Num jogo de Pokémon, um ginásio é um sítio onde enfrentas vários treinadores seguidos, e cada um combate com um Pokémon. Esta lista tem o nível do Pokémon de cada treinador, pela ordem em que os enfrentas:

```python
niveis = [8, 12, 25, 30, 18]
```

O teu Pikachu está no nível 20, e o teu Eevee, no nível 28. Um treinador é mais forte quando o Pokémon dele tem um nível maior do que o do teu. Escreve o programa `ginasio_niveis.py`, com uma função `primeiro_mais_forte(niveis, meu_nivel)`. A função devolve o índice do primeiro treinador mais forte, ou -1 se nenhum for. Com a lista acima, o programa escreve:

```text
Com o Pikachu: o primeiro mais forte é o treinador 3
Com o Eevee: o primeiro mais forte é o treinador 4
```

Com a lista `[8, 12, 25]`, a segunda linha passa a ser `Com o Eevee: nenhum treinador é mais forte`. As linhas de teste da função incluem a lista vazia, um treinador com o teu nível e a mesma lista com dois níveis teus diferentes.

Rever: [O `return` termina a função](../06-funcoes-e-procedimentos.md#o-return-termina-a-função).

## Exercício 8: A sala de cinema

Uma sala de cinema guarda-se numa tabela, com uma linha por fila. Um `"."` é um lugar livre, e um `"X"` é um lugar ocupado:

```python
sala = [
    [".", "X", ".", "."],
    ["X", "X", "X", "X"],
    [".", "X", "X", "."],
]
```

Escreve o programa `cinema.py`, com três funções:

a) `lugares_livres(sala)` devolve quantos lugares estão livres na sala toda. Nesta sala, são 5.

b) `sala_cheia(sala)` devolve `True` se já não houver nenhum lugar livre, e `False` se ainda houver.

c) `esta_livre(sala, fila, lugar)` recebe o índice de uma fila e o de um lugar. Devolve `True` se esse lugar existir e estiver livre, e `False` se estiver ocupado ou se não existir.

Com esta sala, o programa escreve `Lugares livres: 5`. Com uma sala sem lugares livres, escreve só `Sala cheia.`. As linhas de teste das duas primeiras funções incluem uma sala cheia e uma sala com um só lugar, livre. As da terceira usam a sala de cima, e por isso a `sala` escreve-se antes delas:

| Chamada | Esperado |
| --- | --- |
| `esta_livre(sala, 0, 0)` | `True` |
| `esta_livre(sala, 1, 2)` | `False` |
| `esta_livre(sala, 3, 0)` | `False` |
| `esta_livre(sala, 0, 4)` | `False` |
| `esta_livre(sala, -1, 0)` | `False` |
| `esta_livre(sala, 0, -1)` | `False` |

Rever: [Percorrer uma lista de listas: um `for` dentro de outro](../05-ciclo-for-e-listas-simples.md#percorrer-uma-lista-de-listas-um-for-dentro-de-outro) e [Uma função que devolve `True` ou `False`](../06-funcoes-e-procedimentos.md#uma-função-que-devolve-true-ou-false). Para a alínea c): [Listas de listas: uma tabela numa só variável](../05-ciclo-for-e-listas-simples.md#listas-de-listas-uma-tabela-numa-só-variável) e [O índice é a posição de cada elemento](../05-ciclo-for-e-listas-simples.md#o-índice-é-a-posição-de-cada-elemento).

<details>
<summary>Pista</summary>

Um ciclo passa por cada fila, e outro, dentro dele, passa por cada lugar dessa fila. A segunda função não precisa de nenhum ciclo.

</details>

## Exercício 9: O torneio de dardos

Este programa mostra os pontos de três jogadores num torneio de dardos. Cada lista tem os pontos de cada lançamento, e acertar no centro do alvo vale 50. O programa funciona, mas repete as mesmas contas para cada jogador:

```python
# dardos.py: os pontos dos jogadores de um torneio de dardos.
CENTRO = 50

falcao = [20, 50, 5, 50, 1]
raio = [50, 50, 50]
cometa = []

total = 0
no_centro = 0
for pontos in falcao:
    total += pontos
    if pontos == CENTRO:
        no_centro += 1
print("Falcão:", total, "pontos,", no_centro, "no centro")

total = 0
no_centro = 0
for pontos in raio:
    total += pontos
    if pontos == CENTRO:
        no_centro += 1
print("Raio:", total, "pontos,", no_centro, "no centro")

total = 0
no_centro = 0
for pontos in cometa:
    total += pontos
    if pontos == CENTRO:
        no_centro += 1
print("Cometa:", total, "pontos,", no_centro, "no centro")
```

O programa escreve:

```text
Falcão: 126 pontos, 2 no centro
Raio: 150 pontos, 3 no centro
Cometa: 0 pontos, 0 no centro
```

Copia-o para o ficheiro `dardos.py` e reescreve-o com funções, sem nenhum ciclo na parte principal. Uma delas é um procedimento, que escreve a linha de um jogador. O ecrã tem de continuar igual, letra a letra. Depois, junta um quarto jogador, o Trovão, com os lançamentos `[5, 50, 20]`, que acrescenta a linha `Trovão: 75 pontos, 1 no centro`.

Rever: [As funções calculam, e a parte principal escreve](../06-funcoes-e-procedimentos.md#as-funções-calculam-e-a-parte-principal-escreve) e [A ordem no ficheiro: constantes, funções e parte principal](../06-funcoes-e-procedimentos.md#a-ordem-no-ficheiro-constantes-funções-e-parte-principal).

<details>
<summary>Pista</summary>

Começa por um só jogador: o que precisa o bloco dele de saber para escrever a linha?

</details>

## Exercício 10: A tabela do torneio

Os pontos de um torneio de dardos estão numa tabela, com uma linha por jogador e uma coluna por ronda:

```python
torneio = [
    [20, 50, 5],
    [50, 50, 50],
    [1, 20, 30],
]
```

Escreve o programa `torneio_dardos.py`, com uma função `total_do_jogador(tabela, jogador)` e outra `total_da_ronda(tabela, ronda)`. Recebem o índice de uma linha ou de uma coluna e devolvem a soma dela. A parte principal mostra o total de cada jogador e de cada ronda:

```text
Jogador 1 fez 75 pontos
Jogador 2 fez 150 pontos
Jogador 3 fez 51 pontos
Ronda 1 teve 71 pontos
Ronda 2 teve 120 pontos
Ronda 3 teve 85 pontos
```

Experimenta-o também com o torneio `[[20, 50, 5], [1, 2, 3]]`, de dois jogadores e três rondas. Dá cinco linhas: os jogadores fazem 75 e 6 pontos, e as rondas têm 21, 52 e 8.

Rever: [Listas de listas: uma tabela numa só variável](../05-ciclo-for-e-listas-simples.md#listas-de-listas-uma-tabela-numa-só-variável).

## Desafios

### Desafio 1: As cartas repetidas

Num jogo de cartas, a mão é uma lista com os números das cartas. Escreve o programa `repetidos.py`, com uma função `tem_repetidos(cartas)`, que devolve `True` se algum número aparecer mais do que uma vez, e `False` se não aparecer. A função deixa de procurar assim que encontra a primeira repetida. Testa-a com `[]`, `[5]`, `[1, 2, 3]`, `[3, 7, 3]`, `[4, 9, 2, 9]` e `[8, 8]`.

Rever: [O `return` termina a função](../06-funcoes-e-procedimentos.md#o-return-termina-a-função).

### Desafio 2: As manobras de skate

Num jogo de skate, cada manobra de uma volta dá pontos. O programa `skate.py` devia mostrar o total da volta e o número da melhor manobra, a contar do 1, mas tem três erros, de propósito.

```python fragment erros de propósito: o exercício pede que o aluno os encontre
# skate.py: os pontos das manobras de uma volta num jogo de skate.
# Este programa tem três erros, de propósito.


def total_de_pontos(manobras)
    """Devolve o total de pontos de uma volta.

    Recebe a lista dos pontos de cada manobra, inteiros.
    Devolve um inteiro: a soma, ou 0 se a lista estiver vazia.
    """
    total = 0
    for pontos in manobras:
        total += pontos
    return total


def melhor_manobra(manobras):
    """Devolve o número da manobra com mais pontos, a contar do 1.

    Recebe a lista dos pontos de cada manobra, inteiros, com pelo menos uma.
    Devolve um inteiro e, num empate, o número da primeira.
    """
    i_melhor = 0
    for i in range(0, len(manobras)):
        if manobras[i] > manobras[i_melhor]:
            i_melhor = i
    return i_melhor


manobras = [300, 750, 120, 750]
print("Total da volta:", total_de_pontos(manobras))
print("Melhor manobra:", melhor_manobra)
```

| Lista | Resultado esperado |
| --- | --- |
| `[300, 750, 120, 750]` | `Total da volta: 1920` e `Melhor manobra: 2` |
| `[500]` | `Total da volta: 500` e `Melhor manobra: 1` |
| `[100, 200]` | `Total da volta: 300` e `Melhor manobra: 2` |

Copia o programa para o ficheiro `skate.py` e corrige-o, mudando o mínimo possível, até dar o esperado nas três listas. No fim do ficheiro, escreve só sobre o erro do número da melhor manobra, em três linhas:

```python
# Caso: o que devia aparecer e o que apareceu.
# Causa: porque é que acontece.
# Mudei: a linha, antes e depois.
```

Rever: [Os três tipos de erro](../01-do-algoritmo-ao-programa.md#os-três-tipos-de-erro) e [Depurar com método, agora no computador](../01-do-algoritmo-ao-programa.md#depurar-com-método-agora-no-computador).

<details>
<summary>Pista</summary>

O primeiro erro não deixa o programa começar. Depois de o corrigires, a última linha nem sequer é um número. Quando já mostrar um número, compara-o com o esperado nas três listas: falha sempre pela mesma diferença?

</details>

## Critérios de conclusão

- O `combate.py` tem, no comentário do fim, as linhas previstas e a explicação das que falharam.
- O `ultima_ronda.py` escreve o dobro dos pontos, com a conta feita na função.
- O `montanha_russa.py` escreve as três linhas certas, e a `pode_entrar` dá o esperado com 139, 140 e 141.
- O `medalha.py` dá a medalha certa nos dois lados de cada limite, e as linhas de teste mostram-no.
- O `pocoes.py` diz se a compra se faz nos quatro casos, com o custo devolvido por uma função.
- O `desmaiados.py` escreve `Desmaiados: 2`, e a função devolve 0 com a lista vazia.
- O `ginasio_niveis.py` dá as duas linhas certas com as duas listas, e a função devolve -1 quando nenhum treinador é mais forte.
- O `cinema.py` conta os lugares livres da sala, e escreve `Sala cheia.` quando não há nenhum. A `esta_livre` dá o esperado nas seis chamadas da tabela.
- O `dardos.py` escreve o mesmo ecrã com funções, uma delas um procedimento, sem ciclos na parte principal, e mostra também o Trovão.
- O `torneio_dardos.py` dá o total de cada jogador e de cada ronda, nos dois torneios.
- Cada função que escreveste tem a sua docstring, e as que devolvem um valor têm linhas de teste, desligadas com `#`.

![Rodapé](../../imagens/rodape.png)
