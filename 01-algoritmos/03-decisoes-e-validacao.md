![Cabeçalho](../imagens/cabecalho.png)

# Decisões e validação

Neste guia, os algoritmos passam a escolher o caminho conforme os dados. Escreves condições, juntas condições com `e`, `ou` e `não`, e escolhes os casos de teste nos limites de cada decisão. No fim, o algoritmo já recusa os valores que não fazem sentido. Trabalhas em papel.

Usa a comparação, o tipo `bool` e a tabela de trace do tema 02, e os limites que deixam dúvidas do tema 01. Rever: [Comparar não é atribuir](02-pseudocodigo.md#comparar-não-é-atribuir), [Tipos de dados](02-pseudocodigo.md#tipos-de-dados), [A tabela de trace](02-pseudocodigo.md#a-tabela-de-trace) e [Instruções ambíguas](01-do-problema-ao-algoritmo.md#instruções-ambíguas). Para praticar: [ficha de exercícios](exercicios/03-decisoes-e-validacao-exercicios.md).

## Neste guia

1. [Algoritmos que escolhem o caminho](#algoritmos-que-escolhem-o-caminho)
2. [Condições](#condições)
3. [Operadores de comparação](#operadores-de-comparação)
4. [Dois sinais de igual para perguntar](#dois-sinais-de-igual-para-perguntar)
5. [Seleção simples](#seleção-simples)
6. [Seleção composta](#seleção-composta)
7. [Seleção encadeada](#seleção-encadeada)
8. [Operador `e`](#operador-e)
9. [Operador `ou`](#operador-ou)
10. [Operador `não`](#operador-não)
11. [Misturar `e` e `ou`](#misturar-e-e-ou)
12. [Intervalos](#intervalos)
13. [A reta com as regiões](#a-reta-com-as-regiões)
14. [O contrário de um intervalo](#o-contrário-de-um-intervalo)
15. [Condições que não se sobrepõem e que cobrem todos os casos](#condições-que-não-se-sobrepõem-e-que-cobrem-todos-os-casos)
16. [Fronteiras e casos de teste](#fronteiras-e-casos-de-teste)
17. [Validar os dados antes de os usar](#validar-os-dados-antes-de-os-usar)
18. [O que o contrato supõe e o que decide](#o-que-o-contrato-supõe-e-o-que-decide)
19. [A árvore de casos e a tabela de casos esperados](#a-árvore-de-casos-e-a-tabela-de-casos-esperados)
20. [Exemplo guiado: classificar a nota de um teste](#exemplo-guiado-classificar-a-nota-de-um-teste)

## Algoritmos que escolhem o caminho

No guia 02, um Pidgey, uma das criaturas dos jogos Pokémon, gastava 12 doces para evoluir, isto é, para passar a outra mais forte. Com 30 doces, o algoritmo dava 2 evoluções e 6 doces de sobra. Com -30, fazia as mesmas contas, e o resultado não tinha sentido. O contrato diz que -30 não é uma entrada válida, mas o algoritmo não tinha forma de o verificar.

Num jogo, quase nada se faz sempre da mesma maneira. Só apanhas um Pokémon se ainda tiveres uma Poké Ball, a bola que se lança para o apanhar. Um Pidgey só evolui se os doces chegarem. O que o algoritmo faz passa a depender dos dados que recebe.

No dia a dia, também decides assim: "se estiver a chover, levo o guarda-chuva". A frase tem uma pergunta de sim ou não, e o que fazer quando a resposta é sim. Os algoritmos deste guia decidem da mesma maneira.

## Condições

No guia 01, uma condição era uma situação que pode acontecer ou não e que muda o que se faz. Agora, escreve-se dentro do algoritmo. Uma **condição** é uma pergunta cuja resposta só pode ser sim ou não. "O número de Poké Balls é maior do que zero?" é uma condição. "Quantas Poké Balls tens?" não é, porque a resposta é um número.

Num algoritmo, a resposta a uma condição é um valor do tipo `bool`, `true` ou `false`. No meio do texto, diz-se verdadeiro e falso. Uma conta dá um número: `7 + 3` dá `10`. Uma condição dá um `bool`: `7 == 10` dá `false`.

A resposta depende só do valor que as variáveis têm quando a condição é avaliada. Com `pokeBalls` a valer 0, a resposta a "o número de Poké Balls é maior do que zero?" é não. Podes estar quase a ganhar uma, mas o algoritmo só vê o estado, e o estado diz 0.

## Operadores de comparação

As condições mais simples comparam dois valores, com um de seis operadores. O nível de um Pokémon é um número que sobe à medida que ele treina. A tabela mostra o resultado de cada operador com `nivel` a valer 10:

| Operador | Pergunta | Exemplo | Com `nivel` a valer 10 |
| --- | --- | --- | --- |
| `==` | é igual a? | `nivel == 10` | `true` |
| `!=` | é diferente de? | `nivel != 10` | `false` |
| `<` | é menor do que? | `nivel < 10` | `false` |
| `<=` | é menor ou igual a? | `nivel <= 10` | `true` |
| `>` | é maior do que? | `nivel > 10` | `false` |
| `>=` | é maior ou igual a? | `nivel >= 10` | `true` |

Na Matemática, escreves ≤, ≥ e ≠. Aqui usam-se `<=`, `>=` e `!=`, que estão no teclado e são os mesmos do Python. O ponto de exclamação de `!=` quer dizer "não": não igual.

Os textos também se comparam, com `==` e `!=`. `resposta == "S"` pergunta se `resposta` guarda exatamente o texto `"S"`. Dois textos só são iguais com os mesmos caracteres, pela mesma ordem, e as maiúsculas contam. `"s"` e `"S"` são textos diferentes, e `"Sim"` e `"S"` também. Para ler uma resposta destas, a variável nasce como `string`: `string resposta = ler valor`.

## Dois sinais de igual para perguntar

Numa condição, a pergunta "é igual a?" escreve-se sempre com dois sinais. `pokeBalls == 0` lê-se "o número de Poké Balls é igual a 0?".

O engano mais comum é escrever um só sinal, `pokeBalls = 0`. Lida por palavras, a linha diz "pokeBalls recebe 0", que é uma ordem, e não uma pergunta. Avaliar uma condição não muda nenhuma variável.

<details>
<summary>Para ires mais longe: uma condição guardada numa variável</summary>

Os dois sinais podem aparecer na mesma linha:

```text
bool semPokeBalls = pokeBalls == 0
```

Como em qualquer atribuição, calcula-se primeiro o lado direito, que aqui é uma comparação. O resultado, `true` ou `false`, fica guardado em `semPokeBalls`. Com 0 Poké Balls, `semPokeBalls` fica com `true`. Com 7, fica com `false`. Em nenhum dos casos `pokeBalls` muda.

</details>

## Seleção simples

Queres um aviso quando as Poké Balls estão quase a acabar, e só nesse caso. Uma **seleção** é uma instrução que escolhe o que executar conforme uma condição. A mais simples executa um bloco, um grupo de linhas seguidas, quando a condição é verdadeira, e não faz nada quando é falsa:

```text
Se condição
    instruções que só se executam se a condição for verdadeira
```

As instruções que dependem da condição escrevem-se por baixo do `Se`, recuadas quatro espaços. Esse recuo chama-se **indentação**, e é a única marca do que fica dentro do `Se`. Nenhuma palavra fecha o bloco. Ele acaba na primeira linha que volta a ficar alinhada com o `Se`, e essa linha já está fora.

No aviso, o valor de `pokeBalls` foi lido mais acima, numa parte do algoritmo que aqui não se mostra. Prevê o que aparece no ecrã com 3 Poké Balls e com 12.

```text
Se pokeBalls < 5
    Escreve: "Atenção: tens poucas Poké Balls"
Escreve: "Mochila verificada"
```

A tabela de trace ganha uma coluna, "Condição e resultado". Na linha do `Se`, mostra a condição com o valor no lugar da variável, e o que ela dá. Com 3 Poké Balls:

| Passo | Instrução executada | pokeBalls | Condição e resultado | Ecrã |
| ---: | --- | ---: | --- | --- |
| 0 | antes da seleção | 3 | nenhuma | nada |
| 1 | `Se pokeBalls < 5` | 3 | `3 < 5` dá `true` | nada |
| 2 | `Escreve: "Atenção: tens poucas Poké Balls"` | 3 | nenhuma | Atenção: tens poucas Poké Balls |
| 3 | `Escreve: "Mochila verificada"` | 3 | nenhuma | Mochila verificada |

Com 12, `12 < 5` dá `false`. O bloco é saltado, e a linha do aviso não aparece no trace. "Mochila verificada" aparece nos dois casos, porque essa linha está fora da seleção.

A indentação muda o que o algoritmo faz. Esta versão tem as mesmas palavras, mas a última linha também está recuada:

```text
Se pokeBalls < 5
    Escreve: "Atenção: tens poucas Poké Balls"
    Escreve: "Mochila verificada"
```

Agora, as duas mensagens dependem da condição. Com 3, aparecem as duas. Com 12, não aparece nada. Por isso, recua só o que depende da condição.

### Um bloco que muda uma variável

Dentro do bloco, também se pode mudar uma variável que já existe. Escreve-se só o nome, sem o tipo. Num dia especial, cada Pokémon apanhado dá 100 pontos, e quem apanhar 5 ou mais ganha outros 250:

```text
int pontos = apanhados * 100
Se apanhados >= 5
    pontos = pontos + 250
Escreve: "Pontos: ", pontos
```

Com 4, o bloco é saltado, e aparece "Pontos: 400". Com 5, a conta dá 500, o bloco soma 250, e aparece "Pontos: 750". A conta e a mensagem ficam fora do bloco, porque se fazem sempre.

Nestes exemplos curtos, os limites vão escritos na própria condição. Num algoritmo completo, são constantes, como o 12 dos doces do Pidgey.

## Seleção composta

No guia 01, "se houver muitas pessoas" não dizia quantas. O Centro Pokémon, o sítio onde os treinadores levam os Pokémon a curar, fixou o número. Com mais de 8 pessoas na fila, abre um segundo balcão. Com 8 ou menos, fica com um só. São duas respostas, e cada uma tem de aparecer no seu caso.

A **seleção composta** escolhe entre dois blocos, um para quando a condição é verdadeira e outro para quando é falsa:

```text
Se condição
    instruções para quando a condição é verdadeira
Senão
    instruções para quando a condição é falsa
```

Cada um destes caminhos chama-se **ramo**. O `Senão` escreve-se alinhado com o `Se` a que pertence. Não leva condição, porque apanha todos os valores que sobraram.

```text
Se pessoasNaFila > 8
    Escreve: "Abrir o segundo balcão"
Senão
    Escreve: "Manter um só balcão"
```

| pessoasNaFila | Condição e resultado | Ramo executado | Ecrã |
| ---: | --- | --- | --- |
| 12 | `12 > 8` dá `true` | o do `Se` | Abrir o segundo balcão |
| 5 | `5 > 8` dá `false` | o do `Senão` | Manter um só balcão |
| 8 | `8 > 8` dá `false` | o do `Senão` | Manter um só balcão |

Numa seleção composta, executa-se sempre um dos dois ramos, e só um. O 8 fica no segundo, porque 8 não é mais de 8.

## Seleção encadeada

Sobre as Poké Balls, há três respostas possíveis: não tens nenhuma, tens poucas ou chegam. A seleção composta só tem dois ramos. A **seleção encadeada**, ou cadeia, acrescenta condições com `Senão se`, umas a seguir às outras:

```text
Se condição1
    instruções para quando a condição1 é verdadeira
Senão se condição2
    instruções para quando a condição1 é falsa e a condição2 é verdadeira
Senão
    instruções para quando todas as condições são falsas
```

Funciona com três regras:

1. As condições avaliam-se por ordem, de cima para baixo.
2. A primeira condição verdadeira ganha. Executa-se o seu ramo, e o algoritmo salta para depois da cadeia. As condições abaixo dela nem são avaliadas.
3. Se nenhuma for verdadeira, executa-se o ramo do `Senão`. Sem `Senão`, não se executa nada.

Prevê o que aparece com 3, com 9 e com 0 Poké Balls.

```text
Se pokeBalls == 0
    Escreve: "Não tens nenhuma"
Senão se pokeBalls < 5
    Escreve: "Tens poucas"
Senão
    Escreve: "Chegam"
```

| pokeBalls | `pokeBalls == 0` | `pokeBalls < 5` | Ramo executado | Ecrã |
| ---: | --- | --- | --- | --- |
| 3 | `3 == 0` dá `false` | `3 < 5` dá `true` | o do `Senão se` | Tens poucas |
| 9 | `9 == 0` dá `false` | `9 < 5` dá `false` | o do `Senão` | Chegam |
| 0 | `0 == 0` dá `true` | não é avaliada | o do `Se` | Não tens nenhuma |

Com 0, a segunda condição também seria verdadeira, porque 0 é menor do que 5. Nunca chega a ser avaliada, porque a primeira já ganhou. Daqui sai uma consequência: quando o algoritmo pergunta `pokeBalls < 5`, já sabe que tens pelo menos uma.

O `Senão se` e o `Senão` escrevem-se alinhados com o `Se`, e é isso que mostra que continuam a mesma cadeia. Outra linha qualquer com o mesmo alinhamento já está fora dela. Numa cadeia executa-se, no máximo, um ramo. Com `Senão` no fim, executa-se sempre exatamente um.

<details>
<summary>Para ires mais longe: uma decisão dentro de outra</summary>

A mesma escolha pode escrever-se com um `Se` inteiro dentro de um ramo de outro `Se`. Chama-se decisão aninhada, porque fica dentro da outra, como num ninho. Vais encontrá-la em algoritmos escritos por outras pessoas:

```text
Se pokeBalls == 0
    Escreve: "Não tens nenhuma"
Senão
    Se pokeBalls < 5
        Escreve: "Tens poucas"
    Senão
        Escreve: "Chegam"
```

Há dois níveis de indentação. Um `Senão` pertence ao `Se` mais próximo que está na mesma coluna, acima dele. O `Senão` da linha 3 é do `Se` da linha 1, e o da linha 6 é do `Se` da linha 4.

Com 0, com 3 e com 9, esta versão escreve o mesmo que a cadeia. Com 0, a pergunta de dentro nem é feita, porque está no outro ramo. A cadeia com `Senão se` diz o mesmo com menos indentação, e os exercícios deste tema usam só cadeias.

</details>

## Operador `e`

Numa versão simples do jogo, só apanhas um Pokémon à solta se se cumprirem duas condições. Tens de ter uma Poké Ball, e ele tem de ter 20 pontos de vida ou menos, porque com mais vida consegue fugir. São duas perguntas, e as duas contam. Os **operadores lógicos** `e`, `ou` e `não` juntam ou invertem condições. Escrevem-se em minúsculas.

A variável `temPokeBall` é do tipo `bool`, e `vida` é do tipo `int`:

```text
temPokeBall e vida <= 20
```

As comparações calculam-se sempre antes do `e`, do `ou` e do `não`: primeiro `vida <= 20`, e só depois o `e`. `temPokeBall` entra sozinha, sem comparação, porque já vale `true` ou `false`. Escrever `temPokeBall == true` dava o mesmo, com mais letras.

`A e B` só é verdadeira quando as duas partes são verdadeiras. Uma tabela que mostra o resultado de um operador em todas as combinações possíveis chama-se **tabela de verdade**:

| A: `temPokeBall` | B: `vida <= 20` | `A e B` | Um caso assim |
| --- | --- | --- | --- |
| `true` | `true` | `true` | com Poké Ball e 10 de vida: apanhas |
| `true` | `false` | `false` | com Poké Ball e 35 de vida: ainda está forte |
| `false` | `true` | `false` | sem Poké Ball e 10 de vida |
| `false` | `false` | `false` | sem Poké Ball e 35 de vida |

## Operador `ou`

O Centro Pokémon mudou a regra da fila. Abre o segundo balcão se houver mais de 8 pessoas ou se a espera passar de 10 minutos. Os minutos de espera estão na variável `espera`:

```text
pessoasNaFila > 8 ou espera > 10
```

`A ou B` é verdadeira quando pelo menos uma das duas é verdadeira. Só é falsa quando são as duas falsas:

| A: `pessoasNaFila > 8` | B: `espera > 10` | `A ou B` | Uma fila assim |
| --- | --- | --- | --- |
| `true` | `true` | `true` | 12 pessoas e 15 minutos |
| `true` | `false` | `true` | 12 pessoas e 4 minutos: comprida, mas anda |
| `false` | `true` | `true` | 5 pessoas e 15 minutos: curta, mas parada |
| `false` | `false` | `false` | 5 pessoas e 4 minutos |

Com as duas partes verdadeiras, o `ou` dá verdadeiro. Em português, "ou" às vezes quer dizer "um ou outro, mas não os dois", como em "sopa ou sobremesa". O `ou` dos algoritmos é o de "pagar com dinheiro ou com cartão". Quem tem os dois continua a poder pagar.

## Operador `não`

`não A` troca o valor de `A`: se `A` é verdadeiro, dá falso, e se `A` é falso, dá verdadeiro. Com 7 Poké Balls, `pokeBalls > 0` dá `true`, e `não (pokeBalls > 0)` dá `false`.

Quase sempre se escreve o mesmo sem `não`, trocando a comparação pela contrária. `não (pokeBalls > 0)` é o mesmo que `pokeBalls <= 0`. O contrário de "maior do que 0" não é "menor do que 0". O 0 não é maior do que 0, e por isso tem de caber no contrário.

| Condição | A sua contrária |
| --- | --- |
| `a == b` | `a != b` |
| `a != b` | `a == b` |
| `a < b` | `a >= b` |
| `a <= b` | `a > b` |
| `a > b` | `a <= b` |
| `a >= b` | `a < b` |

## Misturar `e` e `ou`

A Master Ball é uma bola rara que nunca falha: quem tem uma apanha qualquer Pokémon. A variável `temMasterBall`, do tipo `bool`, junta-se à condição, e há duas maneiras de pôr os parênteses:

```text
(temPokeBall e vida <= 20) ou temMasterBall
temPokeBall e (vida <= 20 ou temMasterBall)
```

Prevê o que dá cada uma quando já não tens Poké Balls, tens uma Master Ball e o Pokémon tem 10 de vida.

- Na primeira, o parêntese dá falso, porque `temPokeBall` é falso. Depois, falso `ou` verdadeiro dá verdadeiro, e apanhas o Pokémon.
- Na segunda, o parêntese dá verdadeiro. Depois, falso `e` verdadeiro dá falso, e o Pokémon escapa.

As mesmas três partes dão resultados diferentes. A certa é a primeira, porque a Master Ball serve sozinha. Quando o enunciado não disser como as partes se juntam, pergunta-se. Sempre que misturares `e` com `ou`, põe parênteses a mostrar o que se avalia primeiro.

## Intervalos

No Centro Pokémon do guia 01, o número de uma senha só faz sentido de 1 a 40. Um conjunto de valores entre dois limites chama-se **intervalo**. Os dois limites são os **extremos** do intervalo, e cada um pode estar incluído ou excluído. Não são os casos extremos do guia 01, que obrigavam a tomar uma decisão.

Num algoritmo, um intervalo escreve-se com duas comparações ligadas por `e`:

```text
senha >= 1 e senha <= 40
```

Leva `e` porque o valor tem de cumprir as duas partes. O 45 cumpre a primeira e falha a segunda, e o 0 cumpre a segunda e falha a primeira. Com `ou`, a condição deixava de separar: qualquer número cumpre uma das partes, e o 45 passava.

Os operadores escolhem-se pelo que o enunciado diz de cada extremo. Nos enunciados destes guias, cada expressão tem uma só leitura:

| O enunciado diz | Operador | O limite conta? |
| --- | --- | --- |
| mais de, acima de, superior a | `>` | não |
| pelo menos, a partir de, ou mais | `>=` | sim |
| menos de, abaixo de, inferior a | `<` | não |
| até, no máximo, não ultrapassa, ou menos | `<=` | sim |
| de 1 a 40 | `>=` e `<=` | sim, os dois |
| entre 1 e 40 | | não se sabe: pergunta |

Às vezes, o enunciado junta "inclusive", para dizer que o limite conta. Se não se perceber se um extremo conta, é uma ambiguidade, como as do guia 01: não adivinhes, pergunta. Quando escreves um enunciado, usa uma destas expressões, para ninguém hesitar.

Há uma forma que parece natural e que nas aulas não se usa, `1 <= senha <= 40`. Muitas linguagens calculam `1 <= senha`, que dá `true` ou `false`, e depois comparam esse resultado com 40, o que não faz sentido. Por isso, escreve as duas comparações, cada uma com os seus dois valores. Por palavras, também serve: "a senha está entre 1 e 40, incluindo o 1 e o 40".

<details>
<summary>Para ires mais longe: os intervalos na Matemática</summary>

Na Matemática, os intervalos escrevem-se com parênteses retos. [1, 40] são os números de 1 a 40, com os dois extremos incluídos. Um extremo incluído diz-se fechado, e um extremo excluído diz-se aberto. Na notação portuguesa, o extremo aberto leva o parêntese virado para fora: [1, 40[ inclui o 1 e exclui o 40. Em Python, `1 <= senha <= 40` funciona, mas nas aulas escrevem-se as duas comparações, como na algoritmia.

</details>

## A reta com as regiões

A forma mais segura de pensar num intervalo é desenhá-lo. Desenha-se uma reta com os valores possíveis e marcam-se os limites. Por cima de cada pedaço da reta, escreve-se a resposta que o algoritmo dá. Cada pedaço chama-se **região**. Para o número da senha:

```text
       inválida    |              válida              |    inválida
  ...  -1    0     |   1    2    3   ...   39    40   |   41    42  ...
                   ↑                                  ↑
              entre 0 e 1                        entre 40 e 41
```

A reta tem três regiões. Uma **fronteira** é o sítio entre dois valores vizinhos onde a resposta do algoritmo muda. Aqui há duas, marcadas com as setas: entre o 0 e o 1, e entre o 40 e o 41.

## O contrário de um intervalo

Muitas vezes interessa o contrário: a senha não está no intervalo de 1 a 40. Um valor está fora quando está abaixo do limite de baixo ou acima do limite de cima:

```text
senha < 1 ou senha > 40
```

Para escrever o contrário de uma condição com `e` ou com `ou`, fazem-se duas trocas. Cada parte passa à sua contrária, pela tabela do operador `não`. E o operador do meio também troca: onde estava `e` fica `ou`, e onde estava `ou` fica `e`. Aqui, `>= 1` passou a `< 1`, e `<= 40` passou a `> 40`.

Leva `ou` porque, para estar fora, basta falhar um dos lados. Escrita com `e`, a condição pedia um número abaixo de 1 e acima de 40 ao mesmo tempo. Esse número não existe, e `senha < 1 e senha > 40` nunca é verdadeira. Uma validação com ela nunca apanhava nada.

A mesma regra serve fora dos intervalos. O Pokémon escapa no caso contrário de `temPokeBall e vida <= 20`:

```text
(não temPokeBall) ou vida > 20
```

Os parênteses mostram que o `não` se aplica só a `temPokeBall`. Lê-se assim: o Pokémon escapa se não tiveres uma Poké Ball, ou se ele tiver mais de 20 de vida.

## Condições que não se sobrepõem e que cobrem todos os casos

Quando uma seleção separa os valores em grupos, há duas propriedades a confirmar. A primeira é que as condições não se sobrepõem: nenhum valor pertence a dois grupos. Com "poucas até 10, inclusive" e "chegam a partir de 10, inclusive", o 10 ficava nos dois.

A segunda é que as condições cobrem todos os casos: cada valor pertence a algum grupo. Com "poucas abaixo de 10" e "chegam acima de 10", o 10 não ficava em nenhum, e não tinha resposta.

As duas confirmam-se na reta. Cada valor tem de cair numa região, e numa só.

Numa seleção encadeada, a sobreposição fica escondida. Como a primeira condição verdadeira ganha, um valor que pertencia a dois grupos vai, sem aviso, para o que está escrito primeiro. Se não era isso que o enunciado pedia, o algoritmo está errado, e nada no ecrã o mostra.

## Fronteiras e casos de teste

Os erros de uma decisão escondem-se nas fronteiras. `senha <= 40` e `senha < 40` dão o mesmo para o 39, para o 41 e para qualquer valor longe do 40. Só discordam no 40. Quem testa com 20 e com 50 nunca descobre que escreveu o operador errado.

Um caso de fronteira é um valor encostado a uma fronteira, de um lado ou do outro. Na fronteira entre o 40 e o 41, são esses dois.

Para cada limite, testam-se três valores: o imediatamente abaixo, o próprio limite e o imediatamente acima. Dois deles são os casos de fronteira. Com inteiros, para o limite 40, são o 39, o 40 e o 41. Para o limite 1, são o 0, o 1 e o 2.

Cada um apanha um erro diferente. A condição certa é `senha <= 40`, e as outras três têm um erro cada:

| senha | `senha <= 40` (a certa) | `senha < 40` | `senha <= 41` | `senha == 40` |
| ---: | --- | --- | --- | --- |
| 39 | `true` | `true` | `true` | `false`, erra |
| 40 | `true` | `false`, erra | `true` | `true` |
| 41 | `false` | `false` | `true`, erra | `false` |

O 40 apanha o igual esquecido, e o 41 apanha o limite posto uma unidade ao lado. Os dois só se notam na fronteira, e por isso um algoritmo testado no meio das regiões parece quase sempre certo. O 39 apanha um `==` no lugar de `<=`.

## Validar os dados antes de os usar

Um algoritmo de notas recebe 100, escrito por engano em vez de 10, e classifica-o como positiva. Outro tira da mochila as Poké Balls que lançaste. Se receber -10, a mochila fica com mais bolas do que tinha. Os dois dão respostas erradas com ar de certas.

No guia 01, cada entrada do contrato tinha os valores aceitáveis, como "número da senha, um inteiro de 1 a 40". Rever: [Entradas e saídas](01-do-problema-ao-algoritmo.md#entradas-e-saídas). Esse conjunto de valores chama-se o **domínio** da entrada. O domínio do número de doces são os inteiros a partir de 0. O de uma resposta de sim ou não são os textos `"S"` e `"N"`. Uma entrada é válida quando pertence ao domínio, e inválida quando não pertence.

**Validar** uma entrada é verificar se é válida antes de a usar, e recusá-la com uma mensagem se não for. Faz-se sempre da mesma maneira:

1. Escreve o domínio de cada entrada, com os limites e se cada um conta.
2. Escreve a condição que apanha os valores fora do domínio. Se o domínio é um intervalo, é o contrário do intervalo, com `ou`.
3. Põe a validação antes de qualquer conta ou decisão que use o valor.
4. No ramo do inválido, escreve uma mensagem que diga o que está errado, e não uses o valor para mais nada.

A validação é o primeiro ramo de uma cadeia, e o resto do algoritmo fica nos outros ramos. Com uma entrada inválida, só aparece a mensagem.

## O que o contrato supõe e o que decide

Nesta fase, assume-se que um `ler valor` para uma variável `int` recebe sempre um número inteiro. Uma **suposição** é uma coisa que o contrato dá como certa e que, por isso, o algoritmo não valida. Escreve-se nas entradas do contrato, ao pé dos valores a que diz respeito. Assim, quem lê o contrato sabe em que condições o algoritmo funciona. Uma suposição que ninguém escreveu é um erro escondido.

O jogo conta as Poké Balls da mochila, e é esse número que o algoritmo lê. O contrato pode dizer: "o número vem da contagem do jogo e nunca é negativo, e por isso não se valida". Se alguém escrever -5, esse caso fica fora do contrato.

O contrato guarda também as decisões sobre o que o enunciado não diz, as ambiguidades do guia 01. Cada uma escreve-se numa linha que começa por "Decisão:". Não é um `Se` do algoritmo: é uma escolha de quem escreve o contrato, feita antes de haver algoritmo.

| No contrato | O que diz | Exemplo |
| --- | --- | --- |
| Suposição | Que uma situação não vai acontecer; o algoritmo não a verifica | O número de Poké Balls vem da contagem do jogo e nunca é negativo |
| Decisão | O que o algoritmo faz numa situação que pode acontecer e que o enunciado não resolve | Decisão: as senhas "entre 1 e 40" incluem o 1 e o 40 |

## A árvore de casos e a tabela de casos esperados

Antes de escreveres o pseudocódigo de uma decisão, há duas ferramentas que mostram se a percebeste.

A **árvore de casos** mostra as perguntas que o algoritmo faz, pela ordem, e onde vai parar cada resposta. Cada ponta da árvore, onde já não há perguntas, é um resultado possível. Para a cadeia das Poké Balls:

```text
Pergunta 1: pokeBalls == 0?
├── Sim → "Não tens nenhuma"
└── Não → Pergunta 2: pokeBalls < 5?
          ├── Sim → "Tens poucas"
          └── Não → "Chegam"
```

A árvore tem três pontas, e a cadeia tem três ramos, pela mesma ordem. Se o pseudocódigo tiver mais ramos, ou menos, do que a árvore tem pontas, um dos dois está errado.

A **tabela de casos esperados** é a lista das entradas de teste. Cada uma tem o resultado que o algoritmo deve dar e a razão da escolha, como no [contrato dos doces do Pidgey](02-pseudocodigo.md#o-contrato), do guia 02. Numa decisão, segue duas regras:

- cada ponta da árvore tem pelo menos um caso, para todos os caminhos serem percorridos;
- cada limite tem os seus três casos. Rever: [Fronteiras e casos de teste](#fronteiras-e-casos-de-teste).

A tabela constrói-se antes do algoritmo, a partir do enunciado. Com o algoritmo à frente, é fácil escolher resultados que concordam com ele, e a tabela deixa de apanhar erros.

## Exemplo guiado: classificar a nota de um teste

### O problema

> Um professor quer um algoritmo para classificar os testes. O algoritmo lê a nota, um número inteiro de 0 a 20. Uma nota de 10 ou mais é "Positiva", e uma nota abaixo de 10 é "Negativa". Uma nota fora da escala não se classifica: o algoritmo escreve "Nota inválida".

### O contrato

| Pergunta | Resposta |
| --- | --- |
| Entradas | A nota do teste, de 0 a 20; supõe-se que a pessoa escreve sempre um número inteiro |
| Saídas | Uma só de três mensagens: "Positiva", "Negativa" ou "Nota inválida" |
| Restrições | A escala vai de 0 a 20, com os dois extremos incluídos |
| Condições | A nota pode estar fora da escala; dentro dela, pode ser de 10 ou mais, ou abaixo de 10 |

O algoritmo lê qualquer inteiro que lhe escrevam, e é ele que verifica se o valor pertence à escala. O domínio da nota são os inteiros de 0 a 20. Ao limite que separa duas respostas dentro da escala chama-se **limiar**. O limiar de positiva é 10, e "10 ou mais" quer dizer que o 10 já é positiva.

### A reta da escala

```text
     inválida   |         negativa         |          positiva          |   inválida
  ...  -2   -1  |   0   1   2  ...  8   9  |  10  11  12  ...  19  20   |  21  22  ...
                ↑                          ↑                            ↑
           entre -1 e 0               entre 9 e 10                entre 20 e 21
```

A reta tem quatro regiões e três fronteiras. Cada inteiro cai numa região, e numa só. As condições vão cobrir todos os casos sem se sobreporem.

### A árvore da nota

A primeira pergunta é a da validação. Não faz sentido perguntar se uma nota é positiva antes de saber se é uma nota.

```text
Pergunta 1: a nota está fora da escala?  (nota < 0 ou nota > 20)
├── Sim → "Nota inválida"
└── Não → Pergunta 2: a nota é 10 ou mais?  (nota >= 10)
          ├── Sim → "Positiva"
          └── Não → "Negativa"
```

As duas regiões inválidas da reta, a de baixo e a de cima, dão a mesma resposta. Por isso, são uma só ponta, apanhada por uma única pergunta com `ou`. A árvore tem três pontas, uma por mensagem.

### Os casos de teste, antes do algoritmo

Os limites são o 0, o 10 e o 20, e cada um dá três casos. Os resultados esperados saem do enunciado e da reta:

| Nota | Resultado esperado | Porque se escolheu |
| ---: | --- | --- |
| -1 | Nota inválida | Imediatamente abaixo do limite 0 |
| 0 | Negativa | O limite 0, que é uma nota válida |
| 1 | Negativa | Imediatamente acima do limite 0 |
| 9 | Negativa | Imediatamente abaixo do limiar 10 |
| 10 | Positiva | O limiar, que o enunciado diz ser positiva |
| 11 | Positiva | Imediatamente acima do limiar |
| 19 | Positiva | Imediatamente abaixo do limite 20 |
| 20 | Positiva | O limite 20, que é uma nota válida |
| 21 | Nota inválida | Imediatamente acima do limite 20 |

Cada ponta da árvore tem pelo menos um caso.

### As condições

Os limites da escala e o limiar são regras do enunciado, e por isso são constantes: `NOTA_MINIMA`, `NOTA_MAXIMA` e `LIMIAR_POSITIVA`. A nota é inválida quando está fora da escala, o contrário de um intervalo: `nota < NOTA_MINIMA ou nota > NOTA_MAXIMA`. É positiva quando `nota >= LIMIAR_POSITIVA`, com o 10 incluído.

A condição de positiva não precisa de `nota <= 20`. Vai ficar num `Senão se`, logo a seguir à validação. Quando o algoritmo lá chega, já sabe que a nota é válida. A negativa não precisa de condição, porque é tudo o que sobra para o `Senão`.

### O pseudocódigo

```text
const NOTA_MINIMA = 0
const NOTA_MAXIMA = 20
const LIMIAR_POSITIVA = 10
Escreve: "Nota do teste (inteiro de 0 a 20)? "
int nota = ler valor
Se nota < NOTA_MINIMA ou nota > NOTA_MAXIMA
    Escreve: "Nota inválida"
Senão se nota >= LIMIAR_POSITIVA
    Escreve: "Positiva"
Senão
    Escreve: "Negativa"
```

A pergunta diz a escala, para quem usa o algoritmo saber o que escrever. Se o limiar mudar, muda-se uma só linha.

Em frases claras, o mesmo algoritmo também vale:

> Pergunta a nota do teste, um inteiro de 0 a 20, e lê-a. Se a nota for menor do que 0 ou maior do que 20, escreve "Nota inválida". Se não, e se for 10 ou mais, escreve "Positiva". Nos outros casos, escreve "Negativa".

As frases dizem os limites com números. "Se a nota for boa" não chegava, porque não diz a partir de quanto.

### A validação vem primeiro

Imagina a cadeia a começar pela positiva, depois das mesmas constantes e da mesma leitura. Prevê o que esta versão escreve com a nota 21 e com a nota -1.

```text
Se nota >= LIMIAR_POSITIVA
    Escreve: "Positiva"
Senão se nota < NOTA_MINIMA ou nota > NOTA_MAXIMA
    Escreve: "Nota inválida"
Senão
    Escreve: "Negativa"
```

Com 21, a primeira condição, `21 >= 10`, é verdadeira, e aparece "Positiva". A validação nunca chega a ser avaliada, e uma nota que não existe foi classificada.

Com -1, esta versão responde bem. `-1 >= 10` é falso, passa-se à validação, que é verdadeira, e aparece "Nota inválida". Quem testasse só o -1 ficava convencido de que a validação funcionava. É por isso que a tabela tem um caso inválido de cada lado da escala.

### O trace dos casos de fronteira

As três linhas `const` não têm passo nem coluna, porque só dão nome a valores fixos. Com a nota 10, o limiar:

| Passo | Instrução executada | nota | Condição e resultado | Ecrã |
| ---: | --- | ---: | --- | --- |
| 0 | antes de começar | sem valor | nenhuma | nada |
| 1 | `Escreve: "Nota do teste (inteiro de 0 a 20)? "` | sem valor | nenhuma | Nota do teste (inteiro de 0 a 20)? |
| 2 | `int nota = ler valor` | 10 | nenhuma | a pessoa escreve 10 |
| 3 | `Se nota < NOTA_MINIMA ou nota > NOTA_MAXIMA` | 10 | `10 < 0` dá `false`, `10 > 20` dá `false`; `false ou false` dá `false` | nada |
| 4 | `Senão se nota >= LIMIAR_POSITIVA` | 10 | `10 >= 10` dá `true` | nada |
| 5 | `Escreve: "Positiva"` | 10 | nenhuma | Positiva |

O `Senão` e a sua mensagem não aparecem na tabela, porque não foram executados.

Para comparar vários casos, chega uma linha por entrada. Os casos de fronteira são seis, dois por cada fronteira da reta:

| nota | Está fora da escala? | `nota >= LIMIAR_POSITIVA` | Ramo executado | Ecrã |
| ---: | --- | --- | --- | --- |
| -1 | `true`, porque `-1 < 0` dá `true` | não é avaliada | o do `Se` | Nota inválida |
| 0 | `false`, porque `0 < 0` dá `false` | `false` | o do `Senão` | Negativa |
| 9 | `false` | `9 >= 10` dá `false` | o do `Senão` | Negativa |
| 10 | `false` | `10 >= 10` dá `true` | o do `Senão se` | Positiva |
| 20 | `false`, porque `20 > 20` dá `false` | `true` | o do `Senão se` | Positiva |
| 21 | `true`, porque `21 > 20` dá `true` | não é avaliada | o do `Se` | Nota inválida |

### Comparar com o previsto

A coluna "Ecrã" coincide com o resultado esperado. Nos três casos que faltam, o 1 segue o caminho do 0, e o 11 e o 19 seguem o do 10. Os nove casos passam, e o algoritmo cumpre o contrato.

## Erros frequentes

### Limiar sem o igual

Com `nota > LIMIAR_POSITIVA` na condição de positiva, a nota 10 aparece como negativa. É o único valor que mostra o erro. Acontece por ler "10 ou mais" como "mais de 10", e corrige-se voltando ao enunciado. Rever: [Fronteiras e casos de teste](#fronteiras-e-casos-de-teste).

### Dois `Se` separados em vez de uma cadeia

A validação ficou num `Se` sozinho, e a classificação noutro `Se`, logo a seguir:

```text
Se nota < NOTA_MINIMA ou nota > NOTA_MAXIMA
    Escreve: "Nota inválida"
Se nota >= LIMIAR_POSITIVA
    Escreve: "Positiva"
Senão
    Escreve: "Negativa"
```

Com 21, aparecem duas mensagens, "Nota inválida" e "Positiva". Com -1, aparecem "Nota inválida" e "Negativa". Com as notas válidas funciona, e quem só testa notas válidas não dá por nada.

A terceira linha começa por `Se`, quando devia começar por `Senão se`. Um `Se` encostado à margem começa uma seleção nova, que se avalia sempre. Quando só um dos resultados deve acontecer, escreve-se uma só cadeia.

### Um `Senão se` ou um `Senão` desalinhado do seu `Se`

Com o `Senão` mais recuado, ou menos, do que o `Se`, quem lê não sabe a que `Se` ele pertence. O algoritmo deixa de ter uma só leitura. Para encontrares o erro, põe o dedo no `Se` e desce a direito. O `Senão se` e o `Senão` da mesma cadeia começam por baixo do dedo.

## Palavras novas deste guia

- Condição: uma pergunta cuja resposta só pode ser sim ou não; num algoritmo, dá `true` ou `false`.
- Seleção: uma instrução que escolhe o que executar conforme uma condição.
- Indentação: o recuo de quatro espaços que marca as instruções que ficam dentro de um bloco.
- Seleção composta: a seleção que escolhe entre dois blocos, um para quando a condição é verdadeira e outro para quando é falsa.
- Ramo: cada um dos caminhos que uma seleção pode seguir; no pseudocódigo, o que está recuado por baixo da linha que o abre.
- Seleção encadeada: a seleção que acrescenta condições com `Senão se`; a primeira condição verdadeira ganha.
- Operadores lógicos: `e`, `ou` e `não`, que juntam ou invertem condições.
- Tabela de verdade: uma tabela que mostra o resultado de um operador em todas as combinações possíveis.
- Intervalo: um conjunto de valores entre dois limites.
- Extremos: os dois limites de um intervalo; cada um pode estar incluído ou excluído.
- Região: cada pedaço da reta dos valores, com a resposta que o algoritmo dá aos valores que lá caem.
- Fronteira: o sítio entre dois valores vizinhos onde a resposta do algoritmo muda.
- Domínio: o conjunto dos valores aceitáveis de uma entrada.
- Validar: verificar se uma entrada é válida antes de a usar, e recusá-la com uma mensagem se não for.
- Suposição: uma coisa que o contrato dá como certa e que, por isso, o algoritmo não valida.
- Árvore de casos: o desenho das perguntas que o algoritmo faz, pela ordem, e de onde vai parar cada resposta.
- Tabela de casos esperados: a lista das entradas de teste, cada uma com o resultado que o algoritmo deve dar e a razão da escolha.
- Limiar: o limite que separa duas respostas dentro da escala, como o 10 entre negativa e positiva.

## O que vem a seguir

No tema seguinte, [Repetição e padrões](04-repeticao-e-padroes.md), o algoritmo passa a repetir instruções, por exemplo para voltar a pedir uma nota até ela ser válida.

![Rodapé](../imagens/rodape.png)
