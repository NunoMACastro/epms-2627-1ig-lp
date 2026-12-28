![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Ciclo for e listas simples

## O que vais construir

Vais construir o `apanhados.py`, que diz quantos apanhaste de cada Pokémon. Os nomes ficam numa lista e as capturas noutra, com os mesmos índices. O programa mostra a lista, o total, o Pokémon que apanhaste mais, o primeiro que te falta e os que estão abaixo do teu objetivo. No fim, as capturas passam a sair de uma tabela com dois dias, e o ecrã fica assim:

```text
Pokémon na lista: 5
1. Pidgey: 12
2. Rattata: 30
3. Magikarp: 45
4. Pikachu: 0
5. Eevee: 8
Apanhados ao todo: 95
O que apanhaste mais: Magikarp com 45
O primeiro que te falta: Pikachu
Abaixo do objetivo: ['Pikachu', 'Eevee']
```

1. [Fase 1: Uma lista guarda vários valores com um só nome](#fase-1-uma-lista-guarda-vários-valores-com-um-só-nome)
2. [Fase 2: Percorrer a lista pelo valor, com `for`](#fase-2-percorrer-a-lista-pelo-valor-com-for)
3. [Fase 3: Percorrer a lista pelo índice, com `range` e `len`](#fase-3-percorrer-a-lista-pelo-índice-com-range-e-len)
4. [Fase 4: O maior valor de uma lista](#fase-4-o-maior-valor-de-uma-lista)
5. [Fase 5: Parar a pesquisa com `break`](#fase-5-parar-a-pesquisa-com-break)
6. [Fase 6: Juntar elementos com `append`](#fase-6-juntar-elementos-com-append)
7. [Fase 7: As funções prontas: `sum`, `max`, `min` e `in`](#fase-7-as-funções-prontas-sum-max-min-e-in)
8. [Fase 8: A lista vazia e os três casos de teste](#fase-8-a-lista-vazia-e-os-três-casos-de-teste)
9. [Fase 9: Listas de listas: uma tabela numa só variável](#fase-9-listas-de-listas-uma-tabela-numa-só-variável)

## O que precisas

- A pasta `lp-python`, aberta no VS Code, e o terminal do VS Code a trabalhar nessa pasta. Se ainda não existir, cria-a como no [laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#preparar-o-projeto).
- O comando com que corres os teus programas: `python`, `py` ou `python3`. Neste laboratório aparece `python`, e trocas pelo teu, se for outro.

O `apanhados.py` é um programa novo, e não precisas dos programas dos laboratórios anteriores.

## Fase 1: Uma lista guarda vários valores com um só nome

Crias o programa com duas listas, uma com os nomes e outra com as capturas, que dizem quantos apanhaste de cada um. Usas também o índice, que começa em 0, e o `len`, que diz quantos elementos tem a lista. Rever: [Uma lista guarda vários valores com um só nome](../05-ciclo-for-e-listas-simples.md#uma-lista-guarda-vários-valores-com-um-só-nome) e [O índice é a posição de cada elemento](../05-ciclo-for-e-listas-simples.md#o-índice-é-a-posição-de-cada-elemento).

1. Cria o ficheiro `apanhados.py` na pasta `lp-python`, com esta primeira versão:

   ```python
   # apanhados.py: quantos apanhaste de cada Pokémon, num jogo de Pokémon.
   # Guarda os nomes e as capturas em duas listas, com os mesmos índices.

   nomes = ["Pidgey", "Rattata", "Magikarp", "Pikachu", "Eevee"]
   capturas = [12, 30, 45, 0, 8]
   print(nomes)
   print(capturas)
   ```

2. Guarda e corre:

   ```bash
   python apanhados.py
   ```

   O que deves ver:

   ```text
   ['Pidgey', 'Rattata', 'Magikarp', 'Pikachu', 'Eevee']
   [12, 30, 45, 0, 8]
   ```

   Isto quer dizer que as duas listas ficaram guardadas, cada uma com um só nome. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

3. Mostra o primeiro e o último Pokémon. No fim do ficheiro, acrescenta:

   ```python
   print("Primeiro Pokémon:", nomes[0], capturas[0])
   print("Último Pokémon:", nomes[-1], capturas[-1])
   ```

   Guarda e corre. O que deves ver, a seguir às listas: `Primeiro Pokémon: Pidgey 12` e `Último Pokémon: Eevee 8`. O mesmo índice, nas duas listas, dá o nome e as capturas do mesmo Pokémon:

   | Índice | `nomes` | `capturas` |
   | ---: | --- | ---: |
   | 0 | `"Pidgey"` | 12 |
   | 1 | `"Rattata"` | 30 |
   | 2 | `"Magikarp"` | 45 |
   | 3 | `"Pikachu"` | 0 |
   | 4 | `"Eevee"` | 8 |

4. Experimenta uma lista mais curta do que a outra. Em `capturas`, apaga o 8 do Eevee e a vírgula antes dele, para ficar `[12, 30, 45, 0]`. Guarda e corre. O que deves ver, no fim: `Último Pokémon: Eevee 0`. O nome é o do Eevee, mas o 0 é do Pikachu, e não aparece nenhuma mensagem de erro. As duas listas têm de ter sempre o mesmo número de elementos. Volta a pôr `[12, 30, 45, 0, 8]` e guarda.

5. Provoca um erro de propósito. Na última linha, troca o `nomes[-1]` por `nomes[5]`. Guarda e corre. O que deves ver no fim:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\apanhados.py", line 9, in <module>
       print("Último Pokémon:", nomes[5], capturas[-1])
                                ~~~~~^^^
   IndexError: list index out of range
   ```

   A lista tem cinco elementos, com os índices de 0 a 4, e o 5 não existe. Volta a pôr `nomes[-1]` e guarda.

6. Troca as duas linhas que escrevem as listas inteiras por esta, que diz quantos Pokémon há. Rever: [O `len` diz quantos elementos tem a lista](../05-ciclo-for-e-listas-simples.md#o-len-diz-quantos-elementos-tem-a-lista).

   ```python
   print("Pokémon na lista:", len(nomes))
   ```

   Guarda e corre. O que deves ver:

   ```text
   Pokémon na lista: 5
   Primeiro Pokémon: Pidgey 12
   Último Pokémon: Eevee 8
   ```

### Paragem 1

O `apanhados.py` diz quantos Pokémon há na lista e mostra o primeiro e o último, com as capturas de cada um.

## Fase 2: Percorrer a lista pelo valor, com `for`

Somas as capturas de todos os Pokémon, com um `for` que passa por cada número da lista. O total começa em 0 antes do ciclo e soma cada elemento com o `+=`. Rever: [Percorrer a lista pelo valor, com `for`](../05-ciclo-for-e-listas-simples.md#percorrer-a-lista-pelo-valor-com-for).

1. No fim do ficheiro, deixa uma linha em branco e acrescenta:

   ```python
   total = 0
   for quantos in capturas:
       total += quantos
   print("Apanhados ao todo:", total)
   ```

   Guarda e corre. O que deves ver, no fim: `Apanhados ao todo: 95`. Em cada volta, `quantos` recebeu um dos números de `capturas`, e o `+=` somou-o ao total.

2. Provoca um erro de lógica. Põe quatro espaços no início do último `print`, para ele passar para dentro do ciclo. Guarda e corre. O que deves ver no fim:

   ```text
   Apanhados ao todo: 12
   Apanhados ao todo: 42
   Apanhados ao todo: 87
   Apanhados ao todo: 87
   Apanhados ao todo: 95
   ```

   São cinco linhas, uma por volta, e só a última é o total. O 87 aparece duas vezes, porque na 4.ª volta `quantos` recebeu o 0 do Pikachu, e somar 0 não muda nada. Tira os quatro espaços e guarda.

### Paragem 2

O programa mostra quantos apanhaste ao todo, numa só linha, depois da última volta.

## Fase 3: Percorrer a lista pelo índice, com `range` e `len`

Trocas o primeiro e o último Pokémon pela lista numerada de todos. Cada volta precisa do índice, para ir buscar o nome e as capturas do mesmo Pokémon. Rever: [Percorrer a lista pelo índice, com `range` e `len`](../05-ciclo-for-e-listas-simples.md#percorrer-a-lista-pelo-índice-com-range-e-len) e [Contar voltas com `for` e `range`](../05-ciclo-for-e-listas-simples.md#contar-voltas-com-for-e-range).

1. Apaga as linhas do primeiro e do último Pokémon e, no lugar delas, escreve:

   ```python
   # nomes[i] e capturas[i] são do mesmo Pokémon, porque as listas têm os mesmos índices.
   for i in range(0, len(nomes)):
       print(str(i + 1) + ".", nomes[i] + ":", capturas[i])
   ```

   O `range(0, len(nomes))` dá os índices de 0 a 4. O `str(i + 1) + "."` junta o número ao ponto, sem espaço pelo meio. Rever: [Juntar textos](../02-dados-e-interacao.md#juntar-textos).

2. Guarda e corre. O que deves ver:

   ```text
   Pokémon na lista: 5
   1. Pidgey: 12
   2. Rattata: 30
   3. Magikarp: 45
   4. Pikachu: 0
   5. Eevee: 8
   Apanhados ao todo: 95
   ```

   Este ciclo vai pelo índice, que serve para numerar os Pokémon e para ir buscar o nome de cada um. O do total vai pelo valor, porque só precisa das capturas.

3. Provoca um erro no limite. Na linha do `for`, troca `len(nomes)` por `len(nomes) + 1`. Guarda e corre. O que deves ver, a seguir às cinco linhas dos Pokémon:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\apanhados.py", line 9, in <module>
       print(str(i + 1) + ".", nomes[i] + ":", capturas[i])
                               ~~~~~^^^
   IndexError: list index out of range
   ```

   Na 6.ª volta, `i` vale 5, e a lista não tem o índice 5. O programa parou antes do total. Volta a pôr `len(nomes)` e guarda.

### Paragem 3

O programa mostra os cinco Pokémon numerados, de 1 a 5, e o total.

## Fase 4: O maior valor de uma lista

Descobres o Pokémon que apanhaste mais, com o padrão do maior. Como precisas também do nome, o ciclo vai pelo índice. Rever: [O maior valor de uma lista](../05-ciclo-for-e-listas-simples.md#o-maior-valor-de-uma-lista).

1. Depois do `print` do total, deixa uma linha em branco e acrescenta:

   ```python
   # O maior começa no primeiro Pokémon, e o ciclo procura um com mais capturas.
   maior = capturas[0]
   nome_maior = nomes[0]
   for i in range(0, len(capturas)):
       if capturas[i] > maior:
           maior = capturas[i]
           nome_maior = nomes[i]
   print("O que apanhaste mais:", nome_maior, "com", maior)
   ```

   O nome e o número mudam juntos, dentro do mesmo `if`, para nunca ficarem de Pokémon diferentes.

2. Guarda e corre. O que deves ver, no fim: `O que apanhaste mais: Magikarp com 45`. O maior começou no 12 do Pidgey. Na 2.ª volta passou a 30, do Rattata, e na 3.ª a 45, do Magikarp. Nas outras voltas, nenhum número era maior do que o guardado.

3. Experimenta um empate. Na lista `capturas`, troca o 45 do Magikarp por 30, que é o mesmo do Rattata. Guarda e corre. A última linha passa a ser `O que apanhaste mais: Rattata com 30`. Com o `>`, um empate não troca o maior, e fica o primeiro dos dois. Volta a pôr 45 e guarda.

### Paragem 4

O programa diz que Pokémon apanhaste mais, com o nome e o número.

## Fase 5: Parar a pesquisa com `break`

Procuras o primeiro Pokémon que te falta, com 0 capturas. Uma bandeira diz, depois do ciclo, se apareceu algum, e o `break` para a pesquisa no primeiro. Rever: [Procurar um valor com uma bandeira](../05-ciclo-for-e-listas-simples.md#procurar-um-valor-com-uma-bandeira), [Parar a pesquisa com `break`](../05-ciclo-for-e-listas-simples.md#parar-a-pesquisa-com-break) e [Contar as voltas: a pesquisa com e sem `break`](../05-ciclo-for-e-listas-simples.md#contar-as-voltas-a-pesquisa-com-e-sem-break).

1. Depois do `print` de `O que apanhaste mais`, deixa uma linha em branco e escreve:

   ```python
   # A bandeira começa em False e só passa a True num Pokémon que te falta.
   encontrado = False
   for i in range(0, len(capturas)):
       if capturas[i] == 0:
           print("O primeiro que te falta:", nomes[i])
           encontrado = True
   if not encontrado:
       print("Já tens todos.")
   ```

   Guarda e corre. O que deves ver, no fim: `O primeiro que te falta: Pikachu`.

2. Faz de conta que também te falta o Eevee. Na lista `capturas`, troca o 8 por 0. Guarda e corre. O que deves ver, no fim:

   ```text
   O primeiro que te falta: Pikachu
   O primeiro que te falta: Eevee
   ```

   O ciclo continuou depois do Pikachu, e o Eevee também passou no `if`. A segunda linha está errada, porque o Eevee não é o primeiro.

3. Para a pesquisa no primeiro. A seguir à linha `encontrado = True`, com os mesmos oito espaços, acrescenta:

   ```python fragment fica dentro do if, a seguir a encontrado = True
           # O primeiro já foi encontrado, e os outros Pokémon não interessam.
           break
   ```

   Guarda e corre, ainda com o Eevee a 0. O que deves ver, no fim: só `O primeiro que te falta: Pikachu`. O ciclo parou na 4.ª volta, a do Pikachu, e poupou a do Eevee. Numa lista de cem Pokémon em que te faltasse logo o primeiro, poupava 99 voltas. Volta a pôr o 8 do Eevee e guarda.

4. Experimenta uma lista em que não te falta nenhum. Troca o 0 do Pikachu por 6, guarda e corre. O que deves ver, no fim: `Já tens todos.`. A bandeira ficou em `False`, porque o ciclo chegou ao fim sem passar pelo `break`. Volta a pôr o 0 do Pikachu e guarda.

### Paragem 5

O programa diz qual é o primeiro Pokémon que te falta, ou que já tens todos.

## Fase 6: Juntar elementos com `append`

Fazes a lista dos Pokémon que estão abaixo do teu objetivo, apanhar pelo menos 10 de cada. Começa vazia, e o `append` junta-lhe um nome de cada vez. Rever: [Juntar elementos com `append`](../05-ciclo-for-e-listas-simples.md#juntar-elementos-com-append).

1. O objetivo não muda enquanto o programa corre, e por isso fica numa constante. Acrescenta estas duas linhas a seguir à linha em branco que vem depois dos comentários do início. Deixa outra linha em branco antes de `nomes`:

   ```python
   # O teu objetivo: apanhar pelo menos este número de cada Pokémon.
   OBJETIVO = 10
   ```

2. No fim do ficheiro, a seguir a uma linha em branco, escreve:

   ```python
   abaixo = []
   for i in range(0, len(capturas)):
       # Um Pokémon entra nesta lista quando tem menos capturas do que o objetivo.
       if capturas[i] < OBJETIVO:
           abaixo.append(nomes[i])
   print("Abaixo do objetivo:", abaixo)
   ```

   Guarda e corre. O que deves ver, no fim: `Abaixo do objetivo: ['Pikachu', 'Eevee']`. O Pikachu tem 0 e o Eevee tem 8, os dois abaixo de 10. A linha `abaixo = []` fica antes do ciclo. Dentro dele, a lista voltava a ficar vazia em cada volta, e no fim só tinha o Eevee, que a última juntou.

3. Provoca um erro de propósito. Na linha do `append`, escreve `abaixo = abaixo.append(nomes[i])`. Guarda e corre. O que deves ver no fim:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\apanhados.py", line 43, in <module>
       abaixo = abaixo.append(nomes[i])
                ^^^^^^^^^^^^^
   AttributeError: 'NoneType' object has no attribute 'append'
   ```

   O `append` do Pikachu correu, mas a atribuição guardou o `None` em `abaixo`, e no do Eevee já não havia lista. Volta a escrever só `abaixo.append(nomes[i])` e guarda.

### Paragem 6

O programa já mostra tudo o que queres saber sobre a lista. O ficheiro `apanhados.py` completo, como deve estar agora:

```python
# apanhados.py: quantos apanhaste de cada Pokémon, num jogo de Pokémon.
# Guarda os nomes e as capturas em duas listas, com os mesmos índices.

# O teu objetivo: apanhar pelo menos este número de cada Pokémon.
OBJETIVO = 10

nomes = ["Pidgey", "Rattata", "Magikarp", "Pikachu", "Eevee"]
capturas = [12, 30, 45, 0, 8]
print("Pokémon na lista:", len(nomes))
# nomes[i] e capturas[i] são do mesmo Pokémon, porque as listas têm os mesmos índices.
for i in range(0, len(nomes)):
    print(str(i + 1) + ".", nomes[i] + ":", capturas[i])

total = 0
for quantos in capturas:
    total += quantos
print("Apanhados ao todo:", total)

# O maior começa no primeiro Pokémon, e o ciclo procura um com mais capturas.
maior = capturas[0]
nome_maior = nomes[0]
for i in range(0, len(capturas)):
    if capturas[i] > maior:
        maior = capturas[i]
        nome_maior = nomes[i]
print("O que apanhaste mais:", nome_maior, "com", maior)

# A bandeira começa em False e só passa a True num Pokémon que te falta.
encontrado = False
for i in range(0, len(capturas)):
    if capturas[i] == 0:
        print("O primeiro que te falta:", nomes[i])
        encontrado = True
        # O primeiro já foi encontrado, e os outros Pokémon não interessam.
        break
if not encontrado:
    print("Já tens todos.")

abaixo = []
for i in range(0, len(capturas)):
    # Um Pokémon entra nesta lista quando tem menos capturas do que o objetivo.
    if capturas[i] < OBJETIVO:
        abaixo.append(nomes[i])
print("Abaixo do objetivo:", abaixo)
```

A constante e as duas listas vêm primeiro. Depois, cada resultado é um ciclo sobre as listas, com o `print` logo a seguir.

## Fase 7: As funções prontas: `sum`, `max`, `min` e `in`

Confirmas os resultados dos padrões com as funções prontas do Python. Elas dão o valor, mas não dizem a posição. Rever: [As funções prontas: `sum`, `max`, `min` e `in`](../05-ciclo-for-e-listas-simples.md#as-funções-prontas-sum-max-min-e-in).

1. No fim do ficheiro, acrescenta estas duas linhas provisórias:

   ```python
   print("Confirmação:", sum(capturas), max(capturas), min(capturas))
   print("Falta algum?", 0 in capturas, "Há Onix?", "Onix" in nomes)
   ```

   Guarda e corre. O que deves ver, no fim:

   ```text
   Confirmação: 95 45 0
   Falta algum? True Há Onix? False
   ```

   O 95 é o total, e o 45 é o maior. O `max` não diz que o 45 é do Magikarp. Por isso, a linha `O que apanhaste mais` precisa do padrão da fase 4, que guarda também o nome. O `0 in capturas` confirma que te falta algum Pokémon, mas não diz qual é.

2. Apaga as duas linhas provisórias do fim, guarda e corre. O ecrã volta a ser o de "O que vais construir", sem a confirmação.

### Paragem 7

O programa voltou a ser o da paragem 6, e as funções prontas confirmaram o total e o maior.

## Fase 8: A lista vazia e os três casos de teste

Corres o programa com a lista vazia, com um só Pokémon e com vários, e comparas com o que pensaste antes. A lista vazia apanha os índices que não existem. Rever: [A lista vazia e os três casos de teste](../05-ciclo-for-e-listas-simples.md#a-lista-vazia-e-os-três-casos-de-teste).

1. Antes de correres, pensa no que o programa deve fazer em cada caso. A resposta:

   | Caso | `nomes` | `capturas` | O que deve acontecer |
   | --- | --- | --- | --- |
   | Vazia | `[]` | `[]` | 0 Pokémon, total 0, nenhum maior, nenhum em falta e nenhum abaixo do objetivo, sem parar com um erro |
   | Um Pokémon | `["Magikarp"]` | `[45]` | 1 Pokémon, total 45, o Magikarp como o maior, nenhum em falta e nenhum abaixo do objetivo |
   | Vários | os cinco Pokémon | `[12, 30, 45, 0, 8]` | o ecrã de "O que vais construir" |

2. Esvazia as listas: troca as duas listas por `nomes = []` e `capturas = []`. Guarda e corre. O que deves ver:

   ```text
   Pokémon na lista: 0
   Apanhados ao todo: 0
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\apanhados.py", line 20, in <module>
       maior = capturas[0]
               ~~~~~~~~^^^
   IndexError: list index out of range
   ```

   O ciclo da lista numerada e o do total deram zero voltas, e funcionaram. O padrão do maior parou, porque numa lista vazia nem o índice 0 existe. Com um Pokémon ou com vários, esse índice existe, e o erro nunca aparecia. Só o caso vazio o mostra.

3. Protege o padrão do maior. Substitui as linhas do maior, do comentário ao `print` de `O que apanhaste mais`, por estas:

   ```python
   # Com a lista vazia, não há maior: capturas[0] nem existe.
   if len(capturas) == 0:
       print("A lista está vazia.")
   else:
       # O maior começa no primeiro Pokémon, e o ciclo procura um com mais capturas.
       maior = capturas[0]
       nome_maior = nomes[0]
       for i in range(0, len(capturas)):
           if capturas[i] > maior:
               maior = capturas[i]
               nome_maior = nomes[i]
       print("O que apanhaste mais:", nome_maior, "com", maior)
   ```

   O padrão do maior passou para dentro do `else`, com mais quatro espaços em cada linha. No VS Code, podes selecionar as linhas e carregar em Tab, para lhes dar os quatro espaços de uma vez.

4. Guarda e corre, com as listas ainda vazias. O que deves ver:

   ```text
   Pokémon na lista: 0
   Apanhados ao todo: 0
   A lista está vazia.
   Já tens todos.
   Abaixo do objetivo: []
   ```

   O `Já tens todos.` aparece porque, numa lista sem nenhum Pokémon, também não há nenhum que te falte.

5. Experimenta um só Pokémon: troca as listas por `nomes = ["Magikarp"]` e `capturas = [45]`. Guarda e corre. O que deves ver:

   ```text
   Pokémon na lista: 1
   1. Magikarp: 45
   Apanhados ao todo: 45
   O que apanhaste mais: Magikarp com 45
   Já tens todos.
   Abaixo do objetivo: []
   ```

   Com um só Pokémon, a primeira volta é também a última, e o Magikarp é ao mesmo tempo o primeiro e o maior.

6. Volta a pôr as duas listas com os cinco Pokémon e as capturas `[12, 30, 45, 0, 8]`. Guarda e corre. O que deves ver: o ecrã de "O que vais construir".

### Paragem 8

Os três casos dão agora o que pensaste antes, e a lista vazia já não para o programa com um erro.

## Fase 9: Listas de listas: uma tabela numa só variável

As capturas passam a estar numa tabela de dois dias, com uma linha por Pokémon e uma coluna por dia: o sábado e o domingo. O total de cada Pokémon sai da soma da sua linha, com um `for` dentro de outro. Rever: [Listas de listas: uma tabela numa só variável](../05-ciclo-for-e-listas-simples.md#listas-de-listas-uma-tabela-numa-só-variável) e [Percorrer uma lista de listas: um `for` dentro de outro](../05-ciclo-for-e-listas-simples.md#percorrer-uma-lista-de-listas-um-for-dentro-de-outro).

1. Acrescenta a tabela. A seguir à linha da lista `nomes`, escreve:

   ```python
   # Uma linha por Pokémon, pela ordem de nomes, e uma coluna por dia: sábado e domingo.
   tabela = [
       [8, 4],
       [20, 10],
       [30, 15],
       [0, 0],
       [5, 3],
   ]
   print("Magikarp no domingo:", tabela[2][1])
   ```

   Guarda e corre. O que deves ver, logo na primeira linha: `Magikarp no domingo: 15`. O índice 2 escolhe a linha do Magikarp, e o índice 1 escolhe a coluna do domingo.

2. Provoca um erro de propósito. No `print` que acabaste de escrever, troca `tabela[2][1]` por `tabela[2][2]`. Guarda e corre. O que deves ver:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\apanhados.py", line 16, in <module>
       print("Magikarp no domingo:", tabela[2][2])
                                     ~~~~~~~~~^^^
   IndexError: list index out of range
   ```

   A linha do Magikarp só tem dois dias, com os índices 0 e 1. Apaga este `print`, que já não faz falta, e guarda.

3. As capturas passam a sair da tabela. Substitui a linha `capturas = [12, 30, 45, 0, 8]` por uma linha em branco e estas:

   ```python
   # As capturas de cada Pokémon são a soma da sua linha da tabela.
   capturas = []
   for linha in tabela:
       total_pokemon = 0
       for quantos_dia in linha:
           total_pokemon += quantos_dia
       capturas.append(total_pokemon)
   ```

   O ciclo de fora passa pelas linhas, e o de dentro soma os dias de uma linha. O `append` junta cada soma à lista, pela ordem dos Pokémon.

4. Guarda e corre. O ecrã é igual ao de antes da tabela, porque as somas das linhas dão as capturas de antes:

   | Pokémon | Sábado | Domingo | Soma |
   | --- | ---: | ---: | ---: |
   | Pidgey | 8 | 4 | 12 |
   | Rattata | 20 | 10 | 30 |
   | Magikarp | 30 | 15 | 45 |
   | Pikachu | 0 | 0 | 0 |
   | Eevee | 5 | 3 | 8 |

   O resto do programa, que só usa `capturas`, não precisou de mudar. Com um terceiro dia, só mudava a tabela, com mais um valor em cada linha. O ciclo de dentro passava a dar três voltas por Pokémon.

5. Provoca um erro de lógica. Passa a linha `total_pokemon = 0` para antes do `for linha in tabela:`, encostada à margem. Guarda e corre. O que deves ver: as capturas 12, 42, 87, 87 e 95, `O que apanhaste mais: Eevee com 95` e `Já tens todos.`. O total já não volta a 0 em cada Pokémon, e cada linha soma também as anteriores. Volta a pôr a linha onde estava, dentro do ciclo de fora, com quatro espaços, e guarda.

### Paragem 9

O programa mostra as capturas a partir da tabela dos dois dias. O ficheiro `apanhados.py` completo, como deve estar no fim:

```python
# apanhados.py: quantos apanhaste de cada Pokémon, num jogo de Pokémon.
# Guarda os nomes e as capturas em duas listas, com os mesmos índices.

# O teu objetivo: apanhar pelo menos este número de cada Pokémon.
OBJETIVO = 10

nomes = ["Pidgey", "Rattata", "Magikarp", "Pikachu", "Eevee"]
# Uma linha por Pokémon, pela ordem de nomes, e uma coluna por dia: sábado e domingo.
tabela = [
    [8, 4],
    [20, 10],
    [30, 15],
    [0, 0],
    [5, 3],
]

# As capturas de cada Pokémon são a soma da sua linha da tabela.
capturas = []
for linha in tabela:
    total_pokemon = 0
    for quantos_dia in linha:
        total_pokemon += quantos_dia
    capturas.append(total_pokemon)
print("Pokémon na lista:", len(nomes))
# nomes[i] e capturas[i] são do mesmo Pokémon, porque as listas têm os mesmos índices.
for i in range(0, len(nomes)):
    print(str(i + 1) + ".", nomes[i] + ":", capturas[i])

total = 0
for quantos in capturas:
    total += quantos
print("Apanhados ao todo:", total)

# Com a lista vazia, não há maior: capturas[0] nem existe.
if len(capturas) == 0:
    print("A lista está vazia.")
else:
    # O maior começa no primeiro Pokémon, e o ciclo procura um com mais capturas.
    maior = capturas[0]
    nome_maior = nomes[0]
    for i in range(0, len(capturas)):
        if capturas[i] > maior:
            maior = capturas[i]
            nome_maior = nomes[i]
    print("O que apanhaste mais:", nome_maior, "com", maior)

# A bandeira começa em False e só passa a True num Pokémon que te falta.
encontrado = False
for i in range(0, len(capturas)):
    if capturas[i] == 0:
        print("O primeiro que te falta:", nomes[i])
        encontrado = True
        # O primeiro já foi encontrado, e os outros Pokémon não interessam.
        break
if not encontrado:
    print("Já tens todos.")

abaixo = []
for i in range(0, len(capturas)):
    # Um Pokémon entra nesta lista quando tem menos capturas do que o objetivo.
    if capturas[i] < OBJETIVO:
        abaixo.append(nomes[i])
print("Abaixo do objetivo:", abaixo)
```

A tabela é a única fonte dos números, e a lista `capturas` faz-se a partir dela. O resto do programa é o da fase 8, e trabalha sobre `capturas` como antes.

## Se alguma coisa falhar

1. Guardaste as alterações? Só corre o que está guardado.
2. O terminal está na pasta certa? O caminho escrito antes do `>` ou do `%` tem de acabar em `lp-python`.
3. Aparece `>>>`? Estás na consola, e voltas ao terminal com `exit()`.
4. Já não te lembras de como se cria um ficheiro, como o `apanhados.py`? Vê a [fase 1 do laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#fase-1-correr-um-programa).
5. A tua mensagem tem outras palavras? Noutras versões do Python, o nome do erro é o mesmo, e podem faltar os sinais por baixo da linha.

### `IndexError: list index out of range`

Usaste um índice que a lista não tem. Confirma que o `range` é `range(0, len(...))`, sem o `+ 1`, e que `nomes` e `capturas` têm o mesmo número de elementos. Com a lista vazia, confirma que o padrão do maior está dentro do `else`.

### `AttributeError: 'NoneType' object has no attribute 'append'`

O `append` ficou numa atribuição. Escreve-se sozinho na linha: `abaixo.append(nomes[i])`.

### `TypeError: unsupported operand type(s) for +: 'int' and 'str'`

Na lista numerada, falta o `str` à volta do `i + 1`. Um número não se junta a um texto com o `+`.

### `SyntaxError: '[' was never closed`

Falta um `]` numa lista ou na tabela. Cada `[` tem o seu `]`, e a tabela fecha com um `]` sozinho na última linha.

### `TypeError: list indices must be integers or slices, not tuple`

Falta uma vírgula entre duas linhas da tabela. Por cima do erro aparece o aviso `perhaps you missed a comma?`, "talvez te tenhas esquecido de uma vírgula?". Cada linha da tabela acaba numa vírgula.

### `NameError: name 'tabela' is not defined`

O ciclo que soma as linhas ficou antes da tabela. A tabela tem de vir primeiro, logo a seguir a `nomes`.

### Aparecem duas linhas de `O primeiro que te falta`

Falta o `break`. Se, pelo contrário, aparece sempre `Já tens todos.`, o `break` ficou com quatro espaços, fora do `if`, e o ciclo acaba logo na primeira volta.

### As capturas crescem de Pokémon para Pokémon

O `total_pokemon = 0` ficou fora do ciclo de fora. Tem de estar dentro dele, com quatro espaços, para voltar a 0 em cada Pokémon.

## Desafios

1. O evento. Num evento do jogo, recebes vários Pokémon iguais. Antes de mostrar a lista, o programa pergunta que Pokémon chegou e quantos. Os que chegam somam-se aos que já tens desse Pokémon, na lista `capturas`, depois de ela ser feita a partir da tabela. Um Pokémon que não está em `nomes` dá `Esse Pokémon não está na lista.` e não muda nada. Testa-o com 20 Pikachu e com Onix. Pista: primeiro procura a posição do Pokémon, e só depois muda o número.

2. O melhor dia. No fim, o programa mostra quantos Pokémon apanhaste em cada dia e diz em que dia apanhaste mais. Com a tabela da fase 9, são 63 no dia 1, o sábado, e 32 no dia 2, o domingo. Pista: num dia, a coluna fica sempre a mesma, e mudam as linhas.

3. Quantos faltam. Em vez da lista, para cada Pokémon abaixo do objetivo, o programa mostra quantos faltam para lá chegar, como `Pikachu: faltam 10`. Se nenhum estiver abaixo, mostra `Chegaste ao objetivo em todos.`. Testa-o também com uma tabela em que apanhaste 10 ou mais de cada. Pista: a frase de quando não falta nenhum só se pode escrever depois do ciclo.

## Antes de terminares

- [ ] O `apanhados.py` mostra os Pokémon numerados, o total, o que apanhaste mais, o primeiro que te falta e os que estão abaixo do objetivo.
- [ ] As capturas saem da tabela dos dois dias, com um `for` dentro de outro.
- [ ] Correste os três casos da fase 8, e a lista vazia não para o programa com um erro.

![Rodapé](../../imagens/rodape.png)
