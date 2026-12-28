![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Ciclo while

## O que vais construir

Vais construir o `passeios.py`, o registo dos teus passeios num jogo de Pokémon, a apanhar Pidgey, um dos mais comuns. O programa lê os Pidgey de cada passeio até se escrever 0 e mostra os passeios e os Pidgey apanhados. Cada Pidgey dá 3 doces, e com 12 doces um deles evolui, ou seja, transforma-se num Pokémon mais forte. No fim, o programa pergunta quantos queres evoluir e diz os doces que ficam. Com três passeios, de 12, 5 e 10 Pidgey, e 5 para evoluir, o ecrã fica assim:

```text
Pidgey deste passeio (0 para terminar)? 12
Pidgey deste passeio (0 para terminar)? 5
Pidgey deste passeio (0 para terminar)? 10
Pidgey deste passeio (0 para terminar)? 0
Passeios: 3
Passeios bons: 2
Pidgey apanhados: 27
Pidgey por passeio, em média: 9.0
Quantos Pidgey queres evoluir? 5
Evoluções feitas: 5
Doces que ficam: 21
```

1. [Fase 1: Ler até à sentinela](#fase-1-ler-até-à-sentinela)
2. [Fase 2: O ciclo que nunca acaba, e o Ctrl+C](#fase-2-o-ciclo-que-nunca-acaba-e-o-ctrlc)
3. [Fase 3: O contador e o acumulador](#fase-3-o-contador-e-o-acumulador)
4. [Fase 4: Ver as voltas com linhas de observação](#fase-4-ver-as-voltas-com-linhas-de-observação)
5. [Fase 5: Contar só algumas voltas](#fase-5-contar-só-algumas-voltas)
6. [Fase 6: A média, só quando há valores](#fase-6-a-média-só-quando-há-valores)
7. [Fase 7: A validação repetida pede o valor outra vez](#fase-7-a-validação-repetida-pede-o-valor-outra-vez)

## O que precisas

- A pasta `lp-python` aberta no VS Code, e um terminal dentro dela.
- O comando que corre o Python no teu computador: `python`, `py` ou `python3`. Neste laboratório aparece `python`, e trocas pelo teu se for outro.

O `passeios.py` é um programa novo, e não precisas dos ficheiros dos laboratórios anteriores.

## Fase 1: Ler até à sentinela

O programa lê os Pidgey de cada passeio com um `while`, até aparecer o 0, a sentinela, e por agora só conta os passeios. Um passeio sem nenhum Pidgey não se regista, e por isso o 0 pode querer dizer "acabou". Rever: [Ler até à sentinela](../04-ciclo-while.md#ler-até-à-sentinela).

1. Cria `passeios.py` na pasta `lp-python`, com esta primeira versão:

   ```python
   # passeios.py: os Pidgey que apanhas em cada passeio, num jogo de Pokémon.
   # Lê os Pidgey de cada passeio até ao 0.

   # O valor que diz que acabaram os passeios.
   SENTINELA = 0

   passeios = 0
   pidgeys = int(input("Pidgey deste passeio (0 para terminar)? "))
   while pidgeys != SENTINELA:
       passeios += 1
       # Ler o valor seguinte é a atualização: sem esta linha, o ciclo nunca acabava.
       pidgeys = int(input("Pidgey deste passeio (0 para terminar)? "))
   print("Passeios:", passeios)
   ```

   O `passeios += 1` soma 1 aos passeios, com a forma curta do guia ([A forma curta da atualização: `+=`](../04-ciclo-while.md#a-forma-curta-da-atualização-)). O `print` do fim fica encostado à margem.

2. Vais testar zero passeios, um e vários. Antes de correres, prevê quantas voltas dá o ciclo em cada caso. Guarda e corre o programa uma vez por caso:

   ```bash
   python passeios.py
   ```

   A resposta:

   | Valores escritos, por ordem | Voltas | A última linha |
   | --- | ---: | --- |
   | 0 | 0 | `Passeios: 0` |
   | 7, 0 | 1 | `Passeios: 1` |
   | 12, 5, 10, 0 | 3 | `Passeios: 3` |

   O que deves ver, no último caso:

   ```text
   Pidgey deste passeio (0 para terminar)? 12
   Pidgey deste passeio (0 para terminar)? 5
   Pidgey deste passeio (0 para terminar)? 10
   Pidgey deste passeio (0 para terminar)? 0
   Passeios: 3
   ```

   O 0 termina o ciclo e nunca é contado. Se quisesses registar também os passeios sem nenhum Pidgey, o 0 passava a ser um dado verdadeiro. A sentinela tinha de ser outro valor, que nenhum passeio pode ter, como o -1. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

### Paragem 1

O `passeios.py` lê os Pidgey de cada passeio até ao 0 e conta os passeios.

## Fase 2: O ciclo que nunca acaba, e o Ctrl+C

Tiras de propósito a atualização, para veres um ciclo que nunca acaba e o parares com Ctrl+C. Sem a leitura do fim do corpo, `pidgeys` nunca muda, e a condição dá sempre `True`. Rever: [O ciclo que nunca acaba, e o Ctrl+C](../04-ciclo-while.md#o-ciclo-que-nunca-acaba-e-o-ctrlc).

1. Na linha 12, a leitura do fim do corpo, escreve um `#` logo antes de `pidgeys`, e deixa os quatro espaços antes do `#`. A linha passa a comentário e deixa de correr. Guarda, corre e escreve `7`.

   O que deves ver: depois do 7, não aparece mais nada, e o terminal não fica pronto para outro comando. O programa está a dar voltas sem parar, muito depressa, sem escrever nada.

2. Para o programa. Clica dentro do terminal e carrega em Ctrl+C: segura a tecla Ctrl e carrega na tecla C. No macOS, a tecla é a Control, e não a Cmd. O que deves ver no fim do ecrã é parecido com isto:

   ```text
   Pidgey deste passeio (0 para terminar)? 7
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\passeios.py", line 10, in <module>
       passeios += 1
       ^^^^^^^^
   KeyboardInterrupt
   ```

   O programa parou. Nalguns terminais, aparece também `^C` antes de `Traceback`.

3. Com a linha 12 ainda em comentário, corre outra vez e escreve logo `0`. O que deves ver: `Passeios: 0`. O programa termina, porque o ciclo dá zero voltas e a linha que falta nunca é precisa.

4. Tira o `#` que escreveste, guarda e corre com `7` e `0`. O que deves ver: `Passeios: 1`. O programa volta a terminar.

### Paragem 2

O `passeios.py` voltou a ler até ao 0, e sabes parar um programa que não acaba.

## Fase 3: O contador e o acumulador

O programa passa a somar os Pidgey de todos os passeios. A variável `passeios` é um contador, e o acumulador `total_pidgeys` soma o valor de cada volta, com `+=`. Rever: [O contador e o acumulador](../04-ciclo-while.md#o-contador-e-o-acumulador).

1. O acumulador começa antes do ciclo, a 0. A seguir à linha `passeios = 0`, acrescenta:

   ```python
   total_pidgeys = 0
   ```

2. Cada volta soma os Pidgey deste passeio, antes de ler os do seguinte. A seguir à linha `passeios += 1`, acrescenta, com os mesmos quatro espaços:

   ```python fragment uma linha do corpo do while, com os quatro espaços
       total_pidgeys += pidgeys
   ```

3. No fim do ficheiro, encostado à margem, acrescenta:

   ```python
   print("Pidgey apanhados:", total_pidgeys)
   ```

4. Guarda e corre com os três passeios, 12, 5, 10 e 0. O que deves ver no fim:

   ```text
   Passeios: 3
   Pidgey apanhados: 27
   ```

   Corre também com o 0 logo à primeira. O que deves ver: `Passeios: 0` e `Pidgey apanhados: 0`. Sem passeios, os dois ficam com o valor com que começaram.

### Paragem 3

O `passeios.py` conta os passeios e soma os Pidgey.

## Fase 4: Ver as voltas com linhas de observação

Prevês a tabela de iterações de um caso e confirma-la no computador. As linhas de observação são `print` provisórios que mostram as variáveis, e escrevem a tabela observada. Rever: [Ver as voltas com linhas de observação](../04-ciclo-while.md#ver-as-voltas-com-linhas-de-observação).

1. Prevê a tabela de iterações para 12, 5, 10 e 0, com uma linha por cada teste da condição e os valores nesse momento. A resposta:

   | Teste | `pidgeys` | `passeios` | `total_pidgeys` | Condição |
   | --- | ---: | ---: | ---: | --- |
   | 1.º | 12 | 0 | 0 | `12 != 0` dá `True` |
   | 2.º | 5 | 1 | 12 | `5 != 0` dá `True` |
   | 3.º | 10 | 2 | 17 | `10 != 0` dá `True` |
   | 4.º | 0 | 3 | 27 | `0 != 0` dá `False` |

2. Logo a seguir à linha do `while`, acrescenta, com quatro espaços:

   ```python fragment duas linhas do corpo do while, com os quatro espaços
       # Linha de observação: tira-a quando acabares de ver as voltas.
       print("(observação) pidgeys =", pidgeys, "passeios =", passeios, "total =", total_pidgeys)
   ```

3. Logo a seguir ao ciclo, antes de `print("Passeios:", passeios)`, acrescenta, encostado à margem:

   ```python
   # Linha de observação: o estado no teste que deu False.
   print("(observação) pidgeys =", pidgeys, "passeios =", passeios, "total =", total_pidgeys)
   ```

4. Guarda, corre e escreve 12, 5, 10 e 0. O que deves ver:

   ```text
   Pidgey deste passeio (0 para terminar)? 12
   (observação) pidgeys = 12 passeios = 0 total = 0
   Pidgey deste passeio (0 para terminar)? 5
   (observação) pidgeys = 5 passeios = 1 total = 12
   Pidgey deste passeio (0 para terminar)? 10
   (observação) pidgeys = 10 passeios = 2 total = 17
   Pidgey deste passeio (0 para terminar)? 0
   (observação) pidgeys = 0 passeios = 3 total = 27
   Passeios: 3
   Pidgey apanhados: 27
   ```

   As quatro linhas de observação são a tabela observada. São iguais às da tabela prevista, linha a linha.

5. Provoca um erro de propósito. Apaga a linha `total_pidgeys += pidgeys` e escreve-a outra vez no fim do corpo, por baixo da leitura do valor seguinte, com quatro espaços. Guarda, corre e escreve os mesmos valores. O que deves ver:

   ```text
   Pidgey deste passeio (0 para terminar)? 12
   (observação) pidgeys = 12 passeios = 0 total = 0
   Pidgey deste passeio (0 para terminar)? 5
   (observação) pidgeys = 5 passeios = 1 total = 5
   Pidgey deste passeio (0 para terminar)? 10
   (observação) pidgeys = 10 passeios = 2 total = 15
   Pidgey deste passeio (0 para terminar)? 0
   (observação) pidgeys = 0 passeios = 3 total = 15
   Passeios: 3
   Pidgey apanhados: 15
   ```

   Não há mensagem de erro, e o total devia ser 27. A primeira linha diferente da tabela prevista é a do 2.º teste, com o total a 5, e não a 12. A soma passou a usar os Pidgey do passeio seguinte: o 12 nunca foi somado, e o 0 foi. Volta a pôr a linha logo a seguir a `passeios += 1`.

6. Apaga as duas linhas de observação e os comentários delas. Guarda e corre outra vez com os três passeios. O que deves ver: `Passeios: 3` e `Pidgey apanhados: 27`, sem nenhuma linha de observação.

### Paragem 4

As linhas de observação já saíram, e a tabela observada coincidiu com a prevista. O ficheiro `passeios.py` completo, como deve estar agora:

```python
# passeios.py: os Pidgey que apanhas em cada passeio, num jogo de Pokémon.
# Lê os Pidgey de cada passeio até ao 0.

# O valor que diz que acabaram os passeios.
SENTINELA = 0

passeios = 0
total_pidgeys = 0
pidgeys = int(input("Pidgey deste passeio (0 para terminar)? "))
while pidgeys != SENTINELA:
    passeios += 1
    total_pidgeys += pidgeys
    # Ler o valor seguinte é a atualização: sem esta linha, o ciclo nunca acabava.
    pidgeys = int(input("Pidgey deste passeio (0 para terminar)? "))
print("Passeios:", passeios)
print("Pidgey apanhados:", total_pidgeys)
```

O contador e o acumulador começam antes do ciclo, e o corpo trata um passeio de cada vez. Os resultados vêm depois do ciclo, encostados à margem.

## Fase 5: Contar só algumas voltas

O programa passa a contar os passeios bons, os que dão 10 Pidgey ou mais. Este contador só aumenta nas voltas em que a condição de um `if` dá `True`. Rever: [Contar só algumas voltas](../04-ciclo-while.md#contar-só-algumas-voltas).

1. A regra dos passeios bons é uma constante. A seguir à linha `SENTINELA = 0`, acrescenta:

   ```python
   # O número de Pidgey a partir do qual um passeio é bom.
   PASSEIO_BOM = 10
   ```

2. O contador novo começa antes do ciclo. A seguir à linha `total_pidgeys = 0`, acrescenta:

   ```python
   passeios_bons = 0
   ```

3. No corpo do ciclo, a seguir a `total_pidgeys += pidgeys`, acrescenta estas linhas, com a indentação que mostram:

   ```python fragment duas linhas do corpo do while, com o if lá dentro
       if pidgeys >= PASSEIO_BOM:
           passeios_bons += 1
   ```

   A linha do aumento fica com oito espaços, porque está dentro do `if`, que está dentro do `while`.

4. A seguir a `print("Passeios:", passeios)`, acrescenta:

   ```python
   print("Passeios bons:", passeios_bons)
   ```

5. Antes de correres, prevê: com 12, 5, 10 e 0, o passeio de 10 Pidgey conta como bom? Guarda, corre e confirma. O que deves ver no fim:

   ```text
   Passeios: 3
   Passeios bons: 2
   Pidgey apanhados: 27
   ```

   Sim, conta: a condição usa `>=`, e `10 >= 10` dá `True`. Os passeios bons são o de 12 e o de 10. O `if` compara os Pidgey de cada passeio, e não o total. Com 9, 9, 9 e 0, são 27 Pidgey e nenhum passeio bom.

6. Provoca um erro de propósito. Na linha da leitura do fim do corpo, a do `input`, acrescenta quatro espaços no início, para ficar com oito, alinhada com `passeios_bons += 1`. Guarda, corre e escreve 12 e depois 5.

   O que deves ver: depois do 5, não aparece mais nada. A leitura passou para dentro do `if`, e um passeio com menos de 10 já não lê o valor seguinte. Carrega em Ctrl+C e tira os quatro espaços que puseste. Guarda e corre com 12, 5, 10 e 0, para confirmares as três linhas do passo 5.

### Paragem 5

O `passeios.py` conta os passeios, os passeios bons e os Pidgey. O corpo conta, soma e, só às vezes, conta um passeio bom, e a leitura do fim do corpo voltou aos quatro espaços.

## Fase 6: A média, só quando há valores

O programa passa a mostrar a média de Pidgey por passeio. Sem passeios, a conta seria 0 a dividir por 0, e por isso a média vai ficar dentro de um `if`. Rever: [A média, só quando há valores](../04-ciclo-while.md#a-média-só-quando-há-valores).

1. Experimenta primeiro sem o `if`. No fim do ficheiro, acrescenta:

   ```python
   media = total_pidgeys / passeios
   print("Pidgey por passeio, em média:", media)
   ```

   Guarda e corre com os passeios de sempre, 12, 5, 10 e 0. O que deves ver na última linha: `Pidgey por passeio, em média: 9.0`.

2. Provoca o erro do dia sem passeios. Corre com o 0 logo à primeira. O que deves ver:

   ```text
   Pidgey deste passeio (0 para terminar)? 0
   Passeios: 0
   Passeios bons: 0
   Pidgey apanhados: 0
   Traceback (most recent call last):
     File "C:\Users\aluno\Documents\lp-python\passeios.py", line 23, in <module>
       media = total_pidgeys / passeios
               ~~~~~~~~~~~~~~^~~~~~~~~~
   ZeroDivisionError: division by zero
   ```

   É um erro de execução: as três linhas dos resultados apareceram, e o programa parou na divisão por zero.

3. Substitui as duas linhas que acrescentaste no passo 1 por estas:

   ```python
   # Sem este if, sem passeios, a conta seria 0 / 0 e o programa parava.
   if passeios > 0:
       media = total_pidgeys / passeios
       print("Pidgey por passeio, em média:", media)
   else:
       print("Não houve passeios, por isso não há média.")
   ```

   O `if` fica encostado à margem, depois do ciclo, e corre uma só vez, com tudo contado. Dentro do ciclo, calculava e escrevia uma média em cada volta, com a contagem a meio.

4. Guarda e corre o programa uma vez por caso. O que deves ver na última linha:

   | Valores escritos | A última linha |
   | --- | --- |
   | 0 | `Não houve passeios, por isso não há média.` |
   | 7, 0 | `Pidgey por passeio, em média: 7.0` |
   | 12, 5, 10, 0 | `Pidgey por passeio, em média: 9.0` |

   O caso sem passeios passa pelo `else`, e os outros dois pelo `if`, com uma volta e com várias.

### Paragem 6

O `passeios.py` mostra a média só quando houve passeios, e o dia sem passeios já não para o programa.

## Fase 7: A validação repetida pede o valor outra vez

No fim, o programa pergunta quantos Pidgey queres evoluir, e só aceita de 0 até às evoluções que os teus doces pagam. Enquanto o número estiver fora desse intervalo, o `while` volta a pedi-lo. Rever: [A validação repetida pede o valor outra vez](../04-ciclo-while.md#a-validação-repetida-pede-o-valor-outra-vez).

1. Cada Pidgey apanhado dá 3 doces, e cada evolução gasta 12. O doce que o jogo devolve em cada evolução não conta, como no laboratório 02. As duas regras são constantes. A seguir à linha `PASSEIO_BOM = 10`, acrescenta:

   ```python
   # Os doces que cada Pidgey apanhado dá, e os que cada evolução gasta.
   DOCES_POR_CAPTURA = 3
   DOCES_POR_EVOLUCAO = 12
   ```

2. O programa passa a fazer mais uma coisa, e o comentário do início deve dizê-lo. Troca a segunda linha do ficheiro por esta:

   ```python
   # Lê os Pidgey de cada passeio até ao 0, e no fim gasta os doces em evoluções.
   ```

3. No fim do ficheiro, depois do `else` da média, deixa uma linha em branco. Acrescenta, encostado à margem, as contas dos doces, a pergunta e a validação:

   ```python
   doces = total_pidgeys * DOCES_POR_CAPTURA
   maximo = doces // DOCES_POR_EVOLUCAO
   evoluir = int(input("Quantos Pidgey queres evoluir? "))
   # Enquanto o número estiver fora de 0 ao máximo, pede-se outra vez.
   while evoluir < 0 or evoluir > maximo:
       evoluir = int(input("Número inválido. Escreve de 0 a " + str(maximo) + ": "))
   ```

   O `//` dá as evoluções completas que os doces pagam. A pergunta repetida junta esse máximo ao texto, com `+` e `str`, como no tema 02. A validação vem depois do primeiro ciclo. O limite dela sai do total de Pidgey, que só se sabe no fim dos passeios.

4. A seguir à validação, encostado à margem, acrescenta os resultados:

   ```python
   print("Evoluções feitas:", evoluir)
   print("Doces que ficam:", doces - evoluir * DOCES_POR_EVOLUCAO)
   ```

5. Guarda e corre. Escreve os três passeios e o 0, e na pergunta das evoluções escreve 8, depois -2 e depois 5. O fim do ecrã deve ser este:

   ```text
   Pidgey por passeio, em média: 9.0
   Quantos Pidgey queres evoluir? 8
   Número inválido. Escreve de 0 a 6: -2
   Número inválido. Escreve de 0 a 6: 5
   Evoluções feitas: 5
   Doces que ficam: 21
   ```

   Os 27 Pidgey dão 81 doces, que pagam 6 evoluções. O 8 e o -2 foram recusados, um de cada lado do intervalo, e o 5 foi aceite à terceira pergunta.

6. Experimenta as fronteiras, com os mesmos passeios. Com 6, o máximo, deves ver `Evoluções feitas: 6` e `Doces que ficam: 9`. Com 7, a pergunta repete-se, e acabas com um número válido. Com 0, deves ver `Evoluções feitas: 0` e `Doces que ficam: 81`.

7. Provoca um erro de propósito. Na linha do `while` da validação, escreve a condição de um número válido: `while evoluir >= 0 and evoluir <= maximo:`. Antes de correres, prevê o que acontece com 5. Guarda, corre com 12, 5, 10 e 0, e escreve 5 e depois 8.

   O que deves ver: o 5 é recusado, e o 8 é aceite, com `Evoluções feitas: 8` e `Doces que ficam: -15`. O ciclo continua enquanto a condição dá `True`, e por isso a sua condição tem de descrever um número inválido. Volta a pôr `while evoluir < 0 or evoluir > maximo:`, guarda e corre com 5, para confirmares `Doces que ficam: 21`.

### Paragem 7

O `passeios.py` está completo. O ficheiro, como deve estar agora:

```python
# passeios.py: os Pidgey que apanhas em cada passeio, num jogo de Pokémon.
# Lê os Pidgey de cada passeio até ao 0, e no fim gasta os doces em evoluções.

# O valor que diz que acabaram os passeios.
SENTINELA = 0
# O número de Pidgey a partir do qual um passeio é bom.
PASSEIO_BOM = 10
# Os doces que cada Pidgey apanhado dá, e os que cada evolução gasta.
DOCES_POR_CAPTURA = 3
DOCES_POR_EVOLUCAO = 12

passeios = 0
total_pidgeys = 0
passeios_bons = 0
pidgeys = int(input("Pidgey deste passeio (0 para terminar)? "))
while pidgeys != SENTINELA:
    passeios += 1
    total_pidgeys += pidgeys
    if pidgeys >= PASSEIO_BOM:
        passeios_bons += 1
    # Ler o valor seguinte é a atualização: sem esta linha, o ciclo nunca acabava.
    pidgeys = int(input("Pidgey deste passeio (0 para terminar)? "))
print("Passeios:", passeios)
print("Passeios bons:", passeios_bons)
print("Pidgey apanhados:", total_pidgeys)
# Sem este if, sem passeios, a conta seria 0 / 0 e o programa parava.
if passeios > 0:
    media = total_pidgeys / passeios
    print("Pidgey por passeio, em média:", media)
else:
    print("Não houve passeios, por isso não há média.")

doces = total_pidgeys * DOCES_POR_CAPTURA
maximo = doces // DOCES_POR_EVOLUCAO
evoluir = int(input("Quantos Pidgey queres evoluir? "))
# Enquanto o número estiver fora de 0 ao máximo, pede-se outra vez.
while evoluir < 0 or evoluir > maximo:
    evoluir = int(input("Número inválido. Escreve de 0 a " + str(maximo) + ": "))
print("Evoluções feitas:", evoluir)
print("Doces que ficam:", doces - evoluir * DOCES_POR_EVOLUCAO)
```

O programa tem dois ciclos, um a seguir ao outro. O primeiro junta os passeios até ao 0, e o segundo só deixa passar um número de evoluções que os doces pagam.

Corre-o uma última vez com o caso sem passeios: escreve 0, e na pergunta das evoluções escreve 5 e depois 0. A pergunta repetida diz `Número inválido. Escreve de 0 a 0:`, e no fim aparecem `Evoluções feitas: 0` e `Doces que ficam: 0`.

## Se alguma coisa falhar

1. O ficheiro está guardado? O Python corre a versão guardada, e não a que vês no editor.
2. O caminho que aparece antes do cursor, no terminal, acaba em `lp-python`? Se não acabar, abre outro terminal.
3. A linha começa por `>>>`? Estás na consola do Python: escreve `exit()`.
4. Não sabes criar o `passeios.py` ou abrir o terminal? Vê a [fase 1 do laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#fase-1-correr-um-programa).
5. A tua mensagem não é igual à do laboratório? As mensagens daqui são as do Python 3.14. Noutra versão, as palavras e os sinais por baixo da linha podem mudar, e o caminho do ficheiro é outro em cada computador.

### O programa não termina

Olha para o cursor. À frente de uma pergunta, o programa está à espera da tua resposta. Numa linha vazia, é um ciclo que não acaba: carrega em Ctrl+C. Depois, procura a leitura do fim do corpo, que falta ou ficou dentro do `if`.

### O Ctrl+C não para o programa

Clica primeiro dentro do terminal, para ele ficar com o cursor. No Windows, se houver texto selecionado no terminal, o Ctrl+C copia-o: clica no terminal, sem arrastar, e carrega outra vez.

### `ValueError: invalid literal for int() with base 10: ''`

Carregaste em Enter sem escrever nada. A mesma mensagem, com outro texto no fim, aparece quando escreves uma letra ou um número com casas decimais. Corre outra vez e escreve só números inteiros.

### Escreves 0 e o programa continua a perguntar

A leitura do fim do corpo ficou sem o `int`. O 0 fica guardado como o texto `"0"`, que é diferente do número 0, e a condição continua a dar `True`.

### `TypeError: unsupported operand type(s) for +=: 'int' and 'str'`

Uma das leituras dos Pidgey ficou sem o `int`, e o `+=` não soma um texto a um número. A mensagem aponta a linha da soma, mas a causa está na leitura.

### `ZeroDivisionError: division by zero`

A divisão da média não está dentro do `if passeios > 0:`. Confirma que as duas linhas da média têm quatro espaços, por baixo do `if`.

### Os resultados aparecem várias vezes

Um `print` dos resultados ficou com quatro espaços, dentro do ciclo. Os `print` dos resultados ficam encostados à margem.

## Desafios

Nos três desafios, o programa continua a perguntar pelas evoluções. Responde 0, que não muda estes resultados.

1. As caixas. Os Pokémon guardam-se em caixas, e cada caixa leva 30. No fim, o programa diz também quantas caixas enches com os Pidgey apanhados e quantos sobram. Com 40, 20 e 0, são 2 caixas cheias e sobram 0; com 12, 5, 10 e 0, são 0 caixas cheias e sobram 27. Pista: as contas das caixas são como as das evoluções, no laboratório do tema 02.

2. As Poké Balls. Um Pokémon apanha-se com uma bola, a Poké Ball, e cada Pidgey apanhado gasta uma. Em cada passeio levas 20, e por isso não podes apanhar mais de 20 Pidgey. Um número maior do que 20, ou negativo, é um engano. Quando isso acontece, o programa volta a perguntar os Pidgey daquele passeio. Com 12, 25, 5, -3, 10 e 0, o 25 e o -3 são recusados, e no fim aparecem 3 passeios e 27 Pidgey. Testa-o também com 25 logo à primeira, e depois 7 e 0. Pista: os Pidgey leem-se em dois sítios, e os dois precisam da validação.

3. A meta. Queres apanhar 25 Pidgey. Depois do ciclo, o programa escreve em que passeio atingiste a meta, como `Meta atingida no passeio 3.`. Se não a atingiste, escreve quantos faltam, como `Faltam 13 Pidgey para a meta.`. Testa-o com 12, 5, 10 e 0, com 30, 4 e 0, com 12 e 0, e com o 0 logo à primeira. Pista: o passeio da meta descobre-se dentro do ciclo, na primeira volta em que o total chega aos 25.

## Antes de terminares

- [ ] O `passeios.py` lê os Pidgey de cada passeio até ao 0 e mostra os passeios, os passeios bons, os Pidgey e a média.
- [ ] Correste os três casos da fase 6, sem passeios, com um e com vários, e cada um deu a última linha da tabela.
- [ ] As linhas de observação já saíram do programa.
- [ ] A pergunta das evoluções só aceita de 0 até ao máximo que os doces pagam, e as contas usam as constantes `DOCES_POR_CAPTURA` e `DOCES_POR_EVOLUCAO`.

![Rodapé](../../imagens/rodape.png)
