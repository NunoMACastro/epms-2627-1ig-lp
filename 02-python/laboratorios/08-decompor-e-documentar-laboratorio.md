![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Decompor e documentar

## O que vais construir

Vais construir o gestor do armazém do jogo de construção, no ficheiro `gestor_armazem.py`. Começas pelo plano, guardas o inventário num dicionário e juntas tudo num menu que regista as entradas e as saídas de material. Parte do ecrã, no fim:

```text
1 Ver, 2 Entrada, 3 Saída, 0 Sair. Escolhe: 2
Que material chegou? ferro
Quantas unidades (1 a 64)? 20
Entrada registada. ferro: 20

1 Ver, 2 Entrada, 3 Saída, 0 Sair. Escolhe: 1
troncos: 12
tábuas: 30
pedra: 45
ferro: 20
carvão: 8
Total: 115 unidades, em 2 baús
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

1. Cria o ficheiro novo. No painel Explorer, passa o rato por cima de `LP-PYTHON`, carrega no ícone `New File...`, escreve `gestor_armazem.py` e carrega em Enter.

2. Escreve as duas primeiras linhas, que dizem o nome e o papel do programa:

   ```python
   # gestor_armazem.py: o gestor do armazém do inventário do jogo de construção.
   # Mostra o inventário e regista as entradas e as saídas de material, num menu.
   ```

3. Guarda e corre:

   ```bash
   python gestor_armazem.py
   ```

   O que deves ver: nada. O terminal volta a mostrar o caminho da pasta, sem nenhuma mensagem. O ficheiro só tem comentários, e por isso não escreve nada. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

## Fase 1: Um requisito, uma função: o plano

Antes de escreveres código, transformas o enunciado num plano: cada requisito, a função que o faz e o teste que o confirma. Rever: [Um requisito, uma função: o plano](../08-decompor-e-documentar.md#um-requisito-uma-função-o-plano).

1. Lê o enunciado do programa que vais construir.

   Queremos um programa para gerir o armazém do jogo de construção. O armazém guarda, para cada material, o nome e as unidades que há. O nome não se repete, e as unidades são um número inteiro igual ou maior do que zero. Cada entrada ou saída leva de 1 a 64 unidades. Cada baú do armazém leva 64 unidades, de qualquer material.

   O armazém começa com 12 troncos, 30 tábuas, 45 de pedra, 0 de ferro e 8 de carvão. O inventário aparece assim:

   ```text
   troncos: 12
   tábuas: 30
   pedra: 45
   ferro: 0
   carvão: 8
   Total: 95 unidades, em 2 baús
   ```

   Deves poder:

   - ver o inventário;
   - registar uma entrada, com o material e as unidades que chegam, e um material que ainda não está no inventário passa a estar;
   - registar uma saída, com o material e as unidades que saem;
   - sair.

   O programa recusa, e nada muda:

   - uma opção que não está no menu;
   - unidades que não sejam um número inteiro de 1 a 64, e pergunta outra vez;
   - a saída de um material que não está no inventário, ou de mais unidades do que as que há.

   São sete requisitos: os quatro de "Deves poder" e os três de "O programa recusa".

2. Escreve o plano. A seguir às duas primeiras linhas, depois de uma linha em branco, acrescenta este comentário:

   ```python
   # Plano: cada requisito, a função que o faz e o teste que o confirma.
   # 1. Ver o inventário: mostrar_inventario(inventario), que usa
   #    total_de_unidades(inventario) e baus_precisos(unidades).
   #    Teste: total_de_unidades({"ferro": 7}) dá 7; baus_precisos(65) dá 2;
   #    a opção 1.
   # 2. Registar uma entrada: quantidade_com_entrada(inventario, material,
   #    unidades). Teste: quantidade_com_entrada({"ferro": 5}, "areia", 7)
   #    dá 7; a opção 2.
   # 3. Registar uma saída: pode_sair(inventario, material, unidades), e a
   #    parte principal tira as unidades. Teste: pode_sair({"ferro": 5},
   #    "ferro", 5) dá True; a opção 3.
   # 4. Sair: a parte principal. Teste: a opção 0.
   # 5. Recusar uma opção que não existe: a parte principal. Teste: a opção 7.
   # 6. Recusar unidades que não sejam de 1 a 64: e_inteiro_entre(texto,
   #    minimo, maximo), do tema 07. Teste: e_inteiro_entre("65", 1, 64) dá
   #    False; e_inteiro_entre("doze", 1, 64) dá False.
   # 7. Recusar a saída de um material que não existe, ou que não chega:
   #    pode_sair. Teste: pode_sair({"ferro": 5}, "vidro", 1) dá False;
   #    pode_sair({"ferro": 5}, "ferro", 6) dá False.
   ```

   Cada requisito tem o seu número, quem o faz e pelo menos um teste. Um teste é uma chamada com o resultado esperado, ou uma opção do menu para experimentar. As funções ainda não existem: o plano diz o nome delas e o que recebem, e são esses nomes que vais usar.

3. O requisito 6 usa uma função que já está feita e testada. A seguir ao plano, depois de uma linha em branco, escreve as constantes dos limites:

   ```python
   # Uma entrada ou uma saída leva de 1 a 64 unidades.
   MINIMO_MOVIMENTO = 1
   MAXIMO_MOVIMENTO = 64
   ```

4. Abre a [Paragem 9 do laboratório 07](07-validar-e-depurar-laboratorio.md#paragem-9) e copia as duas funções, da linha `def e_inteiro(texto):` até à linha `return numero >= minimo and numero <= maximo`. Cola-as a seguir às constantes, com duas linhas em branco antes de cada `def`.

5. Testa a `e_inteiro_entre` com os casos do plano. A seguir às funções, depois de duas linhas em branco, acrescenta:

   ```python
   # Testes das funções sozinhas: o valor devolvido e o que se esperava.
   print(e_inteiro_entre("0", 1, 64), "esperado: False")
   print(e_inteiro_entre("1", 1, 64), "esperado: True")
   print(e_inteiro_entre("64", 1, 64), "esperado: True")
   print(e_inteiro_entre("65", 1, 64), "esperado: False")
   print(e_inteiro_entre("doze", 1, 64), "esperado: False")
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

6. Desliga as linhas de teste. Seleciona as cinco linhas que começam por `print(` e escolhe `Toggle Line Comment`, no menu Edit. Guarda e corre. O que deves ver: nada, como na preparação.

### Paragem 1

O ficheiro tem o plano, as constantes, as duas funções do tema 07 e as suas linhas de teste, desligadas. Corre sem escrever nada.

Pensa antes de continuares: o plano tem sete requisitos. Quantas funções novas vais escrever? A resposta: cinco. Três para o requisito 1, uma para o 2 e a `pode_sair`, que serve o 3 e o 7. Os requisitos 4 e 5 ficam na parte principal, e o 6 usa uma função que já existia.

## Fase 2: Um dicionário guarda cada valor com um nome

Guardas o inventário num dicionário, com o nome de cada material como chave e as unidades como valor. Rever: [Um dicionário guarda cada valor com um nome](../08-decompor-e-documentar.md#um-dicionário-guarda-cada-valor-com-um-nome).

1. Escreve a parte principal. No fim do ficheiro, depois de duas linhas em branco, acrescenta:

   ```python
   # A parte principal: o armazém do jogo.
   inventario = {
       "troncos": 12,
       "tábuas": 30,
       "pedra": 45,
       "ferro": 0,
       "carvão": 8,
   }
   print(inventario)
   print("Tábuas:", inventario["tábuas"])
   ```

   O dicionário ocupa várias linhas, um material por linha, para se ler melhor. A vírgula do fim da última linha não faz mal, e assim todas as linhas ficam iguais.

2. Guarda e corre. O que deves ver:

   ```text
   {'troncos': 12, 'tábuas': 30, 'pedra': 45, 'ferro': 0, 'carvão': 8}
   Tábuas: 30
   ```

   O `print(inventario)` mostra o dicionário inteiro, com as chaves entre aspas simples, porque são textos. O `inventario["tábuas"]` dá o valor dessa chave, 30.

3. Antes de correres, prevê o que escreve esta linha, que acrescentas no fim:

   ```python
   print("Ferro:", inventario["ferro"])
   ```

   Guarda e corre. O que deves ver, na terceira linha: `Ferro: 0`. A chave existe, e o seu valor é 0.

### Paragem 2

O programa escreve o dicionário, as tábuas e o ferro.

Pensa antes de continuares: no `armazem_funcoes.py` do laboratório 06, como saberias as unidades do ferro? A resposta: terias de procurar o índice de `"ferro"` na lista dos nomes e de usar esse índice na lista das quantidades. Com o dicionário, `inventario["ferro"]` chega.

## Fase 3: Mudar e acrescentar valores num dicionário

Mudas as unidades de um material e acrescentas um material novo, com o nome entre parênteses retos e um `=`. Rever: [Mudar e acrescentar valores num dicionário](../08-decompor-e-documentar.md#mudar-e-acrescentar-valores-num-dicionário).

1. No fim do ficheiro, acrescenta estas linhas provisórias, que saem na fase 7:

   ```python
   # Linhas provisórias: uma entrada de ferro e um material novo, a areia.
   inventario["ferro"] += 20
   inventario["areia"] = 7
   print(inventario)
   ```

2. Guarda e corre. O que deves ver, na última linha:

   ```text
   {'troncos': 12, 'tábuas': 30, 'pedra': 45, 'ferro': 20, 'carvão': 8, 'areia': 7}
   ```

   O ferro passou de 0 a 20, no mesmo sítio. A areia não existia, e entrou no fim, com 7.

### Paragem 3

O dicionário muda e cresce, e o programa mostra-o antes e depois.

Pensa antes de continuares: corre outra vez o programa. O ferro começa com 20? A resposta: não, começa outra vez com 0. O dicionário nasce com os valores da parte principal sempre que o programa começa. O que muda fica só na memória, enquanto o programa corre.

## Fase 4: Perguntar se a chave existe, com `in`

Vês o erro de uma chave que não existe e escreves as duas funções do plano que perguntam primeiro, com `in`. Rever: [Perguntar se a chave existe, com `in`](../08-decompor-e-documentar.md#perguntar-se-a-chave-existe-com-in).

1. Provoca um erro de propósito. No fim do ficheiro, acrescenta:

   ```python
   inventario["vidro"] += 3
   ```

   Guarda e corre. O que deves ver, no fim:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\gestor_armazem.py", line 80, in <module>
       inventario["vidro"] += 3
       ~~~~~~~~~~^^^^^^^^^
   KeyError: 'vidro'
   ```

   O `KeyError`, "erro de chave", diz que o dicionário não tem a chave `'vidro'`. O `+=` precisava de ler as unidades do vidro, e não havia. Apaga a linha e guarda.

2. Escreve a função do requisito 2. A seguir à `e_inteiro_entre`, acrescenta esta função. Deixa duas linhas em branco entre a função de cima e esta, e duas entre esta e o que vem a seguir:

   ```python
   def quantidade_com_entrada(inventario, material, unidades):
       """Devolve as unidades que um material fica a ter depois de uma entrada.

       Recebe o inventário, um dicionário com o nome de cada material como
       chave e as unidades como valor, o nome do material, um texto, e as
       unidades que chegam, um inteiro. Devolve um inteiro: as unidades que o
       material já tinha mais as que chegam, ou só as que chegam, se o
       material ainda não estiver no inventário. Não muda o inventário.
       """
       # Sem esta pergunta, um material novo dava KeyError.
       if material in inventario:
           return inventario[material] + unidades
       return unidades
   ```

3. Testa-a. A seguir às linhas de teste desligadas, sem linha em branco, acrescenta:

   ```python
   print(quantidade_com_entrada({"ferro": 5}, "ferro", 20), "esperado: 25")
   print(quantidade_com_entrada({"ferro": 5}, "areia", 7), "esperado: 7")
   print(quantidade_com_entrada({}, "areia", 7), "esperado: 7")
   ```

   Cada linha de teste leva um dicionário pequeno, escrito ali mesmo, em vez do inventário. O último é o dicionário vazio, `{}`. Guarda e corre. O que deves ver no início:

   ```text
   25 esperado: 25
   7 esperado: 7
   7 esperado: 7
   ```

   As três batem certo: o ferro já existia e somou, e a areia não existia e ficou só com as que chegam. Desliga as três linhas.

4. Escreve a função dos requisitos 3 e 7, a seguir à `quantidade_com_entrada`, com duas linhas em branco de cada lado:

   ```python
   def pode_sair(inventario, material, unidades):
       """Diz se uma saída de material se pode fazer.

       Recebe o inventário, um dicionário com o nome de cada material como
       chave e as unidades como valor, o nome do material, um texto, e as
       unidades que saem, um inteiro. Devolve True se o material estiver no
       inventário e tiver essas unidades ou mais, e False se não estiver ou
       se não tiver unidades que cheguem.
       """
       if material in inventario:
           return inventario[material] >= unidades
       # Só se chega aqui se o material não estiver no inventário.
       return False
   ```

5. Testa-a, a seguir às linhas de teste desligadas:

   ```python
   print(pode_sair({"ferro": 5}, "ferro", 3), "esperado: True")
   print(pode_sair({"ferro": 5}, "ferro", 5), "esperado: True")
   print(pode_sair({"ferro": 5}, "ferro", 6), "esperado: False")
   print(pode_sair({"ferro": 5}, "vidro", 1), "esperado: False")
   ```

   O 5 é a fronteira: sair tudo o que há é permitido. Guarda e corre. As quatro linhas do início batem certo. Desliga-as.

6. Usa a função nas linhas provisórias. Troca as quatro linhas provisórias, do comentário ao `print(inventario)`, por estas cinco:

   ```python
   # Linhas provisórias: uma entrada de ferro e outra de vidro, que é novo.
   inventario["ferro"] = quantidade_com_entrada(inventario, "ferro", 20)
   inventario["vidro"] = quantidade_com_entrada(inventario, "vidro", 3)
   print(inventario)
   print("Saem 50 de pedra?", pode_sair(inventario, "pedra", 50))
   ```

   Guarda e corre. O que deves ver, nas duas últimas linhas:

   ```text
   {'troncos': 12, 'tábuas': 30, 'pedra': 45, 'ferro': 20, 'carvão': 8, 'vidro': 3}
   Saem 50 de pedra? False
   ```

   O vidro entrou sem `KeyError`. A função calcula as unidades, e é a parte principal que as guarda no dicionário.

### Paragem 4

As duas funções têm as suas linhas de teste, desligadas, e as linhas provisórias usam-nas sem erro.

Pensa antes de continuares: porque é que a `quantidade_com_entrada` devolve as unidades, em vez de mudar ela o inventário? A resposta: pela regra do tema 06, uma função não muda as variáveis da parte principal. Devolve o valor novo, e a parte principal guarda-o. Assim, também se testa com linhas de teste, com dicionários pequenos.

## Fase 5: Percorrer um dicionário com `for`

Escreves as funções que percorrem o inventário: a que soma as unidades e o procedimento que o escreve. Rever: [Percorrer um dicionário com `for`](../08-decompor-e-documentar.md#percorrer-um-dicionário-com-for).

1. Escreve a função que soma, a seguir à `pode_sair`, com duas linhas em branco de cada lado:

   ```python
   def total_de_unidades(inventario):
       """Devolve a soma das unidades de todos os materiais do inventário.

       Recebe o inventário, um dicionário com o nome de cada material como
       chave e as unidades, inteiros, como valor. Devolve um inteiro: a soma,
       ou 0 se o inventário estiver vazio.
       """
       total = 0
       # O for percorre as chaves, e inventario[material] dá o valor de cada uma.
       for material in inventario:
           total += inventario[material]
       return total
   ```

2. Escreve as linhas de teste dela, por baixo das que estão desligadas:

   ```python
   print(total_de_unidades({}), "esperado: 0")
   print(total_de_unidades({"ferro": 7}), "esperado: 7")
   print(total_de_unidades({"troncos": 12, "pedra": 45}), "esperado: 57")
   ```

   Guarda e corre. O que deves ver no início: `0 esperado: 0`, `7 esperado: 7` e `57 esperado: 57`. O inventário vazio, com um material e com vários, como as listas do tema 05. Desliga as três linhas.

3. Escreve o procedimento que mostra o inventário, a seguir à `total_de_unidades`, com duas linhas em branco de cada lado:

   ```python
   def mostrar_inventario(inventario):
       """Escreve o inventário, um material por linha, e o total.

       Recebe o inventário, um dicionário com o nome de cada material como
       chave e as unidades, inteiros, como valor. Não devolve nada: escreve uma
       linha por material e uma linha com o total de unidades.
       """
       for material in inventario:
           print(material + ":", inventario[material])
       print("Total:", total_de_unidades(inventario), "unidades")
   ```

4. Usa-o na parte principal. Troca as três linhas `print` que estão a seguir ao dicionário, a do inventário, a das tábuas e a do ferro, por uma só:

   ```python
   mostrar_inventario(inventario)
   ```

   Depois, nas linhas provisórias, troca as duas últimas, a do `print(inventario)` e a da pedra, por estas duas:

   ```python
   print()
   mostrar_inventario(inventario)
   ```

5. Guarda e corre. O que deves ver:

   ```text
   troncos: 12
   tábuas: 30
   pedra: 45
   ferro: 0
   carvão: 8
   Total: 95 unidades

   troncos: 12
   tábuas: 30
   pedra: 45
   ferro: 20
   carvão: 8
   vidro: 3
   Total: 118 unidades
   ```

   O inventário aparece quase como o enunciado pede, antes e depois das duas entradas. Os baús chegam na fase 8.

### Paragem 5

O inventário aparece com um material por linha e o total. As funções que calculam têm as linhas de teste desligadas; a `mostrar_inventario` escreve, e testa-se a correr o programa.

Pensa antes de continuares: porque é que o vidro aparece em último lugar? A resposta: o `for` percorre as chaves pela ordem em que entraram no dicionário, e o vidro entrou depois do carvão.

## Fase 6: O contrato de dados diz o que o programa guarda

Escreves, por baixo do plano, o contrato de dados: o que o programa guarda, em que estrutura e com que regras. Rever: [O contrato de dados diz o que o programa guarda](../08-decompor-e-documentar.md#o-contrato-de-dados-diz-o-que-o-programa-guarda).

1. A seguir à última linha do plano, depois de uma linha em branco, acrescenta:

   ```python
   # Contrato de dados
   # inventario: um dicionário. A chave é o nome do material, um texto, e o
   #   valor são as unidades que há, um inteiro igual ou maior do que zero.
   #   Cada material aparece uma só vez, porque as chaves não se repetem.
   # Uma entrada ou uma saída leva de 1 a 64 unidades.
   # O programa não guarda dados de pessoas.
   ```

   Fica uma linha em branco entre o contrato e o comentário das constantes.

2. Guarda e corre. O que deves ver: o mesmo ecrã da fase 5. O contrato é só comentários.

### Paragem 6

O plano e o contrato estão no topo do programa, e o programa escreve o mesmo da fase 5.

Pensa antes de continuares: alguma operação do plano pode deixar as unidades de um material abaixo de zero, contra o contrato? A resposta: não. Uma entrada soma de 1 a 64, e uma saída só se faz quando a `pode_sair` diz que as unidades chegam.

## Fase 7: O menu repete-se até escolheres sair

A parte principal passa a ser um menu: pergunta uma opção, faz o que ela pede e volta a perguntar, até escolheres 0. Rever: [O menu repete-se até escolheres sair](../08-decompor-e-documentar.md#o-menu-repete-se-até-escolheres-sair).

1. Na parte principal, troca o comentário `# A parte principal: o armazém do jogo.` por este:

   ```python
   # A parte principal: o menu repete-se até se escolher 0.
   ```

2. Apaga tudo o que está a seguir ao dicionário: a chamada do `mostrar_inventario` e as linhas provisórias. No sítio delas, deixa uma linha em branco e escreve a primeira versão do menu, com as opções 1 e 0:

   ```python
   opcao = ""
   while opcao != "0":
       # A linha em branco separa cada volta do menu da anterior.
       print()
       opcao = input("1 Ver, 2 Entrada, 3 Saída, 0 Sair. Escolhe: ")
       if opcao == "1":
           mostrar_inventario(inventario)
       # O 0 também não é 1, 2 nem 3: sem esta condição, sair dava uma recusa.
       elif opcao != "0":
           print("Essa opção não existe.")
   print("Até à próxima.")
   ```

3. Guarda e corre. Escreve `1`, depois `7` e depois `0`. O que deves ver:

   ```text
   1 Ver, 2 Entrada, 3 Saída, 0 Sair. Escolhe: 1
   troncos: 12
   tábuas: 30
   pedra: 45
   ferro: 0
   carvão: 8
   Total: 95 unidades

   1 Ver, 2 Entrada, 3 Saída, 0 Sair. Escolhe: 7
   Essa opção não existe.

   1 Ver, 2 Entrada, 3 Saída, 0 Sair. Escolhe: 0
   Até à próxima.
   ```

   O menu voltou depois de cada opção, até ao 0. As opções 2 e 3 ainda caem em `Essa opção não existe.`.

4. Acrescenta a opção 2, a entrada. A seguir à linha `mostrar_inventario(inventario)` do menu, antes do comentário do 0, acrescenta:

   ```python fragment fica dentro do while do menu, a seguir ao ramo da opção 1
       elif opcao == "2":
           material = input("Que material chegou? ")
           texto = input("Quantas unidades (1 a 64)? ")
           while not e_inteiro_entre(texto, MINIMO_MOVIMENTO, MAXIMO_MOVIMENTO):
               texto = input("Inválido. Escreve um número de 1 a 64: ")
           unidades = int(texto)
           nova = quantidade_com_entrada(inventario, material, unidades)
           # A função só calcula: é aqui que o inventário muda.
           inventario[material] = nova
           print("Entrada registada.", material + ":", inventario[material])
   ```

   O `elif` fica na coluna do `if`, com quatro espaços, e o resto do bloco com oito. A validação das unidades é a do tema 07, com a `e_inteiro_entre`.

5. Guarda e corre. Escreve `2`, `areia`, `doze`, `0`, `65` e `7`, e depois `1` e `0`. O que deves ver, nas linhas da entrada:

   ```text
   1 Ver, 2 Entrada, 3 Saída, 0 Sair. Escolhe: 2
   Que material chegou? areia
   Quantas unidades (1 a 64)? doze
   Inválido. Escreve um número de 1 a 64: 0
   Inválido. Escreve um número de 1 a 64: 65
   Inválido. Escreve um número de 1 a 64: 7
   Entrada registada. areia: 7
   ```

   Com a opção 1, a areia aparece em último lugar, com 7, e o total passa a 102.

6. Acrescenta a opção 3, a saída. A seguir à última linha da opção 2, antes do comentário do 0:

   ```python fragment fica dentro do while do menu, a seguir ao ramo da opção 2
       elif opcao == "3":
           material = input("Que material sai? ")
           texto = input("Quantas unidades (1 a 64)? ")
           while not e_inteiro_entre(texto, MINIMO_MOVIMENTO, MAXIMO_MOVIMENTO):
               texto = input("Inválido. Escreve um número de 1 a 64: ")
           unidades = int(texto)
           if pode_sair(inventario, material, unidades):
               inventario[material] -= unidades
               print("Saída registada.", material + ":", inventario[material])
           else:
               print("Saída recusada: não há", unidades, "de", material + ".")
   ```

7. Guarda e corre com os casos desta tabela, cada linha numa volta do menu, e compara a última linha de cada um. No fim, escreve `1` e `0`:

   | O que escreves | O que deves ver no fim |
   | --- | --- |
   | `3`, `ferro`, `5` | `Saída recusada: não há 5 de ferro.` |
   | `3`, `vidro`, `1` | `Saída recusada: não há 1 de vidro.` |
   | `3`, `pedra`, `45` | `Saída registada. pedra: 0` |

   Com a opção 1, a pedra aparece com 0, e o total passa a 50 unidades. O ferro tinha 0, e o vidro não existe: as duas saídas foram recusadas, e o inventário não mudou.

### Paragem 7

O menu faz as quatro opções e recusa a opção 7. Os requisitos do plano já estão todos feitos, menos os baús, na linha do total.

Pensa antes de continuares: porque é que as opções se comparam com `"1"`, entre aspas, e não com `1`? A resposta: o `input` devolve um texto, e o programa não o converte. Assim, uma opção como `x` não dá `ValueError`: cai no `Essa opção não existe.`.

## Fase 8: Usar o que o Python já tem, com `import`

Escreves a função dos baús com o `math.ceil`, do módulo `math`, que se traz para o programa com o `import`. Rever: [Usar o que o Python já tem, com `import`](../08-decompor-e-documentar.md#usar-o-que-o-python-já-tem-com-import).

1. Escreve a constante dos baús. Nas constantes, por cima das três linhas dos movimentos, que acabam em `MAXIMO_MOVIMENTO = 64`, acrescenta:

   ```python
   # Cada baú do armazém leva 64 unidades, de qualquer material.
   UNIDADES_POR_BAU = 64
   ```

2. Escreve a função entre a `total_de_unidades` e a `mostrar_inventario`, com duas linhas em branco de cada lado:

   ```python
   def baus_precisos(unidades):
       """Devolve quantos baús são precisos para guardar as unidades.

       Recebe as unidades, um inteiro igual ou maior do que zero. Devolve um
       inteiro: as unidades a dividir por UNIDADES_POR_BAU, arredondado para
       cima, porque um baú com poucas unidades também ocupa um lugar.
       """
       return math.ceil(unidades / UNIDADES_POR_BAU)
   ```

3. Acrescenta as linhas de teste, a seguir às desligadas:

   ```python
   print(baus_precisos(0), "esperado: 0")
   print(baus_precisos(1), "esperado: 1")
   print(baus_precisos(64), "esperado: 1")
   print(baus_precisos(65), "esperado: 2")
   print(baus_precisos(95), "esperado: 2")
   ```

   O 64 e o 65 são a fronteira de um baú cheio. Guarda e corre. O que deves ver:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\gestor_armazem.py", line 148, in <module>
       print(baus_precisos(0), "esperado: 0")
             ~~~~~~~~~~~~~^^^
     File "C:\Users\aluno\Documents\lp-python\gestor_armazem.py", line 117, in baus_precisos
       return math.ceil(unidades / UNIDADES_POR_BAU)
              ^^^^
   NameError: name 'math' is not defined. Did you forget to import 'math'?
   ```

   O Python não conhece o nome `math`. O módulo existe, mas ainda não foi trazido para o programa. A mensagem pergunta se te esqueceste do `import`.

4. Escreve o `import`. A seguir à última linha do contrato, e antes do comentário dos baús, acrescenta esta linha, com uma linha em branco antes e outra depois:

   ```python
   import math
   ```

   Guarda e corre. O que deves ver no início: as cinco linhas de teste, todas certas, de `0 esperado: 0` a `2 esperado: 2`. Escreve `0` para sair, e desliga as cinco linhas.

5. Põe os baús na linha do total. Na `mostrar_inventario`, troca a última linha, a do `print("Total:"...`, por estas duas:

   ```python fragment fica dentro da função mostrar_inventario, no lugar da última linha
       total = total_de_unidades(inventario)
       print("Total:", total, "unidades, em", baus_precisos(total), "baús")
   ```

   Na docstring, troca o fim da última frase, `e uma linha com o total de unidades.`, por `e uma linha com o total de unidades e os baús.`.

6. Guarda e corre. Escreve `1` e `0`. O que deves ver, na linha do total: `Total: 95 unidades, em 2 baús`. As 95 unidades não cabem num baú de 64, e o `math.ceil` arredondou 1,48 para cima, para 2.

### Paragem 8

O programa faz tudo o que o enunciado pede. O ficheiro `gestor_armazem.py` completo, como deve estar no fim:

```python
# gestor_armazem.py: o gestor do armazém do inventário do jogo de construção.
# Mostra o inventário e regista as entradas e as saídas de material, num menu.

# Plano: cada requisito, a função que o faz e o teste que o confirma.
# 1. Ver o inventário: mostrar_inventario(inventario), que usa
#    total_de_unidades(inventario) e baus_precisos(unidades).
#    Teste: total_de_unidades({"ferro": 7}) dá 7; baus_precisos(65) dá 2;
#    a opção 1.
# 2. Registar uma entrada: quantidade_com_entrada(inventario, material,
#    unidades). Teste: quantidade_com_entrada({"ferro": 5}, "areia", 7)
#    dá 7; a opção 2.
# 3. Registar uma saída: pode_sair(inventario, material, unidades), e a
#    parte principal tira as unidades. Teste: pode_sair({"ferro": 5},
#    "ferro", 5) dá True; a opção 3.
# 4. Sair: a parte principal. Teste: a opção 0.
# 5. Recusar uma opção que não existe: a parte principal. Teste: a opção 7.
# 6. Recusar unidades que não sejam de 1 a 64: e_inteiro_entre(texto,
#    minimo, maximo), do tema 07. Teste: e_inteiro_entre("65", 1, 64) dá
#    False; e_inteiro_entre("doze", 1, 64) dá False.
# 7. Recusar a saída de um material que não existe, ou que não chega:
#    pode_sair. Teste: pode_sair({"ferro": 5}, "vidro", 1) dá False;
#    pode_sair({"ferro": 5}, "ferro", 6) dá False.

# Contrato de dados
# inventario: um dicionário. A chave é o nome do material, um texto, e o
#   valor são as unidades que há, um inteiro igual ou maior do que zero.
#   Cada material aparece uma só vez, porque as chaves não se repetem.
# Uma entrada ou uma saída leva de 1 a 64 unidades.
# O programa não guarda dados de pessoas.

import math

# Cada baú do armazém leva 64 unidades, de qualquer material.
UNIDADES_POR_BAU = 64
# Uma entrada ou uma saída leva de 1 a 64 unidades.
MINIMO_MOVIMENTO = 1
MAXIMO_MOVIMENTO = 64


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


def quantidade_com_entrada(inventario, material, unidades):
    """Devolve as unidades que um material fica a ter depois de uma entrada.

    Recebe o inventário, um dicionário com o nome de cada material como
    chave e as unidades como valor, o nome do material, um texto, e as
    unidades que chegam, um inteiro. Devolve um inteiro: as unidades que o
    material já tinha mais as que chegam, ou só as que chegam, se o
    material ainda não estiver no inventário. Não muda o inventário.
    """
    # Sem esta pergunta, um material novo dava KeyError.
    if material in inventario:
        return inventario[material] + unidades
    return unidades


def pode_sair(inventario, material, unidades):
    """Diz se uma saída de material se pode fazer.

    Recebe o inventário, um dicionário com o nome de cada material como
    chave e as unidades como valor, o nome do material, um texto, e as
    unidades que saem, um inteiro. Devolve True se o material estiver no
    inventário e tiver essas unidades ou mais, e False se não estiver ou
    se não tiver unidades que cheguem.
    """
    if material in inventario:
        return inventario[material] >= unidades
    # Só se chega aqui se o material não estiver no inventário.
    return False


def total_de_unidades(inventario):
    """Devolve a soma das unidades de todos os materiais do inventário.

    Recebe o inventário, um dicionário com o nome de cada material como
    chave e as unidades, inteiros, como valor. Devolve um inteiro: a soma,
    ou 0 se o inventário estiver vazio.
    """
    total = 0
    # O for percorre as chaves, e inventario[material] dá o valor de cada uma.
    for material in inventario:
        total += inventario[material]
    return total


def baus_precisos(unidades):
    """Devolve quantos baús são precisos para guardar as unidades.

    Recebe as unidades, um inteiro igual ou maior do que zero. Devolve um
    inteiro: as unidades a dividir por UNIDADES_POR_BAU, arredondado para
    cima, porque um baú com poucas unidades também ocupa um lugar.
    """
    return math.ceil(unidades / UNIDADES_POR_BAU)


def mostrar_inventario(inventario):
    """Escreve o inventário, um material por linha, e o total.

    Recebe o inventário, um dicionário com o nome de cada material como
    chave e as unidades, inteiros, como valor. Não devolve nada: escreve uma
    linha por material e uma linha com o total de unidades e os baús.
    """
    for material in inventario:
        print(material + ":", inventario[material])
    total = total_de_unidades(inventario)
    print("Total:", total, "unidades, em", baus_precisos(total), "baús")


# Testes das funções sozinhas: o valor devolvido e o que se esperava.
# print(e_inteiro_entre("0", 1, 64), "esperado: False")
# print(e_inteiro_entre("1", 1, 64), "esperado: True")
# print(e_inteiro_entre("64", 1, 64), "esperado: True")
# print(e_inteiro_entre("65", 1, 64), "esperado: False")
# print(e_inteiro_entre("doze", 1, 64), "esperado: False")
# print(quantidade_com_entrada({"ferro": 5}, "ferro", 20), "esperado: 25")
# print(quantidade_com_entrada({"ferro": 5}, "areia", 7), "esperado: 7")
# print(quantidade_com_entrada({}, "areia", 7), "esperado: 7")
# print(pode_sair({"ferro": 5}, "ferro", 3), "esperado: True")
# print(pode_sair({"ferro": 5}, "ferro", 5), "esperado: True")
# print(pode_sair({"ferro": 5}, "ferro", 6), "esperado: False")
# print(pode_sair({"ferro": 5}, "vidro", 1), "esperado: False")
# print(total_de_unidades({}), "esperado: 0")
# print(total_de_unidades({"ferro": 7}), "esperado: 7")
# print(total_de_unidades({"troncos": 12, "pedra": 45}), "esperado: 57")
# print(baus_precisos(0), "esperado: 0")
# print(baus_precisos(1), "esperado: 1")
# print(baus_precisos(64), "esperado: 1")
# print(baus_precisos(65), "esperado: 2")
# print(baus_precisos(95), "esperado: 2")


# A parte principal: o menu repete-se até se escolher 0.
inventario = {
    "troncos": 12,
    "tábuas": 30,
    "pedra": 45,
    "ferro": 0,
    "carvão": 8,
}

opcao = ""
while opcao != "0":
    # A linha em branco separa cada volta do menu da anterior.
    print()
    opcao = input("1 Ver, 2 Entrada, 3 Saída, 0 Sair. Escolhe: ")
    if opcao == "1":
        mostrar_inventario(inventario)
    elif opcao == "2":
        material = input("Que material chegou? ")
        texto = input("Quantas unidades (1 a 64)? ")
        while not e_inteiro_entre(texto, MINIMO_MOVIMENTO, MAXIMO_MOVIMENTO):
            texto = input("Inválido. Escreve um número de 1 a 64: ")
        unidades = int(texto)
        nova = quantidade_com_entrada(inventario, material, unidades)
        # A função só calcula: é aqui que o inventário muda.
        inventario[material] = nova
        print("Entrada registada.", material + ":", inventario[material])
    elif opcao == "3":
        material = input("Que material sai? ")
        texto = input("Quantas unidades (1 a 64)? ")
        while not e_inteiro_entre(texto, MINIMO_MOVIMENTO, MAXIMO_MOVIMENTO):
            texto = input("Inválido. Escreve um número de 1 a 64: ")
        unidades = int(texto)
        if pode_sair(inventario, material, unidades):
            inventario[material] -= unidades
            print("Saída registada.", material + ":", inventario[material])
        else:
            print("Saída recusada: não há", unidades, "de", material + ".")
    # O 0 também não é 1, 2 nem 3: sem esta condição, sair dava uma recusa.
    elif opcao != "0":
        print("Essa opção não existe.")
print("Até à próxima.")
```

O topo diz o que o programa faz e guarda, e o `import` e as constantes vêm logo a seguir. Depois vêm as funções, cada uma com a sua docstring, e as que calculam têm as suas linhas de teste. A parte principal é o menu, que lê, valida e chama as funções.

Pensa antes de continuares: o `int(95 / 64)` não servia para os baús? A resposta: não. Dava 1, porque o `int` corta a parte decimal, e 95 unidades precisam de 2 baús. O `math.ceil` arredonda para cima.

## Fase 9: Ler a documentação de uma função

Lês na consola do Python a documentação do `math.ceil` e, no editor, a das tuas funções. Rever: [Ler a documentação de uma função](../08-decompor-e-documentar.md#ler-a-documentação-de-uma-função).

1. Abre a consola do Python: no terminal, escreve só `python`. O que deves ver: a versão do Python e, por baixo, o sinal `>>>`.

2. Traz o módulo e pede a documentação do `ceil`. Escreve uma linha de cada vez, e carrega em Enter depois de cada uma:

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
   math.ceil(95 / 64)
   math.ceil(2.0)
   ```

   O que deves ver: `2` e `2`. O 2.0 já é um número inteiro, e por isso o `ceil` não sobe.

4. Sai da consola com `exit()`. O que deves ver: o caminho da pasta outra vez, sem o `>>>`.

5. Vê a documentação no editor. Na função `baus_precisos`, passa o rato por cima da palavra `ceil`, sem clicar. O que deves ver: uma caixa com o cabeçalho do `ceil` e a mesma frase em inglês. Depois, na parte principal, passa o rato por cima de `pode_sair`. O que deves ver: o cabeçalho da função e a tua docstring.

### Paragem 9

Sabes ler a documentação de uma função na consola, com o `help`, e no editor, com o rato.

Pensa antes de terminares: o que aparece quando passas o rato por cima de `pode_sair`? A resposta: o cabeçalho e a docstring que escreveste. Quem usar a tua função lê isso, e não o corpo. Por isso, a docstring diz o que a função recebe e devolve.

## Se alguma coisa falhar

1. Guardaste as alterações? Só corre o que está guardado.
2. O terminal está na pasta certa? O caminho escrito antes do `>` ou do `%` tem de acabar em `lp-python`.
3. Estás a correr o `gestor_armazem.py`, e não um programa de outro laboratório?
4. A tua mensagem tem outras palavras, ou não tem os sinais por baixo da linha? Noutras versões do Python, o nome do erro é o mesmo. Se o número da linha for outro, procura a linha pelo texto que a mensagem mostra.

### `SyntaxError: invalid syntax. Perhaps you forgot a comma?`

Falta a vírgula no fim de uma linha do dicionário. Cada material, menos o último, acaba com uma vírgula.

### `SyntaxError: '{' was never closed`

Falta a chaveta que fecha o dicionário, `}`, sozinha na linha a seguir ao último material.

### `KeyError` com o nome de um material

Usaste `inventario[...]` com uma chave que o dicionário não tem. Confirma o nome, com as mesmas letras e os mesmos acentos: `Ferro`, com maiúscula, não é a chave `ferro`. Nas funções, a pergunta com `in` vem antes de ler a chave.

### `NameError: name 'math' is not defined`

Falta a linha `import math`, ou está mais abaixo do que as linhas de teste ou o menu, que chamam a função. Fica no topo, depois do contrato e antes das constantes.

### O menu diz sempre `Essa opção não existe.`

As opções comparam-se com textos: `opcao == "1"`, entre aspas. Com `opcao == 1`, sem aspas, a comparação dá sempre `False`, porque o `input` devolve um texto.

### O menu não acaba com o 0

A condição do `while` tem de ser `opcao != "0"`, com o 0 entre aspas. Se precisares de o parar, clica no terminal e carrega em Ctrl+C.

### Aparecem linhas com `esperado` antes do menu

Ficou uma linha de teste ligada. Desliga-a: seleciona as linhas com `esperado` e escolhe `Toggle Line Comment`, no menu Edit.

### A consola mostra `>>>`, e o `python gestor_armazem.py` dá `SyntaxError`

Estás dentro da consola do Python. Sai com `exit()` e escreve o comando outra vez.

## Desafios

1. Os materiais a encomendar. Acrescenta a opção 4, que escreve os materiais com menos de 10 unidades, um por linha, ou `Nada para encomendar.`. Escreve uma função `materiais_a_encomendar(inventario)`, que devolve a lista dos nomes, com a sua docstring e as suas linhas de teste. Acrescenta a opção ao plano e ao menu. Pista: começa pela linha do plano, com o requisito, a função e o teste.

2. O nome vazio. Uma entrada com o nome vazio, só com Enter, cria um material sem nome. Acrescenta essa recusa ao enunciado e ao plano, e faz o programa perguntar o nome outra vez enquanto ele estiver vazio. Testa-o com Enter, Enter e `vidro`. Pista: um texto vazio compara-se com `""`.

3. O material esgotado. Depois de uma saída que deixa um material com 0 unidades, o programa escreve também `Atenção: o material ficou esgotado.`. Pista: a pergunta faz-se na parte principal, depois de tirar as unidades.

## Antes de terminares

- [ ] O `gestor_armazem.py` começa pelo plano e pelo contrato de dados.
- [ ] O menu mostra o inventário, regista entradas e saídas, recusa o que o enunciado manda recusar e acaba com o 0.
- [ ] Todas as funções têm a sua docstring, e as que o plano testa têm as suas linhas de teste, desligadas com `#`.

![Rodapé](../../imagens/rodape.png)
