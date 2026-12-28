![Cabeçalho](../imagens/cabecalho.png)

# Pseudocódigo

Neste guia, os algoritmos ganham uma escrita própria, o pseudocódigo. O estado passa a ter nomes, as variáveis, e cada valor tem um tipo. Fazes contas, usas funções que já vêm feitas e segues um algoritmo à mão, numa tabela de trace. Trabalhas em papel.

Usa o contrato e o estado do tema 01. Rever: [O contrato do problema](01-do-problema-ao-algoritmo.md#o-contrato-do-problema-entradas-saídas-restrições-e-condições), [Exemplos concretos](01-do-problema-ao-algoritmo.md#exemplos-concretos) e [Ação e estado](01-do-problema-ao-algoritmo.md#ação-e-estado). Para praticar: [ficha de exercícios](exercicios/02-pseudocodigo-exercicios.md).

## Neste guia

1. [Uma notação própria para algoritmos](#uma-notação-própria-para-algoritmos)
2. [Variáveis e estado](#variáveis-e-estado)
3. [Tipos de dados](#tipos-de-dados)
4. [Constantes](#constantes)
5. [Onde nasce uma variável, e com que tipo](#onde-nasce-uma-variável-e-com-que-tipo)
6. [Atribuição: dar um valor não é perguntar se é igual](#atribuição-dar-um-valor-não-é-perguntar-se-é-igual)
7. [Ler e escrever](#ler-e-escrever)
8. [Expressões aritméticas](#expressões-aritméticas)
9. [Funções predefinidas](#funções-predefinidas)
10. [Sequência](#sequência)
11. [A forma do pseudocódigo nas aulas](#a-forma-do-pseudocódigo-nas-aulas)
12. [A tabela de trace](#a-tabela-de-trace)
13. [Exemplo guiado: os doces do Pidgey](#exemplo-guiado-os-doces-do-pidgey)

## Uma notação própria para algoritmos

No guia 01, escreveste algoritmos em português, em passos numerados. O português deixa passar ambiguidades sem dar sinal. "Esperar um pouco" parece uma instrução, mas duas pessoas esperam tempos diferentes.

Uma linguagem de programação, como o Python, não tem esse problema, porque cada instrução tem um só significado. Mas tem regras de escrita rígidas. Um parêntese esquecido impede o programa de correr, mesmo com o raciocínio certo.

O **pseudocódigo** fica a meio caminho. É texto escrito com um vocabulário pequeno: umas poucas palavras e sinais, sempre com o mesmo significado. "Pseudo" quer dizer falso: o pseudocódigo parece código, mas nenhum computador o executa. Serve para pensar, com a atenção no raciocínio e não na pontuação.

## Variáveis e estado

Nos jogos de Pokémon, os jogadores são treinadores: apanham umas criaturas, os Pokémon, e treinam-nas. No Centro Pokémon do guia 01, onde as levam a curar, o estado era uma fotografia: "senha 14 ao balcão, 6 pessoas à espera". Com o pseudocódigo, cada parte dessa fotografia ganha um nome. `senhaAtual` vale 14, e `pessoasAEspera` vale 6.

```mermaid
graph LR
    A["senhaAtual = 14<br>pessoasAEspera = 6"] -- "chamar a senha seguinte" --> B["senhaAtual = 15<br>pessoasAEspera = 5"]
```

Uma **variável** é um espaço com um nome, onde se guarda um valor que pode mudar enquanto o algoritmo é executado. Imagina uma caixa com uma etiqueta. A etiqueta é o nome e não muda. O conteúdo é o valor e pode ser trocado. Quando entra um valor novo, o antigo sai e não fica guardado em lado nenhum.

O estado de um algoritmo, num momento, passa a ser o valor de todas as suas variáveis nesse momento. Cada instrução que muda uma variável muda o estado.

O nome deve dizer o que a variável guarda: `docesQueSobram` diz, e `x` não diz. Nos algoritmos desta disciplina, os nomes das variáveis seguem três regras:

- começam por letra minúscula;
- não têm espaços: as palavras juntam-se, e cada uma a partir da segunda começa por maiúscula, como em `precoEmCentimos`;
- não têm acentos nem cedilhas, porque as linguagens de programação nem sempre os aceitam: escreve-se `preco`, e não `preço`.

## Tipos de dados

Uma equipa nunca tem 2,5 Pokémon, e com o nome de um treinador não se fazem contas. Cada variável guarda valores de um **tipo**, que decide que valores são possíveis e o que se pode fazer com eles. Nas aulas usam-se quatro:

| Tipo | Guarda | Exemplos | O que se faz com ele |
| --- | --- | --- | --- |
| `int` | números inteiros | `12`, `0`, `-3` | contas com unidades inteiras |
| `float` | números com parte decimal | `1.5`, `0.75` | contas em que a parte decimal interessa |
| `string` | texto, entre aspas | `"Ana"`, `"Pikachu"` | mostrar e guardar; não se fazem contas |
| `bool` | só um de dois valores | `true` (verdadeiro), `false` (falso) | guardar a resposta a uma pergunta de sim ou não |

No pseudocódigo e nas tabelas, a parte decimal separa-se com um ponto, `1.5`, e no texto em português continua a vírgula, 1,5.

O tipo escolhe-se pelo que o valor representa e pelo que vais fazer com ele, e não pelo aspeto. Um número de alunos é um `int`, porque não há meio aluno. Um peso em quilogramas e uma média são `float`. O nome de um Pokémon é uma `string`. "O jogo está guardado?" é um `bool`: uma variável `jogoGuardado` com `false` diz que ainda não está.

O dinheiro guarda-se em cêntimos, num `int`: 3,49 euros são 349 cêntimos. Quando um número tem parte decimal, o computador guarda-o muitas vezes com um pequeno erro. Num preço, nem um erro pequeno se aceita, e com cêntimos inteiros as contas dão sempre o valor exato.

Um número de telefone só tem algarismos e é uma `string`, porque ninguém soma dois telefones. Guardado como número, perdia um zero que tivesse à esquerda e não podia ter o + de +351. Na dúvida, pergunta: vou fazer contas com este valor? Se não, é quase sempre uma `string`.

As aspas também contam. `12` é um número, e `"12"` é um texto com dois caracteres, o 1 e o 2. Com aspas, é texto; sem aspas, é um número, um nome, `true` ou `false`.

<details>
<summary>Para ires mais longe: de onde vêm os nomes dos tipos</summary>

Os nomes vêm do inglês. `int` vem de *integer*, que quer dizer inteiro. `float` vem de *floating point*, "vírgula flutuante", a forma como o computador guarda os números com parte decimal. `string` quer dizer "fio": um texto é uma fila de caracteres, como as missangas de um colar. `bool` vem de George Boole, um matemático inglês do século XIX que estudou a lógica do verdadeiro e do falso. Em Python, os tipos chamam-se `int`, `float`, `str` e `bool`, e os valores lógicos escrevem-se com maiúscula, `True` e `False`.

</details>

## Constantes

O Pidgey é um Pokémon pequeno, em forma de pássaro. Cada um que apanhas dá-te doces e, com 12 doces, um Pidgey evolui, isto é, passa a um Pokémon mais forte. Esse 12 é uma regra do jogo, e não um dado que muda de jogador para jogador. Escrito solto numa conta, ninguém sabe o que quer dizer: tanto podiam ser os meses do ano como uma idade.

Uma **constante** é um valor com nome que não muda durante o algoritmo. Cria-se numa linha própria, no início, antes de ser usada, com a palavra `const` à frente:

```text
const DOCES_POR_EVOLUCAO = 12
```

Lê-se "a constante DOCES_POR_EVOLUCAO vale 12". O nome escreve-se em maiúsculas, com traço baixo entre as palavras, para se distinguir das variáveis à primeira vista. A constante não leva tipo, porque o valor dela está à vista na mesma linha: `12` é um `int`.

O nome diz o que o número significa. E, se o jogo passar a pedir 15 doces, muda-se uma linha, e o resto do algoritmo fica igual. Sem a constante, terias de procurar todos os 12 espalhados pelo algoritmo, com o risco de esquecer um.

A constante recebe o valor na linha do `const` e nunca mais. Uma instrução que lhe dê outro valor a meio do algoritmo está errada.

## Onde nasce uma variável, e com que tipo

Antes de guardar um valor, é preciso dizer que a variável existe. Dizer o nome, o tipo e o valor com que ela começa chama-se **declarar** a variável. Nas aulas, declara-se na linha onde a variável aparece pela primeira vez, com o tipo à frente do nome:

```text
int pidgeys = 7
pidgeys = 8
```

A primeira linha lê-se "nasce a variável `pidgeys`, do tipo `int`, e recebe 7". O sinal `=` quer dizer "recebe": o valor da direita vai para a variável da esquerda. A segunda linha não leva `int`, porque `pidgeys` já existe, e só lhe muda o valor para 8. Se escrevesses `int pidgeys = 8`, parecia que nascia uma segunda variável com o mesmo nome.

O tipo à frente deixa à vista que valores a variável aceita: para o saber, procuras a linha onde ela nasce. Também ajuda a apanhar enganos. Se nasceu `pidgeys` e mais abaixo aparece `pidgey`, sem o s, esse nome não nasceu em lado nenhum.

## Atribuição: dar um valor não é perguntar se é igual

Em matemática, x = 3 é uma afirmação: x e 3 são a mesma coisa, sempre. Num algoritmo, o `=` é uma ordem, executada num momento.

**Atribuir** é dar um valor a uma variável, com um só `=`. A atribuição faz-se em duas fases, por esta ordem:

1. calcula-se o lado direito, com os valores que as variáveis têm nesse momento;
2. guarda-se o resultado na variável da esquerda, e o valor antigo perde-se.

```text
int total = 10
total = total + 5
```

Como igualdade de matemática, a segunda linha seria impossível, porque nenhum número é igual a ele próprio mais 5. Como atribuição, calcula-se `10 + 5`, que dá 15, e guarda-se 15 em `total`. O 10 desaparece.

Do lado esquerdo do `=` está sempre uma só variável, porque é lá que o valor fica guardado. `10 = total` não faz sentido, porque não se guarda nada dentro do número 10.

### A atribuição copia o valor

Num fim de semana especial, um jogo dá os pontos a dobrar. O `*` é o sinal de multiplicar:

```text
int pontos = 40
int total = pontos * 2
pontos = 60
```

Na tabela, cada linha mostra os valores depois de uma instrução, e o passo 0 é o momento antes de começar. "Sem valor" quer dizer que a variável ainda não nasceu. A última coluna diz o que aparece no ecrã, e aqui nenhuma instrução escreve nada. Prevê: quanto vale `total` no fim?

| Passo | Instrução executada | pontos | total | Ecrã |
| ---: | --- | ---: | ---: | --- |
| 0 | antes de começar | sem valor | sem valor | nada |
| 1 | `int pontos = 40` | 40 | sem valor | nada |
| 2 | `int total = pontos * 2` | 40 | 80 | nada |
| 3 | `pontos = 60` | 60 | 80 | nada |

`total` fica com 80. A conta fez-se uma vez, no passo 2, com os pontos que havia nesse momento. Para ter o dobro de 60, é preciso escrever outra vez `total = pontos * 2`, depois de mudar os pontos.

### O valor antigo perde-se

As variáveis deste exemplo só servem para trocar valores, e por isso chamam-se `a` e `b`. Com `a` a valer 4 e `b` a valer 9, estas linhas parecem fazer a troca:

```text
int a = 4
int b = 9
a = b
b = a
```

| Passo | Instrução executada | a | b | Ecrã |
| ---: | --- | ---: | ---: | --- |
| 0 | antes de começar | sem valor | sem valor | nada |
| 1 | `int a = 4` | 4 | sem valor | nada |
| 2 | `int b = 9` | 4 | 9 | nada |
| 3 | `a = b` | 9 | 9 | nada |
| 4 | `b = a` | 9 | 9 | nada |

As duas ficam com 9. No passo 3, `a` recebe o 9, e o 4 perde-se. No passo 4, `b` recebe o valor que `a` tem nesse momento, que já é 9.

### Comparar não é atribuir

**Comparar** é perguntar se dois valores são iguais, ou se um é maior do que o outro. A resposta é `true` ou `false`, e a variável comparada não muda. A pergunta "são iguais?" escreve-se com dois sinais de igual, `==`. `doces == 12` lê-se "doces é igual a 12?". Com `doces` a 12, dá `true`; com 5, dá `false`. Em nenhum dos casos `doces` muda.

As comparações usam-se nas decisões, que são o tema 03. Aqui, basta distingui-las de uma atribuição:

| Aspeto | Atribuição | Comparação |
| --- | --- | --- |
| Escreve-se | `total = total + 1` | `total == total + 1` |
| Lê-se | "total recebe total mais 1" | "total é igual a total mais 1?" |
| É | uma ordem | uma pergunta |
| Muda a variável | sim | não |
| Resultado | `total` fica com mais 1 | `false`, seja qual for o valor de `total` |

Na dúvida, lê a linha por palavras. Se diz "recebe", é um sinal; se pergunta "é igual a?", são dois.

## Ler e escrever

O contrato tem entradas e saídas, e o pseudocódigo tem uma forma para cada uma.

Para receber um valor de fora, escrito por uma pessoa no teclado, usa-se `ler valor`, do lado direito de uma atribuição:

```text
int doces = ler valor
```

Lê-se "nasce `doces`, do tipo `int`, e recebe o valor que a pessoa escrever". Cada `ler valor` lê um só valor, e por isso dois valores leem-se em duas linhas. Por agora, os algoritmos partem do princípio de que a pessoa escreve um valor que o contrato aceita.

Para mostrar alguma coisa a quem usa o algoritmo, usa-se `Escreve:`, seguido do que se quer mostrar. As partes separam-se por vírgulas, que não aparecem no ecrã. O que está entre aspas aparece tal e qual. O que está sem aspas é uma variável ou uma conta, e aparece o seu valor. Os dois pontos de `Escreve:` fazem parte da instrução e não aparecem no ecrã.

Uma poção dá vida a um Pokémon ferido. Prevê o que aparece no ecrã com `pocoes` a valer 2, antes de leres a coluna da direita:

| Instrução | O que aparece no ecrã |
| --- | --- |
| `Escreve: "pocoes"` | pocoes |
| `Escreve: pocoes` | 2 |
| `Escreve: "Poções: ", pocoes` | Poções: 2 |
| `Escreve: "Tens", pocoes, "poções"` | Tens2poções |

Na última linha faltam os espaços dentro das aspas, e as palavras saem coladas ao número. O algoritmo escreve exatamente o que lhe mandas, e nada mais. `Escreve: "Tens ", pocoes, " poções"` mostra "Tens 2 poções".

Antes de cada `ler valor`, escreve-se quase sempre um `Escreve:` com a pergunta. Sem ela, a pessoa fica a olhar para um ecrã parado, sem saber que o algoritmo espera por ela. O espaço antes da aspa final, como em `"Quantos doces tens? "`, separa a pergunta da resposta.

## Expressões aritméticas

Cada Pidgey que apanhas dá 3 doces. Para saber quantos doces dão 7 Pidgey, é preciso uma conta. Uma **expressão** é uma conta escrita no algoritmo, como `pidgeys * DOCES_POR_CAPTURA`, feita de valores, nomes e operadores. Um **operador** é o sinal ou a palavra que diz que conta se faz:

| Operador | O que faz | Exemplo | Resultado |
| --- | --- | --- | ---: |
| `+` | soma | `7 + 2` | `9` |
| `-` | subtração | `7 - 2` | `5` |
| `*` | multiplicação | `7 * 2` | `14` |
| `/` | divisão, com parte decimal | `7 / 2` | `3.5` |
| `div` | divisão inteira: quantas vezes cabe | `7 div 2` | `3` |
| `resto` | o que sobra da divisão inteira | `7 resto 2` | `1` |

O "x" não serve para multiplicar, porque podia ser o nome de uma variável.

### `div` e `resto`

Uma equipa completa tem 6 Pokémon. Com 17, enchem-se 2 equipas, que levam 12, e sobram 5:

```text
[oooooo] [oooooo]  o o o o o
 equipa   equipa    sobram
```

Em pseudocódigo, `17 div 6` dá `2`, e `17 resto 6` dá `5`. O número que se divide fica sempre à esquerda.

As duas contas confirmam-se juntas: o divisor vezes o `div`, mais o `resto`, dá o número de partida. Aqui, 6 vezes 2, mais 5, dá 17. E o resto é sempre mais pequeno do que o divisor: se sobrassem 6 Pokémon, enchia-se mais uma equipa.

Há dois casos que enganam. Num múltiplo exato, o resto é zero: `12 div 6` dá `2`, e `12 resto 6` dá `0`. Com um número mais pequeno do que o divisor, sobra tudo: `4 div 6` dá `0`, e `4 resto 6` dá `4`, e não 2.

### `/` contra `div`

Entre dois `int`, as contas com `+`, `-`, `*`, `div` e `resto` dão sempre um `int`. A divisão com `/` dá sempre um `float`, mesmo quando é exata: `6 / 2` dá `3.0`. Uma conta que mistura um `int` com um `float` também dá um `float`: `2 + 0.5` dá `2.5`.

Usa `div` e `resto` quando a parte decimal não faz sentido, como em equipas, pessoas ou senhas. Usa `/` quando ela interessa, como numa média ou numa percentagem.

### A ordem das operações

A ordem é a da matemática. Primeiro faz-se o que está entre parênteses, depois `*`, `/`, `div` e `resto`, e no fim `+` e `-`. Entre operações do mesmo nível, faz-se da esquerda para a direita.

| Expressão | Dá | Porquê |
| --- | ---: | --- |
| `2 + 3 * 4` | `14` | A multiplicação faz-se primeiro |
| `(2 + 3) * 4` | `20` | Os parênteses passam a soma à frente |
| `20 - 8 - 2` | `10` | Da esquerda para a direita: 20 menos 8, e depois menos 2 |
| `10 + 7 div 2` | `13` | O `div` faz-se antes da soma: dá 3, mais 10 |

O erro mais frequente aparece nas médias. A média de 14 e 17 é `(14 + 17) / 2`, que dá `15.5`. Sem parênteses, `14 + 17 / 2` divide só o 17 e dá `22.5`, uma média maior do que as duas notas. Para dividir uma soma, põe a soma entre parênteses.

<details>
<summary>Para ires mais longe: o div e o resto noutros sítios</summary>

Nas aulas, `div` e `resto` usam-se só com números inteiros. O número da esquerda é igual ou maior do que zero, e o divisor é maior do que zero. Com números negativos, as linguagens de programação não estão de acordo sobre o resultado. Noutros livros, o resto aparece como `MOD` ou `%`. Em Python, a divisão inteira escreve-se `//` e o resto escreve-se `%`.

</details>

## Funções predefinidas

Um jogo custa 1990 cêntimos e tem 15% de desconto. A conta do desconto é 1990 vezes 15, a dividir por 100, e dá 298,5 cêntimos. Meio cêntimo não se paga, e a loja arredonda ao cêntimo mais próximo: um valor acabado em ,5 vai para cima. Fica 299.

Para arredondar, usa-se uma **função predefinida**, um pedaço de algoritmo que já vem feito, com um nome. Dás-lhe um valor entre parênteses, o **argumento**, e ela devolve um resultado, que usas numa conta ou guardas numa variável. Não precisas de saber como trabalha por dentro: chega-te o contrato dela, o que recebe e o que devolve. Aqui, a função é `arredondar`:

```text
Escreve: "Preço do jogo, em cêntimos? "
int precoEmCentimos = ler valor
Escreve: "Percentagem de desconto? "
int percentagem = ler valor
float descontoExato = precoEmCentimos * percentagem / 100
int desconto = arredondar(descontoExato)
int precoFinal = precoEmCentimos - desconto
Escreve: "Desconto: ", desconto, " cêntimos"
Escreve: "Preço final: ", precoFinal, " cêntimos"
```

Com 1990 e 15, `descontoExato` fica com 298.5, um `float`, porque vem de uma divisão com `/`. É só um valor a meio da conta: o dinheiro que se mostra continua em cêntimos inteiros. `arredondar` recebe 298.5 e devolve 299, um `int`. O ecrã mostra "Desconto: 299 cêntimos" e "Preço final: 1691 cêntimos". O argumento não muda: `descontoExato` continua com 298.5.

Há quatro funções predefinidas, e os algoritmos das aulas usam só estas:

| Função | O que devolve | Exemplo | Tipo do resultado |
| --- | --- | --- | --- |
| `abs(x)` | o valor absoluto: o número sem sinal | `abs(-7)` dá `7` | o mesmo tipo de `x` |
| `arredondar(x)` | o inteiro mais próximo; um valor acabado em ,5 vai para cima | `arredondar(2.5)` dá `3` | `int` |
| `truncar(x)` | a parte inteira, cortando as casas decimais | `truncar(3.9)` dá `3` | `int` |
| `raiz(x)` | a raiz quadrada; `x` não pode ser negativo | `raiz(25)` dá `5.0` | `float` |

O nome escreve-se em minúsculas, e o argumento vai entre parênteses, logo a seguir. O argumento pode ser um número, uma variável ou uma conta. Em `abs(nivelA - nivelB)`, faz-se primeiro a subtração, e só depois se aplica a função. A variável que guarda o resultado leva o tipo que a função devolve, mesmo que o valor seja certo: `float lado = raiz(49)`.

Cada uma serve para uma coisa diferente:

- `abs` dá o tamanho de uma diferença, sem o sentido. O nível de um Pokémon sobe à medida que ele combate. Entre um do nível 12 e outro do 19, `abs(12 - 19)` e `abs(19 - 12)` dão os dois `7`.
- `arredondar` dá o inteiro mais próximo, como no desconto: `arredondar(2.2)` dá `2`. Nenhuma das quatro funções arredonda sempre para cima.
- `truncar` fica só com as unidades completas. Uma viagem de 2,75 horas tem 2 horas completas: `truncar(2.75)` dá `2`. No desconto, `truncar(298.5)` dava 298, e o cliente perdia um cêntimo.
- `raiz` dá o lado de um quadrado a partir da área. Uma sala quadrada com 49 metros quadrados tem 7 metros de lado: `raiz(49)` dá `7.0`.

<details>
<summary>Para ires mais longe: os casos que enganam</summary>

- `arredondar` faz um só arredondamento. `arredondar(2.49)` dá `2`, e não 3, porque 2,49 está mais perto de 2 e não passa por 2,5.
- Nos números negativos, "para cima" quer dizer para o lado dos maiores. `arredondar(-2.6)` dá `-3`, mas `arredondar(-2.5)` dá `-2`.
- `truncar` corta as casas decimais, e por isso aproxima sempre de zero. `truncar(-3.7)` dá `-3`, e `arredondar(-3.7)` dá `-4`.
- A função aplicada a cada parcela não é a função aplicada à conta toda. `abs(-3) + abs(5)` dá `8`, e `abs(-3 + 5)` dá `2`. `raiz(9 + 16)` dá `5.0`, e `raiz(9) + raiz(16)` dá `7.0`.
- Não existe raiz de um número negativo. `raiz(-4)` não tem resultado, e cabe a quem usa a função garantir que o argumento não é negativo.
- Com dois inteiros positivos, `truncar(17 / 5)` dá o mesmo que `17 div 5`, que é `3`. Nesse caso, usa `div`, que diz logo a quem lê que a conta é inteira.

</details>

## Sequência

Uma receita em que todos os passos se fazem sempre, pela mesma ordem, é uma sequência. Uma **estrutura sequencial** é um conjunto de instruções executadas uma depois da outra, de cima para baixo, cada uma exatamente uma vez. Todos os algoritmos deste guia são assim: fazem os mesmos passos, seja qual for a entrada.

Numa sequência, a ordem importa, porque uma instrução só pode usar valores que já existem quando é executada. Por isso, primeiro leem-se os dados, depois fazem-se as contas, e só no fim se escrevem os resultados.

Uma receita com "se a massa estiver mole, junta farinha" já não é uma sequência. Tem um passo que umas vezes se faz e outras não. Também não o é uma receita com "bate as claras até ficarem firmes", que repete um gesto sem se saber quantas vezes.

## A forma do pseudocódigo nas aulas

Livros e vídeos escrevem pseudocódigo de maneiras diferentes, e nenhuma está errada. Nas aulas usa-se sempre a do quadro, para toda a turma se entender. Em pseudocódigo, um erro de escrita não faz o algoritmo parar.

### Frases claras também valem

Se não te lembrares de como se escreve uma linha, escreve-a em frases. Um algoritmo em frases claras vale tanto como um em pseudocódigo, desde que não deixe dúvidas. Faz a cada frase três perguntas: diz quanto? Diz que conta se faz? Diz o que se mostra?

Este algoritmo devia dizer quantos doces dão os Pidgey que apanhaste, mas as frases deixam dúvidas:

1. Pergunta quantos Pidgey apanhaste.
2. Multiplica pelos doces.
3. Mostra o resultado.

A segunda não diz quantos doces dá cada Pidgey. A terceira não diz que resultado se mostra. Estas não deixam dúvidas:

1. Cada Pidgey dá sempre 3 doces. Chama `DOCES_POR_CAPTURA` a esse 3.
2. Pergunta quantos Pidgey apanhaste e guarda a resposta, um número inteiro, em `pidgeys`.
3. Guarda em `doces` o valor de `pidgeys` vezes `DOCES_POR_CAPTURA`.
4. Mostra "Doces: " seguido do valor de `doces`.

### A forma, peça a peça

As mesmas frases, em pseudocódigo:

```text
const DOCES_POR_CAPTURA = 3
Escreve: "Quantos Pidgey apanhaste? "
int pidgeys = ler valor
int doces = pidgeys * DOCES_POR_CAPTURA
Escreve: "Doces: ", doces
```

Com 7 Pidgey, o ecrã mostra "Doces: 21". O algoritmo começa na primeira linha e acaba na última, pela ordem que viste em [Sequência](#sequência).

As peças deste tema, para consultares quando escreves:

| Peça | Como se escreve | Exemplo |
| --- | --- | --- |
| Constante | `const`, o nome em maiúsculas, `=` e o valor, no início | `const DOCES_POR_EVOLUCAO = 12` |
| Variável | nasce com o tipo à frente; depois, usa-se só o nome | `int total = 0` e, mais abaixo, `total = total + pontos` |
| Tipos | `int`, `float`, `string`, `bool` | `float descontoExato = precoEmCentimos * percentagem / 100` |
| Valores lógicos | `true`, `false` | `bool jogoGuardado = false` |
| Entrada | `ler valor`, à direita de uma atribuição | `int doces = ler valor` |
| Saída | `Escreve:`, com texto e valores separados por vírgulas | `Escreve: "Total: ", total` |
| Aritmética | `+`, `-`, `*`, `/`, `div`, `resto` e parênteses | `int evolucoes = doces div DOCES_POR_EVOLUCAO` |
| Funções predefinidas | o nome em minúsculas e o argumento entre parênteses | `abs(nivelA - nivelB)` |

`Escreve:` começa por maiúscula, como as palavras que vão abrir instruções nos temas seguintes. Os tipos, `const`, `div`, `resto`, as funções e `ler valor` escrevem-se em minúsculas. Uma variável não pode ter o nome de uma palavra que o pseudocódigo já usa, como `const`, `div` ou `resto`. Nos algoritmos deste tema, todas as linhas começam encostadas à margem esquerda.

<details>
<summary>Para ires mais longe: a forma completa, com o que vem a seguir</summary>

Quando um algoritmo escolhe um caminho, as linhas de cada escolha vão recuadas quatro espaços. Esse recuo chama-se indentação, e nenhuma palavra fecha o bloco. Com uma quantidade até 50, este algoritmo escreve "Aceite":

```text
const LIMITE = 50
Escreve: "Diz uma quantidade: "
int quantidade = ler valor
Se quantidade <= LIMITE
    Escreve: "Aceite"
Senão
    Escreve: "Recusado"
```

O resto da forma, dos temas seguintes:

| Peça | Como se escreve | Exemplo |
| --- | --- | --- |
| Comparações | além do `==`, `!=` (diferente), `<`, `<=`, `>`, `>=` | `quantidade <= LIMITE` |
| Operadores lógicos | `e`, `ou`, `não`, em minúsculas | `nota >= 0 e nota <= 20` |
| Seleção | `Se condição`, `Senão se condição`, `Senão`, com o que está dentro indentado | o exemplo do `LIMITE` |
| Repetição condicional | `Enquanto condição`, com o corpo indentado | `Enquanto quantidade != SENTINELA` |
| Repetição contada | `Para i de 1 até n`, com o corpo indentado | `Para i de 1 até n` |
| Array | os valores entre parênteses retos, separados por vírgulas; cada valor pelo índice, que começa em 0 | `notas = [12, 8, 15]` e `notas[0]` |
| Percorrer um array | pelo índice, com `Para i de 0 até` o último índice, ou pelo valor, com `Para cada` | `Para cada nota em notas` |
| Função criada por ti | `Função`, o nome e, entre parênteses, os nomes dos valores que recebe; o corpo indentado | `Função mostraObjeto(objeto, quantidade)` |

</details>

## A tabela de trace

Quando o resultado de um algoritmo está errado, o ecrã não diz onde está o erro. Uma **tabela de trace** é uma tabela onde se executa um algoritmo à mão, com o valor de todas as variáveis depois de cada instrução. Já a usaste na secção da atribuição. *Trace* quer dizer rasto, em inglês, e diz-se muitas vezes só "fazer o trace".

Constrói-se assim:

1. Faz uma coluna para o passo, uma para a instrução, uma para cada variável e uma para o ecrã. As constantes não têm coluna nem passo, porque nunca mudam.
2. No passo 0, antes de começar, escreve "sem valor" em todas as variáveis.
3. Cada instrução executada acrescenta uma linha. Copia os valores da linha de cima e muda só o que essa instrução muda. Se ela não mostra nada, o ecrã diz "nada".
4. Numa atribuição, muda só a variável à esquerda do `=`. Numa leitura, a variável recebe o valor que a pessoa escreveu, e o ecrã diz "a pessoa escreve 30", por exemplo.
5. Num `Escreve:`, nenhuma variável muda, e o ecrã mostra exatamente o que aparece, com os valores desse momento.

A diferença entre uma linha e a de cima é o efeito da instrução. A regra mais importante é executar o que está escrito, e não o que achas que o algoritmo devia fazer. Uma tabela preenchida com os valores que esperavas concorda sempre contigo e não encontra erro nenhum. Por isso, faz a conta em todas as linhas, também quando já sabes o que vai dar.

## Exemplo guiado: os doces do Pidgey

Queres gastar os teus doces a evoluir Pidgey, e cada evolução gasta 12. O algoritmo pergunta quantos doces tens e diz quantas evoluções consegues fazer e quantos doces sobram. Tens Pidgey que cheguem para todas. No jogo verdadeiro, cada evolução devolve 1 doce. Aqui, não se conta com ele.

### O contrato

A análise do guia 01 continua a ser o primeiro passo:

| Pergunta | Resposta |
| --- | --- |
| Entradas | O número de doces que tens, um inteiro igual ou maior do que zero |
| Saídas | O número de evoluções, um inteiro, e o número de doces que sobram, um inteiro de 0 a 11 |
| Restrições | Cada evolução gasta sempre 12 doces |
| Condições | Não há: os passos são sempre os mesmos |

Nunca sobram 12 doces, porque 12 davam mais uma evolução. Se o algoritmo mostrar 12 ou mais, está errado.

Os exemplos concretos do guia 01 chamam-se agora casos de teste. Um **caso de teste** é uma entrada escolhida para testar o algoritmo, com o resultado calculado à mão antes de o executar. Estes três testam coisas diferentes:

| doces | evolucoes | docesQueSobram | Porque se escolheu |
| ---: | ---: | ---: | --- |
| 30 | 2 | 6 | Caso normal: várias evoluções e alguns doces de fora |
| 24 | 2 | 0 | Múltiplo exato de 12: não sobra nada |
| 5 | 0 | 5 | Menos doces do que uma evolução gasta: não se faz nenhuma |

Um algoritmo mal feito pode acertar no 30 e falhar no 24, se tratar mal o resto zero. Ou pode falhar no 5, se contar sempre com pelo menos uma evolução.

### As contas

Com 30 doces, as evoluções são as vezes que 12 cabe em 30: `30 div 12` dá `2`. Os doces de fora são o que sobra: `30 resto 12` dá `6`. Para confirmar, 12 vezes 2, mais 6, dá 30.

A divisão com `/` não serve. `30 / 12` dá `2.5`, e o 0,5 não são 5 doces: é meia evolução, ou seja, 6 doces.

### O pseudocódigo

```text
const DOCES_POR_EVOLUCAO = 12
Escreve: "Quantos doces tens? "
int doces = ler valor
int evolucoes = doces div DOCES_POR_EVOLUCAO
int docesQueSobram = doces resto DOCES_POR_EVOLUCAO
Escreve: "Evoluções que podes fazer: ", evolucoes
Escreve: "Doces que sobram: ", docesQueSobram
```

As três variáveis são `int`, porque o contrato só tem números inteiros. `doces` e `docesQueSobram` são variáveis diferentes, porque guardam coisas diferentes. Com `doces = doces resto DOCES_POR_EVOLUCAO`, perdia-se o número de doces com que começaste.

### O trace de três entradas

Com 30 doces:

| Passo | Instrução executada | doces | evolucoes | docesQueSobram | Ecrã |
| ---: | --- | ---: | ---: | ---: | --- |
| 0 | antes de começar | sem valor | sem valor | sem valor | nada |
| 1 | `Escreve: "Quantos doces tens? "` | sem valor | sem valor | sem valor | Quantos doces tens? |
| 2 | `int doces = ler valor` | 30 | sem valor | sem valor | a pessoa escreve 30 |
| 3 | `int evolucoes = doces div DOCES_POR_EVOLUCAO` | 30 | 2 | sem valor | nada |
| 4 | `int docesQueSobram = doces resto DOCES_POR_EVOLUCAO` | 30 | 2 | 6 | nada |
| 5 | `Escreve: "Evoluções que podes fazer: ", evolucoes` | 30 | 2 | 6 | Evoluções que podes fazer: 2 |
| 6 | `Escreve: "Doces que sobram: ", docesQueSobram` | 30 | 2 | 6 | Doces que sobram: 6 |

No passo 3, `doces` continua com 30, porque usar uma variável numa conta não a altera.

Os traces de 24 e de 5 têm as mesmas sete linhas, com outros valores. A diferença está nos passos 3 e 4:

| doces | Passo 3: evolucoes | Passo 4: docesQueSobram | O ecrã, nos passos 5 e 6 |
| ---: | ---: | ---: | --- |
| 24 | 2 | 0 | Evoluções que podes fazer: 2 e Doces que sobram: 0 |
| 5 | 0 | 5 | Evoluções que podes fazer: 0 e Doces que sobram: 5 |

Com 24, o algoritmo mostra "Doces que sobram: 0" e não salta essa linha, porque numa sequência todas as instruções se executam. Com 0 doces, os passos 3 e 4 dão 0 e 0, sem nenhuma instrução especial.

### Confirmar que cumpre o contrato

O algoritmo passa num caso de teste se o trace mostrar o resultado calculado à mão. Aqui passa nos três: 2 e 6, 2 e 0, 0 e 5. Se um caso falhasse, procurava-se no trace a primeira linha onde um valor ficou diferente do previsto. É aí que está o erro.

## Erros frequentes

### Uma variável usada antes de ter valor

No trace, a coluna de uma variável diz "sem valor" na linha que a usa, e a conta dessa linha fica sem resultado. Neste algoritmo, a conta foi escrita antes da leitura:

```text
const DOCES_POR_CAPTURA = 3
int doces = pidgeys * DOCES_POR_CAPTURA
Escreve: "Quantos Pidgey apanhaste? "
int pidgeys = ler valor
Escreve: "Doces: ", doces
```

Na linha da conta, `pidgeys` ainda não nasceu, e de nada serve a pessoa escrever o número depois. Para encontrares este erro, vê se a linha onde a variável nasce, com o tipo à frente, está antes da que a usa. Corrige-se passando a conta para depois da leitura.

## Palavras novas deste guia

- Pseudocódigo: texto escrito com um vocabulário pequeno, que parece código mas que nenhum computador executa; serve para pensar.
- Variável: um espaço com um nome, onde se guarda um valor que pode mudar enquanto o algoritmo é executado.
- Tipo: o que decide que valores uma variável pode guardar e o que se pode fazer com eles.
- Constante: um valor com nome que não muda durante o algoritmo; escreve-se com `const`, em maiúsculas.
- Declarar: dizer o nome de uma variável, o tipo e o valor com que começa.
- Atribuir: dar um valor a uma variável, com um só `=`; lê-se "recebe".
- Comparar: perguntar se dois valores são iguais, ou se um é maior do que o outro; a resposta é `true` ou `false`.
- Expressão: uma conta escrita no algoritmo, feita de valores, nomes e operadores.
- Operador: o sinal ou a palavra que diz que conta se faz, como `+`, `*` ou `div`.
- Função predefinida: um pedaço de algoritmo que já vem feito, com um nome; recebe um valor entre parênteses e devolve um resultado.
- Argumento: o valor que se dá a uma função, entre parênteses.
- Estrutura sequencial: um conjunto de instruções executadas uma depois da outra, de cima para baixo, cada uma exatamente uma vez.
- Tabela de trace: uma tabela onde se executa um algoritmo à mão, com o valor de todas as variáveis depois de cada instrução.
- Caso de teste: uma entrada escolhida para testar o algoritmo, com o resultado calculado à mão antes de o executar.

## O que vem a seguir

No tema seguinte, [Decisões e validação](03-decisoes-e-validacao.md), o algoritmo passa a escolher o caminho, por exemplo para recusar -30 doces, que o contrato não aceita.

![Rodapé](../imagens/rodape.png)
