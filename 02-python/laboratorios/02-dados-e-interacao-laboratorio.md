![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Dados e interação

## O que vais construir

Vais construir o `doces.py`, a calculadora de doces de um jogo de Pokémon. Cada Pidgey que apanhas dá 3 doces, e com 12 doces um Pidgey evolui, isto é, passa a um Pokémon mais forte. O doce que o jogo devolve em cada evolução não entra nestas contas. O programa pergunta quantos Pidgey apanhaste e diz quantos doces dão, quantas evoluções fazes e quantos doces sobram. Com 17 Pidgey, o ecrã fica assim:

```text
Quantos Pidgey apanhaste? 17
Pidgey apanhados: 17
Poké Balls: 30
Poções: 5
Doces: 51
Evoluções que podes fazer: 4
Doces que sobram: 3
```

1. [Fase 1: Guardar valores em variáveis](#fase-1-guardar-valores-em-variáveis)
2. [Fase 2: Os tipos dos valores e as contas](#fase-2-os-tipos-dos-valores-e-as-contas)
3. [Fase 3: Constantes](#fase-3-constantes)
4. [Fase 4: Ler do teclado e converter](#fase-4-ler-do-teclado-e-converter)
5. [Fase 5: Testar com uma tabela de entradas e saídas](#fase-5-testar-com-uma-tabela-de-entradas-e-saídas)

## O que precisas

- A pasta `lp-python`, aberta no VS Code. Se não a tiveres, cria-a como no [laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#preparar-o-projeto).
- O terminal do VS Code aberto, com o caminho antes do `>` ou do `%` a acabar em `lp-python`.
- O comando que funcionou no teu computador no tema anterior, `python`, `py` ou `python3`. Neste laboratório, onde o texto diz `python`, usa o teu.

## Fase 1: Guardar valores em variáveis

O programa guarda o que tens no jogo em variáveis e escreve-o no ecrã. Cada quantidade fica numa variável, com um nome e um valor. Rever: [Guardar valores em variáveis](../02-dados-e-interacao.md#guardar-valores-em-variáveis).

1. Cria o ficheiro `doces.py` na pasta `lp-python`, com esta primeira versão:

   ```python
   # doces.py: a calculadora de doces do Pidgey, num jogo de Pokémon.
   pidgeys = 17
   print("Pidgey apanhados:", pidgeys)
   ```

2. Guarda e corre o programa no terminal:

   ```bash
   python doces.py
   ```

   O que deves ver: `Pidgey apanhados: 17`. Isto quer dizer que a variável guardou o valor e que o `print` o escreveu. O `"Pidgey apanhados:"`, entre aspas, é um texto e aparece tal e qual. O `pidgeys`, sem aspas, é o nome da variável, e por isso aparece o valor dela. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

3. Acrescenta as Poké Balls, as bolas com que se apanham os Pokémon, e as poções, que lhes recuperam vida. Em `doces.py`, a seguir a `pidgeys = 17`, acrescenta:

   ```python
   poke_balls = 30
   pocoes = 5
   ```

   No fim do ficheiro, acrescenta:

   ```python
   print("Poké Balls:", poke_balls)
   print("Poções:", pocoes)
   ```

   Guarda e corre. O que deves ver:

   ```text
   Pidgey apanhados: 17
   Poké Balls: 30
   Poções: 5
   ```

4. Experimenta o espaço do `print`. Na linha do `print` dos Pidgey, põe um espaço dentro das aspas, depois dos dois pontos: `print("Pidgey apanhados: ", pidgeys)`. Guarda e corre. O que deves ver na primeira linha: `Pidgey apanhados:  17`, com dois espaços, porque o espaço das aspas e o do `print` se somam. Tira o espaço que puseste, guarda e corre outra vez.

5. Provoca um erro de propósito, para o reconheceres quando te acontecer. Na linha do `print` dos Pidgey, escreve o nome com maiúscula: `print("Pidgey apanhados:", Pidgeys)`. Guarda e corre. O que deves ver:

   ```text
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\doces.py", line 5, in <module>
       print("Pidgey apanhados:", Pidgeys)
                                  ^^^^^^^
   NameError: name 'Pidgeys' is not defined. Did you mean: 'pidgeys'?
   ```

   É um erro de execução. O programa só conhece `pidgeys`, em minúsculas, e até sugere esse nome, em "Did you mean", isto é, "querias dizer". Volta a pôr o nome em minúsculas, guarda e corre.

### Paragem 1

O `doces.py` mostra os Pidgey, as Poké Balls e as poções, com os valores guardados em variáveis.

## Fase 2: Os tipos dos valores e as contas

Experimentas na consola do Python, sem criar ficheiros. Cada valor tem um tipo, e o tipo muda o resultado das contas. Rever: [Os tipos dos valores e as contas](../02-dados-e-interacao.md#os-tipos-dos-valores-e-as-contas).

1. Entra na consola. O que deves ver: a versão do Python e, numa linha à parte, `>>>`.

2. Confirma o tipo de três valores. Escreve cada linha a seguir ao `>>>`, sem o `>>>`, que é o Python que o põe. O que deves ver:

   ```text
   >>> type(7)
   <class 'int'>
   >>> type(2.5)
   <class 'float'>
   >>> type("7")
   <class 'str'>
   ```

   O nome entre aspas simples é o tipo.

3. Compara estas contas, uma linha de cada vez. O que deves ver:

   ```text
   >>> 51 / 12
   4.25
   >>> 51 // 12
   4
   >>> 51 % 12
   3
   >>> 36 / 12
   3.0
   ```

   Com 51 doces, fazes 4 evoluções completas, de 12 doces cada uma, e sobram 3. Para confirmar, 12 vezes 4, mais 3, dá 51. A última linha mostra que o `/` dá sempre um `float`, mesmo numa conta exata.

4. Confirma a ordem das contas. O que deves ver:

   ```text
   >>> 2 + 3 * 4
   14
   >>> (2 + 3) * 4
   20
   ```

   A multiplicação faz-se antes da soma, e os parênteses passam à frente de tudo.

5. Compara um número com um texto. Prevê o resultado de cada linha antes de carregares em Enter:

   ```python
   17 * 3
   "17" * 3
   ```

   O que deves ver:

   ```text
   >>> 17 * 3
   51
   >>> "17" * 3
   '171717'
   ```

   Com o número, o `*` multiplica. Com o texto, repete-o três vezes, e não aparece nenhuma mensagem de erro.

6. Sai da consola, com `exit()`. O que deves ver: a linha do terminal outra vez, com `lp-python`.

### Paragem 2

Voltaste ao terminal, e não ficou nenhum ficheiro novo na pasta.

## Fase 3: Constantes

O programa passa a fazer as contas dos doces. O 3 e o 12 são regras do jogo, e por isso ficam em constantes, com o nome em maiúsculas. Rever: [Constantes](../02-dados-e-interacao.md#constantes).

1. Antes de mexeres no código, calcula de cabeça, com 17 Pidgey, quantos doces, quantas evoluções e quantos doces sobram. A resposta: 17 vezes 3 dá 51 doces, 51 a dividir por 12 dá 4 evoluções completas, e sobram 3 doces.

2. Acrescenta as regras do jogo e a primeira conta. Em `doces.py`, a seguir à primeira linha, acrescenta:

   ```python
   # Diz quantos doces dão os Pidgey que apanhaste, e quantas evoluções fazes com eles.

   # As regras do jogo, que não mudam enquanto o programa corre.
   DOCES_POR_CAPTURA = 3
   DOCES_POR_EVOLUCAO = 12
   ```

   Deixa uma linha em branco a seguir às constantes. No fim do ficheiro, acrescenta uma linha em branco e estas duas:

   ```python
   doces = pidgeys * DOCES_POR_CAPTURA
   print("Doces:", doces)
   ```

   Guarda e corre. O que deves ver, depois das três linhas que já lá estavam: `Doces: 51`.

3. Acrescenta as contas das evoluções. A seguir à linha `doces = pidgeys * DOCES_POR_CAPTURA`, acrescenta:

   ```python
   # O // dá as evoluções completas, e o % dá os doces que não chegam para mais uma.
   evolucoes = doces // DOCES_POR_EVOLUCAO
   sobram = doces % DOCES_POR_EVOLUCAO
   ```

   No fim do ficheiro, acrescenta:

   ```python
   print("Evoluções que podes fazer:", evolucoes)
   print("Doces que sobram:", sobram)
   ```

   Guarda e corre. O que deves ver:

   ```text
   Pidgey apanhados: 17
   Poké Balls: 30
   Poções: 5
   Doces: 51
   Evoluções que podes fazer: 4
   Doces que sobram: 3
   ```

   Os números são os que calculaste no passo 1.

4. Provoca um erro de lógica. Na linha das evoluções, troca o `//` por `/`: `evolucoes = doces / DOCES_POR_EVOLUCAO`. Guarda e corre. O que deves ver na linha das evoluções: `Evoluções que podes fazer: 4.25`. Não há mensagem nenhuma, mas um quarto de evolução não existe. Volta a pôr `//`, guarda e corre outra vez.

5. Muda uma regra do jogo. O Eevee, outro Pokémon, evolui com 25 doces. Na linha da constante das evoluções, troca o 12 por 25: `DOCES_POR_EVOLUCAO = 25`. Guarda e corre. O que deves ver nas duas últimas linhas: `Evoluções que podes fazer: 2` e `Doces que sobram: 1`. Mudaste uma só linha, e as duas contas passaram a usar o 25. Volta a pôr o 12, guarda e corre outra vez.

### Paragem 3

O programa calcula os doces, as evoluções e os doces que sobram. O ficheiro `doces.py` completo, como deve estar agora:

```python
# doces.py: a calculadora de doces do Pidgey, num jogo de Pokémon.
# Diz quantos doces dão os Pidgey que apanhaste, e quantas evoluções fazes com eles.

# As regras do jogo, que não mudam enquanto o programa corre.
DOCES_POR_CAPTURA = 3
DOCES_POR_EVOLUCAO = 12

pidgeys = 17
poke_balls = 30
pocoes = 5
print("Pidgey apanhados:", pidgeys)
print("Poké Balls:", poke_balls)
print("Poções:", pocoes)

doces = pidgeys * DOCES_POR_CAPTURA
# O // dá as evoluções completas, e o % dá os doces que não chegam para mais uma.
evolucoes = doces // DOCES_POR_EVOLUCAO
sobram = doces % DOCES_POR_EVOLUCAO
print("Doces:", doces)
print("Evoluções que podes fazer:", evolucoes)
print("Doces que sobram:", sobram)
```

As constantes ficam no início, o que tens no jogo a seguir, e as contas e os resultados no fim. As contas das evoluções usam o resultado da conta dos doces.

## Fase 4: Ler do teclado e converter

O programa passa a perguntar quantos Pidgey apanhaste. Vais ver o que acontece quando não convertes a resposta num número. Rever: [Ler do teclado e converter](../02-dados-e-interacao.md#ler-do-teclado-e-converter).

1. Em `doces.py`, substitui a linha `pidgeys = 17` por esta:

   ```python
   pidgeys = input("Quantos Pidgey apanhaste? ")
   ```

2. Lembra-te da fase 2 e prevê o que acontece se escreveres 17. Guarda e corre. Quando aparecer a pergunta, escreve `17` e carrega em Enter. O que deves ver:

   ```text
   Quantos Pidgey apanhaste? 17
   Pidgey apanhados: 17
   Poké Balls: 30
   Poções: 5
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\doces.py", line 17, in <module>
       evolucoes = doces // DOCES_POR_EVOLUCAO
                   ~~~~~~^^~~~~~~~~~~~~~~~~~~~
   TypeError: unsupported operand type(s) for //: 'str' and 'int'
   ```

   É um erro de execução, um erro de tipo. A mensagem quer dizer "tipos que não servem para o `//`: um texto e um inteiro". O `input` devolveu o texto `"17"`. Na linha dos doces, `"17" * 3` não deu erro: repetiu o texto, e `doces` ficou com `"171717"`. O erro só apareceu na linha das evoluções, mas a causa está na linha da leitura. A linha apontada é onde o Python deu pelo problema, e não onde ele nasceu.

3. Corrige a causa. Substitui a linha da leitura por estas duas:

   ```python
   # O input devolve sempre um texto; o int converte-o num número, para as contas.
   pidgeys = int(input("Quantos Pidgey apanhaste? "))
   ```

4. Guarda, corre e escreve `17`. O que deves ver: as sete linhas de [O que vais construir](#o-que-vais-construir), com 51 doces, 4 evoluções e 3 doces a sobrar.

5. Provoca outro erro de propósito. Corre outra vez e, na pergunta, escreve `dezassete`. O que deves ver:

   ```text
   Quantos Pidgey apanhaste? dezassete
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\doces.py", line 9, in <module>
       pidgeys = int(input("Quantos Pidgey apanhaste? "))
   ValueError: invalid literal for int() with base 10: 'dezassete'
   ```

   É um erro de execução, um erro de valor: o `int` só converte textos que são números inteiros, escritos com algarismos. Aqui, o programa não está errado: pede um número de Pidgey, e quem o usou não escreveu um número.

### Paragem 4

O programa pergunta quantos Pidgey apanhaste, converte a resposta num número e faz as contas com ela. Em relação à paragem 3, só mudou a leitura.

## Fase 5: Testar com uma tabela de entradas e saídas

Corres o programa com quatro casos e comparas o resultado com o que calculaste antes. Um caso só não chega para confiar num programa. Rever: [Testar com uma tabela de entradas e saídas](../02-dados-e-interacao.md#testar-com-uma-tabela-de-entradas-e-saídas).

1. Os casos de teste são 0, 1, 4 e 17 Pidgey. Antes de correres, calcula o que o programa deve mostrar em cada caso. A resposta:

   | Pidgey | Doces | Evoluções | Sobram |
   | ---: | ---: | ---: | ---: |
   | 0 | 0 | 0 | 0 |
   | 1 | 3 | 0 | 3 |
   | 4 | 12 | 1 | 0 |
   | 17 | 51 | 4 | 3 |

   Cada caso tem uma razão. O 0 é o mínimo. O 1 dá menos doces do que uma evolução gasta. O 4 dá os doces exatos para uma evolução, e o resto é 0. É um caso de fronteira, em cima do limite de uma evolução. O 17 é um caso normal, com evoluções e sobras.

2. Corre o programa quatro vezes, uma por linha da tabela, e compara as três últimas linhas do ecrã com o que calculaste. Com 4 Pidgey, deves ver:

   ```text
   Quantos Pidgey apanhaste? 4
   Pidgey apanhados: 4
   Poké Balls: 30
   Poções: 5
   Doces: 12
   Evoluções que podes fazer: 1
   Doces que sobram: 0
   ```

3. Se algum caso não der o que calculaste, depura com método. Rever: [Depurar com método, agora no computador](../01-do-algoritmo-ao-programa.md#depurar-com-método-agora-no-computador). Corrige só a causa e corre outra vez os quatro casos, e não só o que falhou. Num comentário no fim do `doces.py`, escreve as três linhas sobre o erro: o caso, a causa e o que mudaste.

### Paragem 5

Os quatro casos da tabela passaram.

## Se alguma coisa falhar

1. Guardaste o ficheiro? O Python corre o que está guardado no disco.
2. Estás na pasta certa? O texto antes do cursor tem de acabar em `lp-python`. Se não acabar, abre um terminal novo.
3. Estás na consola do Python sem quereres? Se a linha começa por `>>>`, escreve `exit()` e carrega em Enter. Não te lembras de como se entra? Vê a [fase 2 do laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#fase-2-a-consola-do-python).
4. Não te lembras de como se cria o `doces.py` ou se abre o terminal? Vê a [fase 1 do laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#fase-1-correr-um-programa).
5. O programa parou e não volta ao terminal? Está à espera que escrevas um valor, depois da pergunta.
6. A mensagem é diferente da deste laboratório? As mensagens aqui são as do Python 3.14. Noutra versão, as palavras podem mudar, mas o nome do erro antes dos dois pontos é o mesmo. O caminho do ficheiro, na linha com `File`, é outro em cada computador.

### `TypeError` numa linha de contas, depois de um `input`

Falta o `int` à volta do `input`, e um texto não serve para contas. Põe a leitura na forma `pidgeys = int(input("Quantos Pidgey apanhaste? "))`.

### `NameError: name '...' is not defined`

O Python não conhece um nome que escreveste. Confirma que está escrito igual em todas as linhas, e que a linha que dá valor à variável vem antes da que a usa.

### Dois espaços seguidos, ou uma evolução com parte decimal

Ficou por corrigir um dos erros que provocaste. Ou há um espaço dentro das aspas, junto a uma vírgula, ou há um `/` no lugar do `//`.

## Desafios

1. As Poké Balls. Em cada passeio gastas 7 Poké Balls. Acrescenta ao programa as contas das Poké Balls: quantos passeios podes fazer e quantas Poké Balls sobram. Pista: precisas de uma constante nova.

2. Tudo perguntado. Muda o programa para perguntar também quantas Poké Balls e quantas poções tens, em vez de as ter fixas. Testa-o com três casos à tua escolha, com o resultado esperado de cada um calculado antes de correres.

3. O que falta para a próxima evolução. Faz o programa dizer também quantos doces faltam para mais uma evolução. Com 17 Pidgey, sobram 3 doces, e faltam 9. Testa-o com os quatro casos da fase 5. Pista: pensa no caso de 4 Pidgey, em que não sobra nenhum doce. Quantos faltam aí?

## Antes de terminares

- [ ] O `doces.py` pergunta quantos Pidgey apanhaste e mostra o que tens, os doces, as evoluções e os doces que sobram.
- [ ] O `doces.py` tem o `int` à volta do `input`, e as regras do jogo em constantes.
- [ ] Correste os quatro casos da fase 5, e cada um deu o que calculaste antes de correr.

![Rodapé](../../imagens/rodape.png)
