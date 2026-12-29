![Cabeçalho](../imagens/cabecalho.png)

# Ciclo for e listas simples

Neste guia, os teus programas passam a guardar muitos valores com um só nome, numa lista, e a percorrê-los com o ciclo `for`. Somas, procuras, contas e mudas os valores de uma lista, e comparas o trabalho de duas versões do mesmo programa. No fim, guardas uma tabela inteira numa só variável.

Usa os arrays da algoritmia, os índices dos textos e a sentinela do tema 04. Rever: [Arrays: muitos valores numa só variável](../01-algoritmos/04-repeticao-e-padroes.md#arrays-muitos-valores-numa-só-variável), [Percorrer um array com o para cada](../01-algoritmos/04-repeticao-e-padroes.md#percorrer-um-array-com-o-para-cada), [Um índice dá um carácter](02-dados-e-interacao.md#um-índice-dá-um-carácter) e [Ler até à sentinela](04-ciclo-while.md#ler-até-à-sentinela). Para praticar: [laboratório](laboratorios/05-ciclo-for-e-listas-simples-laboratorio.md) e [ficha de exercícios](exercicios/05-ciclo-for-e-listas-simples-exercicios.md).

## Neste guia

1. [Uma lista guarda vários valores com um só nome](#uma-lista-guarda-vários-valores-com-um-só-nome)
2. [O índice é a posição de cada elemento](#o-índice-é-a-posição-de-cada-elemento)
3. [O `len` diz quantos elementos tem a lista](#o-len-diz-quantos-elementos-tem-a-lista)
4. [Percorrer a lista pelo valor, com `for`](#percorrer-a-lista-pelo-valor-com-for)
5. [Juntar elementos com `append`](#juntar-elementos-com-append)
6. [Contar voltas com `for` e `range`](#contar-voltas-com-for-e-range)
7. [Percorrer a lista pelo índice, com `range` e `len`](#percorrer-a-lista-pelo-índice-com-range-e-len)
8. [Escolher entre o valor e o índice](#escolher-entre-o-valor-e-o-índice)
9. [Mudar um elemento pelo índice](#mudar-um-elemento-pelo-índice)
10. [O maior valor de uma lista](#o-maior-valor-de-uma-lista)
11. [Procurar um valor com uma bandeira](#procurar-um-valor-com-uma-bandeira)
12. [Parar a pesquisa com `break`](#parar-a-pesquisa-com-break)
13. [Contar as voltas: a pesquisa com e sem `break`](#contar-as-voltas-a-pesquisa-com-e-sem-break)
14. [Saltar uma volta com `continue`](#saltar-uma-volta-com-continue)
15. [As funções prontas: `sum`, `max`, `min` e `in`](#as-funções-prontas-sum-max-min-e-in)
16. [A lista vazia e os três casos de teste](#a-lista-vazia-e-os-três-casos-de-teste)
17. [Listas de listas: uma tabela numa só variável](#listas-de-listas-uma-tabela-numa-só-variável)
18. [Percorrer uma lista de listas: um `for` dentro de outro](#percorrer-uma-lista-de-listas-um-for-dentro-de-outro)
19. [Exemplo guiado: as colheitas da quinta](#exemplo-guiado-as-colheitas-da-quinta)

## Uma lista guarda vários valores com um só nome

Num jogo de Pokémon, tomas nota de quantos apanhas em cada dia. Foram 12 no primeiro, 7 no segundo, 24 no terceiro, 5 no quarto e 30 no quinto. Para os guardar todos com um só nome, usas o array do pseudocódigo, que em Python se chama lista. Escreve-se da mesma maneira, com os elementos entre parênteses retos, separados por vírgulas:

```python
# capturas.py: quantos Pokémon apanhaste em cada dia.
capturas = [12, 7, 24, 5, 30]
print("Apanhados por dia:", capturas)
```

O resultado é `Apanhados por dia: [12, 7, 24, 5, 30]`, porque o `print` mostra a lista inteira, com os parênteses retos. Rever: [Arrays: muitos valores numa só variável](../01-algoritmos/04-repeticao-e-padroes.md#arrays-muitos-valores-numa-só-variável).

Uma lista também guarda textos, como `["Pidgey", "Pikachu", "Eevee"]`. Quando o `print` escreve essa lista, mostra cada texto entre aspas simples, `['Pidgey', 'Pikachu', 'Eevee']`, para se ver onde começa e acaba cada um.

## O índice é a posição de cada elemento

Para usar só o número do terceiro dia, é preciso dizer qual. O índice de cada elemento começa em 0, como nos arrays, e escreve-se entre parênteses retos, a seguir ao nome da lista. Os índices negativos contam a partir do fim, como nos textos. Um elemento usa-se como qualquer variável, numa conta ou num `print`:

```text
>>> capturas = [12, 7, 24, 5, 30]
>>> capturas[0]
12
>>> capturas[2]
24
>>> capturas[-1]
30
>>> capturas[0] + capturas[1]
19
```

O terceiro dia, para as pessoas, tem o índice 2. O `capturas[-1]` dá sempre o último elemento, seja qual for o tamanho da lista. Rever: [O índice de cada elemento](../01-algoritmos/04-repeticao-e-padroes.md#o-índice-de-cada-elemento) e [Um índice dá um carácter](02-dados-e-interacao.md#um-índice-dá-um-carácter).

O erro típico é usar um índice que não existe. Numa lista de 5 elementos, os índices vão de 0 a 4, e `capturas[5]` para o programa com `IndexError: list index out of range`, "índice da lista fora dos limites". Um **`IndexError`** é o erro de um índice que não existe. É um erro de execução: a linha está bem escrita, mas a lista só tem cinco dias.

## O `len` diz quantos elementos tem a lista

Na algoritmia, o número de elementos de um array ficava numa constante. Se a lista ganhar um sexto dia e a constante ficar em 5, o sexto fica de fora, e o programa não avisa.

O **`len`**, do inglês *length*, comprimento, é uma função predefinida que recebe uma lista e devolve quantos elementos ela tem. Numa lista com `n` elementos, o último índice é `n - 1`.

```python
# capturas_len.py: quantos dias tem a lista, e quantos Pokémon apanhaste no último.
capturas = [12, 7, 24, 5, 30]
numero_de_dias = len(capturas)
print("Dias:", numero_de_dias)
print("Último dia:", capturas[numero_de_dias - 1], "Pokémon")
```

Aparecem `Dias: 5` e `Último dia: 30 Pokémon`. Com mais um dia na lista, os dois resultados mudam sozinhos. O `len` dá 5, mas o último índice é o 4, e por isso `capturas[len(capturas)]` dá sempre `IndexError`.

<details>
<summary>Para ires mais longe: o <code>len</code> de um texto</summary>

O `len` também conta os caracteres de um texto: `len("Eevee")` dá 5. Os espaços e os sinais contam como caracteres, e `len("025, Pikachu")` dá 12.

</details>

## Percorrer a lista pelo valor, com `for`

Para saber quantos apanhaste ao todo, percorre-se a lista com um ciclo. O `Para cada quantos em capturas` do pseudocódigo passa a `for quantos in capturas:`, com os dois pontos e o corpo indentado, como no `while`. O `in` quer dizer "em", e o nome da variável diz o que é cada elemento: quantos apanhaste num dia.

O total é o acumulador do tema 04. Começa em 0 antes do ciclo, e cada volta soma-lhe um elemento com o `+=`.

```python
# total_capturas.py: soma os Pokémon apanhados em todos os dias.
capturas = [12, 7, 24, 5, 30]
total = 0
for quantos in capturas:
    total += quantos
print("Apanhados ao todo:", total)
```

Em cada volta, `quantos` tem um elemento, pela ordem da lista: 12, 7, 24, 5 e, na última, 30. O programa escreve `Apanhados ao todo: 78`, uma só vez, porque o `print` está encostado à margem, fora do ciclo. Rever: [Percorrer um array com o para cada](../01-algoritmos/04-repeticao-e-padroes.md#percorrer-um-array-com-o-para-cada) e [O contador e o acumulador](04-ciclo-while.md#o-contador-e-o-acumulador).

## Juntar elementos com `append`

No tema 04, os programas liam valores até aparecer a sentinela, e contavam-nos ou somavam-nos. Depois do ciclo, cada valor tinha-se perdido, e só ficavam a contagem e o total. Para os guardar, a lista começa vazia, `[]`, e cresce um elemento de cada vez.

O `append` acrescenta um elemento no fim da lista. Escreve-se a seguir ao nome da lista, com um ponto: `capturas.append(12)`. Uma função que se escreve assim, ligada a um valor por um ponto, chama-se **método**. O `append` muda a própria lista e não devolve nada.

```python
# capturas_lidas.py: junta numa lista os Pokémon apanhados em cada dia, até aparecer o 0.
SENTINELA = 0

capturas = []
quantos = int(input("Pokémon apanhados neste dia (0 para acabar)? "))
while quantos != SENTINELA:
    capturas.append(quantos)
    quantos = int(input("Pokémon apanhados neste dia (0 para acabar)? "))
print("Dias:", len(capturas))
print("Apanhados por dia:", capturas)
```

```text
Pokémon apanhados neste dia (0 para acabar)? 12
Pokémon apanhados neste dia (0 para acabar)? 7
Pokémon apanhados neste dia (0 para acabar)? 24
Pokémon apanhados neste dia (0 para acabar)? 0
Dias: 3
Apanhados por dia: [12, 7, 24]
```

A lista cresce um elemento por volta:

| Volta | O `append` junta | `capturas` no fim da volta | Valor lido a seguir |
| --- | ---: | --- | ---: |
| antes do ciclo | nada | `[]` | 12 |
| 1.ª | 12 | `[12]` | 7 |
| 2.ª | 7 | `[12, 7]` | 24 |
| 3.ª | 24 | `[12, 7, 24]` | 0 |

A lista nasce antes do ciclo, como um contador nasce a 0. A sentinela não entra, porque o ciclo acaba antes de chegar ao `append`. Com um 0 logo na primeira pergunta, aparecem `Dias: 0` e `Apanhados por dia: []`, a lista vazia. Aqui a sentinela pode ser o 0, porque só tomas nota dos dias em que apanhaste pelo menos um Pokémon.

## Contar voltas com `for` e `range`

Às vezes não há lista nenhuma, e só se quer repetir um número certo de vezes. Um torneio de Pokémon começa com três rondas de treino, e sabe-se antes de começar quantas voltas o ciclo vai dar. Na algoritmia, era o `Para`.

Em Python, o `Para` escreve-se com `for` e com o **`range`**, uma função que dá uma sequência de inteiros: `range(1, 4)` dá 1, 2 e 3. O primeiro número entra, e o segundo já não entra. As voltas são o segundo menos o primeiro: 4 - 1 dá 3.

```python
# rondas_treino.py: o torneio começa com três rondas de treino.
RONDAS_DE_TREINO = 3

for ronda in range(1, RONDAS_DE_TREINO + 1):
    print("Ronda de treino", ronda)
print("Começa o torneio.")
```

| Volta | `ronda` | Durante a volta |
| --- | ---: | --- |
| 1.ª | 1 | escreve `Ronda de treino 1` |
| 2.ª | 2 | escreve `Ronda de treino 2` |
| 3.ª | 3 | escreve `Ronda de treino 3` |

Depois da 3.ª volta, aparece `Começa o torneio.`. O `+ 1` está lá porque o fim do `range` não entra, e as rondas vão até à 3.

As três peças do ciclo estão na linha do `for`. O primeiro número do `range` é a inicialização, e o segundo faz o papel da condição. A atualização não se escreve, porque é o `for` que passa ao número seguinte. Rever: [Para: a forma curta do ciclo contado](../01-algoritmos/04-repeticao-e-padroes.md#para-a-forma-curta-do-ciclo-contado).

As formas do `Para` das aulas passam a `range` assim:

| No pseudocódigo | `range` | Valores da variável | Voltas |
| --- | --- | --- | ---: |
| `Para i de 1 até 10` | `range(1, 11)` | 1, 2, ..., 10 | 10 |
| `Para i = 0, i < 10, i++` | `range(0, 10)` | 0, 1, ..., 9 | 10 |
| a mesma, sem escrever o 0 | `range(10)` | 0, 1, ..., 9 | 10 |
| `Para i de 3 até 2` | `range(3, 3)` | nenhum | 0 |

O erro típico é esquecer que o fim não entra. Com `range(1, RONDAS_DE_TREINO)`, só há duas rondas de treino, sem nenhuma mensagem. Testa sempre a primeira e a última volta.

<details>
<summary>Para ires mais longe: o passo do <code>range</code></summary>

O `range` pode ter um terceiro número, o passo. Com um passo negativo, conta para trás, como na contagem antes de um combate começar:

```python
for segundos in range(3, 0, -1):
    print(segundos)
print("Já!")
```

Aparecem 3, 2, 1 e `Já!`. O fim, o 0, também não entra.

</details>

## Percorrer a lista pelo índice, com `range` e `len`

Para escrever "No dia 1 apanhaste 12 Pokémon", cada volta precisa da posição do elemento, e o `for` pelo valor não a dá. Percorre-se então a lista pelo índice, como na algoritmia.

O `range(0, len(capturas))` dá os números de 0 a 4, que são exatamente os índices válidos da lista. Em cada volta, `i` recebe um índice, e `capturas[i]` é o elemento nessa posição. O nome `i` é a escolha habitual para um índice.

```python
# dias_numerados.py: escreve quantos Pokémon apanhaste em cada dia, com o número do dia.
capturas = [12, 7, 24, 5, 30]
for i in range(0, len(capturas)):
    # As pessoas contam os dias a partir de 1, e os índices começam no 0.
    print("No dia", i + 1, "apanhaste", capturas[i], "Pokémon")
```

Aparecem cinco linhas. A primeira é `No dia 1 apanhaste 12 Pokémon`, com o `i` a 0. A última é `No dia 5 apanhaste 30 Pokémon`, com o `i` a 4. Rever: [Percorrer um array com o índice](../01-algoritmos/04-repeticao-e-padroes.md#percorrer-um-array-com-o-índice).

## Escolher entre o valor e o índice

As duas formas passam por todos os elementos. A pergunta que decide é esta: preciso de saber em que posição está cada elemento?

| O que se compara | Pelo valor | Pelo índice |
| --- | --- | --- |
| A linha do ciclo | `for quantos in capturas:` | `for i in range(0, len(capturas)):` |
| A variável recebe | o elemento | a posição |
| Para usar o elemento | `quantos` | `capturas[i]` |
| Pode usar um índice que não existe | não | sim, se o `range` estiver errado |
| Serve para | somar, contar, comparar com um limite | dizer a posição, mudar um elemento, ler duas listas com os mesmos índices |

Duas listas com os mesmos índices guardam duas informações sobre as mesmas coisas. Aqui, `jogadores[i]` e `moedas[i]` são do mesmo jogador, e só o índice as liga:

```python
# moedas_equipa.py: as moedas de cada jogador, em duas listas com os mesmos índices.
jogadores = ["Ana", "Rui", "Bia"]
moedas = [30, 12, 45]
for i in range(0, len(jogadores)):
    print(jogadores[i], "tem", moedas[i], "moedas")
```

Aparecem `Ana tem 30 moedas`, `Rui tem 12 moedas` e `Bia tem 45 moedas`.

## Mudar um elemento pelo índice

Afinal, no segundo dia apanhaste 9 Pokémon, e não 7. Para corrigir, dás um valor novo ao elemento, como a uma variável: `capturas[1] = 9`. O 7 perde-se, e os outros elementos ficam como estavam.

Para mudar todos, percorre-se a lista pelo índice. Na lista original, falta o bónus do jogo, de 5 Pokémon por dia:

```python
# bonus.py: junta a cada dia o bónus de 5 Pokémon, com o for pelo índice.
BONUS = 5

capturas = [12, 7, 24, 5, 30]
for i in range(0, len(capturas)):
    capturas[i] += BONUS
print("Com o bónus:", capturas)
```

Escreve `Com o bónus: [17, 12, 29, 10, 35]`. O erro típico é tentar o mesmo com o `for` pelo valor. Prevê que lista aparece com este ciclo:

```python fragment fica no lugar do ciclo do bonus.py
for quantos in capturas:
    quantos += BONUS
```

Aparece `Com o bónus: [12, 7, 24, 5, 30]`, e a lista não mudou. Em cada volta, `quantos` recebe uma cópia do valor do elemento, e o `+=` muda só a cópia. Rever: [O para cada não muda o array](../01-algoritmos/04-repeticao-e-padroes.md#o-para-cada-não-muda-o-array).

Só se mudam elementos que já existem: `capturas[5] = 10`, numa lista de cinco, dá `IndexError: list assignment index out of range`. Para acrescentar, usa-se o `append`.

## O maior valor de uma lista

Em que dia apanhaste mais Pokémon? Olhando para `[12, 7, 24, 5, 30]`, vês logo que foi no de 30. O programa não vê a lista toda de uma vez. Olha para um elemento de cada vez, e tem de se lembrar do maior que já viu.

O padrão é este: cada elemento que ultrapassa o maior visto até ali passa a ser o novo maior. No fim do ciclo, o maior é o maior de todos.

```python
# maior_captura.py: encontra o maior número de Pokémon apanhados num só dia.
capturas = [12, 7, 24, 5, 30]
# O maior começa no primeiro elemento, que é um valor da própria lista.
maior = capturas[0]
for quantos in capturas:
    if quantos > maior:
        maior = quantos
print("Mais Pokémon num dia:", maior)
```

| Volta | `quantos` | `quantos > maior` | `maior` no fim da volta |
| --- | ---: | --- | ---: |
| antes do ciclo | sem valor | sem pergunta | 12 |
| 1.ª | 12 | `False` | 12 |
| 2.ª | 7 | `False` | 12 |
| 3.ª | 24 | `True` | 24 |
| 4.ª | 5 | `False` | 24 |
| 5.ª | 30 | `True` | 30 |

O programa escreve `Mais Pokémon num dia: 30`. Na 1.ª volta, o 12 compara-se consigo mesmo, e nada muda.

Para dizer também qual foi o dia, percorre-se pelo índice e guarda-se a posição ao mesmo tempo que o valor:

```python
# melhor_dia.py: diz em que dia apanhaste mais Pokémon, e quantos foram.
capturas = [12, 7, 24, 5, 30]
maior = capturas[0]
dia_maior = 1
for i in range(0, len(capturas)):
    if capturas[i] > maior:
        maior = capturas[i]
        dia_maior = i + 1
print("Melhor dia:", dia_maior, "com", maior, "Pokémon")
```

Aparece `Melhor dia: 5 com 30 Pokémon`. Num empate, o `>` não troca o dia, e fica o primeiro dos dois. Com `>=`, ficava o último.

## Procurar um valor com uma bandeira

Houve algum dia fraco, com menos de 8 Pokémon? A resposta fica numa bandeira, a flag da algoritmia. É uma variável `bool` que começa em `False` e passa a `True` quando aparece o que se procura:

```python
# dia_fraco.py: diz se houve algum dia fraco, com menos de 8 Pokémon.
LIMITE_FRACO = 8

capturas = [12, 7, 24, 5, 30]
houve_fraco = False
for quantos in capturas:
    if quantos < LIMITE_FRACO:
        houve_fraco = True
if houve_fraco:
    print("Houve pelo menos um dia fraco.")
else:
    print("Nenhum dia foi fraco.")
```

Aparece `Houve pelo menos um dia fraco.`, por causa dos dias com 7 e com 5 Pokémon. Rever: [Padrão flag](../01-algoritmos/04-repeticao-e-padroes.md#padrão-flag).

O erro típico é responder dentro do ciclo, antes de ver a lista toda. Com o `print` do "não" num `else` do primeiro `if`, a frase `Nenhum dia foi fraco.` aparecia nos dias com 12, 24 e 30.

## Parar a pesquisa com `break`

Qual foi o primeiro dia fraco? Depois de o encontrar, o resto da lista não interessa. O `Parar` do pseudocódigo escreve-se `break`, e termina o ciclo logo ali, sem passar às voltas seguintes.

```python
# primeiro_fraco.py: diz qual foi o primeiro dia fraco, com menos de 8 Pokémon.
LIMITE_FRACO = 8

capturas = [12, 7, 24, 5, 30]
encontrado = False
for i in range(0, len(capturas)):
    if capturas[i] < LIMITE_FRACO:
        print("Primeiro dia fraco: dia", i + 1)
        encontrado = True
        break
if not encontrado:
    print("Nenhum dia foi fraco.")
```

| Volta | `i` | `capturas[i]` | `capturas[i] < 8` | O que acontece |
| --- | ---: | ---: | --- | --- |
| 1.ª | 0 | 12 | `False` | nada |
| 2.ª | 1 | 7 | `True` | escreve a resposta, iça a bandeira e sai do ciclo com o `break` |

Aparece `Primeiro dia fraco: dia 2`. Olhar para os elementos um a um, a partir do primeiro, e parar no que se procura chama-se **pesquisa linear**. Sem o `break`, o dia 4 também passava no `if`, e apareciam duas linhas a dizer "primeiro". A bandeira continua a fazer falta. O ciclo pode acabar no `break` ou no fim da lista, e é ela que diz qual das duas aconteceu.

O `break` fica dentro do `if`, com oito espaços. Com quatro, alinhado com o `if`, executa-se logo na primeira volta, e o programa diz que nenhum dia foi fraco.

## Contar as voltas: a pesquisa com e sem `break`

O `break` também serve quando só se quer saber se houve algum dia fraco. A resposta não muda, mas o ciclo deixa de olhar para os dias que já não interessam.

Para comparar o trabalho de duas versões, conta-se quantas voltas dá o ciclo, com um contador provisório. O contador soma 1 no início de cada volta e, como uma linha de observação do tema 04, sai do programa depois de medir.

```python
# dia_fraco.py, com um contador de voltas provisório e o break.
LIMITE_FRACO = 8

capturas = [12, 7, 24, 5, 30]
voltas = 0
houve_fraco = False
for quantos in capturas:
    voltas += 1
    if quantos < LIMITE_FRACO:
        houve_fraco = True
        break
if houve_fraco:
    print("Houve pelo menos um dia fraco.")
else:
    print("Nenhum dia foi fraco.")
print("Voltas:", voltas)
```

Com esta lista, aparecem a mesma resposta e `Voltas: 2`. Sem o `break`, aparecia `Voltas: 5`. A tabela mostra as duas versões com outras listas, todas de cinco dias:

| Lista | Resposta | Voltas sem `break` | Voltas com `break` |
| --- | --- | ---: | ---: |
| `[12, 7, 24, 5, 30]` | houve | 5 | 2 |
| `[5, 12, 24, 30, 9]` | houve | 5 | 1 |
| `[12, 9, 24, 30, 5]` | houve | 5 | 5 |
| `[12, 9, 24, 30, 10]` | não houve | 5 | 5 |

Sem o `break`, o ciclo dá sempre 5 voltas, e com ele dá entre 1 e 5. O **melhor caso** são os dados com que o programa faz menos trabalho: aqui, uma lista em que o primeiro dia é fraco. O **pior caso** são os dados com que faz mais: o único dia fraco é o último, ou não há nenhum.

O erro típico é achar que o melhor caso é a lista mais curta. Só se comparam listas do mesmo tamanho, e o que muda é o sítio onde está o dia fraco.

Com mil dias, a versão sem `break` dá sempre mil voltas, e a outra pode acabar na primeira. As duas versões dão a mesma resposta em todas as listas. Por isso, a versão com o `break` é uma melhoria: faz o mesmo com menos trabalho.

## Saltar uma volta com `continue`

Nos dias em que o telemóvel ficou sem bateria, não há registo, e a lista tem -1. Esse valor não pode entrar na soma. O `Continuar` do pseudocódigo escreve-se `continue`. Termina só a volta atual: as linhas abaixo dele não correm, e o ciclo passa ao elemento seguinte.

```python
# dias_com_registo.py: soma os Pokémon apanhados nos dias que têm registo.
# Um dia em que o telemóvel ficou sem bateria não tem registo, e a lista tem -1.
SEM_REGISTO = -1

capturas = [12, -1, 24, 5, -1]
total = 0
dias_com_registo = 0
for quantos in capturas:
    if quantos == SEM_REGISTO:
        continue
    total += quantos
    dias_com_registo += 1
print("Dias com registo:", dias_com_registo)
print("Apanhados nesses dias:", total)
```

| Volta | `quantos` | O que acontece | `total` | `dias_com_registo` |
| --- | ---: | --- | ---: | ---: |
| 1.ª | 12 | soma e conta | 12 | 1 |
| 2.ª | -1 | o `continue` salta as duas contas | 12 | 1 |
| 3.ª | 24 | soma e conta | 36 | 2 |
| 4.ª | 5 | soma e conta | 41 | 3 |
| 5.ª | -1 | o `continue` salta as duas contas | 41 | 3 |

Aparecem `Dias com registo: 3` e `Apanhados nesses dias: 41`. O -1 não é um número de Pokémon, mas um sinal combinado, e por isso tem um nome, como uma sentinela.

O erro típico é trocar o `continue` pelo `break`. O `break` acaba o ciclo inteiro, e com ele apareciam só um dia e 12 Pokémon, porque o ciclo acabava na 2.ª volta.

<details>
<summary>Para ires mais longe: o <code>continue</code> num <code>while</code></summary>

Num `while`, o `continue` salta também a atualização, se ela estiver abaixo dele. A condição volta a ser testada com o mesmo valor, e o ciclo pode nunca acabar. Num `for`, este perigo não existe, porque é o próprio `for` que passa ao elemento seguinte.

</details>

## As funções prontas: `sum`, `max`, `min` e `in`

Somar, encontrar o maior e procurar são tão frequentes que o Python já os traz feitos. Agora que sabes o que fazem por dentro, podes usá-los diretamente.

| Função | O que devolve | Com `capturas = [12, 7, 24, 5, 30]` |
| --- | --- | --- |
| `sum(capturas)` | a soma dos elementos | `78` |
| `max(capturas)` | o maior elemento | `30` |
| `min(capturas)` | o menor elemento | `5` |
| `24 in capturas` | se o 24 está na lista | `True` |
| `25 in capturas` | se o 25 está na lista | `False` |

Fora da linha de um `for`, o `in` pergunta se um valor está na lista, e dá `True` ou `False`. Com o `sum` e o `len`, a média faz-se numa linha: `sum(capturas) / len(capturas)` dá `15.6`.

As funções prontas não respondem a tudo. O `max` dá o maior valor, mas não diz em que dia foi. O `in` só procura um valor igual, e não responde a "há algum dia com menos de 8?". Quando precisas da posição ou de uma condição, voltas aos padrões à mão.

## A lista vazia e os três casos de teste

Uma lista pode não ter nenhum elemento: `[]`, a lista vazia, com o `len` igual a 0. É a lista de quem ainda não jogou nenhum dia, e um `for` sobre ela não dá nenhuma volta.

Com `capturas = []`, o `melhor_dia.py`, que diz também o dia, para logo na primeira linha do padrão:

```text
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\melhor_dia.py", line 3, in <module>
    maior = capturas[0]
            ~~~~~~~~^^^
IndexError: list index out of range
```

Corrige-se com um `if len(capturas) == 0:`, que escreve `Ainda não jogaste nenhum dia.`, e o padrão do maior passa para o `else`. Com essa correção, os três casos dão:

| Lista | O que aparece |
| --- | --- |
| `[]` | `Ainda não jogaste nenhum dia.` |
| `[9]` | `Melhor dia: 1 com 9 Pokémon` |
| `[12, 7, 24, 5, 30]` | `Melhor dia: 5 com 30 Pokémon` |

Cada programa com listas testa-se, pelo menos, com estes três casos, que são os dos ciclos: zero voltas, uma e várias. Rever: [Casos normais, de fronteira e inválidos](../01-algoritmos/05-testar-depurar-e-melhorar.md#casos-normais-de-fronteira-e-inválidos).

A lista vazia apanha os índices que não existem e as divisões por zero. A lista de um elemento apanha o que falha quando a primeira volta é também a última. A lista de vários elementos apanha o que só aparece a partir da segunda volta.

As funções prontas também precisam deste cuidado: o `sum([])` dá 0, mas o `max([])` para o programa com `ValueError: max() iterable argument is empty`, e o `min([])` também.

## Listas de listas: uma tabela numa só variável

Num torneio de perguntas sobre Pokémon, três jogadores respondem a quatro rondas. Os pontos formam uma tabela, com uma linha por jogador e uma coluna por ronda. Com uma lista por jogador, precisavas de três nomes, e de mais um por cada jogador novo.

Os elementos de uma lista podem ser listas. Uma **lista de listas** guarda uma tabela numa só variável. Cada elemento é uma linha, e cada linha é uma lista com os valores das colunas.

```python
# torneio.py: os pontos de três jogadores em quatro rondas de um torneio de perguntas.
# Uma linha por jogador e uma coluna por ronda.
pontos = [
    [10, 7, 12, 5],
    [8, 15, 9, 11],
    [14, 6, 10, 12],
]
print("Jogador 2, ronda 3:", pontos[1][2])
print("Pontos do jogador 1:", pontos[0])
print("Jogadores:", len(pontos))
print("Rondas:", len(pontos[0]))
```

Dentro dos parênteses retos, o Python aceita mudar de linha. Por isso, a tabela escreve-se com uma linha do torneio em cada linha do programa, e a vírgula depois da última é opcional.

| Linha e coluna | Ronda 1, coluna 0 | Ronda 2, coluna 1 | Ronda 3, coluna 2 | Ronda 4, coluna 3 |
| --- | ---: | ---: | ---: | ---: |
| Jogador 1, linha 0 | 10 | 7 | 12 | 5 |
| Jogador 2, linha 1 | 8 | 15 | 9 | 11 |
| Jogador 3, linha 2 | 14 | 6 | 10 | 12 |

```mermaid
graph LR
    A["pontos"] -- "[1]" --> B["pontos[1] vale [8, 15, 9, 11]"]
    B -- "[2]" --> C["pontos[1][2] vale 9"]
```

`pontos[1]` é a linha de índice 1, a lista `[8, 15, 9, 11]`, e `pontos[1][2]` é o elemento de índice 2 dessa lista, o 9. O primeiro índice escolhe a linha, e o segundo escolhe a coluna. O programa escreve:

```text
Jogador 2, ronda 3: 9
Pontos do jogador 1: [10, 7, 12, 5]
Jogadores: 3
Rondas: 4
```

O `len(pontos)` conta as linhas, porque os elementos da lista de fora são as linhas. O `len(pontos[0])` conta os elementos da primeira linha, que são as colunas.

### Mudar um valor da tabela

Para mudar um valor, usam-se também os dois índices. Afinal, o jogador 2 fez 15 pontos na ronda 3, e não 9:

```python fragment acrescenta-se no fim do torneio.py
print("Antes:", pontos[1])
pontos[1][2] = 15
print("Depois:", pontos[1])
```

Aparecem `Antes: [8, 15, 9, 11]` e `Depois: [8, 15, 15, 11]`. Só esse valor muda, e o resto da tabela fica como estava.

O erro típico é trocar a ordem dos índices. `pontos[2][1]` dá 6, que é a ronda 2 do jogador 3, sem nenhuma mensagem. E `pontos[3][0]` dá `IndexError`, porque só há três linhas.

## Percorrer uma lista de listas: um `for` dentro de outro

Para saber quantos pontos fez cada jogador, somam-se as rondas de cada linha. Um `for` passa pelas linhas, e, dentro dele, outro `for` passa pelos valores de uma linha. É o ciclo dentro de outro da algoritmia. Rever: [Um ciclo dentro de outro](../01-algoritmos/04-repeticao-e-padroes.md#um-ciclo-dentro-de-outro).

```python
# torneio_totais.py: soma os pontos de cada jogador do torneio.
pontos = [
    [10, 7, 12, 5],
    [8, 15, 9, 11],
    [14, 6, 10, 12],
]
for i in range(0, len(pontos)):
    # O total volta a 0 para cada jogador, antes de somar as rondas dele.
    total = 0
    for pontos_da_ronda in pontos[i]:
        total += pontos_da_ronda
    print("Jogador", i + 1, "fez", total, "pontos")
```

O ciclo de fora dá uma volta por jogador, e em cada uma o de dentro soma as quatro rondas dele:

| Volta de fora | `i` | `pontos[i]` | O ciclo de dentro | Escreve |
| --- | ---: | --- | --- | --- |
| 1.ª | 0 | `[10, 7, 12, 5]` | soma 10, 7, 12 e 5, e `total` fica 34 | `Jogador 1 fez 34 pontos` |
| 2.ª | 1 | `[8, 15, 9, 11]` | soma 8, 15, 9 e 11, e `total` fica 43 | `Jogador 2 fez 43 pontos` |
| 3.ª | 2 | `[14, 6, 10, 12]` | soma 14, 6, 10 e 12, e `total` fica 42 | `Jogador 3 fez 42 pontos` |

O `print` está no corpo do ciclo de fora, com quatro espaços, e por isso corre uma vez por jogador. Com oito, ficava no de dentro, e escrevia um total a meio em cada ronda.

O sítio do `total = 0` decide o que se soma. Antes dos dois ciclos, o total nunca voltava a 0, e o jogador 2 ficava com 77 pontos, os dele e os do jogador 1.

## Exemplo guiado: as colheitas da quinta

### Passo 1: O enunciado

> Num jogo de uma quinta, cada canteiro deu uma colheita de bagas, guardada numa lista: `[12, 0, 7, 25, 3, 18]`. Uma colheita de 0 é "sem colheita", de 1 a 9 é "pequena", e de 10 ou mais é "grande". O programa conta os canteiros de cada categoria e diz qual deu a maior colheita, contando o primeiro como canteiro 1. Num empate, fica o primeiro canteiro. Uma quinta sem canteiros não tem maior colheita.

### Passo 2: Os casos de teste, antes do programa

Os resultados esperados saem do enunciado. Os limites das categorias são o 0 e o 1, e o 9 e o 10:

| Lista | Sem colheita | Pequenas | Grandes | Maior colheita | Porque se escolheu |
| --- | ---: | ---: | ---: | --- | --- |
| `[]` | 0 | 0 | 0 | não há | A lista vazia |
| `[0]` | 1 | 0 | 0 | canteiro 1, com 0 | Um só elemento, que é também o maior |
| `[0, 1, 9, 10]` | 1 | 2 | 1 | canteiro 4, com 10 | Os dois lados de cada limite |
| `[5, 8, 8]` | 0 | 3 | 0 | canteiro 2, com 8 | Um empate no maior |
| `[12, 0, 7, 25, 3, 18]` | 1 | 2 | 3 | canteiro 4, com 25 | Vários elementos, com as três categorias |

### Passo 3: Contar as categorias

As categorias contam-se com três contadores, um por categoria. Cada canteiro só cabe numa, e por isso uma cadeia com `if`, `elif` e `else` escolhe um contador em cada volta. Aqui não é preciso a posição, e percorre-se pelo valor. O programa começa assim:

```python
# colheitas.py: a maior colheita da quinta e quantos canteiros há de cada categoria.
LIMITE_GRANDE = 10

bagas = [12, 0, 7, 25, 3, 18]

sem_colheita = 0
pequenas = 0
grandes = 0
for quantidade in bagas:
    if quantidade == 0:
        sem_colheita += 1
    elif quantidade < LIMITE_GRANDE:
        pequenas += 1
    else:
        grandes += 1
print("Sem colheita:", sem_colheita)
print("Colheitas pequenas:", pequenas)
print("Colheitas grandes:", grandes)
```

Aparecem 1, 2 e 3, como na última linha da tabela. O `elif` não pergunta se a colheita é maior do que 0, porque o 0 já ficou no primeiro ramo.

### Passo 4: A maior colheita

A maior colheita precisa do número do canteiro, e por isso o padrão do maior percorre pelo índice. Acrescenta-se no fim do programa:

```python fragment acrescenta-se no fim do colheitas.py do passo 3
maior = bagas[0]
canteiro_maior = 1
for i in range(0, len(bagas)):
    # Com >, um empate não troca o canteiro: fica o primeiro.
    if bagas[i] > maior:
        maior = bagas[i]
        canteiro_maior = i + 1
print("Maior colheita: canteiro", canteiro_maior, "com", maior, "bagas")
```

Com a lista do enunciado, aparece também `Maior colheita: canteiro 4 com 25 bagas`.

### Passo 5: A quinta sem canteiros

Com `bagas = []`, os três contadores ficam a 0, e o programa para em `maior = bagas[0]`, com `IndexError`. O padrão do maior passa para dentro de um `if`, que confirma primeiro que há canteiros. O programa completo fica assim:

```python
# colheitas.py: a maior colheita da quinta e quantos canteiros há de cada categoria.
LIMITE_GRANDE = 10

bagas = [12, 0, 7, 25, 3, 18]

sem_colheita = 0
pequenas = 0
grandes = 0
for quantidade in bagas:
    if quantidade == 0:
        sem_colheita += 1
    elif quantidade < LIMITE_GRANDE:
        pequenas += 1
    else:
        grandes += 1
print("Sem colheita:", sem_colheita)
print("Colheitas pequenas:", pequenas)
print("Colheitas grandes:", grandes)

# Sem canteiros, não há maior colheita: bagas[0] nem existe.
if len(bagas) == 0:
    print("A quinta ainda não tem canteiros.")
else:
    maior = bagas[0]
    canteiro_maior = 1
    for i in range(0, len(bagas)):
        # Com >, um empate não troca o canteiro: fica o primeiro.
        if bagas[i] > maior:
            maior = bagas[i]
            canteiro_maior = i + 1
    print("Maior colheita: canteiro", canteiro_maior, "com", maior, "bagas")
```

Começa-se a ler pelas constantes e pela lista. A primeira parte conta as categorias, pelo valor, e a segunda procura o maior, pelo índice, só quando há canteiros.

### Passo 6: Correr os casos

O programa corre-se cinco vezes, uma por linha da tabela do passo 2, mudando a lista do início. Os cinco casos dão o resultado da tabela.

### Passo 7: Porque é que a tabela tem um empate

Imagina que tinhas escrito `if bagas[i] >= maior:`. O programa corria sem mensagem, e dos cinco casos só o `[5, 8, 8]` falhava, com o canteiro 3 em vez do 2. A hipótese é "num empate, o `>=` troca o canteiro", e confirma-se com os valores: na 3.ª volta, `8 >= 8` dá `True`. Sem o caso do empate, os testes não davam por este erro.

## Erros frequentes

### Usar o valor como se fosse o índice

Com `for quantos in capturas:` e, no corpo, `print(capturas[quantos])`, o programa para logo na primeira volta, com `IndexError: list index out of range`. A variável vale 12, e o 12 não é uma posição da lista. Pelo valor, usa-se diretamente a variável: `print(quantos)`. Se precisas da posição, percorre pelo índice.

### O `range` a começar no 1, com o `i` como índice

Para numerar os dias de 1 a 5, há quem ponha o `range` a contar como as pessoas:

```python
# dias_de_1.py: numera os dias com o range a começar no 1.
capturas = [12, 7, 24, 5, 30]
for i in range(1, len(capturas) + 1):
    print("No dia", i, "apanhaste", capturas[i], "Pokémon")
```

```text
No dia 1 apanhaste 7 Pokémon
No dia 2 apanhaste 24 Pokémon
No dia 3 apanhaste 5 Pokémon
No dia 4 apanhaste 30 Pokémon
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\dias_de_1.py", line 4, in <module>
    print("No dia", i, "apanhaste", capturas[i], "Pokémon")
                                    ~~~~~~~~^^^
IndexError: list index out of range
```

O programa salta o primeiro dia e para na última volta. Os índices vão de 0 a 4, e o `i` foi de 1 a 5. Corrige-se com `range(0, len(capturas))` e o `i + 1` só no `print`: a posição e o número que as pessoas veem são coisas diferentes.

### Guardar o resultado do `append` na lista

Quem escreve `capturas = capturas.append(quantos)` perde a lista. O `append` muda a lista e não devolve nada, e a atribuição guarda esse nada, o `None`, em `capturas`. No `append` seguinte, o programa para:

```text
AttributeError: 'NoneType' object has no attribute 'append'
```

Quer dizer "o `None` não tem o método `append`". O `append` escreve-se sozinho na linha, sem atribuição: `capturas.append(quantos)`.

## Palavras novas deste guia

- `IndexError`: o erro de execução de um índice que não existe na lista.
- `len`: a função predefinida que devolve quantos elementos tem uma lista.
- Método: uma função que se escreve ligada a um valor por um ponto, como o `append` em `capturas.append(12)`.
- `range`: a função que dá uma sequência de inteiros, do primeiro número até ao segundo, sem o segundo.
- Pesquisa linear: olhar para os elementos de uma lista um a um, a partir do primeiro, e parar no que se procura.
- Melhor caso: os dados com que um programa faz menos trabalho.
- Pior caso: os dados com que um programa faz mais trabalho.
- Lista de listas: uma lista cujos elementos são listas, que guarda uma tabela numa só variável.

## O que vem a seguir

No tema seguinte, [Funções e procedimentos](06-funcoes-e-procedimentos.md), dás um nome a partes do programa, como somar uma lista, para as usares sempre que precisares.

## Para saber mais

- [Listas](https://docs.python.org/3/tutorial/introduction.html#lists): a parte do tutorial oficial do Python, em inglês, sobre as listas, os índices e o `len`.
- [Mais sobre listas](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists): os métodos das listas, como o `append`, no tutorial oficial, em inglês.
- [Instruções `for`](https://docs.python.org/3/tutorial/controlflow.html#for-statements): o `for` no tutorial oficial, em inglês, com o `range` na secção seguinte.

![Rodapé](../imagens/rodape.png)
