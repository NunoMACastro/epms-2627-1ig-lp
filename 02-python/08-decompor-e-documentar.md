![Cabeçalho](../imagens/cabecalho.png)

# Decompor e documentar

Neste guia, planeias um programa antes de o escreveres: cada requisito passa a uma função e a um teste. Guardas os dados num dicionário e juntas as funções num menu. Usas também funções que o Python já traz, com `import`, e lês a documentação delas.

Usa a decomposição da algoritmia, as linhas de teste do tema 06, a validação do tema 07 e o `in` das listas. Rever: [Decompor um problema em subproblemas](../01-algoritmos/01-do-problema-ao-algoritmo.md#decompor-um-problema-em-subproblemas), [Testar cada função sozinha](06-funcoes-e-procedimentos.md#testar-cada-função-sozinha), [Primeiro o número, depois o intervalo](07-validar-e-depurar.md#primeiro-o-número-depois-o-intervalo) e [As funções prontas: `sum`, `max`, `min` e `in`](05-ciclo-for-e-listas-simples.md#as-funções-prontas-sum-max-min-e-in). Para praticar: [laboratório](laboratorios/08-decompor-e-documentar-laboratorio.md) e [ficha de exercícios](exercicios/08-decompor-e-documentar-exercicios.md).

## Neste guia

1. [Um requisito, uma função: o plano](#um-requisito-uma-função-o-plano)
2. [Um dicionário guarda cada valor com um nome](#um-dicionário-guarda-cada-valor-com-um-nome)
3. [Mudar e acrescentar valores num dicionário](#mudar-e-acrescentar-valores-num-dicionário)
4. [Perguntar se a chave existe, com `in`](#perguntar-se-a-chave-existe-com-in)
5. [Percorrer um dicionário com `for`](#percorrer-um-dicionário-com-for)
6. [O contrato de dados diz o que o programa guarda](#o-contrato-de-dados-diz-o-que-o-programa-guarda)
7. [O menu repete-se até escolheres sair](#o-menu-repete-se-até-escolheres-sair)
8. [Usar o que o Python já tem, com `import`](#usar-o-que-o-python-já-tem-com-import)
9. [Ler a documentação de uma função](#ler-a-documentação-de-uma-função)
10. [Exemplo guiado: a caderneta de cromos](#exemplo-guiado-a-caderneta-de-cromos)

## Um requisito, uma função: o plano

Um programa com cinco coisas para fazer, escrito de cima para baixo, fica um bloco comprido. Quando falha, não sabes por onde começar a procurar, e não há nada que se teste sozinho. Na algoritmia, um problema grande partia-se em subproblemas. Em Python, cada subproblema passa a uma função.

Um **requisito** é uma coisa que o programa tem de fazer ou de recusar. Os requisitos estão no enunciado: cada linha de "Deves poder" e de "O programa recusa" é um. O **plano** liga cada requisito à função que o faz e a pelo menos um teste que o confirma. Escreve-se antes do código.

A bancada dos laboratórios 03 e 07 já é tua conhecida. O enunciado dela, com os requisitos numerados, é este:

A bancada tem 24 tábuas, e cada baú gasta 8. Deves poder:

1. pedir de 1 a 5 baús;
2. construir os baús, se as tábuas chegarem, e ver as tábuas que ficam.

O programa recusa:

3. um pedido que não seja um número de 1 a 5, e pergunta outra vez;
4. um pedido para o qual as tábuas não chegam, e diz quantas faltam.

Para cada requisito, decide-se quem o faz. Uma conta ou uma pergunta que se pode testar passa a uma função que devolve. Ler do teclado e escrever no ecrã ficam na parte principal, como no tema 06. O plano da bancada fica assim:

| Requisito | Quem o faz | Teste |
| --- | --- | --- |
| 1. Pedir de 1 a 5 baús | A parte principal, com o `input` | Correr com `3` |
| 2. Construir, se as tábuas chegarem | `pode_construir(baus, tabuas)` | `pode_construir(3, 24)` dá `True` |
| 3. Recusar um pedido inválido | `e_inteiro_entre(texto, 1, 5)`, do tema 07 | `e_inteiro_entre("6", 1, 5)` dá `False` |
| 4. Recusar e dizer quantas faltam | `pode_construir` e `tabuas_em_falta(baus, tabuas)` | `pode_construir(4, 24)` dá `False`, e `tabuas_em_falta(4, 24)` dá 8 |

```mermaid
graph TD
    P["parte principal: lê, chama as funções e escreve"]
    P --> A["e_inteiro_entre(texto, 1, 5)"]
    P --> B["pode_construir(baus, tabuas)"]
    P --> C["tabuas_em_falta(baus, tabuas)"]
```

O diagrama mostra a decomposição da bancada. A parte principal fala com quem usa o programa, e cada função faz uma das perguntas ou das contas, que se testa sozinha.

No programa, o plano escreve-se num comentário no topo, a seguir às linhas que dizem o que o programa faz. Assim, quem abre o ficheiro vê logo o que ele faz e onde está cada coisa:

```python
# Plano: cada requisito, a função que o faz e o teste que o confirma.
# 1. Pedir de 1 a 5 baús: a parte principal. Teste: correr com 3.
# 2. Construir, se as tábuas chegarem: pode_construir(baus, tabuas).
#    Teste: pode_construir(3, 24) dá True.
# 3. Recusar um pedido inválido: e_inteiro_entre(texto, 1, 5), do tema 07.
#    Teste: e_inteiro_entre("6", 1, 5) dá False.
# 4. Recusar e dizer quantas faltam: pode_construir e
#    tabuas_em_falta(baus, tabuas). Teste: tabuas_em_falta(4, 24) dá 8.
```

Um requisito sem quem o faça e sem teste fica por fazer, e ninguém dá por isso. O plano mostra-o antes de começares. Uma função pode servir dois requisitos, como a `pode_construir`, e uma função já testada noutro programa, como a `e_inteiro_entre`, entra sem ser escrita outra vez.

## Um dicionário guarda cada valor com um nome

No laboratório 06, o armazém tinha duas listas com os mesmos índices: os nomes dos materiais numa, as quantidades na outra. Para saberes as unidades do ferro, terias de procurar o índice de `"ferro"` na primeira lista e de usar esse índice na segunda. Se uma das listas mudasse de ordem, os números ficavam trocados, sem nenhuma mensagem.

Um **dicionário** guarda cada valor com um nome, que se chama **chave**. Escreve-se entre chavetas, `{` e `}`, com pares `chave: valor` separados por vírgulas. O valor de uma chave lê-se com a chave entre parênteses retos:

```python
# dicionario.py: o inventário do armazém num dicionário.
inventario = {"troncos": 12, "tábuas": 30, "pedra": 45}
print(inventario)
print("Tábuas:", inventario["tábuas"])
```

```text
{'troncos': 12, 'tábuas': 30, 'pedra': 45}
Tábuas: 30
```

Cada material está ao lado das suas unidades, e `inventario["tábuas"]` dá 30, sem índices. A chave faz o papel que o índice tinha numa lista, mas é um nome, e não uma posição:

| Lista | Dicionário |
| --- | --- |
| `[12, 30, 45]`, entre parênteses retos | `{"troncos": 12, "tábuas": 30, "pedra": 45}`, entre chavetas |
| o valor lê-se pela posição: `quantidades[1]` | o valor lê-se pela chave: `inventario["tábuas"]` |
| os valores podem repetir-se | as chaves não se repetem; os valores podem repetir-se |

```mermaid
graph LR
    subgraph listas["duas listas"]
        N["nomes[1]: tábuas"] -. "o mesmo índice" .- Q["quantidades[1]: 30"]
    end
    subgraph dic["um dicionário"]
        K["chave: tábuas"] --> V["valor: 30"]
    end
```

Nas duas listas, as tábuas e o 30 só andam juntos porque têm o mesmo índice. No dicionário, o 30 está preso à sua chave.

Nos teus programas, as chaves são textos, como os nomes dos materiais. Um dicionário com muitos pares escreve-se em várias linhas, um par por linha, para se ler melhor:

```python
inventario = {
    "troncos": 12,
    "tábuas": 30,
    "pedra": 45,
}
```

## Mudar e acrescentar valores num dicionário

O armazém não fica parado: chegam e saem materiais. Para mudar o valor de uma chave, dá-se-lhe um valor novo com o `=`, como a uma variável. O `+=` e o `-=` também servem:

```python
# mudar.py: mudar e acrescentar materiais no inventário.
inventario = {"troncos": 12, "tábuas": 30, "pedra": 45}
inventario["tábuas"] = 26
inventario["pedra"] -= 5
inventario["ferro"] = 9
print(inventario)
print("Materiais:", len(inventario))
```

```text
{'troncos': 12, 'tábuas': 26, 'pedra': 40, 'ferro': 9}
Materiais: 4
```

A mesma forma faz duas coisas diferentes, conforme a chave:

| Linha | A chave já existia? | O que acontece |
| --- | --- | --- |
| `inventario["tábuas"] = 26` | sim | as tábuas passam de 30 a 26 |
| `inventario["pedra"] -= 5` | sim | a pedra passa de 45 a 40 |
| `inventario["ferro"] = 9` | não | o ferro entra no fim do dicionário, com 9 |

O `len` diz quantos pares tem o dicionário, como dizia quantos elementos tem uma lista. Um dicionário vazio escreve-se `{}`, e o `len` dele dá 0. Como as chaves não se repetem, um `=` com uma chave que já existe nunca cria um segundo ferro: muda o que lá estava.

## Perguntar se a chave existe, com `in`

Pedir uma chave que o dicionário não tem faz parar o programa:

```python
# chave.py: pedir uma chave que o dicionário não tem.
inventario = {"troncos": 12, "tábuas": 30, "pedra": 45}
print("Ferro:", inventario["ferro"])
```

```text
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\chave.py", line 3, in <module>
    print("Ferro:", inventario["ferro"])
                    ~~~~~~~~~~^^^^^^^^^
KeyError: 'ferro'
```

O **`KeyError`**, "erro de chave", é a exceção de uma chave que não existe. Com o `+=`, acontece o mesmo: `inventario["ferro"] += 3` precisa de ler o ferro antes de somar.

O `in` das listas também serve aqui: `"ferro" in inventario` dá `True` se a chave existir e `False` se não existir. Pergunta-se antes de ler, como no tema 07 se perguntava ao texto se era um número antes de o converter:

```python
# unidades.py: as unidades de um material, ou 0 se ele não estiver lá.


def unidades_de(inventario, material):
    """Devolve as unidades de um material do inventário.

    Recebe o inventário, um dicionário com o nome de cada material como
    chave e as unidades como valor, e o nome do material, um texto.
    Devolve um inteiro: as unidades do material, ou 0 se ele não estiver
    no inventário.
    """
    # Primeiro a chave: sem esta pergunta, um material que falta dava KeyError.
    if material in inventario:
        return inventario[material]
    return 0


# Testes da função sozinha: o valor devolvido e o que se esperava.
print(unidades_de({"troncos": 12, "pedra": 45}, "pedra"), "esperado: 45")
print(unidades_de({"troncos": 12, "pedra": 45}, "ferro"), "esperado: 0")
print(unidades_de({}, "ferro"), "esperado: 0")
```

As três linhas batem certo. Uma linha de teste leva um dicionário pequeno, escrito ali mesmo, e o dicionário vazio faz o papel da lista vazia nos testes.

Prevê o que dá `30 in {"troncos": 12, "tábuas": 30}`. Dá `False`. Num dicionário, o `in` procura só nas chaves, e 30 é um valor.

## Percorrer um dicionário com `for`

Para mostrar o inventário inteiro, ou para somar todas as unidades, é preciso passar por todos os materiais. O `for` percorre um dicionário como percorria uma lista, mas a variável recebe as chaves, uma de cada vez. O valor de cada uma lê-se com a chave:

```python
# percorrer.py: o inventário, um material por linha, e o total.


def total_de_unidades(inventario):
    """Devolve a soma das unidades de todos os materiais do inventário.

    Recebe o inventário, um dicionário com o nome de cada material como
    chave e as unidades, inteiros, como valor. Devolve um inteiro: a soma,
    ou 0 se o inventário estiver vazio.
    """
    total = 0
    for material in inventario:
        total += inventario[material]
    return total


inventario = {"troncos": 12, "tábuas": 30, "pedra": 45}
for material in inventario:
    print(material + ":", inventario[material])
print("Total:", total_de_unidades(inventario))
```

```text
troncos: 12
tábuas: 30
pedra: 45
Total: 87
```

A tabela segue o `for` da função:

| Volta | `material` | `inventario[material]` | `total` no fim da volta |
| ---: | --- | ---: | ---: |
| 1 | `"troncos"` | 12 | 12 |
| 2 | `"tábuas"` | 30 | 42 |
| 3 | `"pedra"` | 45 | 87 |

As chaves aparecem pela ordem em que entraram no dicionário. Um material acrescentado depois, como o ferro da secção anterior, aparece em último lugar. A variável tem o nome de uma chave, no singular, como `material`: assim, `inventario[material]` lê-se "as unidades deste material".

## O contrato de dados diz o que o programa guarda

Na algoritmia, o contrato de um problema dizia as entradas, as saídas, as restrições e as condições. Rever: [O contrato do problema](../01-algoritmos/01-do-problema-ao-algoritmo.md#o-contrato-do-problema-entradas-saídas-restrições-e-condições). Num programa que guarda dados, falta dizer como os guarda.

Uma **estrutura de dados** é a forma de guardar vários valores juntos. Já conheces três, e a variável, para um só valor. Cada uma serve um caso:

| Estrutura | Quando serve | Exemplo |
| --- | --- | --- |
| Uma variável | um só valor | as tábuas da bancada: `tabuas = 24` |
| Uma lista | vários valores do mesmo tipo, por ordem | os troncos de cada viagem: `[12, 5, 10]` |
| Uma lista de listas | uma tabela, com linhas e colunas | os baús de cada material: `[[8, 4], [20, 10]]` |
| Um dicionário | um valor para cada nome | as unidades de cada material: `{"ferro": 9}` |

O **contrato de dados** diz o que o programa guarda, em que estrutura e com que regras. Escreve-se por baixo do plano, também num comentário. No armazém do laboratório 06, com as duas listas, o contrato teria de dizer que as quantidades estão pela mesma ordem dos nomes. É uma regra que o Python não confirma, e depende de quem escreve o programa nunca a esquecer. Com um dicionário, essa regra desaparece, porque cada valor está colado à sua chave:

```python
# Contrato de dados
# inventario: um dicionário. A chave é o nome do material, um texto, e o
#   valor são as unidades que há, um inteiro igual ou maior do que zero.
#   Cada material aparece uma só vez, porque as chaves não se repetem.
```

O contrato serve para decidir antes de escrever. Cada função do plano tem de o respeitar: uma saída que deixasse as unidades negativas violava-o. Diz também o que o programa não guarda, como os dados das pessoas, quando não fazem falta.

## O menu repete-se até escolheres sair

Um programa com vários requisitos não faz uma coisa e acaba. Quem o usa escolhe o que quer, uma vez, outra vez, e no fim sai. Na parte principal, isso é um menu. É um ciclo que pergunta uma opção, faz o que ela pede e volta a perguntar, até à opção de sair.

É o ciclo com sentinela do tema 04, com a cadeia de `if` do tema 03 lá dentro. Rever: [Ler até à sentinela](04-ciclo-while.md#ler-até-à-sentinela). Aqui, na bancada:

```python
# bancada_menu.py: a bancada de construção, com um menu que se repete.
TABUAS_POR_BAU = 8

tabuas = 24
baus = 0
opcao = ""
while opcao != "0":
    opcao = input("1 Ver, 2 Construir um baú, 0 Sair. Escolhe: ")
    if opcao == "1":
        print("Tábuas:", tabuas, "Baús:", baus)
    elif opcao == "2":
        if tabuas >= TABUAS_POR_BAU:
            tabuas -= TABUAS_POR_BAU
            baus += 1
            print("Baú construído.")
        else:
            print("Não há tábuas que cheguem.")
    elif opcao != "0":
        print("Essa opção não existe.")
print("Até à próxima.")
```

A tabela segue o menu com as respostas `2`, `2`, `2`, `2`, `x` e `0`:

| Volta | `opcao` | O que aparece | `tabuas` | `baus` |
| ---: | --- | --- | ---: | ---: |
| 1 | `"2"` | `Baú construído.` | 16 | 1 |
| 2 | `"2"` | `Baú construído.` | 8 | 2 |
| 3 | `"2"` | `Baú construído.` | 0 | 3 |
| 4 | `"2"` | `Não há tábuas que cheguem.` | 0 | 3 |
| 5 | `"x"` | `Essa opção não existe.` | 0 | 3 |
| 6 | `"0"` | nada; o ciclo acaba, e aparece `Até à próxima.` | 0 | 3 |

Três pormenores fazem o menu funcionar. A `opcao` começa com `""`, um texto que não é o `"0"`, para o ciclo entrar na primeira volta. As opções comparam-se com textos, `"1"` e não `1`, porque o `input` devolve um texto e não se converte: assim, um `x` não dá `ValueError`. E o último ramo é `elif opcao != "0":`, e não `else:`. Com `else:`, escolher 0 escrevia `Essa opção não existe.` antes de sair.

Num programa com funções, cada ramo do menu é curto: lê o que falta, chama as funções do plano e escreve o resultado. É a parte principal a ligar as peças.

## Usar o que o Python já tem, com `import`

Cada baú do armazém leva 64 unidades. Com 95 unidades, quantos baús são precisos? A conta dá 1,48, e o `int` corta a parte decimal: dá 1. Mas 95 unidades não cabem num baú, e são precisos 2. Falta arredondar para cima.

O Python já traz uma função que faz isso, o `ceil`. Está guardada num **módulo**: um ficheiro de Python com funções prontas, que só entra num programa quando se pede. Não é o módulo das aulas, como a UC de Python: em Python, um módulo é um ficheiro. O `ceil` está no módulo `math`, o das contas. A linha `import math` traz o módulo para o programa, e as funções dele escrevem-se com o nome do módulo à frente, separado por um ponto:

```python
# baus.py: quantos baús são precisos para as unidades do armazém.
import math

UNIDADES_POR_BAU = 64

unidades = 95
print("Com int:", int(unidades / UNIDADES_POR_BAU))
print("Com math.ceil:", math.ceil(unidades / UNIDADES_POR_BAU))
```

```text
Com int: 1
Com math.ceil: 2
```

O `math.ceil` devolve o menor inteiro igual ou maior do que o número: 1,48 passa a 2, e 1,0 fica 1. Sem a linha do `import`, o programa escreve a primeira linha e para na segunda:

```text
Traceback (most recent call last):
  File "C:\Users\aluno\Documents\lp-python\baus_sem_import.py", line 7, in <module>
    print("Com math.ceil:", math.ceil(unidades / UNIDADES_POR_BAU))
                            ^^^^
NameError: name 'math' is not defined. Did you forget to import 'math'?
```

O `math` vem com o Python, como muitos outros módulos. O conjunto dos módulos que vêm com o Python chama-se **biblioteca padrão**. Não se instala nada: basta o `import`.

O `import` escreve-se no topo do ficheiro, e a ordem do tema 06 ganha um passo:

1. o comentário do topo, com o plano e o contrato de dados;
2. os `import`;
3. as constantes;
4. as funções, com as suas docstrings;
5. as linhas de teste, desligadas com `#`;
6. a parte principal.

<details>
<summary>Para ires mais longe: o módulo <code>random</code></summary>

O `random` escolhe números ao acaso. Depois de `import random`, `random.randint(1, 6)` dá um número de 1 a 6, como um dado. Cada vez que corres o programa, sai outro número. Por isso, um programa com números ao acaso não se testa com linhas de teste: o esperado muda de cada vez. Nas aulas, os jogos com dados pedem o número a quem joga, como no tabuleiro do guia 07.

</details>

## Ler a documentação de uma função

O `math` tem dezenas de funções, e ninguém as sabe todas de cor. Quem programa lê a documentação de cada uma: o que recebe e o que devolve. É o mesmo que a tua docstring diz das tuas funções.

Na consola do Python, o `help` mostra a documentação de uma função. Rever: [A consola do Python](01-do-algoritmo-ao-programa.md#a-consola-do-python). Depois de `import math`, `help(math.ceil)` mostra isto:

```text
Help on built-in function ceil in module math:

ceil(x, /)
    Return the ceiling of x as an Integral.

    This is the smallest integer >= x.
```

A documentação do Python está em inglês, e lê-se linha a linha:

| Linha | O que quer dizer |
| --- | --- |
| `Help on built-in function ceil in module math:` | ajuda sobre a função `ceil`, do módulo `math` |
| `ceil(x, /)` | o cabeçalho: recebe um valor, o `x`; a barra pode ignorar-se |
| `Return the ceiling of x as an Integral.` | devolve o "teto" de x, um inteiro |
| `This is the smallest integer >= x.` | é o menor inteiro maior ou igual a x |

Se no fundo aparecer `(END)` ou `:`, a consola espera que carregues em q para voltar ao `>>>`. A mesma documentação está no site oficial do Python, na página do módulo `math`, com mais exemplos.

No VS Code, com a extensão Python, a documentação também aparece no editor: basta passar o rato por cima do nome de uma função. Por cima de `ceil`, aparece a mesma frase em inglês. Por cima de uma função tua, aparece a tua docstring. É por isso que a docstring diz o que a função recebe e devolve: quem a usar lê-a a ela, e não o corpo. Rever: [A documentação diz o que a função recebe e devolve](06-funcoes-e-procedimentos.md#a-documentação-diz-o-que-a-função-recebe-e-devolve).

## Exemplo guiado: a caderneta de cromos

### Passo 1: O enunciado

Queremos um programa para a caderneta de cromos de um jogo de criaturas lendárias. A caderneta tem 8 cromos, sempre os mesmos: dragão, fénix, grifo, hidra, kraken, minotauro, pégaso e unicórnio. Para cada cromo, guarda quantos tens: 0 se te falta, 1 se o tens colado, e 2 ou mais se tens repetidos. Cada saqueta traz 5 cromos.

Exemplo: 1 dragão, 0 fénix, 2 grifos, 1 hidra, 0 kraken, 3 minotauros, 1 pégaso e 0 unicórnios. A caderneta aparece assim:

```text
dragão: 1
fénix: 0
grifo: 2
hidra: 1
kraken: 0
minotauro: 3
pégaso: 1
unicórnio: 0
Faltam 3 cromos. Saquetas, no mínimo: 1
```

Deves poder:

- ver a caderneta, com os cromos que faltam e as saquetas de que precisas, no mínimo, para os completar;
- registar um cromo que te saiu;
- dar um cromo repetido;
- sair.

O programa recusa, e nada muda:

- uma opção que não está no menu;
- um cromo que não é desta caderneta;
- dar um cromo que não tens repetido, porque o colado fica sempre.

### Passo 2: O plano

São sete requisitos: quatro em "Deves poder" e três em "O programa recusa". Para cada um, decide-se quem o faz e como se testa:

| Requisito | Quem o faz | Teste |
| --- | --- | --- |
| 1. Ver a caderneta | `mostrar_caderneta(caderneta)`, com `cromos_em_falta(caderneta)` e `saquetas_minimas(em_falta)` | `cromos_em_falta({"grifo": 0})` dá 1; `saquetas_minimas(6)` dá 2; a opção 1 |
| 2. Registar um cromo que saiu | A parte principal soma 1 | A opção 2 com `fénix` |
| 3. Dar um repetido | `tem_repetido(caderneta, cromo)`, e a parte principal tira 1 | `tem_repetido({"hidra": 2}, "hidra")` dá `True`; a opção 3 com `minotauro` |
| 4. Sair | A parte principal | A opção 0 |
| 5. Recusar uma opção | A parte principal | A opção 9 |
| 6. Recusar um cromo de fora | O `in`, na parte principal | As opções 2 e 3 com `sereia` |
| 7. Recusar dar um não repetido | `tem_repetido` | `tem_repetido({"hidra": 1}, "hidra")` dá `False`; a opção 3 com `hidra` |

O registo de um cromo é tão curto, `caderneta[cromo] += 1`, que não precisa de função: fica no ramo do menu, depois do `in`. Ver se faltam cromos e contar as saquetas são contas que se testam, e por isso são funções.

```mermaid
graph TD
    P["parte principal: o menu"]
    P --> M["mostrar_caderneta(caderneta)"]
    M --> F["cromos_em_falta(caderneta)"]
    M --> Q["saquetas_minimas(em_falta)"]
    P --> T["tem_repetido(caderneta, cromo)"]
```

O diagrama mostra quem chama quem. O menu chama o procedimento que mostra a caderneta e a função que diz se um cromo se pode dar. O procedimento chama as duas funções que contam.

### Passo 3: O contrato de dados

A caderneta tem um valor para cada nome: é um dicionário. A diferença para o armazém está numa regra: os cromos são sempre os mesmos 8, e nenhum entra nem sai.

```python
# Contrato de dados
# caderneta: um dicionário com os 8 cromos, sempre os mesmos. A chave é o
#   nome do cromo, um texto, e o valor é quantos tens, um inteiro igual ou
#   maior do que zero: 0 se te falta, 1 se o tens, 2 ou mais se tens repetidos.
# O programa não acrescenta nem tira cromos à caderneta, só muda os valores.
# O programa não guarda dados de pessoas.
```

Por causa desta regra, registar um cromo pergunta primeiro com `in`. Um `caderneta["sereia"] += 1` dava `KeyError`, e um `caderneta["sereia"] = 1` acrescentava um cromo que não existe.

### Passo 4: As funções que calculam, com os testes

O programa começa pelo plano e pelo contrato, num comentário, e logo a seguir vêm o `import` e a constante das saquetas:

```python
import math

# Cada saqueta traz 5 cromos.
CROMOS_POR_SAQUETA = 5
```

Os casos de teste escolhem-se a partir das docstrings, antes do corpo. A `cromos_em_falta` conta os cromos com 0, como o contador do tema 04, a percorrer o dicionário:

```python
def cromos_em_falta(caderneta):
    """Devolve quantos cromos faltam na caderneta.

    Recebe a caderneta, um dicionário com o nome de cada cromo como chave e
    quantos tens como valor. Devolve um inteiro: o número de cromos com 0,
    ou 0 se não faltar nenhum.
    """
    em_falta = 0
    for cromo in caderneta:
        if caderneta[cromo] == 0:
            em_falta += 1
    return em_falta
```

A `saquetas_minimas` usa o `math.ceil`, porque 3 cromos em falta ainda precisam de uma saqueta inteira. É um mínimo: uma saqueta também traz repetidos.

```python
def saquetas_minimas(em_falta):
    """Devolve o número mínimo de saquetas para os cromos em falta.

    Recebe o número de cromos em falta, um inteiro igual ou maior do que zero.
    Devolve um inteiro: os cromos em falta a dividir por CROMOS_POR_SAQUETA,
    arredondado para cima. É um mínimo: as saquetas também trazem repetidos.
    """
    return math.ceil(em_falta / CROMOS_POR_SAQUETA)
```

A `tem_repetido` pergunta primeiro se o cromo é da caderneta, e só depois lê o valor:

```python
def tem_repetido(caderneta, cromo):
    """Diz se um cromo está repetido e se pode dar.

    Recebe a caderneta, um dicionário com o nome de cada cromo como chave e
    quantos tens como valor, e o nome do cromo, um texto. Devolve True se o
    cromo for da caderneta e tiveres 2 ou mais, e False se não for ou se
    tiveres 1 ou 0, porque o colado fica sempre na caderneta.
    """
    if cromo in caderneta:
        return caderneta[cromo] >= 2
    return False
```

As linhas de teste cobrem a caderneta vazia e duas fronteiras. A de uma saqueta fica entre 5 e 6 cromos, e a de um repetido entre 1 e 2:

```python
# Testes das funções sozinhas: o valor devolvido e o que se esperava.
print(cromos_em_falta({}), "esperado: 0")
print(cromos_em_falta({"grifo": 0}), "esperado: 1")
print(cromos_em_falta({"grifo": 0, "hidra": 3, "fénix": 0}), "esperado: 2")
print(saquetas_minimas(0), "esperado: 0")
print(saquetas_minimas(1), "esperado: 1")
print(saquetas_minimas(5), "esperado: 1")
print(saquetas_minimas(6), "esperado: 2")
print(tem_repetido({"hidra": 2}, "hidra"), "esperado: True")
print(tem_repetido({"hidra": 1}, "hidra"), "esperado: False")
print(tem_repetido({"hidra": 0}, "hidra"), "esperado: False")
print(tem_repetido({"hidra": 2}, "sereia"), "esperado: False")
```

As onze linhas batem certo, e desligam-se com `#`.

### Passo 5: O procedimento e o menu

O procedimento escreve a caderneta e a última linha, que muda quando já não falta nenhum cromo. O menu tem um ramo por opção, e cada ramo pergunta, confirma e muda a caderneta. Na opção 3, sem repetido, a mensagem depende de o cromo ser da caderneta ou não. Por baixo das funções do passo 4 e das linhas de teste, desligadas, entram estas partes:

```python
def mostrar_caderneta(caderneta):
    """Escreve a caderneta, um cromo por linha, e o que falta para a completar.

    Recebe a caderneta, um dicionário com o nome de cada cromo como chave e
    quantos tens como valor. Não devolve nada: escreve uma linha por cromo
    e uma linha com os cromos em falta e as saquetas, ou com a caderneta
    completa.
    """
    for cromo in caderneta:
        print(cromo + ":", caderneta[cromo])
    em_falta = cromos_em_falta(caderneta)
    if em_falta == 0:
        print("A caderneta está completa.")
    else:
        saquetas = saquetas_minimas(em_falta)
        print("Faltam", em_falta, "cromos. Saquetas, no mínimo:", saquetas)


# A parte principal: o menu repete-se até se escolher 0.
caderneta = {
    "dragão": 1,
    "fénix": 0,
    "grifo": 2,
    "hidra": 1,
    "kraken": 0,
    "minotauro": 3,
    "pégaso": 1,
    "unicórnio": 0,
}

opcao = ""
while opcao != "0":
    print()
    opcao = input("1 Ver, 2 Saiu um cromo, 3 Dar, 0 Sair. Escolhe: ")
    if opcao == "1":
        mostrar_caderneta(caderneta)
    elif opcao == "2":
        cromo = input("Que cromo saiu? ")
        # Só os 8 cromos da caderneta contam: um nome novo não entra.
        if cromo in caderneta:
            caderneta[cromo] += 1
            print("Registado.", cromo + ":", caderneta[cromo])
        else:
            print("Esse cromo não é desta caderneta.")
    elif opcao == "3":
        cromo = input("Que cromo queres dar? ")
        if tem_repetido(caderneta, cromo):
            caderneta[cromo] -= 1
            print("Dado.", cromo + ":", caderneta[cromo])
        # Sem repetido, a mensagem depende de o cromo ser da caderneta.
        elif cromo in caderneta:
            print("Não podes dar esse cromo: não o tens repetido.")
        else:
            print("Esse cromo não é desta caderneta.")
    elif opcao != "0":
        print("Essa opção não existe.")
print("Até à próxima.")
```

Começa a ler pela parte principal, no fim. O menu repete-se até ao 0, e cada ramo usa as funções do plano. No ficheiro completo, estas duas partes ficam no fim. Antes delas vêm o comentário do topo, o `import math` com a constante, e as funções do passo 4, com as linhas de teste.

### Passo 6: Correr os casos

As respostas são 1; 2 e `fénix`; 2 e `sereia`; 3 e `hidra`; 3 e `minotauro`; 3 e `sereia`; 9; e 0. A partir da segunda volta, o ecrã fica assim:

```text
1 Ver, 2 Saiu um cromo, 3 Dar, 0 Sair. Escolhe: 2
Que cromo saiu? fénix
Registado. fénix: 1

1 Ver, 2 Saiu um cromo, 3 Dar, 0 Sair. Escolhe: 2
Que cromo saiu? sereia
Esse cromo não é desta caderneta.

1 Ver, 2 Saiu um cromo, 3 Dar, 0 Sair. Escolhe: 3
Que cromo queres dar? hidra
Não podes dar esse cromo: não o tens repetido.

1 Ver, 2 Saiu um cromo, 3 Dar, 0 Sair. Escolhe: 3
Que cromo queres dar? minotauro
Dado. minotauro: 2

1 Ver, 2 Saiu um cromo, 3 Dar, 0 Sair. Escolhe: 3
Que cromo queres dar? sereia
Esse cromo não é desta caderneta.

1 Ver, 2 Saiu um cromo, 3 Dar, 0 Sair. Escolhe: 9
Essa opção não existe.

1 Ver, 2 Saiu um cromo, 3 Dar, 0 Sair. Escolhe: 0
Até à próxima.
```

Cada requisito do plano teve o seu teste: a opção 1 mostrou a caderneta do enunciado, e as recusas não mudaram nada. Falta o caso em que a caderneta fica completa. Com 2 e `kraken`, 2 e `unicórnio`, depois do `fénix`, a opção 1 acaba em `A caderneta está completa.`. Com `Unicórnio`, com maiúscula, aparece `Esse cromo não é desta caderneta.`, porque a chave é `unicórnio`.

## Erros frequentes

### Parênteses retos no lugar das chavetas

Com `inventario = ["troncos": 12, "pedra": 45]`, o programa nem começa, e aparece `SyntaxError: invalid syntax`. Os pares `chave: valor` só existem num dicionário, que se escreve entre chavetas. Os parênteses retos ficam para ler um valor: `inventario["troncos"]`.

### A chave com outra maiúscula ou sem acento

Com `inventario["Tábuas"]` ou `inventario["tabuas"]`, aparece `KeyError: 'Tábuas'` ou `KeyError: 'tabuas'`, mesmo com as tábuas no inventário. A chave tem de ser igual, letra a letra, com as mesmas maiúsculas e os mesmos acentos. Copia o nome do dicionário, e pergunta com `in` antes de ler.

### A opção comparada com um número

Com `if opcao == 1:`, sem aspas, o menu responde sempre `Essa opção não existe.`, e não há mensagem de erro. O `input` devolve o texto `"1"`, e o texto `"1"` nunca é igual ao número 1. As opções comparam-se com textos: `opcao == "1"`. O mesmo vale para o `while opcao != "0":`, que com `0` sem aspas nunca acabava.

### O `ceil` sem o `math.` à frente

Com `ceil(95 / 64)`, mesmo com o `import math` no topo, aparece `NameError: name 'ceil' is not defined`. O `import math` traz o módulo, e as funções dele escrevem-se com o nome do módulo e um ponto: `math.ceil`.

## Palavras novas deste guia

- Requisito: uma coisa que o programa tem de fazer ou de recusar, como cada linha de "Deves poder" e de "O programa recusa".
- Plano: a lista dos requisitos, cada um com a função que o faz e pelo menos um teste que o confirma.
- Dicionário: uma estrutura que guarda cada valor com um nome, a chave, entre chavetas, como `{"ferro": 9}`.
- Chave: o nome com que um valor se guarda e se lê num dicionário; não se repete.
- `KeyError`: a exceção de uma chave que o dicionário não tem.
- Estrutura de dados: a forma de guardar vários valores juntos, como uma lista ou um dicionário.
- Contrato de dados: o que o programa guarda, em que estrutura e com que regras.
- Módulo: um ficheiro de Python com funções prontas, que se traz para o programa com `import`, como o `math`.
- Biblioteca padrão: o conjunto dos módulos que vêm com o Python, sem instalar nada.

## O que vem a seguir

No tema seguinte, fazes o teu mini-projeto, do plano e do manual até ao programa a funcionar.

## Para saber mais

- [Dicionários](https://docs.python.org/3/tutorial/datastructures.html#dictionaries): a parte do tutorial oficial do Python, em inglês, sobre os dicionários.
- [O módulo math](https://docs.python.org/3/library/math.html): a documentação oficial, em inglês, de todas as funções do `math`, com o `ceil` e o `floor`.

![Rodapé](../imagens/rodape.png)
