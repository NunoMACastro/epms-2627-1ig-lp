![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Funções e procedimentos

## O que vais construir

O `apanhados.py`, do laboratório 05, mostra quantos apanhaste de cada Pokémon. Vais reorganizá-lo em funções, no `apanhados_funcoes.py`. Cada conta passa para uma função testada sozinha, e a parte principal fica com as listas, as chamadas e os `print`. No fim, as mesmas funções mostram também os Pokémon da Rita, uma amiga tua, e o ecrã fica assim:

```text
Os teus Pokémon
Pokémon na lista: 5
1. Pidgey: 12
2. Rattata: 30
3. Magikarp: 45
4. Pikachu: 0
5. Eevee: 8
Apanhados ao todo: 95
Lugares livres nas caixas: 25
O que apanhaste mais: Magikarp com 45
O primeiro que te falta: Pikachu
Abaixo do objetivo: ['Pikachu', 'Eevee']

Os Pokémon da Rita
Pokémon na lista: 3
1. Magikarp: 60
2. Pikachu: 4
3. Eevee: 15
Apanhados ao todo: 79
Abaixo do objetivo: ['Pikachu']
```

1. [Fase 1: Do pseudocódigo para Python, com `def`](#fase-1-do-pseudocódigo-para-python-com-def)
2. [Fase 2: O `return` devolve um valor a quem chamou](#fase-2-o-return-devolve-um-valor-a-quem-chamou)
3. [Fase 3: Testar cada função sozinha](#fase-3-testar-cada-função-sozinha)
4. [Fase 4: Os procedimentos devolvem `None`](#fase-4-os-procedimentos-devolvem-none)
5. [Fase 5: As funções calculam, e a parte principal escreve](#fase-5-as-funções-calculam-e-a-parte-principal-escreve)
6. [Fase 6: O `return` termina a função](#fase-6-o-return-termina-a-função)
7. [Fase 7: As variáveis de uma função são locais](#fase-7-as-variáveis-de-uma-função-são-locais)
8. [Fase 8: Dentro da função: parâmetros, variáveis locais e constantes](#fase-8-dentro-da-função-parâmetros-variáveis-locais-e-constantes)

## O que precisas

- A pasta `lp-python`, aberta no VS Code, e o terminal do VS Code a trabalhar nessa pasta.
- O comando com que corres os teus programas: `python`, `py` ou `python3`. Neste laboratório aparece `python`, e trocas pelo teu, se for outro.
- O ficheiro completo da [Paragem 9 do laboratório 05](05-ciclo-for-e-listas-simples-laboratorio.md#paragem-9), que é o ponto de partida. Toda a gente parte dele, mesmo quem não acabou o laboratório 05, e o teu `apanhados.py` fica como está.

## Preparar o projeto

1. Cria o ficheiro `apanhados_funcoes.py` na pasta `lp-python`.

2. Abre a [Paragem 9 do laboratório 05](05-ciclo-for-e-listas-simples-laboratorio.md#paragem-9) e copia o ficheiro completo que lá está para o `apanhados_funcoes.py`.

3. A primeira linha diz o nome e o papel do ficheiro. Troca-a por esta:

   ```python
   # apanhados_funcoes.py: quantos apanhaste de cada Pokémon, com funções.
   ```

4. Guarda e corre:

   ```bash
   python apanhados_funcoes.py
   ```

   O que deves ver:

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

   É o ecrã do fim do laboratório 05. Em cada fase, um bloco de código da parte principal passa para uma função. O ecrã fica igual, a não ser onde o passo diz o que muda. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

## Fase 1: Do pseudocódigo para Python, com `def`

A lista numerada passa para `mostrar_apanhados`, um procedimento: uma função que só escreve e não tem `return`. Escreve-se com `def` e chama-se na parte principal. Rever: [Do pseudocódigo para Python, com `def`](../06-funcoes-e-procedimentos.md#do-pseudocódigo-para-python-com-def).

1. Escreve o procedimento. Entre `OBJETIVO = 10` e `nomes = [` já há uma linha em branco. Acrescenta lá a função, de modo que fiquem duas linhas em branco antes do `def` e duas depois da função:

   ```python
   def mostrar_apanhados(nomes, capturas):
       """Escreve quantos Pokémon há na lista e a lista numerada deles.

       Recebe a lista dos nomes dos Pokémon, textos, e a lista das capturas,
       inteiros, com os mesmos índices. Não devolve nada: escreve uma linha com o
       número de Pokémon da lista e uma linha por Pokémon.
       """
       print("Pokémon na lista:", len(nomes))
       # nomes[i] e capturas[i] são do mesmo Pokémon, porque as listas têm os mesmos índices.
       for i in range(0, len(nomes)):
           print(str(i + 1) + ".", nomes[i] + ":", capturas[i])
   ```

   O corpo são as linhas que já escreviam a lista, agora com mais quatro espaços. O texto entre as três aspas é a docstring: diz o que a função recebe e faz, e o Python não o executa. Rever: [A documentação diz o que a função recebe e devolve](../06-funcoes-e-procedimentos.md#a-documentação-diz-o-que-a-função-recebe-e-devolve).

2. Antes de correres, prevê: o que muda no ecrã? Guarda e corre. O ecrã fica igual, e a lista aparece só uma vez. O `def` só cria a função, e o corpo não corre enquanto ninguém a chamar.

3. Chama o procedimento. A parte principal, o que na algoritmia era o algoritmo principal, começa em `nomes = [`. Por cima dessa linha, acrescenta este comentário:

   ```python
   # A parte principal: os teus Pokémon.
   ```

   Depois, apaga as quatro linhas que escreviam a lista: o `print` de `Pokémon na lista`, o comentário dos índices, o `for` e o `print` dele. No lugar delas, escreve:

   ```python
   mostrar_apanhados(nomes, capturas)
   ```

   Guarda e corre. O que deves ver: o mesmo ecrã da preparação. A lista é agora escrita pelo procedimento. Cada parâmetro recebe o argumento que está na mesma posição, e os nomes não têm de ser iguais. Com `mostrar_apanhados(nomes, outra_lista)`, o parâmetro `capturas` recebia `outra_lista`.

4. Provoca um erro de propósito. Na chamada, apaga o segundo argumento, para ficar `mostrar_apanhados(nomes)`. Guarda e corre. O que deves ver:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\apanhados_funcoes.py", line 39, in <module>
       mostrar_apanhados(nomes)
       ~~~~~~~~~~~~~~~~~^^^^^^^
   TypeError: mostrar_apanhados() missing 1 required positional argument: 'capturas'
   ```

   A mensagem quer dizer "falta 1 argumento obrigatório: `capturas`". O cabeçalho tem dois parâmetros, e a chamada só deu um argumento. Volta a pôr `mostrar_apanhados(nomes, capturas)` e guarda.

### Paragem 1

O programa mostra o mesmo ecrã, e a lista numerada é escrita pelo `mostrar_apanhados`.

## Fase 2: O `return` devolve um valor a quem chamou

A soma das capturas passa para uma função, `total_apanhados`, que devolve o total com `return`. Depois, o total serve também para uma conta, a dos lugares livres. Rever: [O `return` devolve um valor a quem chamou](../06-funcoes-e-procedimentos.md#o-return-devolve-um-valor-a-quem-chamou).

1. Escreve a função a seguir ao `mostrar_apanhados`, com duas linhas em branco antes e duas depois:

   ```python
   def total_apanhados(capturas):
       """Devolve quantos Pokémon foram apanhados, ao todo.

       Recebe a lista das capturas, inteiros. Devolve um inteiro: a soma,
       ou 0 se a lista estiver vazia.
       """
       total = 0
       for quantos in capturas:
           total += quantos
       return total
   ```

2. Usa o valor devolvido. Na parte principal, troca as quatro linhas do total, de `total = 0` até ao `print` de `Apanhados ao todo`, por estas duas:

   ```python
   total = total_apanhados(capturas)
   print("Apanhados ao todo:", total)
   ```

   Guarda e corre. O que deves ver: o mesmo ecrã, com `Apanhados ao todo: 95`. A chamada passou a valer 95: é como se a linha fosse `total = 95`.

3. Usa o total numa conta. Tens 4 caixas para guardar os Pokémon, e cada uma leva 30: são 120 lugares. Logo abaixo de `OBJETIVO = 10`, acrescenta a constante:

   ```python
   # Os lugares das tuas 4 caixas, com 30 Pokémon em cada uma.
   LUGARES = 120
   ```

   Na parte principal, logo abaixo do `print` de `Apanhados ao todo`, acrescenta:

   ```python
   print("Lugares livres nas caixas:", LUGARES - total)
   ```

   Antes de correres, prevê o número que aparece. Guarda e corre. O que deves ver, a seguir ao total: `Lugares livres nas caixas: 25`, porque 120 menos 95 dá 25. Nesta linha, `LUGARES - total_apanhados(capturas)` dava o mesmo, sem usar a variável `total`. A chamada vale 95 e pode entrar numa conta, como o `len`.

### Paragem 2

O total vem da função, e o ecrã tem uma linha nova, a dos lugares livres. É com este ecrã que comparas até à fase 8:

```text
Pokémon na lista: 5
1. Pidgey: 12
2. Rattata: 30
3. Magikarp: 45
4. Pikachu: 0
5. Eevee: 8
Apanhados ao todo: 95
Lugares livres nas caixas: 25
O que apanhaste mais: Magikarp com 45
O primeiro que te falta: Pikachu
Abaixo do objetivo: ['Pikachu', 'Eevee']
```

## Fase 3: Testar cada função sozinha

A função `total_apanhados` passa a ter linhas de teste, que comparam o que ela devolve com o que se esperava. Rever: [Testar cada função sozinha](../06-funcoes-e-procedimentos.md#testar-cada-função-sozinha).

1. Escreve as linhas de teste. Entre a última função e o comentário da parte principal, acrescenta estas linhas. Deixa duas linhas em branco antes e duas depois:

   ```python
   # Testes das funções sozinhas: o valor devolvido e o que se esperava.
   print(total_apanhados([]), "esperado: 0")
   print(total_apanhados([7]), "esperado: 7")
   print(total_apanhados([12, 30, 45, 0, 8]), "esperado: 95")
   ```

   Os três casos são a lista vazia, uma lista com um elemento e uma com vários.

2. Guarda e corre. O que deves ver no início, antes da lista:

   ```text
   0 esperado: 0
   7 esperado: 7
   95 esperado: 95
   ```

   As três linhas batem certo, e a função está pronta a usar.

3. Provoca um erro na função. Em `total_apanhados`, troca `total = 0` por `total = 1`. Guarda e corre. O que deves ver no início:

   ```text
   1 esperado: 0
   8 esperado: 7
   96 esperado: 95
   ```

   Os três testes falham pelo mesmo 1 a mais, e o resto do ecrã mostra `Apanhados ao todo: 96` e `Lugares livres nas caixas: 24`. Os testes mostram que o erro está na função, sem procurares na parte principal. Volta a pôr `total = 0` e guarda.

4. Desliga as linhas de teste. Seleciona as três linhas que começam por `print(total_apanhados` e escolhe `Toggle Line Comment`, no menu Edit. Cada linha passa a começar por `# `. Guarda e corre. O que deves ver: o ecrã da Paragem 2, sem as linhas de teste. Ficam no ficheiro para voltares a testar quando mudares a função, e a mesma opção do menu volta a ligá-las.

### Paragem 3

O ficheiro tem as três linhas de teste do `total_apanhados`, desligadas com `#`, e o ecrã é o da Paragem 2.

## Fase 4: Os procedimentos devolvem `None`

As capturas saem da tabela dos dias, e essa conta passa para uma função que devolve uma lista. Depois, vês o que acontece quando o `return` falta, e o que devolve um procedimento. Rever: [Os procedimentos devolvem `None`](../06-funcoes-e-procedimentos.md#os-procedimentos-devolvem-none).

1. Escreve a função a seguir ao `total_apanhados`, com duas linhas em branco antes e duas depois:

   ```python
   def capturas_dos_dias(tabela):
       """Devolve as capturas de cada Pokémon, somando os dias.

       Recebe a tabela dos dias, uma lista de listas de inteiros, com uma linha
       por Pokémon e uma coluna por dia. Devolve uma lista de inteiros, com a
       soma de cada linha, pela mesma ordem, ou a lista vazia se a tabela estiver
       vazia.
       """
       capturas = []
       for linha in tabela:
           # O total volta a 0 em cada Pokémon, antes de somar os dias dele.
           total_pokemon = 0
           for quantos_dia in linha:
               total_pokemon += quantos_dia
           capturas.append(total_pokemon)
       return capturas
   ```

2. Na parte principal, troca o bloco que fazia as capturas, do comentário `# As capturas de cada Pokémon` até ao `capturas.append(total_pokemon)`, por esta linha:

   ```python
   capturas = capturas_dos_dias(tabela)
   ```

   Guarda e corre. O que deves ver: o ecrã da Paragem 2.

3. Testa a função sozinha. Logo a seguir às linhas de teste desligadas, sem linha em branco, acrescenta estas três:

   ```python
   print(capturas_dos_dias([]), "esperado: []")
   print(capturas_dos_dias([[3, 4]]), "esperado: [7]")
   print(capturas_dos_dias([[8, 4], [0, 0], [5, 3]]), "esperado: [12, 0, 8]")
   ```

   Guarda e corre. O que deves ver no início: `[] esperado: []`, `[7] esperado: [7]` e `[12, 0, 8] esperado: [12, 0, 8]`. Desliga as três com `Toggle Line Comment` e guarda.

4. Provoca um erro de propósito. Em `capturas_dos_dias`, põe um `#` no início da linha `return capturas`, para ela passar a comentário. Guarda e corre. O que deves ver:

   ```text
   Pokémon na lista: 5
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\apanhados_funcoes.py", line 74, in <module>
       mostrar_apanhados(nomes, capturas)
       ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^
     File "C:\Users\aluno\Documents\lp-python\apanhados_funcoes.py", line 20, in mostrar_apanhados
       print(str(i + 1) + ".", nomes[i] + ":", capturas[i])
                                               ~~~~~~~~^^^
   TypeError: 'NoneType' object is not subscriptable
   ```

   A mensagem quer dizer "não se pode usar um índice no `None`". Sem `return`, a função devolveu `None`, e `capturas` ficou com ele. O programa parou dentro do `mostrar_apanhados`, mas a causa está na função sem `return`. Tira o `#` e guarda.

5. Vê o que devolve um procedimento. No fim do ficheiro, acrescenta esta linha provisória:

   ```python
   print(mostrar_apanhados(nomes, capturas))
   ```

   Guarda e corre. O que deves ver, no fim: a lista dos cinco Pokémon outra vez, e por baixo `None`. A chamada escreveu a lista, e o `print` escreveu o que ela devolveu. O `mostrar_apanhados` não precisa de `return`, porque o trabalho dele é escrever no ecrã. O `capturas_dos_dias` precisa, porque calcula uma lista que a parte principal usa a seguir. Apaga a linha e guarda.

### Paragem 4

O programa mostra o ecrã da Paragem 2. As capturas vêm do `capturas_dos_dias`, testado sozinho. O ficheiro `apanhados_funcoes.py` completo, como deve estar agora:

```python
# apanhados_funcoes.py: quantos apanhaste de cada Pokémon, com funções.
# Guarda os nomes e as capturas em duas listas, com os mesmos índices.

# O teu objetivo: apanhar pelo menos este número de cada Pokémon.
OBJETIVO = 10
# Os lugares das tuas 4 caixas, com 30 Pokémon em cada uma.
LUGARES = 120


def mostrar_apanhados(nomes, capturas):
    """Escreve quantos Pokémon há na lista e a lista numerada deles.

    Recebe a lista dos nomes dos Pokémon, textos, e a lista das capturas,
    inteiros, com os mesmos índices. Não devolve nada: escreve uma linha com o
    número de Pokémon da lista e uma linha por Pokémon.
    """
    print("Pokémon na lista:", len(nomes))
    # nomes[i] e capturas[i] são do mesmo Pokémon, porque as listas têm os mesmos índices.
    for i in range(0, len(nomes)):
        print(str(i + 1) + ".", nomes[i] + ":", capturas[i])


def total_apanhados(capturas):
    """Devolve quantos Pokémon foram apanhados, ao todo.

    Recebe a lista das capturas, inteiros. Devolve um inteiro: a soma,
    ou 0 se a lista estiver vazia.
    """
    total = 0
    for quantos in capturas:
        total += quantos
    return total


def capturas_dos_dias(tabela):
    """Devolve as capturas de cada Pokémon, somando os dias.

    Recebe a tabela dos dias, uma lista de listas de inteiros, com uma linha
    por Pokémon e uma coluna por dia. Devolve uma lista de inteiros, com a
    soma de cada linha, pela mesma ordem, ou a lista vazia se a tabela estiver
    vazia.
    """
    capturas = []
    for linha in tabela:
        # O total volta a 0 em cada Pokémon, antes de somar os dias dele.
        total_pokemon = 0
        for quantos_dia in linha:
            total_pokemon += quantos_dia
        capturas.append(total_pokemon)
    return capturas


# Testes das funções sozinhas: o valor devolvido e o que se esperava.
# print(total_apanhados([]), "esperado: 0")
# print(total_apanhados([7]), "esperado: 7")
# print(total_apanhados([12, 30, 45, 0, 8]), "esperado: 95")
# print(capturas_dos_dias([]), "esperado: []")
# print(capturas_dos_dias([[3, 4]]), "esperado: [7]")
# print(capturas_dos_dias([[8, 4], [0, 0], [5, 3]]), "esperado: [12, 0, 8]")


# A parte principal: os teus Pokémon.
nomes = ["Pidgey", "Rattata", "Magikarp", "Pikachu", "Eevee"]
# Uma linha por Pokémon, pela ordem de nomes, e uma coluna por dia: sábado e domingo.
tabela = [
    [8, 4],
    [20, 10],
    [30, 15],
    [0, 0],
    [5, 3],
]

capturas = capturas_dos_dias(tabela)
mostrar_apanhados(nomes, capturas)

total = total_apanhados(capturas)
print("Apanhados ao todo:", total)
print("Lugares livres nas caixas:", LUGARES - total)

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

As três funções estão em cima, por baixo das constantes, e as linhas de teste vêm a seguir, desligadas. A parte principal já chama as três. Ainda tem três blocos por passar a funções: o maior, o primeiro que falta e os que estão abaixo do objetivo.

## Fase 5: As funções calculam, e a parte principal escreve

A procura do Pokémon com mais capturas passa para uma função que devolve o índice do maior. Quem escreve o nome e o número é a parte principal. Rever: [As funções calculam, e a parte principal escreve](../06-funcoes-e-procedimentos.md#as-funções-calculam-e-a-parte-principal-escreve).

1. Escreve a função a seguir ao `capturas_dos_dias`, com duas linhas em branco antes e duas depois:

   ```python
   def indice_do_maior(capturas):
       """Devolve o índice do Pokémon com mais capturas.

       Recebe a lista das capturas, inteiros, com pelo menos um elemento.
       Devolve um inteiro: o índice do maior e, num empate, o do primeiro.
       Com a lista vazia, devolve 0, que não é um índice dessa lista, por isso
       confirma antes que ela tem elementos.
       """
       i_maior = 0
       for i in range(0, len(capturas)):
           # Com >, um empate não troca o índice: fica o primeiro.
           if capturas[i] > capturas[i_maior]:
               i_maior = i
       return i_maior
   ```

   A função guarda só o índice do maior. O número de capturas dele está sempre em `capturas[i_maior]`. Com as tuas capturas, `i_maior` começa em 0, o do Pidgey. Na 2.ª volta passa a 1, o do Rattata, e na 3.ª a 2, o do Magikarp.

2. Na parte principal, troca o bloco do maior, do comentário `# Com a lista vazia` até ao `print` de `O que apanhaste mais`, por este:

   ```python
   # Com a lista vazia, não há maior: indice_do_maior precisa de pelo menos um.
   if len(capturas) == 0:
       print("A lista está vazia.")
   else:
       i_maior = indice_do_maior(capturas)
       print("O que apanhaste mais:", nomes[i_maior], "com", capturas[i_maior])
   ```

   Guarda e corre. O que deves ver: o ecrã da Paragem 2, com `O que apanhaste mais: Magikarp com 45`. A parte principal usa o índice porque a função o devolveu. Se a função o escrevesse com `print`, `i_maior` ficava com `None`, e `nomes[i_maior]` parava o programa com um `TypeError`.

3. Testa a função sozinha. Logo a seguir às linhas de teste desligadas, sem linha em branco, acrescenta:

   ```python
   print(indice_do_maior([7]), "esperado: 0")
   print(indice_do_maior([12, 30, 45, 0, 8]), "esperado: 2")
   print(indice_do_maior([5, 9, 9]), "esperado: 1")
   ```

   Guarda e corre. O que deves ver no início: `0 esperado: 0`, `2 esperado: 2` e `1 esperado: 1`. O último caso é um empate, e fica o primeiro dos dois 9. Desliga as três linhas e guarda.

### Paragem 5

O programa mostra o ecrã da Paragem 2, e o Pokémon com mais capturas vem do índice que a função devolve.

## Fase 6: O `return` termina a função

A procura do primeiro Pokémon que te falta passa para uma função com dois `return`: um dentro do ciclo, quando encontra, e outro depois dele. A bandeira e o `break` deixam de fazer falta. Rever: [O `return` termina a função](../06-funcoes-e-procedimentos.md#o-return-termina-a-função).

1. Escreve a função a seguir ao `indice_do_maior`, com duas linhas em branco antes e duas depois:

   ```python
   def indice_do_primeiro_em_falta(capturas):
       """Devolve o índice do primeiro Pokémon que falta apanhar.

       Recebe a lista das capturas, inteiros. Devolve um inteiro: o índice
       do primeiro Pokémon com 0 capturas, ou -1 se não faltar nenhum.
       """
       for i in range(0, len(capturas)):
           if capturas[i] == 0:
               # Encontrado: o return devolve o índice, e a função acaba aqui.
               return i
       # Só se chega aqui depois de o ciclo ver todos os Pokémon.
       return -1
   ```

2. Na parte principal, troca o bloco da bandeira, do comentário `# A bandeira começa em False` até ao `print` de `Já tens todos`, por este:

   ```python
   # O -1 quer dizer que não te falta nenhum: confirma-se antes de usar o índice.
   i_em_falta = indice_do_primeiro_em_falta(capturas)
   if i_em_falta == -1:
       print("Já tens todos.")
   else:
       print("O primeiro que te falta:", nomes[i_em_falta])
   ```

   Guarda e corre. O que deves ver: o ecrã da Paragem 2, com `O primeiro que te falta: Pikachu`. O ciclo da função deu quatro voltas. Na 4.ª encontrou o 0 do Pikachu, e o `return i` acabou a função sem passar ao Eevee, como o `break` fazia.

3. Testa a função sozinha. Junta as linhas de teste dela às outras, logo a seguir e sem linha em branco:

   ```python
   print(indice_do_primeiro_em_falta([]), "esperado: -1")
   print(indice_do_primeiro_em_falta([0]), "esperado: 0")
   print(indice_do_primeiro_em_falta([12, 30, 45, 0, 8]), "esperado: 3")
   print(indice_do_primeiro_em_falta([12, 30]), "esperado: -1")
   ```

   Guarda e corre. As quatro linhas do início batem certo. Desliga-as e guarda.

4. Provoca um erro de lógica. Na função, põe mais quatro espaços antes de `return -1`, para ele ficar com oito, alinhado com o `if`. Antes de correres, prevê o que aparece na linha do primeiro que te falta. Guarda e corre. O que deves ver, no lugar dela: `Já tens todos.`. Com oito espaços, o `return -1` ficou dentro do ciclo. Na 1.ª volta, o Pidgey não te falta, e a função acaba logo com -1. Tira os quatro espaços e guarda.

### Paragem 6

O programa mostra o ecrã da Paragem 2, e o primeiro que te falta vem da função, sem bandeira nem `break`.

## Fase 7: As variáveis de uma função são locais

Confirmas que as variáveis criadas dentro de uma função não existem na parte principal. Rever: [As variáveis de uma função são locais](../06-funcoes-e-procedimentos.md#as-variáveis-de-uma-função-são-locais).

1. Acrescenta, no fim do ficheiro, esta linha provisória:

   ```python
   print(total_pokemon)
   ```

   A variável `total_pokemon` nasce dentro do `capturas_dos_dias`. Antes de correres, prevê o que acontece. Guarda e corre. O que deves ver, a seguir ao ecrã de sempre:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\apanhados_funcoes.py", line 137, in <module>
       print(total_pokemon)
             ^^^^^^^^^^^^^
   NameError: name 'total_pokemon' is not defined
   ```

   O `total_pokemon` só existiu durante a chamada, e desapareceu quando a função acabou, tal como a `linha` e a `quantos_dia`. Da chamada, fica só a lista devolvida, que a parte principal guardou em `capturas`. Apaga a linha e guarda.

### Paragem 7

O programa mostra o ecrã da Paragem 2, sem erros.

## Fase 8: Dentro da função: parâmetros, variáveis locais e constantes

A lista dos Pokémon abaixo do objetivo passa para uma função que lê a constante `OBJETIVO`. Depois, os Pokémon da Rita usam as mesmas funções, com outras listas. Rever: [Dentro da função: parâmetros, variáveis locais e constantes](../06-funcoes-e-procedimentos.md#dentro-da-função-parâmetros-variáveis-locais-e-constantes).

1. Escreve a função a seguir ao `indice_do_primeiro_em_falta`, com duas linhas em branco antes e duas depois:

   ```python
   def pokemon_abaixo(nomes, capturas):
       """Devolve a lista dos Pokémon que estão abaixo do objetivo.

       Recebe a lista dos nomes, textos, e a lista das capturas, inteiros,
       com os mesmos índices. Devolve a lista dos nomes dos Pokémon com menos
       capturas do que OBJETIVO, pela ordem das listas.
       """
       abaixo = []
       for i in range(0, len(capturas)):
           if capturas[i] < OBJETIVO:
               abaixo.append(nomes[i])
       return abaixo
   ```

   A função pode ler a constante `OBJETIVO` sem a receber, porque só a lê e nunca lhe dá um valor. O resto recebe-o pelos parâmetros.

2. Na parte principal, troca o último bloco, de `abaixo = []` até ao `print` de `Abaixo do objetivo`, por esta linha:

   ```python
   print("Abaixo do objetivo:", pokemon_abaixo(nomes, capturas))
   ```

   Guarda e corre. O que deves ver: o ecrã da Paragem 2, com `Abaixo do objetivo: ['Pikachu', 'Eevee']`.

3. Testa a função sozinha. Acrescenta as linhas de teste dela no fim das outras, sem linha em branco:

   ```python
   print(pokemon_abaixo([], []), "esperado: []")
   print(pokemon_abaixo(["Pikachu"], [10]), "esperado: []")
   print(pokemon_abaixo(["Pikachu", "Eevee"], [9, 30]), "esperado: ['Pikachu']")
   ```

   O 10 e o 9 são os dois lados do objetivo. Guarda e corre. As três linhas do início batem certo. Desliga-as e guarda.

4. Dá um título à tua lista. Logo abaixo do comentário `# A parte principal: os teus Pokémon.`, acrescenta:

   ```python
   print("Os teus Pokémon")
   ```

5. Junta os Pokémon da Rita. No fim do ficheiro, depois de uma linha em branco, acrescenta:

   ```python
   # Os Pokémon da Rita usam as mesmas funções, com outras listas.
   nomes_rita = ["Magikarp", "Pikachu", "Eevee"]
   capturas_rita = [60, 4, 15]
   # O print sem nada escreve uma linha em branco, a separar os teus dos da Rita.
   print()
   print("Os Pokémon da Rita")
   mostrar_apanhados(nomes_rita, capturas_rita)
   print("Apanhados ao todo:", total_apanhados(capturas_rita))
   print("Abaixo do objetivo:", pokemon_abaixo(nomes_rita, capturas_rita))
   ```

   Antes de correres, prevê o total da Rita: 79, ou os teus 95? Guarda e corre. O que deves ver: o ecrã de [O que vais construir](#o-que-vais-construir), com `Apanhados ao todo: 79` na lista da Rita. Dentro de `total_apanhados`, `capturas` é o parâmetro, que nesta chamada recebeu `capturas_rita`.

6. Provoca um erro sem mensagem. No cabeçalho de `total_apanhados`, troca o parâmetro, para ficar `def total_apanhados(lista):`, e não mudes o corpo. Guarda e corre. O que deves ver, na lista da Rita: `Apanhados ao todo: 95`, o teu total. O corpo continua a usar `capturas`, que já não é um parâmetro, e o Python foi buscar a lista da parte principal. Por isso, uma função usa sempre os seus parâmetros. Volta a pôr `def total_apanhados(capturas):` e guarda.

### Paragem 8

O programa mostra os teus Pokémon e os da Rita. O ficheiro `apanhados_funcoes.py` completo, como deve estar no fim:

```python
# apanhados_funcoes.py: quantos apanhaste de cada Pokémon, com funções.
# Guarda os nomes e as capturas em duas listas, com os mesmos índices.

# O teu objetivo: apanhar pelo menos este número de cada Pokémon.
OBJETIVO = 10
# Os lugares das tuas 4 caixas, com 30 Pokémon em cada uma.
LUGARES = 120


def mostrar_apanhados(nomes, capturas):
    """Escreve quantos Pokémon há na lista e a lista numerada deles.

    Recebe a lista dos nomes dos Pokémon, textos, e a lista das capturas,
    inteiros, com os mesmos índices. Não devolve nada: escreve uma linha com o
    número de Pokémon da lista e uma linha por Pokémon.
    """
    print("Pokémon na lista:", len(nomes))
    # nomes[i] e capturas[i] são do mesmo Pokémon, porque as listas têm os mesmos índices.
    for i in range(0, len(nomes)):
        print(str(i + 1) + ".", nomes[i] + ":", capturas[i])


def total_apanhados(capturas):
    """Devolve quantos Pokémon foram apanhados, ao todo.

    Recebe a lista das capturas, inteiros. Devolve um inteiro: a soma,
    ou 0 se a lista estiver vazia.
    """
    total = 0
    for quantos in capturas:
        total += quantos
    return total


def capturas_dos_dias(tabela):
    """Devolve as capturas de cada Pokémon, somando os dias.

    Recebe a tabela dos dias, uma lista de listas de inteiros, com uma linha
    por Pokémon e uma coluna por dia. Devolve uma lista de inteiros, com a
    soma de cada linha, pela mesma ordem, ou a lista vazia se a tabela estiver
    vazia.
    """
    capturas = []
    for linha in tabela:
        # O total volta a 0 em cada Pokémon, antes de somar os dias dele.
        total_pokemon = 0
        for quantos_dia in linha:
            total_pokemon += quantos_dia
        capturas.append(total_pokemon)
    return capturas


def indice_do_maior(capturas):
    """Devolve o índice do Pokémon com mais capturas.

    Recebe a lista das capturas, inteiros, com pelo menos um elemento.
    Devolve um inteiro: o índice do maior e, num empate, o do primeiro.
    Com a lista vazia, devolve 0, que não é um índice dessa lista, por isso
    confirma antes que ela tem elementos.
    """
    i_maior = 0
    for i in range(0, len(capturas)):
        # Com >, um empate não troca o índice: fica o primeiro.
        if capturas[i] > capturas[i_maior]:
            i_maior = i
    return i_maior


def indice_do_primeiro_em_falta(capturas):
    """Devolve o índice do primeiro Pokémon que falta apanhar.

    Recebe a lista das capturas, inteiros. Devolve um inteiro: o índice
    do primeiro Pokémon com 0 capturas, ou -1 se não faltar nenhum.
    """
    for i in range(0, len(capturas)):
        if capturas[i] == 0:
            # Encontrado: o return devolve o índice, e a função acaba aqui.
            return i
    # Só se chega aqui depois de o ciclo ver todos os Pokémon.
    return -1


def pokemon_abaixo(nomes, capturas):
    """Devolve a lista dos Pokémon que estão abaixo do objetivo.

    Recebe a lista dos nomes, textos, e a lista das capturas, inteiros,
    com os mesmos índices. Devolve a lista dos nomes dos Pokémon com menos
    capturas do que OBJETIVO, pela ordem das listas.
    """
    abaixo = []
    for i in range(0, len(capturas)):
        if capturas[i] < OBJETIVO:
            abaixo.append(nomes[i])
    return abaixo


# Testes das funções sozinhas: o valor devolvido e o que se esperava.
# print(total_apanhados([]), "esperado: 0")
# print(total_apanhados([7]), "esperado: 7")
# print(total_apanhados([12, 30, 45, 0, 8]), "esperado: 95")
# print(capturas_dos_dias([]), "esperado: []")
# print(capturas_dos_dias([[3, 4]]), "esperado: [7]")
# print(capturas_dos_dias([[8, 4], [0, 0], [5, 3]]), "esperado: [12, 0, 8]")
# print(indice_do_maior([7]), "esperado: 0")
# print(indice_do_maior([12, 30, 45, 0, 8]), "esperado: 2")
# print(indice_do_maior([5, 9, 9]), "esperado: 1")
# print(indice_do_primeiro_em_falta([]), "esperado: -1")
# print(indice_do_primeiro_em_falta([0]), "esperado: 0")
# print(indice_do_primeiro_em_falta([12, 30, 45, 0, 8]), "esperado: 3")
# print(indice_do_primeiro_em_falta([12, 30]), "esperado: -1")
# print(pokemon_abaixo([], []), "esperado: []")
# print(pokemon_abaixo(["Pikachu"], [10]), "esperado: []")
# print(pokemon_abaixo(["Pikachu", "Eevee"], [9, 30]), "esperado: ['Pikachu']")


# A parte principal: os teus Pokémon.
print("Os teus Pokémon")
nomes = ["Pidgey", "Rattata", "Magikarp", "Pikachu", "Eevee"]
# Uma linha por Pokémon, pela ordem de nomes, e uma coluna por dia: sábado e domingo.
tabela = [
    [8, 4],
    [20, 10],
    [30, 15],
    [0, 0],
    [5, 3],
]

capturas = capturas_dos_dias(tabela)
mostrar_apanhados(nomes, capturas)

total = total_apanhados(capturas)
print("Apanhados ao todo:", total)
print("Lugares livres nas caixas:", LUGARES - total)

# Com a lista vazia, não há maior: indice_do_maior precisa de pelo menos um.
if len(capturas) == 0:
    print("A lista está vazia.")
else:
    i_maior = indice_do_maior(capturas)
    print("O que apanhaste mais:", nomes[i_maior], "com", capturas[i_maior])

# O -1 quer dizer que não te falta nenhum: confirma-se antes de usar o índice.
i_em_falta = indice_do_primeiro_em_falta(capturas)
if i_em_falta == -1:
    print("Já tens todos.")
else:
    print("O primeiro que te falta:", nomes[i_em_falta])

print("Abaixo do objetivo:", pokemon_abaixo(nomes, capturas))

# Os Pokémon da Rita usam as mesmas funções, com outras listas.
nomes_rita = ["Magikarp", "Pikachu", "Eevee"]
capturas_rita = [60, 4, 15]
# O print sem nada escreve uma linha em branco, a separar os teus dos da Rita.
print()
print("Os Pokémon da Rita")
mostrar_apanhados(nomes_rita, capturas_rita)
print("Apanhados ao todo:", total_apanhados(capturas_rita))
print("Abaixo do objetivo:", pokemon_abaixo(nomes_rita, capturas_rita))
```

As seis funções fazem as contas e a escrita da lista, e as cinco que calculam foram testadas sozinhas. A parte principal só guarda as listas, chama as funções e escreve os resultados, uma vez para ti e outra para a Rita.

## Se alguma coisa falhar

1. Guardaste as alterações? Só corre o que está guardado.
2. O terminal está na pasta certa? O caminho escrito antes do `>` ou do `%` tem de acabar em `lp-python`.
3. Estás a correr o `apanhados_funcoes.py`, e não o `apanhados.py` do laboratório 05?
4. Não encontras forma de criar o `apanhados_funcoes.py`? Vê a [fase 1 do laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#fase-1-correr-um-programa).
5. A tua mensagem tem outras palavras, ou não tem os sinais por baixo da linha? Noutras versões do Python, o nome do erro é o mesmo. Se o número da linha for outro, procura a linha pelo texto que a mensagem mostra.

### `NameError: name 'mostrar_apanhados' is not defined`

A chamada ficou antes do `def`. As funções ficam todas em cima, por baixo das constantes, e a parte principal fica no fim do ficheiro. O mesmo vale para as outras funções.

### `IndentationError: expected an indented block after function definition`

O corpo da função não tem os quatro espaços. Todas as linhas do corpo, também a docstring, ficam quatro espaços para dentro do `def`.

### Aparecem as linhas de teste antes da lista

Ficou uma linha de teste ligada. Seleciona as linhas que começam por `print(` e têm `esperado` e desliga-as com `Toggle Line Comment`, no menu Edit.

### `TypeError: 'NoneType' object is not subscriptable` ou `None` no ecrã

Uma função que devia devolver um valor chegou ao fim sem `return`. Confirma que cada função que calcula acaba com o seu `return`, com quatro espaços, alinhado com o primeiro `for`.

### `TypeError: ... missing 1 required positional argument`

Falta um argumento na chamada que a mensagem aponta. Compara a chamada com o cabeçalho da função: cada parâmetro precisa do seu argumento, pela mesma ordem.

### Aparece `Já tens todos.` com o Pikachu a 0

O `return -1` ficou dentro do ciclo. Tem de ter quatro espaços, alinhado com o `for`, para só correr depois de o ciclo ver todos os Pokémon.

## Desafios

1. O Pokémon com menos capturas. Escreve uma função `indice_do_menor(capturas)`, com a sua docstring e as suas linhas de teste. Usa-a para mostrar o Pokémon com menos capturas, na tua lista e na da Rita, como `Com menos capturas: Pikachu com 0`. Pista: parte do `indice_do_maior`, e pensa no que muda no `if`.

2. O evento. Num evento do jogo, chegam vários Pokémon iguais de uma vez. Depois de calcular as tuas capturas, e antes do título e da lista, o programa pergunta que Pokémon chegou e quantos são. Soma-os às capturas desse Pokémon. Se ele não estiver em `nomes`, aparece `Esse Pokémon não está na lista.`, e nada muda. Escreve uma função `indice_do_pokemon(nomes, pokemon)`, que devolve a posição do Pokémon ou -1. Testa o programa com 20 Pikachu e com Onix. Pista: a função não lê do teclado; quem pergunta é a parte principal.

3. O resumo de uma lista. Escreve um procedimento `mostrar_resumo(titulo, nomes, capturas)`, que escreve o título e todas as linhas que a tua lista mostra hoje. A Rita passa a ter as mesmas linhas. O procedimento serve para os dois, e por isso três textos mudam: `O que apanhaste mais` passa a `Com mais capturas`, `O primeiro que te falta` a `O primeiro em falta`, e `Já tens todos.` a `Não falta nenhum.`. A parte principal fica com as listas, a conta das tuas capturas e uma chamada por pessoa. Pista: um procedimento também pode chamar outras funções, como o `mostrar_equipa` do [exemplo guiado do guia](../06-funcoes-e-procedimentos.md#passo-6-o-procedimento-e-a-parte-principal).

## Antes de terminares

- [ ] O `apanhados_funcoes.py` mostra os teus Pokémon e os da Rita, como em "O que vais construir".
- [ ] As seis funções têm a sua docstring, e as cinco que calculam têm linhas de teste, desligadas com `#`.
- [ ] A parte principal fica no fim do ficheiro e não tem nenhum ciclo.

![Rodapé](../../imagens/rodape.png)
