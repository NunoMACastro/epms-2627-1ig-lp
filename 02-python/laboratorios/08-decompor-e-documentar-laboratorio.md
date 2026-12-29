![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Decompor e documentar

## O que vais construir

Vais construir a tua coleção de Pokémon, no ficheiro `colecao.py`. Começas pelo plano, guardas a coleção num dicionário e juntas tudo num menu que regista os que apanhas e os que libertas. Parte do ecrã, no fim:

```text
1 Ver, 2 Apanhar, 3 Libertar, 0 Sair. Escolhe: 2
Que Pokémon apanhaste? Pikachu
Quantos (1 a 30)? 20
Apanhado. Pikachu: 20

1 Ver, 2 Apanhar, 3 Libertar, 0 Sair. Escolhe: 1
Pidgey: 12
Rattata: 30
Magikarp: 45
Pikachu: 20
Eevee: 8
Total: 115 Pokémon, em 4 caixas
```

1. [Fase 1: Um requisito, uma função: o plano](#fase-1-um-requisito-uma-função-o-plano)
2. [Fase 2: Um dicionário guarda cada valor com um nome](#fase-2-um-dicionário-guarda-cada-valor-com-um-nome)
3. [Fase 3: Mudar e acrescentar valores num dicionário](#fase-3-mudar-e-acrescentar-valores-num-dicionário)
4. [Fase 4: Perguntar se a chave existe, com `in`](#fase-4-perguntar-se-a-chave-existe-com-in)
5. [Fase 5: Percorrer um dicionário com `for`](#fase-5-percorrer-um-dicionário-com-for)
6. [Fase 6: O contrato de dados diz o que o programa guarda](#fase-6-o-contrato-de-dados-diz-o-que-o-programa-guarda)
7. [Fase 7: O menu repete-se até escolheres sair](#fase-7-o-menu-repete-se-até-escolheres-sair)
8. [Fase 8: Usar o que o Python já tem, com `import`](#fase-8-usar-o-que-o-python-já-tem-com-import)
9. [Fase 9: Ler a documentação de uma função](#fase-9-ler-a-documentação-de-uma-função)

## O que precisas

- A pasta `lp-python`, aberta no VS Code, e o terminal do VS Code a trabalhar nessa pasta.
- O comando com que corres os teus programas: `python`, `py` ou `python3`. Neste laboratório aparece `python`, e trocas pelo teu, se for outro.
- A extensão Python, da Microsoft, do tema 01, que também mostra a documentação das funções no editor.
- A [Paragem 9 do laboratório 07](07-validar-e-depurar-laboratorio.md#paragem-9), de onde copias duas funções. Toda a gente as copia de lá, mesmo quem não acabou o laboratório 07.

## Preparar o projeto

1. Cria o ficheiro `colecao.py` na pasta `lp-python`.

2. Escreve as duas primeiras linhas, que dizem o nome e o papel do programa:

   ```python
   # colecao.py: a tua coleção de Pokémon.
   # Mostra a coleção e regista os que apanhas e os que libertas, num menu.
   ```

3. Guarda e corre:

   ```bash
   python colecao.py
   ```

   O que deves ver: nada. O terminal volta a mostrar o caminho da pasta, sem nenhuma mensagem. O ficheiro só tem comentários, e por isso não escreve nada. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

## Fase 1: Um requisito, uma função: o plano

Antes de escreveres código, transformas o enunciado num plano: cada requisito, a função que o faz e o teste que o confirma. Rever: [Um requisito, uma função: o plano](../08-decompor-e-documentar.md#um-requisito-uma-função-o-plano).

1. Lê o enunciado do programa que vais construir.

   Queremos um programa para uma coleção de Pokémon. A coleção guarda, para cada Pokémon, o nome e quantos tens. O nome não se repete, e quantos tens é um número inteiro igual ou maior do que zero. De cada vez, apanhas ou libertas de 1 a 30 Pokémon. Os Pokémon guardam-se em caixas, e cada caixa leva 30, de qualquer espécie.

   A coleção começa com 12 Pidgey, 30 Rattata, 45 Magikarp, 0 Pikachu e 8 Eevee. Aparece assim:

   ```text
   Pidgey: 12
   Rattata: 30
   Magikarp: 45
   Pikachu: 0
   Eevee: 8
   Total: 95 Pokémon, em 4 caixas
   ```

   Deves poder:

   - ver a coleção;
   - registar os Pokémon que apanhaste, com o nome e quantos são, e um que ainda não está na coleção passa a estar;
   - libertar Pokémon, com o nome e quantos são;
   - sair.

   O programa recusa, e nada muda:

   - uma opção que não está no menu;
   - um número que não seja inteiro de 1 a 30, e pergunta outra vez;
   - libertar um Pokémon que não está na coleção, ou mais do que os que tens.

   São sete requisitos: os quatro de "Deves poder" e os três de "O programa recusa".

2. Escreve o plano. Antes de o copiares, decide, para cada um dos sete requisitos, se é uma função ou a parte principal, e depois compara. A seguir às duas primeiras linhas, depois de uma linha em branco, acrescenta este comentário:

   ```python
   # Plano: cada requisito, a função que o faz e o teste que o confirma.
   # 1. Ver a coleção: mostrar_colecao(colecao), que usa
   #    total_da_colecao(colecao) e caixas_precisas(total).
   #    Teste: total_da_colecao({"Pikachu": 7}) dá 7; caixas_precisas(31)
   #    dá 2; a opção 1 mostra a coleção do enunciado.
   # 2. Apanhar: depois_de_apanhar(colecao, pokemon, quantos), e a parte
   #    principal guarda o valor. Teste: depois_de_apanhar({"Pikachu": 5},
   #    "Vulpix", 7) dá 7; a opção 2 com Vulpix e 7 deixa-te com 7.
   # 3. Libertar: pode_libertar(colecao, pokemon, quantos), e a parte
   #    principal tira-os. Teste: pode_libertar({"Pikachu": 5}, "Pikachu", 5)
   #    dá True; a opção 3 com Rattata e 30 deixa-te com 0.
   # 4. Sair: a parte principal. Teste: a opção 0 acaba o programa.
   # 5. Recusar outra opção: a parte principal. Teste: a opção 7 é recusada.
   # 6. Recusar um número que não seja de 1 a 30: e_inteiro_entre(texto,
   #    minimo, maximo), do tema 07. Teste: e_inteiro_entre("31", 1, 30) dá
   #    False; e_inteiro_entre("doze", 1, 30) dá False.
   # 7. Recusar libertar um Pokémon que não tens, ou mais do que os que tens:
   #    pode_libertar. Teste: pode_libertar({"Pikachu": 5}, "Onix", 1) dá
   #    False; pode_libertar({"Pikachu": 5}, "Pikachu", 6) dá False.
   ```

   Cada requisito tem o seu número, quem o faz e pelo menos um teste. Um teste é uma chamada com o resultado esperado, ou uma opção do menu com o que deves ver. As funções ainda não existem: o plano diz o nome delas e o que recebem, e são esses nomes que vais usar. As novas são cinco: três no requisito 1, uma no 2 e a `pode_libertar`, que serve o 3 e o 7. Os requisitos 4 e 5 ficam na parte principal.

3. O requisito 6 usa uma função que já está feita e testada. A seguir ao plano, depois de uma linha em branco, escreve as constantes dos limites:

   ```python
   # De cada vez, apanhas ou libertas de 1 a 30 Pokémon.
   MINIMO_POR_VEZ = 1
   MAXIMO_POR_VEZ = 30
   ```

4. Abre a [Paragem 9 do laboratório 07](07-validar-e-depurar-laboratorio.md#paragem-9) e copia as duas funções, da linha `def e_inteiro(texto):` até à linha `return numero >= minimo and numero <= maximo`. Cola-as a seguir às constantes, com duas linhas em branco antes de cada `def`.

5. Testa a `e_inteiro_entre` com os casos do plano. A seguir às funções, depois de duas linhas em branco, acrescenta:

   ```python
   # Testes das funções sozinhas: o valor devolvido e o que se esperava.
   print(e_inteiro_entre("0", 1, 30), "esperado: False")
   print(e_inteiro_entre("1", 1, 30), "esperado: True")
   print(e_inteiro_entre("30", 1, 30), "esperado: True")
   print(e_inteiro_entre("31", 1, 30), "esperado: False")
   print(e_inteiro_entre("doze", 1, 30), "esperado: False")
   ```

   Guarda e corre. O que deves ver:

   ```text
   False esperado: False
   True esperado: True
   True esperado: True
   False esperado: False
   False esperado: False
   ```

   As cinco linhas batem certo. O teste do requisito 6 já passa, antes de o resto do programa existir.

6. Desliga as cinco linhas de teste, com `Toggle Line Comment`. Guarda e corre. O que deves ver: nada, como na preparação.

### Paragem 1

O ficheiro tem o plano, as constantes, as duas funções do tema 07 e as suas linhas de teste, desligadas. Corre sem escrever nada.

## Fase 2: Um dicionário guarda cada valor com um nome

Guardas a coleção num dicionário, com o nome de cada Pokémon como chave e quantos tens como valor. Rever: [Um dicionário guarda cada valor com um nome](../08-decompor-e-documentar.md#um-dicionário-guarda-cada-valor-com-um-nome).

1. Escreve a parte principal. No fim do ficheiro, depois de duas linhas em branco, acrescenta:

   ```python
   # A parte principal: a coleção.
   colecao = {
       "Pidgey": 12,
       "Rattata": 30,
       "Magikarp": 45,
       "Pikachu": 0,
       "Eevee": 8,
   }
   print(colecao)
   print("Rattata:", colecao["Rattata"])
   ```

   O dicionário ocupa várias linhas, um Pokémon por linha, para se ler melhor. A vírgula do fim da última linha não faz mal, e assim todas as linhas ficam iguais.

2. Guarda e corre. O que deves ver:

   ```text
   {'Pidgey': 12, 'Rattata': 30, 'Magikarp': 45, 'Pikachu': 0, 'Eevee': 8}
   Rattata: 30
   ```

   O `print(colecao)` mostra o dicionário inteiro, com as chaves entre aspas simples, porque são textos. O `colecao["Rattata"]` dá o valor dessa chave, 30.

3. Antes de correres, prevê o que escreve esta linha, que acrescentas no fim:

   ```python
   print("Pikachu:", colecao["Pikachu"])
   ```

   Guarda e corre. O que deves ver, na terceira linha: `Pikachu: 0`. A chave existe, e o seu valor é 0. Com as duas listas do laboratório 06, terias de procurar o índice de `"Pikachu"` nos nomes e de o usar nas capturas. No dicionário, basta o nome.

### Paragem 2

O programa escreve o dicionário, os Rattata e os Pikachu.

## Fase 3: Mudar e acrescentar valores num dicionário

Mudas quantos tens de um Pokémon e acrescentas um novo, com o nome entre parênteses retos e um `=`. Rever: [Mudar e acrescentar valores num dicionário](../08-decompor-e-documentar.md#mudar-e-acrescentar-valores-num-dicionário).

1. No fim do ficheiro, acrescenta estas linhas provisórias, que saem na fase 7:

   ```python
   # Linhas provisórias: apanhas 20 Pikachu e um Pokémon novo, o Vulpix.
   colecao["Pikachu"] += 20
   colecao["Vulpix"] = 7
   print(colecao)
   ```

2. Guarda e corre. O que deves ver, na última linha:

   ```text
   {'Pidgey': 12, 'Rattata': 30, 'Magikarp': 45, 'Pikachu': 20, 'Eevee': 8, 'Vulpix': 7}
   ```

   O Pikachu passou de 0 a 20, no mesmo sítio. O Vulpix não existia, e entrou no fim, com 7.

3. Corre o programa outra vez, sem mudares nada. O que deves ver: o mesmo ecrã, e o Pikachu começa outra vez com 0, na primeira linha. O dicionário nasce com os valores da parte principal sempre que o programa começa. O que muda fica só na memória, enquanto o programa corre.

### Paragem 3

O dicionário muda e cresce, e o programa mostra-o antes e depois.

## Fase 4: Perguntar se a chave existe, com `in`

Vês o erro de uma chave que não existe e escreves as duas funções do plano que perguntam primeiro, com `in`. Rever: [Perguntar se a chave existe, com `in`](../08-decompor-e-documentar.md#perguntar-se-a-chave-existe-com-in).

1. Provoca um erro de propósito. No fim do ficheiro, acrescenta:

   ```python
   colecao["Onix"] += 3
   ```

   Guarda e corre. O que deves ver, no fim:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\colecao.py", line 80, in <module>
       colecao["Onix"] += 3
       ~~~~~~~^^^^^^^^
   KeyError: 'Onix'
   ```

   O `KeyError`, "erro de chave", diz que o dicionário não tem a chave `'Onix'`. O `+=` precisava de ler quantos Onix havia, e não estavam lá. Apaga a linha e guarda.

2. Escreve a função do requisito 2. A seguir à `e_inteiro_entre`, acrescenta esta função. Deixa duas linhas em branco entre a função de cima e esta, e duas entre esta e o que vem a seguir:

   ```python
   def depois_de_apanhar(colecao, pokemon, quantos):
       """Devolve com quantos ficas de um Pokémon, depois de apanhares mais.

       Recebe a coleção, um dicionário com o nome de cada Pokémon como chave
       e quantos tens como valor, o nome do Pokémon, um texto, e quantos
       apanhaste, um inteiro. Devolve um inteiro: os que já tinhas mais os que
       apanhaste, ou só os que apanhaste, se o Pokémon ainda não estiver na
       coleção. Não muda a coleção.
       """
       # Sem esta pergunta, um Pokémon novo dava KeyError.
       if pokemon in colecao:
           return colecao[pokemon] + quantos
       return quantos
   ```

3. Testa-a. A seguir às linhas de teste desligadas, sem linha em branco, acrescenta:

   ```python
   print(depois_de_apanhar({"Pikachu": 5}, "Pikachu", 20), "esperado: 25")
   print(depois_de_apanhar({"Pikachu": 5}, "Vulpix", 7), "esperado: 7")
   print(depois_de_apanhar({}, "Vulpix", 7), "esperado: 7")
   ```

   Cada linha de teste leva um dicionário pequeno, escrito ali mesmo, em vez da coleção. O último é o dicionário vazio, `{}`. Guarda e corre. O que deves ver no início:

   ```text
   25 esperado: 25
   7 esperado: 7
   7 esperado: 7
   ```

   As três batem certo: o Pikachu já existia e somou, e o Vulpix não existia e ficou só com os que apanhaste. Desliga as três linhas.

4. Escreve a função dos requisitos 3 e 7, a seguir à `depois_de_apanhar`, com duas linhas em branco de cada lado:

   ```python
   def pode_libertar(colecao, pokemon, quantos):
       """Diz se podes libertar alguns Pokémon da coleção.

       Recebe a coleção, um dicionário com o nome de cada Pokémon como chave
       e quantos tens como valor, o nome do Pokémon, um texto, e quantos
       queres libertar, um inteiro. Devolve True se o Pokémon estiver na
       coleção e tiveres esses ou mais, e False se não estiver ou se não
       tiveres que cheguem.
       """
       if pokemon in colecao:
           return colecao[pokemon] >= quantos
       # Só se chega aqui se o Pokémon não estiver na coleção.
       return False
   ```

5. Testa-a, a seguir às linhas de teste desligadas:

   ```python
   print(pode_libertar({"Pikachu": 5}, "Pikachu", 3), "esperado: True")
   print(pode_libertar({"Pikachu": 5}, "Pikachu", 5), "esperado: True")
   print(pode_libertar({"Pikachu": 5}, "Pikachu", 6), "esperado: False")
   print(pode_libertar({"Pikachu": 5}, "Onix", 1), "esperado: False")
   ```

   O 5 é a fronteira: podes libertar todos os que tens. Guarda e corre. As quatro linhas do início batem certo. Desliga-as.

6. Usa a função nas linhas provisórias. Troca as quatro linhas provisórias, do comentário ao `print(colecao)`, por estas cinco:

   ```python
   # Linhas provisórias: apanhas 20 Pikachu e 3 Onix, que são novos.
   colecao["Pikachu"] = depois_de_apanhar(colecao, "Pikachu", 20)
   colecao["Onix"] = depois_de_apanhar(colecao, "Onix", 3)
   print(colecao)
   print("Posso libertar 10 Eevee?", pode_libertar(colecao, "Eevee", 10))
   ```

   Guarda e corre. O que deves ver, nas duas últimas linhas:

   ```text
   {'Pidgey': 12, 'Rattata': 30, 'Magikarp': 45, 'Pikachu': 20, 'Eevee': 8, 'Onix': 3}
   Posso libertar 10 Eevee? False
   ```

   O Onix entrou sem `KeyError`. A função calcula com quantos ficas, e é a parte principal que guarda esse valor no dicionário. É a regra do tema 06: uma função não muda as variáveis da parte principal. Como devolve o valor, a função testa-se sozinha, com dicionários pequenos.

### Paragem 4

As duas funções têm as suas linhas de teste, desligadas, e as linhas provisórias usam-nas sem erro.

## Fase 5: Percorrer um dicionário com `for`

Escreves as funções que percorrem a coleção: a que conta os Pokémon todos e o procedimento que os escreve. Rever: [Percorrer um dicionário com `for`](../08-decompor-e-documentar.md#percorrer-um-dicionário-com-for).

1. Escreve a função que soma, a seguir à `pode_libertar`, com duas linhas em branco de cada lado:

   ```python
   def total_da_colecao(colecao):
       """Devolve quantos Pokémon há na coleção, ao todo.

       Recebe a coleção, um dicionário com o nome de cada Pokémon como chave
       e quantos tens, um inteiro, como valor. Devolve um inteiro: a soma, ou
       0 se a coleção estiver vazia.
       """
       total = 0
       # O for percorre as chaves, e colecao[pokemon] dá o valor de cada uma.
       for pokemon in colecao:
           total += colecao[pokemon]
       return total
   ```

2. Escreve as linhas de teste dela, por baixo das que estão desligadas:

   ```python
   print(total_da_colecao({}), "esperado: 0")
   print(total_da_colecao({"Pikachu": 7}), "esperado: 7")
   print(total_da_colecao({"Pidgey": 12, "Magikarp": 45}), "esperado: 57")
   ```

   Guarda e corre. O que deves ver no início: `0 esperado: 0`, `7 esperado: 7` e `57 esperado: 57`. A coleção vazia, com um Pokémon e com vários, como as listas do tema 05. Desliga as três linhas.

3. Escreve o procedimento que mostra a coleção, a seguir à `total_da_colecao`, com duas linhas em branco de cada lado:

   ```python
   def mostrar_colecao(colecao):
       """Escreve a coleção, um Pokémon por linha, e o total.

       Recebe a coleção, um dicionário com o nome de cada Pokémon como chave
       e quantos tens, um inteiro, como valor. Não devolve nada: escreve uma
       linha por Pokémon e uma linha com o total.
       """
       for pokemon in colecao:
           print(pokemon + ":", colecao[pokemon])
       print("Total:", total_da_colecao(colecao), "Pokémon")
   ```

4. Usa-o na parte principal. Troca as três linhas `print` que estão a seguir ao dicionário, a da coleção, a dos Rattata e a dos Pikachu, por uma só:

   ```python
   mostrar_colecao(colecao)
   ```

   Depois, nas linhas provisórias, troca as duas últimas, a do `print(colecao)` e a dos Eevee, por estas duas:

   ```python
   print()
   mostrar_colecao(colecao)
   ```

5. Guarda e corre. O que deves ver:

   ```text
   Pidgey: 12
   Rattata: 30
   Magikarp: 45
   Pikachu: 0
   Eevee: 8
   Total: 95 Pokémon

   Pidgey: 12
   Rattata: 30
   Magikarp: 45
   Pikachu: 20
   Eevee: 8
   Onix: 3
   Total: 118 Pokémon
   ```

   A coleção aparece quase como o enunciado pede, antes e depois de apanhares os 23. O `for` percorre as chaves pela ordem em que entraram no dicionário, e por isso o Onix fica em último. As caixas chegam na fase 8.

### Paragem 5

A coleção aparece com um Pokémon por linha e o total. As funções que calculam têm as linhas de teste desligadas; a `mostrar_colecao` escreve, e testa-se a correr o programa.

## Fase 6: O contrato de dados diz o que o programa guarda

Escreves, por baixo do plano, o contrato de dados: o que o programa guarda, em que estrutura e com que regras. Rever: [O contrato de dados diz o que o programa guarda](../08-decompor-e-documentar.md#o-contrato-de-dados-diz-o-que-o-programa-guarda).

1. A seguir à última linha do plano, depois de uma linha em branco, acrescenta:

   ```python
   # Contrato de dados
   # colecao: um dicionário. A chave é o nome do Pokémon, um texto, e o valor
   #   é quantos tens dele, um inteiro igual ou maior do que zero. Cada
   #   Pokémon aparece uma só vez, porque as chaves não se repetem.
   # De cada vez, apanhas ou libertas de 1 a 30 Pokémon.
   # O programa não guarda dados de pessoas.
   ```

   Fica uma linha em branco entre o contrato e o comentário das constantes.

2. Guarda e corre. O que deves ver: o mesmo ecrã da fase 5. O contrato é só comentários, e quem o cumpre são as operações do plano. Apanhar soma de 1 a 30, e libertar só se faz quando a `pode_libertar` diz que tens que cheguem. Por isso, nenhum Pokémon fica abaixo de zero.

### Paragem 6

O plano e o contrato estão no topo do programa, e o programa escreve o mesmo da fase 5.

## Fase 7: O menu repete-se até escolheres sair

A parte principal passa a ser um menu: pergunta uma opção, faz o que ela pede e volta a perguntar, até escolheres 0. Rever: [O menu repete-se até escolheres sair](../08-decompor-e-documentar.md#o-menu-repete-se-até-escolheres-sair).

1. Na parte principal, troca o comentário `# A parte principal: a coleção.` por este:

   ```python
   # A parte principal: o menu repete-se até se escolher 0.
   ```

2. Apaga tudo o que está a seguir ao dicionário: a chamada da `mostrar_colecao` e as linhas provisórias. No sítio delas, deixa uma linha em branco e escreve a primeira versão do menu, com as opções 1 e 0:

   ```python
   opcao = ""
   while opcao != "0":
       # A linha em branco separa cada volta do menu da anterior.
       print()
       opcao = input("1 Ver, 2 Apanhar, 3 Libertar, 0 Sair. Escolhe: ")
       if opcao == "1":
           mostrar_colecao(colecao)
       # O 0 também não é 1, 2 nem 3: sem esta condição, sair dava uma recusa.
       elif opcao != "0":
           print("Essa opção não existe.")
   print("Até à próxima.")
   ```

3. Guarda e corre. Escreve `1`, depois `7` e depois `0`. O que deves ver:

   ```text
   1 Ver, 2 Apanhar, 3 Libertar, 0 Sair. Escolhe: 1
   Pidgey: 12
   Rattata: 30
   Magikarp: 45
   Pikachu: 0
   Eevee: 8
   Total: 95 Pokémon

   1 Ver, 2 Apanhar, 3 Libertar, 0 Sair. Escolhe: 7
   Essa opção não existe.

   1 Ver, 2 Apanhar, 3 Libertar, 0 Sair. Escolhe: 0
   Até à próxima.
   ```

   O menu voltou depois de cada opção, até ao 0. As opções 2 e 3 ainda caem em `Essa opção não existe.`. A `opcao` compara-se com textos, como `"1"`, entre aspas, porque o `input` devolve um texto. Como o programa não o converte, um `x` não dá `ValueError`: cai também em `Essa opção não existe.`.

4. Acrescenta a opção 2, a de apanhar. A seguir à linha `mostrar_colecao(colecao)` do menu, antes do comentário do 0, acrescenta:

   ```python fragment fica dentro do while do menu, a seguir ao ramo da opção 1
       elif opcao == "2":
           pokemon = input("Que Pokémon apanhaste? ")
           texto = input("Quantos (1 a 30)? ")
           while not e_inteiro_entre(texto, MINIMO_POR_VEZ, MAXIMO_POR_VEZ):
               texto = input("Inválido. Escreve um número de 1 a 30: ")
           quantos = int(texto)
           novo_total = depois_de_apanhar(colecao, pokemon, quantos)
           # A função só calcula: é aqui que a coleção muda.
           colecao[pokemon] = novo_total
           print("Apanhado.", pokemon + ":", colecao[pokemon])
   ```

   O `elif` fica na coluna do `if`, com quatro espaços, e o resto do bloco com oito. A validação do número é a do tema 07, com a `e_inteiro_entre`.

5. Guarda e corre. Escreve `2`, `Vulpix`, `doze`, `0`, `31` e `7`, e depois `1` e `0`. O que deves ver, nas linhas da opção 2:

   ```text
   1 Ver, 2 Apanhar, 3 Libertar, 0 Sair. Escolhe: 2
   Que Pokémon apanhaste? Vulpix
   Quantos (1 a 30)? doze
   Inválido. Escreve um número de 1 a 30: 0
   Inválido. Escreve um número de 1 a 30: 31
   Inválido. Escreve um número de 1 a 30: 7
   Apanhado. Vulpix: 7
   ```

   Com a opção 1, o Vulpix aparece em último lugar, com 7, e o total passa a 102. Escreve cada nome sempre igual. Com `vulpix`, em minúsculas, a chave é outra, e a coleção fica com dois.

6. Acrescenta a opção 3, a de libertar. A seguir à última linha da opção 2, antes do comentário do 0:

   ```python fragment fica dentro do while do menu, a seguir ao ramo da opção 2
       elif opcao == "3":
           pokemon = input("Que Pokémon queres libertar? ")
           texto = input("Quantos (1 a 30)? ")
           while not e_inteiro_entre(texto, MINIMO_POR_VEZ, MAXIMO_POR_VEZ):
               texto = input("Inválido. Escreve um número de 1 a 30: ")
           quantos = int(texto)
           if pode_libertar(colecao, pokemon, quantos):
               colecao[pokemon] -= quantos
               print("Libertado.", pokemon + ":", colecao[pokemon])
           else:
               print("Recusado: não tens", quantos, pokemon + ".")
   ```

7. Guarda e corre com os casos desta tabela, cada linha numa volta do menu, e compara a última linha de cada um. No fim, escreve `1` e `0`:

   | O que escreves | O que deves ver no fim |
   | --- | --- |
   | `3`, `Pikachu`, `5` | `Recusado: não tens 5 Pikachu.` |
   | `3`, `Onix`, `1` | `Recusado: não tens 1 Onix.` |
   | `3`, `Rattata`, `30` | `Libertado. Rattata: 0` |

   Com a opção 1, o Rattata aparece com 0, e o total passa a 65 Pokémon. O Pikachu tinha 0, e o Onix não existe: os dois pedidos foram recusados, e a coleção não mudou.

### Paragem 7

O menu faz as quatro opções e recusa a opção 7. Os requisitos do plano já estão todos feitos, menos as caixas, na linha do total.

## Fase 8: Usar o que o Python já tem, com `import`

Escreves a função das caixas com o `math.ceil`, do módulo `math`, que se traz para o programa com o `import`. Rever: [Usar o que o Python já tem, com `import`](../08-decompor-e-documentar.md#usar-o-que-o-python-já-tem-com-import).

1. Escreve a constante das caixas. Nas constantes, por cima das três linhas que acabam em `MAXIMO_POR_VEZ = 30`, acrescenta:

   ```python
   # Cada caixa leva 30 Pokémon, de qualquer espécie.
   POKEMON_POR_CAIXA = 30
   ```

2. Escreve a função entre a `total_da_colecao` e a `mostrar_colecao`, com duas linhas em branco de cada lado:

   ```python
   def caixas_precisas(total):
       """Devolve quantas caixas são precisas para guardar os Pokémon.

       Recebe o total de Pokémon, um inteiro igual ou maior do que zero.
       Devolve um inteiro: o total a dividir por POKEMON_POR_CAIXA, arredondado
       para cima, porque uma caixa com poucos Pokémon também conta.
       """
       return math.ceil(total / POKEMON_POR_CAIXA)
   ```

3. Acrescenta as linhas de teste, a seguir às desligadas:

   ```python
   print(caixas_precisas(0), "esperado: 0")
   print(caixas_precisas(1), "esperado: 1")
   print(caixas_precisas(30), "esperado: 1")
   print(caixas_precisas(31), "esperado: 2")
   print(caixas_precisas(95), "esperado: 4")
   ```

   O 30 e o 31 são a fronteira de uma caixa cheia. Guarda e corre. O que deves ver:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\colecao.py", line 148, in <module>
       print(caixas_precisas(0), "esperado: 0")
             ~~~~~~~~~~~~~~~^^^
     File "C:\Users\aluno\Documents\lp-python\colecao.py", line 117, in caixas_precisas
       return math.ceil(total / POKEMON_POR_CAIXA)
              ^^^^
   NameError: name 'math' is not defined. Did you forget to import 'math'?
   ```

   O Python não conhece o nome `math`. O módulo existe, mas ainda não foi trazido para o programa. A mensagem pergunta se te esqueceste do `import`.

4. Escreve o `import`. A seguir à última linha do contrato, e antes do comentário das caixas, acrescenta esta linha, com uma linha em branco antes e outra depois:

   ```python
   import math
   ```

   Guarda e corre. O que deves ver no início: as cinco linhas de teste, todas certas, de `0 esperado: 0` a `4 esperado: 4`. Escreve `0` para sair, e desliga as cinco linhas.

5. Põe as caixas na linha do total. Na `mostrar_colecao`, troca a última linha, a do `print("Total:"...`, por estas duas:

   ```python fragment fica dentro da função mostrar_colecao, no lugar da última linha
       total = total_da_colecao(colecao)
       print("Total:", total, "Pokémon, em", caixas_precisas(total), "caixas")
   ```

   Na docstring, troca o fim da última frase, `e uma linha com o total.`, por `e uma linha com o total e as caixas.`.

6. Guarda e corre. Escreve `1` e `0`. O que deves ver, na linha do total: `Total: 95 Pokémon, em 4 caixas`. Os 95 Pokémon não cabem em 3 caixas de 30, e o `math.ceil` arredondou 3,17 para cima, para 4. O `int(95 / 30)` não servia, porque corta a parte decimal e dava 3.

### Paragem 8

O programa faz tudo o que o enunciado pede. O ficheiro `colecao.py` completo, como deve estar no fim:

```python
# colecao.py: a tua coleção de Pokémon.
# Mostra a coleção e regista os que apanhas e os que libertas, num menu.

# Plano: cada requisito, a função que o faz e o teste que o confirma.
# 1. Ver a coleção: mostrar_colecao(colecao), que usa
#    total_da_colecao(colecao) e caixas_precisas(total).
#    Teste: total_da_colecao({"Pikachu": 7}) dá 7; caixas_precisas(31)
#    dá 2; a opção 1 mostra a coleção do enunciado.
# 2. Apanhar: depois_de_apanhar(colecao, pokemon, quantos), e a parte
#    principal guarda o valor. Teste: depois_de_apanhar({"Pikachu": 5},
#    "Vulpix", 7) dá 7; a opção 2 com Vulpix e 7 deixa-te com 7.
# 3. Libertar: pode_libertar(colecao, pokemon, quantos), e a parte
#    principal tira-os. Teste: pode_libertar({"Pikachu": 5}, "Pikachu", 5)
#    dá True; a opção 3 com Rattata e 30 deixa-te com 0.
# 4. Sair: a parte principal. Teste: a opção 0 acaba o programa.
# 5. Recusar outra opção: a parte principal. Teste: a opção 7 é recusada.
# 6. Recusar um número que não seja de 1 a 30: e_inteiro_entre(texto,
#    minimo, maximo), do tema 07. Teste: e_inteiro_entre("31", 1, 30) dá
#    False; e_inteiro_entre("doze", 1, 30) dá False.
# 7. Recusar libertar um Pokémon que não tens, ou mais do que os que tens:
#    pode_libertar. Teste: pode_libertar({"Pikachu": 5}, "Onix", 1) dá
#    False; pode_libertar({"Pikachu": 5}, "Pikachu", 6) dá False.

# Contrato de dados
# colecao: um dicionário. A chave é o nome do Pokémon, um texto, e o valor
#   é quantos tens dele, um inteiro igual ou maior do que zero. Cada
#   Pokémon aparece uma só vez, porque as chaves não se repetem.
# De cada vez, apanhas ou libertas de 1 a 30 Pokémon.
# O programa não guarda dados de pessoas.

import math

# Cada caixa leva 30 Pokémon, de qualquer espécie.
POKEMON_POR_CAIXA = 30
# De cada vez, apanhas ou libertas de 1 a 30 Pokémon.
MINIMO_POR_VEZ = 1
MAXIMO_POR_VEZ = 30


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


def depois_de_apanhar(colecao, pokemon, quantos):
    """Devolve com quantos ficas de um Pokémon, depois de apanhares mais.

    Recebe a coleção, um dicionário com o nome de cada Pokémon como chave
    e quantos tens como valor, o nome do Pokémon, um texto, e quantos
    apanhaste, um inteiro. Devolve um inteiro: os que já tinhas mais os que
    apanhaste, ou só os que apanhaste, se o Pokémon ainda não estiver na
    coleção. Não muda a coleção.
    """
    # Sem esta pergunta, um Pokémon novo dava KeyError.
    if pokemon in colecao:
        return colecao[pokemon] + quantos
    return quantos


def pode_libertar(colecao, pokemon, quantos):
    """Diz se podes libertar alguns Pokémon da coleção.

    Recebe a coleção, um dicionário com o nome de cada Pokémon como chave
    e quantos tens como valor, o nome do Pokémon, um texto, e quantos
    queres libertar, um inteiro. Devolve True se o Pokémon estiver na
    coleção e tiveres esses ou mais, e False se não estiver ou se não
    tiveres que cheguem.
    """
    if pokemon in colecao:
        return colecao[pokemon] >= quantos
    # Só se chega aqui se o Pokémon não estiver na coleção.
    return False


def total_da_colecao(colecao):
    """Devolve quantos Pokémon há na coleção, ao todo.

    Recebe a coleção, um dicionário com o nome de cada Pokémon como chave
    e quantos tens, um inteiro, como valor. Devolve um inteiro: a soma, ou
    0 se a coleção estiver vazia.
    """
    total = 0
    # O for percorre as chaves, e colecao[pokemon] dá o valor de cada uma.
    for pokemon in colecao:
        total += colecao[pokemon]
    return total


def caixas_precisas(total):
    """Devolve quantas caixas são precisas para guardar os Pokémon.

    Recebe o total de Pokémon, um inteiro igual ou maior do que zero.
    Devolve um inteiro: o total a dividir por POKEMON_POR_CAIXA, arredondado
    para cima, porque uma caixa com poucos Pokémon também conta.
    """
    return math.ceil(total / POKEMON_POR_CAIXA)


def mostrar_colecao(colecao):
    """Escreve a coleção, um Pokémon por linha, e o total.

    Recebe a coleção, um dicionário com o nome de cada Pokémon como chave
    e quantos tens, um inteiro, como valor. Não devolve nada: escreve uma
    linha por Pokémon e uma linha com o total e as caixas.
    """
    for pokemon in colecao:
        print(pokemon + ":", colecao[pokemon])
    total = total_da_colecao(colecao)
    print("Total:", total, "Pokémon, em", caixas_precisas(total), "caixas")


# Testes das funções sozinhas: o valor devolvido e o que se esperava.
# print(e_inteiro_entre("0", 1, 30), "esperado: False")
# print(e_inteiro_entre("1", 1, 30), "esperado: True")
# print(e_inteiro_entre("30", 1, 30), "esperado: True")
# print(e_inteiro_entre("31", 1, 30), "esperado: False")
# print(e_inteiro_entre("doze", 1, 30), "esperado: False")
# print(depois_de_apanhar({"Pikachu": 5}, "Pikachu", 20), "esperado: 25")
# print(depois_de_apanhar({"Pikachu": 5}, "Vulpix", 7), "esperado: 7")
# print(depois_de_apanhar({}, "Vulpix", 7), "esperado: 7")
# print(pode_libertar({"Pikachu": 5}, "Pikachu", 3), "esperado: True")
# print(pode_libertar({"Pikachu": 5}, "Pikachu", 5), "esperado: True")
# print(pode_libertar({"Pikachu": 5}, "Pikachu", 6), "esperado: False")
# print(pode_libertar({"Pikachu": 5}, "Onix", 1), "esperado: False")
# print(total_da_colecao({}), "esperado: 0")
# print(total_da_colecao({"Pikachu": 7}), "esperado: 7")
# print(total_da_colecao({"Pidgey": 12, "Magikarp": 45}), "esperado: 57")
# print(caixas_precisas(0), "esperado: 0")
# print(caixas_precisas(1), "esperado: 1")
# print(caixas_precisas(30), "esperado: 1")
# print(caixas_precisas(31), "esperado: 2")
# print(caixas_precisas(95), "esperado: 4")


# A parte principal: o menu repete-se até se escolher 0.
colecao = {
    "Pidgey": 12,
    "Rattata": 30,
    "Magikarp": 45,
    "Pikachu": 0,
    "Eevee": 8,
}

opcao = ""
while opcao != "0":
    # A linha em branco separa cada volta do menu da anterior.
    print()
    opcao = input("1 Ver, 2 Apanhar, 3 Libertar, 0 Sair. Escolhe: ")
    if opcao == "1":
        mostrar_colecao(colecao)
    elif opcao == "2":
        pokemon = input("Que Pokémon apanhaste? ")
        texto = input("Quantos (1 a 30)? ")
        while not e_inteiro_entre(texto, MINIMO_POR_VEZ, MAXIMO_POR_VEZ):
            texto = input("Inválido. Escreve um número de 1 a 30: ")
        quantos = int(texto)
        novo_total = depois_de_apanhar(colecao, pokemon, quantos)
        # A função só calcula: é aqui que a coleção muda.
        colecao[pokemon] = novo_total
        print("Apanhado.", pokemon + ":", colecao[pokemon])
    elif opcao == "3":
        pokemon = input("Que Pokémon queres libertar? ")
        texto = input("Quantos (1 a 30)? ")
        while not e_inteiro_entre(texto, MINIMO_POR_VEZ, MAXIMO_POR_VEZ):
            texto = input("Inválido. Escreve um número de 1 a 30: ")
        quantos = int(texto)
        if pode_libertar(colecao, pokemon, quantos):
            colecao[pokemon] -= quantos
            print("Libertado.", pokemon + ":", colecao[pokemon])
        else:
            print("Recusado: não tens", quantos, pokemon + ".")
    # O 0 também não é 1, 2 nem 3: sem esta condição, sair dava uma recusa.
    elif opcao != "0":
        print("Essa opção não existe.")
print("Até à próxima.")
```

O topo diz o que o programa faz e guarda, e o `import` e as constantes vêm logo a seguir. Depois vêm as funções, cada uma com a sua docstring, e as que calculam têm as suas linhas de teste. A parte principal é o menu, que lê, valida e chama as funções.

## Fase 9: Ler a documentação de uma função

Lês na consola do Python a documentação do `math.ceil` e, no editor, a das tuas funções. Rever: [Ler a documentação de uma função](../08-decompor-e-documentar.md#ler-a-documentação-de-uma-função).

1. Entra na consola do Python. O que deves ver: a versão do Python e, por baixo, o sinal `>>>`.

2. Traz o módulo e pede a documentação do `ceil`. Escreve uma linha de cada vez:

   ```python
   import math
   help(math.ceil)
   ```

   O que deves ver:

   ```text
   Help on built-in function ceil in module math:

   ceil(x, /)
       Return the ceiling of x as an Integral.

       This is the smallest integer >= x.
   ```

   A documentação diz que o `ceil` recebe um número, o `x`, e devolve o menor inteiro igual ou maior do que ele. Se no fundo aparecer `(END)` ou `:`, carrega em q para voltar ao `>>>`.

3. Confirma o que leste. Antes de correres, prevê o que dá `math.ceil(2.0)`. Escreve na consola:

   ```python
   math.ceil(95 / 30)
   math.ceil(2.0)
   ```

   O que deves ver: `4` e `2`. O 2.0 já é um número inteiro, e por isso o `ceil` não sobe.

4. Sai da consola com `exit()`. O que deves ver: o caminho da pasta outra vez, sem o `>>>`.

5. Vê a documentação no editor. Na função `caixas_precisas`, passa o rato por cima da palavra `ceil`, sem clicar. O que deves ver: uma caixa com o cabeçalho do `ceil` e a mesma frase em inglês. Depois, na parte principal, passa o rato por cima de `pode_libertar`. O que deves ver: o cabeçalho da função e a tua docstring. Quem usar a tua função lê isto, e não o corpo. Por isso, a docstring diz o que a função recebe e devolve.

### Paragem 9

Sabes ler a documentação de uma função na consola, com o `help`, e no editor, com o rato.

## Se alguma coisa falhar

1. Guardaste as alterações? Só corre o que está guardado.
2. O terminal está na pasta certa? O caminho escrito antes do `>` ou do `%` tem de acabar em `lp-python`.
3. Estás a correr o `colecao.py`, e não um programa de outro laboratório?
4. Esqueceste-te de como se cria o `colecao.py`? Vê a [fase 1 do laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#fase-1-correr-um-programa).
5. A tua mensagem tem outras palavras, ou não tem os sinais por baixo da linha? Noutras versões do Python, o nome do erro é o mesmo. Se o número da linha for outro, procura a linha pelo texto que a mensagem mostra.

### `SyntaxError: invalid syntax. Perhaps you forgot a comma?`

Falta a vírgula no fim de uma linha do dicionário. Cada Pokémon, menos o último, acaba com uma vírgula.

### `SyntaxError: '{' was never closed`

Falta a chaveta que fecha o dicionário, `}`, sozinha na linha a seguir ao último Pokémon.

### `KeyError` com o nome de um Pokémon

Usaste `colecao[...]` com uma chave que o dicionário não tem. Confirma o nome, letra a letra: `pikachu`, com minúscula, não é a chave `Pikachu`. Nas funções, a pergunta com `in` vem antes de ler a chave.

### `NameError: name 'math' is not defined`

Falta a linha `import math`, ou está mais abaixo do que as linhas de teste ou o menu, que chamam a função. Fica no topo, depois do contrato e antes das constantes.

### O menu diz sempre `Essa opção não existe.`

As opções comparam-se com textos: `opcao == "1"`, entre aspas. Com `opcao == 1`, sem aspas, a comparação dá sempre `False`, porque o `input` devolve um texto.

### O menu não acaba com o 0

A condição do `while` tem de ser `opcao != "0"`, com o 0 entre aspas. Se precisares de o parar, clica no terminal e carrega em Ctrl+C.

### Aparecem linhas com `esperado` antes do menu

Ficou uma linha de teste ligada. Desliga as linhas que têm `esperado`. Rever: [Testar cada função sozinha](../06-funcoes-e-procedimentos.md#testar-cada-função-sozinha).

### A consola mostra `>>>`, e o `python colecao.py` dá `SyntaxError`

Estás dentro da consola do Python. Sai com `exit()` e escreve o comando outra vez. A consola explica-se na [fase 2 do laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#fase-2-a-consola-do-python).

## Desafios

1. Abaixo do objetivo. O objetivo é ter 10 de cada. Acrescenta a opção 4, que escreve os Pokémon de que tens menos de 10, um por linha, ou `Já tens 10 de cada.`. Escreve uma função `pokemon_abaixo(colecao)`, que devolve a lista dos nomes, com a sua docstring e as suas linhas de teste. Acrescenta a opção ao plano e ao menu. Pista: começa pela linha do plano, com o requisito, a função e o teste.

2. O nome vazio. Na opção 2, um nome vazio, só com Enter, cria um Pokémon sem nome. Acrescenta essa recusa ao plano, com o seu teste, e faz o programa perguntar o nome outra vez enquanto ele estiver vazio. Testa-o com Enter, Enter e `Onix`. Pista: um texto vazio compara-se com `""`.

3. O último. Quando libertas os últimos de um Pokémon e ficas com 0, o programa escreve também `Atenção: ficaste sem nenhum.`. Pista: a pergunta faz-se na parte principal, depois de os tirares da coleção.

## Antes de terminares

- [ ] O `colecao.py` começa pelo plano e pelo contrato de dados.
- [ ] O menu mostra a coleção, regista os que apanhas e os que libertas, recusa o que o enunciado manda recusar e acaba com o 0.
- [ ] Todas as funções têm a sua docstring, e as que o plano testa têm as suas linhas de teste, desligadas com `#`.

![Rodapé](../../imagens/rodape.png)
