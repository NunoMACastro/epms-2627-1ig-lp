![Cabeçalho](../../imagens/cabecalho.png)

# Laboratório: Seleção

## O que vais construir

Num jogo de Pokémon, apanhas criaturas, como o Pidgey, e cada captura dá-te doces. Um Pidgey evolui com 12 doces, ou seja, transforma-se num Pokémon mais forte. Vais construir o `evoluir.py`, que diz se os teus doces chegam para os Pidgey que queres evoluir. Tens 36 doces, e podes pedir de 1 a 5 evoluções de cada vez. O programa pergunta quantos Pidgey queres evoluir e responde que o pedido é inválido, aceite ou recusado. Com 3 Pidgey e com 4, o ecrã fica assim:

```text
Quantos Pidgey queres evoluir (1 a 5)? 3
Pedido aceite. Evoluções feitas: 3
Doces que tens: 0
```

```text
Quantos Pidgey queres evoluir (1 a 5)? 4
Pedido recusado. Faltam 12 doces.
Doces que tens: 36
```

1. [Fase 1: As comparações dão `True` ou `False`](#fase-1-as-comparações-dão-true-ou-false)
2. [Fase 2: Decidir com `if`](#fase-2-decidir-com-if)
3. [Fase 3: Dois caminhos: `if` e `else`](#fase-3-dois-caminhos-if-e-else)
4. [Fase 4: Mais de dois caminhos: a cadeia com `elif`](#fase-4-mais-de-dois-caminhos-a-cadeia-com-elif)
5. [Fase 5: Validar um valor: dentro e fora de um intervalo](#fase-5-validar-um-valor-dentro-e-fora-de-um-intervalo)
6. [Fase 6: Os casos de teste de cada ramo](#fase-6-os-casos-de-teste-de-cada-ramo)

## O que precisas

- A pasta `lp-python`, aberta no VS Code, com o terminal aberto dentro dela. Se não a tiveres, cria-a como no [laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#preparar-o-projeto).
- O teu comando para correr programas, `python`, `py` ou `python3`. Onde o texto diz `python`, usa o teu.

Este laboratório começa um programa novo, e não precisa do `doces.py`.

## Fase 1: As comparações dão `True` ou `False`

Experimentas comparações na consola, sem criar ficheiros. Uma comparação é uma pergunta de sim ou não, e responde `True` ou `False`. Rever: [As comparações dão `True` ou `False`](../03-selecao.md#as-comparações-dão-true-ou-false).

1. Entra na consola. O que deves ver: a versão do Python e `>>>`.

2. Guarda um valor e faz duas perguntas. Escreve cada linha a seguir ao `>>>`. O que deves ver:

   ```text
   >>> doces = 36
   >>> doces >= 24
   True
   >>> doces >= 48
   False
   ```

   A atribuição não responde nada. Com 36 doces, um pedido que gasta 24 cabe, e um que gasta 48 não cabe.

3. Faz mais perguntas, sem mudar o valor. O que deves ver:

   ```text
   >>> doces == 36
   True
   >>> doces != 36
   False
   >>> type(doces == 36)
   <class 'bool'>
   >>> doces
   36
   ```

   Perguntar não muda nada, e `doces` continua com 36. O `<=` e o `<` só discordam no próprio 36: `doces <= 36` dá `True`, e `doces < 36` dá `False`.

4. Compara textos. Prevê cada resposta antes de carregares em Enter:

   ```python
   "Pidgey" == "Pidgey"
   "Pidgey" == "pidgey"
   ```

   O que deves ver:

   ```text
   >>> "Pidgey" == "Pidgey"
   True
   >>> "Pidgey" == "pidgey"
   False
   ```

   O `P` maiúsculo e o `p` minúsculo são caracteres diferentes.

5. Sai da consola, com `exit()`. O que deves ver: o terminal outra vez, sem o `>>>`.

### Paragem 1

Não ficou nenhum ficheiro novo na pasta.

## Fase 2: Decidir com `if`

O programa passa a aceitar o pedido só quando os doces chegam. As instruções que dependem da condição ficam num bloco, quatro espaços para dentro. Rever: [Decidir com `if`](../03-selecao.md#decidir-com-if).

1. Cria o ficheiro `evoluir.py` na pasta `lp-python`, com esta primeira versão, ainda sem decisão:

   ```python
   # evoluir.py: os doces que gastas a evoluir Pidgey, num jogo de Pokémon.
   # Pedes quantos queres evoluir, e o programa aceita ou recusa o pedido.

   # A regra do jogo, que não muda enquanto o programa corre.
   DOCES_POR_EVOLUCAO = 12

   doces = 36
   quantos = int(input("Quantos Pidgey queres evoluir? "))
   precisos = quantos * DOCES_POR_EVOLUCAO

   print("Doces que tens:", doces)
   ```

2. Guarda e corre:

   ```bash
   python evoluir.py
   ```

   Escreve `2`. O que deves ver: a pergunta e `Doces que tens: 36`. Isto quer dizer que o programa lê o pedido, mas ainda não decide nada. Se aparecer outra coisa, vê [Se alguma coisa falhar](#se-alguma-coisa-falhar).

3. Acrescenta a decisão. Em `evoluir.py`, a seguir à linha em branco que está depois de `precisos`, acrescenta:

   ```python
   # O bloco do if só corre quando os doces chegam para o pedido.
   if precisos <= doces:
       doces = doces - precisos
       print("Pedido aceite. Evoluções feitas:", quantos)
   ```

   Quando carregas em Enter depois dos dois pontos, o VS Code já começa a linha seguinte com quatro espaços. O `print` dos doces que tens fica encostado à margem.

4. Guarda e corre com `2`. O que deves ver:

   ```text
   Quantos Pidgey queres evoluir? 2
   Pedido aceite. Evoluções feitas: 2
   Doces que tens: 12
   ```

   Corre outra vez, com a seta para cima e Enter, e escreve `4`. O que deves ver:

   ```text
   Quantos Pidgey queres evoluir? 4
   Doces que tens: 36
   ```

   Dois Pidgey precisam de 24 doces, e o bloco correu. Quatro precisam de 48, e o bloco foi saltado.

5. Provoca um erro de propósito. Apaga os dois pontos do fim da linha do `if`, guarda e corre. O que deves ver:

   ```text
     File "C:\Users\aluno\Documents\lp-python\evoluir.py", line 12
       if precisos <= doces
                           ^
   SyntaxError: expected ':'
   ```

   É um erro de sintaxe, e por isso a pergunta nem apareceu. Volta a pôr os dois pontos e guarda.

6. Provoca um erro de lógica. Põe quatro espaços no início da última linha, a dos doces que tens. Guarda, corre e escreve `4`. O que deves ver: só a pergunta, e mais nada, porque a linha passou para dentro do bloco, que foi saltado. Tira os quatro espaços e guarda.

### Paragem 2

O `evoluir.py` aceita um pedido quando os doces chegam, e desconta-os. Com um pedido em que não chegam, mostra só os doces que tens.

## Fase 3: Dois caminhos: `if` e `else`

O programa passa a responder também quando os doces não chegam. É o `Senão` do pseudocódigo, que se escreve `else`, sem condição. Rever: [Dois caminhos: `if` e `else`](../03-selecao.md#dois-caminhos-if-e-else).

1. Em `evoluir.py`, entre o bloco do `if` e o `print` dos doces que tens, acrescenta:

   ```python fragment continua o if
   else:
       # Esta conta só se faz quando o pedido é recusado.
       faltam = precisos - doces
       print("Pedido recusado. Faltam", faltam, "doces.")
   ```

2. Guarda, corre e escreve `4`. O que deves ver:

   ```text
   Quantos Pidgey queres evoluir? 4
   Pedido recusado. Faltam 12 doces.
   Doces que tens: 36
   ```

   A condição deu `False`, e correu o bloco do `else`. Os doces não mudaram, porque o desconto está no bloco do `if`.

3. Experimenta o limite. Corre com `3`. O que deves ver: `Pedido aceite. Evoluções feitas: 3` e `Doces que tens: 0`. Três Pidgey precisam de 36 doces, e `36 <= 36` dá `True`. O 3 é o maior pedido que cabe, e o 4 é o primeiro que já não cabe.

4. Provoca um erro no limite. Na linha do `if`, troca o `<=` por `<`. Prevê o que aparece com 3 Pidgey, guarda e corre. O que deves ver:

   ```text
   Quantos Pidgey queres evoluir? 3
   Pedido recusado. Faltam 0 doces.
   Doces que tens: 36
   ```

   É um erro de lógica, sem mensagem: `36 < 36` dá `False`. Com 2 ou com 4, os dois operadores dão a mesma resposta. Volta a pôr `<=`, guarda, corre com `3` e confirma `Pedido aceite`.

5. Experimenta um pedido que não faz sentido. Corre com `-2`. O que deves ver: `Pedido aceite. Evoluções feitas: -2` e `Doces que tens: 60`. Descontar menos 24 é somar 24, e o programa está a dar doces de graça.

### Paragem 3

O programa aceita os pedidos quando os doces chegam e recusa os outros, com os doces que faltam.

## Fase 4: Mais de dois caminhos: a cadeia com `elif`

A decisão passa a ter três ramos: inválido, aceite e recusado. A validação vem em primeiro lugar, numa cadeia com `elif`. Rever: [Mais de dois caminhos: a cadeia com `elif`](../03-selecao.md#mais-de-dois-caminhos-a-cadeia-com-elif).

1. Em `evoluir.py`, substitui o comentário e a linha do `if` por estas:

   ```python fragment o elif continua nas linhas de baixo
   # A validação vem primeiro: um pedido sem Pidgey não se aceita nem se recusa.
   if quantos < 1:
       print("Pedido inválido: pede pelo menos 1 Pidgey.")
   elif precisos <= doces:
   ```

   As duas linhas de baixo ficam como estão e passam a ser o bloco do `elif`.

2. Guarda e corre com `-2`, com `0` e com `1`. O que deves ver com -2:

   ```text
   Quantos Pidgey queres evoluir? -2
   Pedido inválido: pede pelo menos 1 Pidgey.
   Doces que tens: 36
   ```

   Com 0, a mesma resposta. Com 1, `Pedido aceite. Evoluções feitas: 1` e `Doces que tens: 24`.

   A ordem dos ramos conta. Com a pergunta dos doces em primeiro lugar, o -2 era aceite, porque `-24 <= 36` dá `True`, e a cadeia acabava aí. Nenhum pedido chegava ao ramo do inválido.

### Paragem 4

O programa tem três respostas, e os pedidos de menos de 1 Pidgey já não mexem nos doces.

## Fase 5: Validar um valor: dentro e fora de um intervalo

Aqui, só podes evoluir até 5 Pidgey de cada vez, e por isso os pedidos válidos são de 1 a 5. Um pedido é inválido abaixo de 1 ou acima de 5, e as duas comparações ligam-se com `or`. Rever: [Validar um valor: dentro e fora de um intervalo](../03-selecao.md#validar-um-valor-dentro-e-fora-de-um-intervalo).

1. Os limites passam a constantes. Em `evoluir.py`, substitui a linha `# A regra do jogo, que não muda enquanto o programa corre.` e a da constante por estas quatro:

   ```python
   # As regras do jogo, que não mudam enquanto o programa corre.
   DOCES_POR_EVOLUCAO = 12
   MINIMO_EVOLUCOES = 1
   MAXIMO_EVOLUCOES = 5
   ```

2. Na linha da leitura, muda a pergunta, para quem usa o programa saber o limite:

   ```python
   quantos = int(input("Quantos Pidgey queres evoluir (1 a 5)? "))
   ```

   Guarda, corre e escreve `2`. O que deves ver: a pergunta nova e `Pedido aceite. Evoluções feitas: 2`.

3. Substitui o comentário, o `if` e o seu `print` por estas linhas:

   ```python
   # A validação vem primeiro: um pedido fora dos limites não se aceita nem se recusa.
   if quantos < MINIMO_EVOLUCOES or quantos > MAXIMO_EVOLUCOES:
       print("Pedido inválido: pede de", MINIMO_EVOLUCOES, "a", MAXIMO_EVOLUCOES, "Pidgey.")
   ```

4. Guarda e corre com 5 e com 6. O que deves ver:

   ```text
   Quantos Pidgey queres evoluir (1 a 5)? 5
   Pedido recusado. Faltam 24 doces.
   Doces que tens: 36
   ```

   ```text
   Quantos Pidgey queres evoluir (1 a 5)? 6
   Pedido inválido: pede de 1 a 5 Pidgey.
   Doces que tens: 36
   ```

   O 5 é válido, e passa à pergunta dos doces. O 6 já está fora do intervalo. Um pedido válido tem de cumprir duas comparações, e por isso a condição dele escrevia-se com `and`: `quantos >= MINIMO_EVOLUCOES and quantos <= MAXIMO_EVOLUCOES`.

5. Provoca um erro de propósito. Na linha do `if`, troca o `or` por `and`. Prevê o que aparece com 6, guarda e corre. O que deves ver com 6: `Pedido recusado. Faltam 36 doces.`. E com 0: `Pedido aceite. Evoluções feitas: 0`. Nenhum número é ao mesmo tempo menor do que 1 e maior do que 5, e nenhum pedido chega ao ramo do inválido. Volta a pôr `or`, guarda, corre com `6` e confirma `Pedido inválido`.

### Paragem 5

O programa valida o pedido, aceita-o quando os doces chegam e recusa-o quando não chegam. O ficheiro `evoluir.py` completo, como deve estar agora:

```python
# evoluir.py: os doces que gastas a evoluir Pidgey, num jogo de Pokémon.
# Pedes quantos queres evoluir, e o programa aceita ou recusa o pedido.

# As regras do jogo, que não mudam enquanto o programa corre.
DOCES_POR_EVOLUCAO = 12
MINIMO_EVOLUCOES = 1
MAXIMO_EVOLUCOES = 5

doces = 36
quantos = int(input("Quantos Pidgey queres evoluir (1 a 5)? "))
precisos = quantos * DOCES_POR_EVOLUCAO

# A validação vem primeiro: um pedido fora dos limites não se aceita nem se recusa.
if quantos < MINIMO_EVOLUCOES or quantos > MAXIMO_EVOLUCOES:
    print("Pedido inválido: pede de", MINIMO_EVOLUCOES, "a", MAXIMO_EVOLUCOES, "Pidgey.")
elif precisos <= doces:
    doces = doces - precisos
    print("Pedido aceite. Evoluções feitas:", quantos)
else:
    # Esta conta só se faz quando o pedido é recusado.
    faltam = precisos - doces
    print("Pedido recusado. Faltam", faltam, "doces.")
print("Doces que tens:", doces)
```

As constantes e a leitura vêm primeiro. A cadeia tem os três ramos, e os doces que tens aparecem no fim, em qualquer caso.

## Fase 6: Os casos de teste de cada ramo

Corres o programa com um caso por ramo e três por limite, e comparas com o que calculaste antes. Os limites são o 1, o 3 e o 5. Rever: [Os casos de teste de cada ramo](../03-selecao.md#os-casos-de-teste-de-cada-ramo).

```mermaid
graph LR
    A["até 0: inválido"] --- B["1 a 3: aceite"] --- C["4 e 5: recusado"] --- D["6 ou mais: inválido"]
```

O diagrama mostra as quatro zonas dos pedidos, e de onde vem cada limite.

1. Os casos de teste são os pedidos de 0 a 6 Pidgey. Antes de correres, calcula o que o programa deve mostrar em cada um. A resposta:

   | Pidgey | Ramo | Resposta esperada | Doces no fim | Porque se escolheu |
   | ---: | --- | --- | ---: | --- |
   | 0 | inválido | `Pedido inválido: pede de 1 a 5 Pidgey.` | 36 | Abaixo do limite de baixo |
   | 1 | aceite | `Pedido aceite. Evoluções feitas: 1` | 24 | O limite de baixo |
   | 2 | aceite | `Pedido aceite. Evoluções feitas: 2` | 12 | Acima do limite de baixo e abaixo do limite dos doces |
   | 3 | aceite | `Pedido aceite. Evoluções feitas: 3` | 0 | O limite dos doces |
   | 4 | recusado | `Pedido recusado. Faltam 12 doces.` | 36 | Acima do limite dos doces e abaixo do limite de cima |
   | 5 | recusado | `Pedido recusado. Faltam 24 doces.` | 36 | O limite de cima |
   | 6 | inválido | `Pedido inválido: pede de 1 a 5 Pidgey.` | 36 | Acima do limite de cima |

2. Corre o programa sete vezes, com a seta para cima, e compara as duas últimas linhas do ecrã com a tabela. Com 0, deves ver:

   ```text
   Quantos Pidgey queres evoluir (1 a 5)? 0
   Pedido inválido: pede de 1 a 5 Pidgey.
   Doces que tens: 36
   ```

   Um pedido do meio, como o 2, dava o resultado certo mesmo com os erros que provocaste nas fases 3 e 5. O `<` no lugar do `<=` só se nota com 3 Pidgey, e o `and` no lugar do `or` nota-se com 0 e com 6.

3. Se um caso falhar, depura com método. Rever: [Depurar com método, agora no computador](../01-do-algoritmo-ao-programa.md#depurar-com-método-agora-no-computador). Corrige só a causa e volta a correr os sete casos. Num comentário no fim do `evoluir.py`, escreve as três linhas sobre o erro: o caso, a causa e o que mudaste.

### Paragem 6

Os sete casos da tabela passaram.

## Se alguma coisa falhar

1. Guardaste as alterações? Só o que está guardado corre.
2. O terminal está em `lp-python`? O caminho antes do `>` ou do `%` tem de acabar nessa pasta.
3. Aparece `>>>`? Estás na consola, e sais com `exit()`. Para entrares, vê a [fase 2 do laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#fase-2-a-consola-do-python).
4. O terminal não responde? O programa espera que escrevas um número, a seguir à pergunta.
5. Falta-te criar o `evoluir.py`, e já não sabes como? Vê a [fase 1 do laboratório 01](01-do-algoritmo-ao-programa-laboratorio.md#fase-1-correr-um-programa).
6. A tua mensagem tem outras palavras? As deste laboratório são as do Python 3.14. O nome do erro é o mesmo noutras versões, e o caminho do ficheiro muda.

### `SyntaxError: expected ':'`

Faltam os dois pontos no fim de uma linha com `if`, `elif` ou `else`.

### `IndentationError`

Uma linha de um bloco não tem os quatro espaços, ou tem um recuo que não corresponde a nenhum nível. O `elif` e o `else` ficam na coluna do `if`.

### `SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?`

Escreveste um só `=` numa condição. Para perguntar, usam-se dois.

### `TypeError: ... not supported between instances of 'str' and 'int'`

A leitura do pedido ficou sem o `int`. A causa está na linha do `input`, e não na do `if`.

### Aparecem duas respostas, ou falta uma linha

Uma linha ficou no bloco errado. Se a linha dos doces que tens não aparece num dos casos, ficou dentro de um bloco. Se aparecem duas respostas, um `elif` foi escrito como `if`.

## Desafios

1. Sem doces. Quando um pedido aceite te deixa com 0 doces, o jogo avisa: `Ficaste sem doces.`. Acrescenta o aviso e testa-o com os sete casos da fase 6. Pista: o aviso só faz sentido depois de um pedido aceite.

2. O Eevee. O programa passa a evoluir também o Eevee, que gasta 25 doces. Aqui, os 36 doces servem para os dois. O programa pergunta primeiro qual é o Pokémon, com `P` ou `E`, e depois quantos queres evoluir. Uma letra que não seja `P` nem `E` dá `Pokémon inválido.`, depois das duas perguntas. Escolhe os casos de teste, com um para cada resposta e para cada Pokémon, e escreve-os num comentário no fim do ficheiro. Pista: os doces de cada evolução passam a depender de uma decisão, que vem antes da conta dos doces. Com uma letra inválida, essa conta não se faz.

3. As capturas que faltam. Quando o pedido é recusado, o jogo diz também quantos Pidgey tens de apanhar, sabendo que cada captura dá 3 doces. Com 4 Pidgey faltam 12 doces, e o programa escreve `Capturas que faltam: 4`. Testa-o com 4 e com 5 Pidgey, e depois a começar com 38 doces. Pista: pensa no caso em que os doces que faltam não são uma conta certa de 3 em 3.

## Antes de terminares

- [ ] O `evoluir.py` pergunta quantos Pidgey queres evoluir e dá uma de três respostas: inválido, aceite ou recusado.
- [ ] Os limites do pedido estão em constantes, e a validação vem em primeiro lugar na cadeia.
- [ ] Correste os sete casos da fase 6, e cada um deu o que calculaste antes de correr.

![Rodapé](../../imagens/rodape.png)
