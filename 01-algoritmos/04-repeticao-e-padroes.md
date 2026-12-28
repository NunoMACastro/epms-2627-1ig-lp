![Cabeçalho](../imagens/cabecalho.png)

# Repetição e padrões

Neste guia, os algoritmos passam a repetir instruções. Escreves ciclos com o `Enquanto` e com o `Para`, e segues cada um numa tabela de iterações. Aprendes cinco padrões que vais usar em quase todos os algoritmos, e guardas vários valores num array. Trabalhas em papel.

Usa a atribuição e a tabela de trace do tema 02, e a seleção e os intervalos do tema 03. Rever: [Atribuição](02-pseudocodigo.md#atribuição-dar-um-valor-não-é-perguntar-se-é-igual), [A tabela de trace](02-pseudocodigo.md#a-tabela-de-trace), [Seleção simples](03-decisoes-e-validacao.md#seleção-simples) e [O contrário de um intervalo](03-decisoes-e-validacao.md#o-contrário-de-um-intervalo). Para praticar: [ficha de exercícios](exercicios/04-repeticao-e-padroes-exercicios.md).

## Neste guia

Cada parte acaba a dizer que exercícios já se podem fazer, e podes parar aí.

1. [Parte 1: Os ciclos](#parte-1-os-ciclos): o `Enquanto`, o `Para` e a tabela de iterações
2. [Parte 2: Os padrões](#parte-2-os-padrões): contar, somar, ler até um sinal e pedir outra vez
3. [Parte 3: Os arrays e a flag](#parte-3-os-arrays-e-a-flag): muitos valores numa variável, e procurar neles
4. [Exemplo guiado: contar compras válidas e somar Poké Balls](#exemplo-guiado-contar-compras-válidas-e-somar-poké-balls)

## Parte 1: Os ciclos

### A mesma instrução cem vezes

Nos jogos de Pokémon, os jogadores são treinadores: apanham criaturas, os Pokémon, e treinam-nas para combates. O Centro Pokémon, onde se levam a curar, atende por senha. Num dia de torneio, precisa das senhas de 1 a 100. Com o que já sabes, o algoritmo seria assim:

```text
Escreve: "Senha ", 1
Escreve: "Senha ", 2
Escreve: "Senha ", 3
(e assim por diante, uma linha por senha, até)
Escreve: "Senha ", 100
```

São cem linhas quase iguais, e um engano na linha 57 passa despercebido. Para 150 senhas, eram mais cinquenta. E há problemas em que nenhum número de linhas serve: quem regista os Pokémon que apanha num dia não sabe quantos vão ser.

Bastava dizer: escreve uma senha, passa à seguinte, e faz o mesmo até à última. É o que fazes com a loiça: enquanto houver pratos na banca, lava um prato. Cada prato lavado sai da banca, e a banca acaba vazia.

Num algoritmo, uma parte que se executa várias vezes seguidas chama-se **ciclo**. Cada execução dessa parte é uma **iteração**, ou uma volta do ciclo.

### Enquanto: repetir enquanto a condição for verdadeira

Este é o algoritmo das senhas com um ciclo, só até à senha 3, para as tabelas ficarem curtas:

```text
const ULTIMA_SENHA = 3
int senha = 1
Enquanto senha <= ULTIMA_SENHA
    Escreve: "Senha ", senha
    senha = senha + 1
Escreve: "Fim da distribuição"
```

As instruções indentadas debaixo do `Enquanto` são o **corpo do ciclo**. O `Enquanto` funciona assim:

1. Avalia a condição, com os valores desse momento.
2. Se der `true`, executa o corpo, de cima para baixo.
3. Depois da última linha do corpo, volta ao `Enquanto` e avalia outra vez a condição, com os valores novos.
4. Se der `false`, salta o corpo e continua na primeira linha a seguir a ele.

É como um `Se` que, no fim do bloco, volta a subir para fazer a mesma pergunta. A condição diz quando continuar, e não quando parar. E só se avalia na linha do `Enquanto`: se ficar falsa a meio do corpo, o corpo vai até ao fim na mesma.

Prevê com que valor fica `senha` depois do ciclo.

O ecrã mostra as senhas 1, 2 e 3 e "Fim da distribuição", e `senha` fica a valer 4, e não 3. Só quando a senha passa da última é que a condição dá `false`.

### A indentação mostra o que está dentro do ciclo

As linhas do corpo têm mais quatro espaços do que o `Enquanto`, e repetem-se. As linhas alinhadas com o `Enquanto` estão fora do ciclo, e executam-se uma vez só.

Com outra margem, as mesmas linhas fazem outro algoritmo. Aqui, a última ganhou quatro espaços:

```text
const ULTIMA_SENHA = 3
int senha = 1
Enquanto senha <= ULTIMA_SENHA
    Escreve: "Senha ", senha
    senha = senha + 1
    Escreve: "Fim da distribuição"
```

A mensagem final passou para o corpo e aparece três vezes, uma depois de cada senha. Para leres a margem, põe o dedo debaixo da primeira letra do `Enquanto` e desce: o corpo são as linhas que começam à direita dele.

### As três peças de um ciclo

Os ciclos que terminam têm três peças. Quando um ciclo falha, é quase sempre porque falta uma, ou porque uma está errada. Nas senhas, são estas:

- `int senha = 1` é a **inicialização**. Fica antes do ciclo, e dá o valor de partida às variáveis que a condição usa.
- `senha <= ULTIMA_SENHA` é a condição. Decide se há mais uma iteração.
- `senha = senha + 1` é a **atualização**. Fica no corpo, muda a variável da condição e aproxima o ciclo do fim. É ela que tira o prato da banca.

Para cada ciclo, faz três perguntas, uma por peça:

1. Com que valor começa, e porquê esse?
2. Em que situação continua, e quando deixa de continuar?
3. O que muda em cada iteração, e a variável da condição chega a um valor que dá `false`?

A senha começa em 1, porque é a primeira. O ciclo continua enquanto ela for menor ou igual a 3. Ela sobe 1 por iteração, até chegar a 4.

### O trace linha a linha do primeiro ciclo

O trace é como os dos guias 02 e 03. A novidade é que, depois da última linha do corpo, vem outra vez a linha do `Enquanto`.

| Passo | Instrução executada | senha | Condição e resultado | Ecrã |
| ---: | --- | ---: | --- | --- |
| 0 | antes de começar | sem valor | nenhuma | nada |
| 1 | `int senha = 1` | 1 | nenhuma | nada |
| 2 | `Enquanto senha <= ULTIMA_SENHA` | 1 | `1 <= 3` dá `true` | nada |
| 3 | `Escreve: "Senha ", senha` | 1 | nenhuma | Senha 1 |
| 4 | `senha = senha + 1` | 2 | nenhuma | nada |
| 5 | `Enquanto senha <= ULTIMA_SENHA` | 2 | `2 <= 3` dá `true` | nada |
| 6 a 10 | as mesmas instruções, com a senha a 2 e depois a 3 | 4 | `3 <= 3` dá `true` | Senha 2 e Senha 3 |
| 11 | `Enquanto senha <= ULTIMA_SENHA` | 4 | `4 <= 3` dá `false` | nada |
| 12 | `Escreve: "Fim da distribuição"` | 4 | nenhuma | Fim da distribuição |

No passo 5, o algoritmo voltou ao `Enquanto` e testou outra vez, com a senha a 2. O teste faz-se quatro vezes, para três iterações, porque o último, no passo 11, é o que dá `false`.

### A tabela de iterações

Com cem senhas, o trace teria 303 passos. A **tabela de iterações** é mais curta: tem uma linha por cada teste da condição. Mostra os valores no momento do teste, como uma fotografia do estado, e o que se escreve e lê na iteração seguinte.

| Teste | senha | Condição | Durante a iteração |
| --- | ---: | --- | --- |
| 1.º | 1 | `1 <= 3` dá `true` | escreve "Senha 1" |
| 2.º | 2 | `2 <= 3` dá `true` | escreve "Senha 2" |
| 3.º | 3 | `3 <= 3` dá `true` | escreve "Senha 3" |
| 4.º | 4 | `4 <= 3` dá `false` | o ciclo termina |

O 1.º teste resume os passos 2 a 4 do trace. A senha passa a 2 durante a 1.ª iteração, e por isso o 2 só aparece na linha do 2.º teste. Nos exercícios, um ciclo segue-se com esta tabela.

### O ciclo que nunca começa

Se a condição der `false` logo no primeiro teste, o corpo não se executa nenhuma vez. Pode ser um erro. Com `Enquanto senha > ULTIMA_SENHA`, o primeiro teste é `1 > 3`, e o ecrã mostra só "Fim da distribuição". Quem escreveu isto pôs no `Enquanto` a situação de parar, no lugar da de continuar.

Outras vezes, zero iterações é a resposta certa: num dia em que não apanhas nenhum Pokémon, um algoritmo que os conta responde 0. Por isso, um ciclo testa-se com quatro casos:

- o caso de zero voltas, em que o corpo nunca se executa;
- um caso com uma só iteração;
- um caso com várias;
- as fronteiras das decisões que estão dentro do ciclo.

### O ciclo que nunca acaba

Um **ciclo infinito** é um ciclo cuja condição nunca chega a dar `false`. Num computador, o programa só para quando alguém o interrompe. No papel, a tabela de iterações mostra o problema. Nesta versão das senhas falta uma linha:

```text
const ULTIMA_SENHA = 3
int senha = 1
Enquanto senha <= ULTIMA_SENHA
    Escreve: "Senha ", senha
Escreve: "Fim da distribuição"
```

| Teste | senha | Condição | Durante a iteração |
| --- | ---: | --- | --- |
| 1.º | 1 | `1 <= 3` dá `true` | escreve "Senha 1" |
| 2.º | 1 | `1 <= 3` dá `true` | escreve "Senha 1" |

As duas linhas são iguais. O corpo não lê nada, e por isso, a partir do mesmo estado, faz sempre o mesmo.

As causas são quatro:

1. Falta a atualização, como aqui. É a causa mais frequente. Num ciclo que lê valores, a atualização é a leitura do valor seguinte.
2. A atualização está fora do corpo, alinhada com o `Enquanto`. Fica depois de um ciclo que nunca acaba, e nunca se executa.
3. A atualização anda no sentido errado. Com `senha = senha - 1`, a senha passa a 0, a -1, a -2, e afasta-se de 4.
4. A atualização salta por cima da saída. Com `Enquanto x != 10`, um `x` que começa em 1 e sobe 2 de cada vez passa do 9 para o 11.

A terceira pergunta das peças apanha as quatro. Olha para a variável da condição: as outras podem mudar, e o ciclo ser infinito na mesma.

### Para: a forma curta do ciclo contado

Um ciclo em que se sabe, antes de começar, quantas iterações vai haver chama-se **ciclo contado**. É o das senhas, e escreve-se mais curto com o `Para`:

```text
const ULTIMA_SENHA = 3
Para senha de 1 até ULTIMA_SENHA
    Escreve: "Senha ", senha
Escreve: "Fim da distribuição"
```

O ecrã é o do `Enquanto`. A inicialização é o `de 1`, e a condição, `senha <= ULTIMA_SENHA`, está escondida no `até`. A atualização é o próprio `Para` que a faz: no fim de cada iteração, soma 1 e volta ao teste.

A variável que o `Para` faz avançar chama-se **variável de controlo**. Não leva tipo, porque é o `Para` que a cria, e segue quatro regras:

1. Avança de 1 em 1.
2. Dentro do corpo, não se muda, e o limite também não. Se for preciso mudá-los, usa-se o `Enquanto`.
3. Se o limite for menor do que o valor inicial, o corpo executa-se zero vezes. Em `Para dia de 1 até 0`, `1 <= 0` dá `false` logo no início.
4. Depois do ciclo, não se usa.

A variável pode chamar-se `i`, mas um nome como `senha` ou `dia` diz o que se conta.

### O Para com as três peças à vista

O `Para` também se escreve com as três peças na primeira linha, separadas por vírgulas, como em várias linguagens de programação:

```text
Para i = 0, i < 10, i++
    Escreve: i
```

1. `i = 0` é a inicialização, feita uma vez, antes do primeiro teste.
2. `i < 10` é a condição, testada antes de cada iteração, como a do `Enquanto`.
3. `i++` é a atualização, feita no fim de cada iteração. Lê-se "i mais mais" e quer dizer `i = i + 1`.

Prevê que números este ciclo escreve.

Escreve os números de 0 a 9, em dez iterações. Quando `i` chega a 10, `10 < 10` dá `false`, e o ciclo termina.

Nesta forma, o `Para` das senhas é `Para senha = 1, senha <= ULTIMA_SENHA, senha++`. O `<=` deixa entrar a última senha, como o `até`. Com `<`, faltava uma iteração.

Aqui, és tu que escreves as três peças, e os erros do `Enquanto` voltam a ser possíveis. Com `senha > ULTIMA_SENHA`, o ciclo nunca começa. Com `senha--`, que quer dizer `senha = senha - 1`, nunca acaba. As regras da variável de controlo são as mesmas.

Com a Parte 1, já podes fazer os [exercícios 1 a 5 da ficha](exercicios/04-repeticao-e-padroes-exercicios.md#parte-1-os-ciclos).

## Parte 2: Os padrões

### Padrão contador

Os ataques tiram pontos de vida a um Pokémon. Levas 5 Pokémon para um combate, e no fim queres saber quantos precisam de ser curados: os que ficaram com menos de 10.

No guia 01, [reconhecer padrões](01-do-problema-ao-algoritmo.md#reconhecimento-de-padrões) era reparar no que se repete. Num algoritmo, um **padrão** é uma forma de resolver um pequeno problema que aparece em muitos algoritmos diferentes. O primeiro é o **contador**, uma variável que conta quantas vezes uma coisa aconteceu:

1. Começa em 0, antes do ciclo, porque ainda não se contou nada.
2. Sempre que a coisa acontece, aumenta 1: `contador = contador + 1`.
3. O resultado lê-se depois do ciclo, quando a contagem está completa.

No algoritmo `ContarPorCurar`, há um `Se` dentro do ciclo, que se avalia em todas as iterações:

```text
const NUMERO_DE_POKEMON = 5
const VIDA_MINIMA = 10
int porCurar = 0
Para pokemon de 1 até NUMERO_DE_POKEMON
    Escreve: "Vida do Pokémon ", pokemon, "?"
    int vida = ler valor
    Se vida < VIDA_MINIMA
        porCurar = porCurar + 1
Escreve: "Pokémon por curar: ", porCurar
```

A linha `int vida = ler valor` executa-se cinco vezes, e cada leitura substitui o valor anterior. Leva o tipo porque é a única linha onde `vida` nasce. Na tabela não se escrevem as perguntas, e cada vida lida só aparece na linha seguinte.

Prevê quantos Pokémon estão por curar com as vidas 12, 4, 10, 0 e 9.

| Teste | pokemon | vida | porCurar | Condição | Durante a iteração |
| --- | ---: | ---: | ---: | --- | --- |
| 1.º | 1 | sem valor | 0 | `1 <= 5` dá `true` | lê 12 |
| 2.º | 2 | 12 | 0 | `2 <= 5` dá `true` | lê 4 |
| 3.º | 3 | 4 | 1 | `3 <= 5` dá `true` | lê 10 |
| 4.º | 4 | 10 | 1 | `4 <= 5` dá `true` | lê 0 |
| 5.º | 5 | 0 | 2 | `5 <= 5` dá `true` | lê 9 |
| 6.º | 6 | 9 | 3 | `6 <= 5` dá `false` | o ciclo termina |

O ecrã acaba com "Pokémon por curar: 3": os que têm 4, 0 e 9. O de 10 não conta, porque `10 < 10` dá `false`.

É a margem que decide quantas vezes cada linha se executa:

| Margem | Linhas | Quantas vezes, com estas vidas |
| --- | --- | --- |
| Nenhuma | `int porCurar = 0` e o `Escreve:` do fim | 1 vez; a do `Para`, que é o teste, 6 |
| Quatro espaços | a pergunta, a leitura da vida e o `Se` | 5 vezes, uma por Pokémon |
| Oito espaços | `porCurar = porCurar + 1` | 3 vezes, só quando o `Se` dá `true` |

### Padrão totalizador

Cada combate que vences dá pontos de experiência, que fazem o teu Pokémon subir de nível. Agora a pergunta é "quanto?": quantos pontos ganhaste ao todo. Um **totalizador** é uma variável que vai somando valores ao longo das iterações. Segue as regras do contador, mas soma o próprio valor, `total = total + valor`, e não 1. Com combates de 12, 30 e 50 pontos, um contador fica com 3, e um totalizador fica com 92.

O algoritmo `TotalDePontos` lê primeiro quantos combates foram. Por isso, quando chega ao `Para`, o ciclo é contado:

```text
Escreve: "Quantos combates venceste?"
int combates = ler valor
int totalPontos = 0
Para combate de 1 até combates
    Escreve: "Pontos do combate ", combate, "?"
    int pontos = ler valor
    totalPontos = totalPontos + pontos
Escreve: "Total: ", totalPontos, " pontos"
```

Com 3 combates, de 125, 80 e 210 pontos:

| Teste | combate | pontos | totalPontos | Condição | Durante a iteração |
| --- | ---: | ---: | ---: | --- | --- |
| 1.º | 1 | sem valor | 0 | `1 <= 3` dá `true` | lê 125 |
| 2.º | 2 | 125 | 125 | `2 <= 3` dá `true` | lê 80 |
| 3.º | 3 | 80 | 205 | `3 <= 3` dá `true` | lê 210 |
| 4.º | 4 | 210 | 415 | `4 <= 3` dá `false` | o ciclo termina |

O algoritmo escreve "Total: 415 pontos". Com 0 combates, o total é 0, que está certo.

Os erros do totalizador estão quase sempre na inicialização. Sem `int totalPontos = 0`, a primeira soma usa uma variável sem valor. O outro erro é pôr a inicialização dentro do ciclo:

```text
Para combate de 1 até combates
    int totalPontos = 0
    Escreve: "Pontos do combate ", combate, "?"
    int pontos = ler valor
    totalPontos = totalPontos + pontos
```

O que se inicializa dentro do ciclo recomeça em cada iteração. Com os mesmos dados, o total vale 125, depois 80 e depois 210, e o algoritmo escreve "Total: 210 pontos", só os do último combate.

### Padrão sentinela

Cada Pokémon que apanhas dá doces, que servem para o fazer evoluir, isto é, passar a um Pokémon mais forte. Queres somar os doces de um dia, e ninguém sabe quantos Pokémon vais apanhar. Não há um número para pôr no `até`, e o `Para` não serve.

Combina-se um valor que quer dizer "acabou", escrito no fim dos dados. Chama-se **sentinela**, e nunca pode ser um dado verdadeiro. Aqui é o 0, porque cada Pokémon dá pelo menos um doce. A pergunta diz a quem escreve que o 0 termina.

O primeiro valor lê-se antes do ciclo, na **leitura antecipada**, e o corpo acaba a ler o valor seguinte. Assim, cada valor vai direto ao teste, e a sentinela termina o ciclo sem ser tratada como dado. O algoritmo `SomarDoces` conta os Pokémon e soma os doces:

```text
const SENTINELA = 0
int apanhados = 0
int totalDoces = 0
Escreve: "Doces deste Pokémon (0 para terminar)?"
int doces = ler valor
Enquanto doces != SENTINELA
    apanhados = apanhados + 1
    totalDoces = totalDoces + doces
    Escreve: "Doces deste Pokémon (0 para terminar)?"
    doces = ler valor
Escreve: "Pokémon apanhados: ", apanhados
Escreve: "Total de doces: ", totalDoces
```

A leitura antecipada leva o tipo, porque `doces` nasce aí; a do fim do corpo já não o leva. Com 3, 10 e 5 doces, e no fim o 0:

| Teste | doces | apanhados | totalDoces | Condição | Durante a iteração |
| --- | ---: | ---: | ---: | --- | --- |
| 1.º | 3 | 0 | 0 | `3 != 0` dá `true` | lê 10 |
| 2.º | 10 | 1 | 3 | `10 != 0` dá `true` | lê 5 |
| 3.º | 5 | 2 | 13 | `5 != 0` dá `true` | lê 0 |
| 4.º | 0 | 3 | 18 | `0 != 0` dá `false` | o ciclo termina |

O ecrã mostra "Pokémon apanhados: 3" e "Total de doces: 18". Se não apanhares nenhum e escreveres logo 0, aparecem dois zeros.

Quem não conhece a leitura antecipada põe a leitura no princípio do corpo e inventa um valor para entrar no ciclo:

```text
int doces = 1
Enquanto doces != SENTINELA
    Escreve: "Doces deste Pokémon (0 para terminar)?"
    doces = ler valor
    apanhados = apanhados + 1
    totalDoces = totalDoces + doces
```

Prevê quantos Pokémon esta versão conta, com os mesmos doces.

Conta 4, quando foram três: o 0 foi contado antes de a condição o testar. O total de doces só está certo por coincidência, porque somar 0 não muda nada. O valor inventado para entrar no ciclo já era um sinal de alarme.

### Padrão validação repetida

No guia 03, uma entrada inválida terminava o algoritmo. Rever: [Validar os dados antes de os usar](03-decisoes-e-validacao.md#validar-os-dados-antes-de-os-usar). Com um ciclo, pede-se o valor outra vez, até ser válido. É a **validação repetida**: a condição do ciclo diz que o valor é inválido, e o corpo volta a pedi-lo.

Uma Poké Ball é a bola com que se apanha um Pokémon. A loja do jogo só vende de 1 a 50 em cada compra, e o algoritmo `PedirQuantidadeValida` pede a quantidade:

```text
const QUANTIDADE_MINIMA = 1
const QUANTIDADE_MAXIMA = 50
Escreve: "Quantas Poké Balls (1 a 50)?"
int quantidade = ler valor
Enquanto quantidade < QUANTIDADE_MINIMA ou quantidade > QUANTIDADE_MAXIMA
    Escreve: "Quantidade inválida. Escreve um número de 1 a 50."
    quantidade = ler valor
Escreve: "Compra aceite: ", quantidade, " Poké Balls"
```

A condição é o contrário do intervalo, com `ou`, e a mensagem diz o que se pode escrever.

Prevê quantas vezes aparece a mensagem de erro quando a pessoa escreve 0, depois 75 e depois 12.

| Teste | quantidade | Condição | Durante a iteração |
| --- | ---: | --- | --- |
| 1.º | 0 | `0 < 1 ou 0 > 50` dá `true` | escreve a mensagem de erro; lê 75 |
| 2.º | 75 | `75 < 1 ou 75 > 50` dá `true` | escreve a mensagem de erro; lê 12 |
| 3.º | 12 | `12 < 1 ou 12 > 50` dá `false` | o ciclo termina |

A mensagem aparece duas vezes, e o ecrã acaba com "Compra aceite: 12 Poké Balls". Se a pessoa escrever logo 12, o ciclo tem zero iterações e não aparece nenhuma mensagem.

Na linha a seguir ao ciclo, a condição acabou de dar `false`. Por isso, a quantidade está de certeza entre 1 e 50, e usa-se sem voltar a verificar.

O erro típico é escrever no `Enquanto` a condição de valor válido:

```text
Enquanto quantidade >= QUANTIDADE_MINIMA e quantidade <= QUANTIDADE_MAXIMA
```

Com 12, aparece "Quantidade inválida"; com 0, o ciclo nem começa, e a compra é aceite. Numa validação, continua-se enquanto o valor for inválido.

Os exemplos 7 e 8 de [intervalos e validação](../exemplos/algoritmos/intervalos-e-validacao/README.md) mostram este padrão com a temperatura de um ar condicionado. O 8 tem um engano de propósito.

### Um ciclo dentro de outro

O corpo de um ciclo pode ter outro ciclo lá dentro. Um torneio de Pokémon dura dois dias, com três combates por dia, e o algoritmo escreve o calendário:

```text
const NUMERO_DE_DIAS = 2
const COMBATES_POR_DIA = 3
Para dia de 1 até NUMERO_DE_DIAS
    Para combate de 1 até COMBATES_POR_DIA
        Escreve: "Dia ", dia, ", combate ", combate
    Escreve: "Fim do dia ", dia
```

O corpo do ciclo de dentro tem oito espaços, porque está dentro de dois blocos. A tabela tem uma linha por cada volta de dentro:

| dia | combate | O que se escreve |
| ---: | ---: | --- |
| 1 | 1 | "Dia 1, combate 1" |
| 1 | 2 | "Dia 1, combate 2" |
| 1 | 3 | "Dia 1, combate 3" e, já fora do ciclo de dentro, "Fim do dia 1" |
| 2 | 1 | "Dia 2, combate 1" |
| 2 | 2 | "Dia 2, combate 2" |
| 2 | 3 | "Dia 2, combate 3" e, já fora do ciclo de dentro, "Fim do dia 2" |

Segue a coluna `dia` com o dedo: só passa a 2 quando `combate` já passou por 1, 2 e 3. Nessa altura, o ciclo de dentro recomeça, com `combate` outra vez em 1, porque a linha do `Para combate` está no corpo do ciclo de fora. O corpo de dentro executa-se 2 vezes 3, ou seja, 6 vezes, e "Fim do dia" aparece 2 vezes, uma por cada volta de fora.

O ciclo de dentro pode ser um `Enquanto`. Aqui, a validação repetida de `PedirQuantidadeValida` fica dentro de um `Para` de duas compras:

```text
const QUANTIDADE_MINIMA = 1
const QUANTIDADE_MAXIMA = 50
const NUMERO_DE_COMPRAS = 2
Para compra de 1 até NUMERO_DE_COMPRAS
    Escreve: "Quantidade da compra ", compra, " (1 a 50)?"
    int quantidade = ler valor
    Enquanto quantidade < QUANTIDADE_MINIMA ou quantidade > QUANTIDADE_MAXIMA
        Escreve: "Quantidade inválida. Escreve um número de 1 a 50."
        quantidade = ler valor
    Escreve: "Compra aceite: ", quantidade, " Poké Balls"
```

A pessoa escreve 0, 75, 12 e 30. Prevê quantas voltas dá o ciclo de dentro em cada compra. A tabela tem agora uma linha por cada teste do `Enquanto`:

| compra | Teste do `Enquanto` | quantidade | Condição | O que acontece a seguir |
| ---: | --- | ---: | --- | --- |
| 1 | 1.º | 0 | `0 < 1 ou 0 > 50` dá `true` | escreve a mensagem de erro; lê 75 |
| 1 | 2.º | 75 | `75 < 1 ou 75 > 50` dá `true` | escreve a mensagem de erro; lê 12 |
| 1 | 3.º | 12 | `12 < 1 ou 12 > 50` dá `false` | sai do `Enquanto`; escreve "Compra aceite: 12 Poké Balls" |
| 2 | 1.º | 30 | `30 < 1 ou 30 > 50` dá `false` | sai do `Enquanto`; escreve "Compra aceite: 30 Poké Balls" |

Na primeira compra, o ciclo de dentro dá duas voltas. Na segunda dá zero, porque o 30 é válido à primeira.

O erro típico é deixar a primeira leitura antes do ciclo de fora:

```text
Escreve: "Quantidade da compra (1 a 50)?"
int quantidade = ler valor
Para compra de 1 até NUMERO_DE_COMPRAS
    Enquanto quantidade < QUANTIDADE_MINIMA ou quantidade > QUANTIDADE_MAXIMA
        Escreve: "Quantidade inválida. Escreve um número de 1 a 50."
        quantidade = ler valor
    Escreve: "Compra aceite: ", quantidade, " Poké Balls"
```

Com os mesmos números, "Compra aceite: 12 Poké Balls" aparece duas vezes, e o 30 nem é lido. Na segunda compra, a quantidade ainda é 12, que é válida, e o `Enquanto` não pede nada. O que tem de recomeçar em cada volta de fora fica dentro do ciclo de fora, antes do ciclo de dentro.

### Escolher entre Enquanto e Para

Quando o algoritmo chega ao ciclo, já se sabe quantas vezes ele se vai repetir? Se sim, o ciclo é contado, e o `Para` é mais seguro. É o caso das senhas de 1 a 100. É também o do `TotalDePontos`, porque a pessoa escreve quantos combates foram antes de o ciclo começar.

Se o fim depende do que acontece durante o ciclo, usa-se o `Enquanto`. Só se sabe que os doces acabaram quando aparece o 0, e que a quantidade é válida depois de a testar.

Todo o `Para` se pode escrever como um `Enquanto`. O contrário não, porque a sentinela e a validação não têm um número para pôr no `até`. Em todos, as três peças estão lá, em sítios diferentes:

| Ciclo | Inicialização | Condição | Atualização |
| --- | --- | --- | --- |
| Senhas, com `Enquanto` | `int senha = 1`, antes do ciclo | `senha <= ULTIMA_SENHA` | `senha = senha + 1`, no corpo |
| Senhas, com `Para` | o `de 1` | escondida no `até` | feita pelo `Para`, no fim de cada iteração |
| Sentinela | a leitura antecipada | o valor lido não é a sentinela | a leitura do valor seguinte, no fim do corpo |
| Validação repetida | a primeira leitura | o valor é inválido | a leitura dentro do corpo |

<details>
<summary>Para ires mais longe: o ciclo que testa no fim</summary>

Há linguagens com um ciclo que testa a condição no fim do corpo, e por isso executa-se sempre pelo menos uma vez. Em alguns livros aparece como `REPETIR ... ATÉ`. Nas aulas não se usa, porque o `Enquanto` faz o mesmo, como na validação repetida. O Python também não o tem.

</details>

Com a Parte 2, já podes fazer os [exercícios 6 a 13](exercicios/04-repeticao-e-padroes-exercicios.md#parte-2-os-padrões). O [exemplo guiado](#exemplo-guiado-contar-compras-válidas-e-somar-poké-balls), no fim do guia, também só usa as Partes 1 e 2.

## Parte 3: Os arrays e a flag

### Arrays: muitos valores numa só variável

Para guardar as notas de 25 alunos, precisavas de 25 variáveis, de `nota1` a `nota25`. Somá-las, ou mostrá-las, levava 25 linhas.

Um **array** é uma variável que guarda vários valores, uns a seguir aos outros, numa ordem fixa. Cada valor guardado é um **elemento** do array. Pensa numa fila de cacifos numerados: a fila tem um nome, e cada cacifo guarda uma coisa. Nas aulas, escreve-se com os valores entre parênteses retos, separados por vírgulas:

```text
notas = [12, 8, 15]
```

O array não leva tipo à frente, e o nome vai no plural, porque guarda vários valores.

### O índice de cada elemento

Para ires buscar o que está num cacifo, dizes o número dele. Num array, a posição de cada elemento chama-se **índice**, e os índices começam em 0:

```text
notas    [ 12 |  8 | 15 ]
índice      0    1    2
```

`notas[0]` é 12, `notas[1]` é 8 e `notas[2]` é 15. O índice diz quantas posições andas desde o início. Por isso, num array com `n` elementos, o último índice é `n - 1`: aqui, é o 2.

Um elemento usa-se como qualquer variável, numa conta, numa condição ou a receber um valor, como em `notas[1] = 10`. O `notas[3]` não existe. Usá-lo é um dos erros mais frequentes, e chama-se índice fora do array.

### Percorrer um array com o índice

Passar por todos os elementos, um a um, e fazer alguma coisa com cada um chama-se **percorrer** o array. Uma das formas usa o `Para`, com a variável de controlo a servir de índice e o número de elementos numa constante:

```text
const N_NOTAS = 3
notas = [12, 8, 15]
Para i de 0 até N_NOTAS - 1
    Escreve: "Nota ", i + 1, ": ", notas[i]
```

A condição escondida do `Para` é `i <= N_NOTAS - 1`, ou seja, `i <= 2`:

| Teste | i | Condição | notas[i] | Durante a iteração |
| --- | ---: | --- | ---: | --- |
| 1.º | 0 | `0 <= 2` dá `true` | 12 | escreve "Nota 1: 12" |
| 2.º | 1 | `1 <= 2` dá `true` | 8 | escreve "Nota 2: 8" |
| 3.º | 2 | `2 <= 2` dá `true` | 15 | escreve "Nota 3: 15" |
| 4.º | 3 | `3 <= 2` dá `false` | não se usa | o ciclo termina |

Em cada iteração, `notas[i]` é o elemento da posição `i`. O `i + 1` está no `Escreve:` porque, para as pessoas, a primeira nota é a nota 1. Com o `Para` até `N_NOTAS`, havia uma quarta iteração, com `notas[3]`, fora do array.

Na forma das três peças, a linha é `Para i = 0, i < N_NOTAS, i++`. Dá as mesmas três iterações, sem o `- 1`, porque a condição usa `<`.

### Percorrer um array com o para cada

Quando só interessa o valor de cada elemento, e não a posição, há o **para cada**. Para somar as notas:

```text
notas = [12, 8, 15]
int soma = 0
Para cada nota em notas
    soma = soma + nota
Escreve: "Soma das notas: ", soma
```

Em cada iteração, a variável `nota` recebe o elemento seguinte, e o ciclo acaba sozinho quando os elementos se esgotam. Não há condição a escrever, nem risco de usar um índice fora do array. A variável não leva tipo, e costuma ter o nome do array no singular.

Como não há condição escrita, a tabela de iterações tem uma linha por iteração, com os valores no fim dela:

| Iteração | nota | soma no fim da iteração |
| --- | ---: | ---: |
| 1.ª | 12 | 12 |
| 2.ª | 8 | 20 |
| 3.ª | 15 | 35 |

O ecrã mostra "Soma das notas: 35". O totalizador é o da Parte 2: começa em 0 e soma a variável do para cada.

### O para cada não muda o array

O professor decidiu dar mais um valor a todas as notas de um teste. A primeira tentativa usa o para cada:

```text
notas = [12, 8, 15]
Para cada nota em notas
    nota = nota + 1
Escreve: notas[0], " ", notas[1], " ", notas[2]
```

Prevê as três notas que o algoritmo escreve.

| Iteração | nota, ao começar | nota, depois da soma | notas |
| --- | ---: | ---: | --- |
| 1.ª | 12 | 13 | [12, 8, 15] |
| 2.ª | 8 | 9 | [12, 8, 15] |
| 3.ª | 15 | 16 | [12, 8, 15] |

Escreve "12 8 15", as notas antigas. A variável do para cada recebe uma cópia do valor do elemento, e não o próprio elemento. Na 1.ª iteração:

```mermaid
graph LR
    A["notas = [12, 8, 15]"] -- "cópia de notas[0]" --> B["nota = 12"]
    B -- "nota = nota + 1" --> C["nota = 13"]
```

A soma muda só a variável, e nada volta ao array. A cópia não sabe de que posição veio, e para mudar um elemento é preciso o índice:

```text
const N_NOTAS = 3
notas = [12, 8, 15]
Para i de 0 até N_NOTAS - 1
    notas[i] = notas[i] + 1
Escreve: notas[0], " ", notas[1], " ", notas[2]
```

Em cada iteração, o algoritmo lê o elemento da posição `i`, soma-lhe 1 e guarda o resultado na mesma posição. O array passa a [13, 8, 15], a [13, 9, 15] e por fim a [13, 9, 16]. O ecrã mostra "13 9 16".

Para somar, contar ou procurar, usa o `Para cada`. Para mudar os elementos, ou quando precisas da posição, usa o `Para` e o índice.

### Padrão flag

Antes de um combate, queres saber se há algum Pokémon da equipa sem vida. A pergunta responde-se com sim ou não: aconteceu alguma vez?

Para responder, usa-se uma **flag**, palavra inglesa que quer dizer bandeira. É uma variável `bool` que guarda se uma coisa já aconteceu. Como uma bandeira num mastro, começa em baixo, é içada quando se vê o que se procura, e fica no alto. Ao lado do contador e do totalizador:

| Padrão | Responde a | Começa, antes do ciclo | Dentro do ciclo |
| --- | --- | --- | --- |
| Contador | quantos? | `0` | soma 1 |
| Totalizador | quanto? | `0` | soma o valor |
| Flag | aconteceu alguma vez? | `false` | passa a `true` dentro de um `Se`, e nunca volta a `false` |

Os três leem-se depois do ciclo. O nome da flag é a pergunta, e `true` quer dizer sim. Por isso, entra sozinha numa condição: `Se haPokemonSemVida` lê-se "se há um Pokémon sem vida". O algoritmo `HaPokemonSemVida` percorre as vidas de quatro Pokémon:

```text
vidas = [12, 0, 9, 7]
bool haPokemonSemVida = false
Para cada vida em vidas
    Se vida == 0
        haPokemonSemVida = true
Se haPokemonSemVida
    Escreve: "Há pelo menos um Pokémon sem vida"
Senão
    Escreve: "Todos os Pokémon têm vida"
```

| Iteração | vida | `vida == 0` | haPokemonSemVida no fim da iteração |
| --- | ---: | --- | --- |
| 1.ª | 12 | `false` | `false` |
| 2.ª | 0 | `true` | `true` |
| 3.ª | 9 | `false` | `true` |
| 4.ª | 7 | `false` | `true` |

O ecrã mostra "Há pelo menos um Pokémon sem vida". Nas iterações 3 e 4, a flag continua `true`: depois de içada, a bandeira não desce. Para saber quantos foram, usa-se um contador.

O erro mais frequente com flags é acrescentar um `Senão` que baixa a bandeira:

```text
Para cada vida em vidas
    Se vida == 0
        haPokemonSemVida = true
    Senão
        haPokemonSemVida = false
```

Prevê o que escreve esta versão com o array `[12, 0, 9, 7]`.

A bandeira é içada no 0 e desce logo no 9, e o algoritmo escreve "Todos os Pokémon têm vida". Com `[12, 9, 7, 0]`, as duas versões dão o mesmo, e esse teste não apanha o erro. Para testar uma flag, usa três arrays: um sem o valor procurado, um com ele a meio e um com ele só no fim.

A resposta a "há algum?" escreve-se depois do ciclo. Com um `Escreve:` num `Senão` dentro do ciclo, aparecia "Todos os Pokémon têm vida" logo no 12, antes de se ver o 0.

<details>
<summary>Para ires mais longe: Parar e Continuar</summary>

São duas instruções que mudam o caminho de um ciclo a meio de uma iteração. Escrevem-se sozinhas numa linha, quase sempre dentro de um `Se`.

`Parar` termina o ciclo imediatamente. Serve, por exemplo, para deixar de procurar quando já se encontrou o que se procurava:

```text
vidas = [12, 0, 9, 7]
bool haPokemonSemVida = false
Para cada vida em vidas
    Se vida == 0
        haPokemonSemVida = true
        Parar
```

Com este array, o ciclo dá duas iterações: no 0, o `Parar` sai sem olhar para o 9 e para o 7. A resposta é a mesma, com menos iterações. Num `Enquanto`, o `Parar` também sai sem voltar ao teste. Por isso, a condição pode ainda ser verdadeira na linha a seguir ao ciclo.

`Continuar` termina só a iteração atual, e o ciclo passa à seguinte. Este algoritmo soma os Pokémon apanhados em cinco dias e põe de lado os valores negativos, que são enganos de escrita:

```text
apanhados = [5, -2, 8, -1, 4]
int total = 0
Para cada valor em apanhados
    Se valor < 0
        Continuar
    total = total + valor
Escreve: "Total de Pokémon: ", total
```

O total é 5 + 8 + 4, que dá 17. Num `Enquanto`, há um cuidado: se a atualização estiver abaixo do `Continuar`, também é saltada, e o ciclo pode nunca acabar.

</details>

### Um ciclo com duas maneiras de acabar

Até aqui, cada ciclo acabava por uma só razão. Há ciclos que podem acabar por duas. Vais escrevendo a vida de cada um dos teus 5 Pokémon, para saber se há algum sem vida, e paras logo que encontras um.

Pensa primeiro em quando o ciclo para: quando aparece um Pokémon sem vida, ou quando já perguntou pelos 5. A condição do `Enquanto` diz quando continuar, e por isso é o contrário:

- para quando `pokemon > NUMERO_DE_POKEMON ou haPokemonSemVida`;
- continua quando `pokemon <= NUMERO_DE_POKEMON e não haPokemonSemVida`.

O `ou` passou a `e`, e cada parte passou à sua contrária. Rever: [O contrário de um intervalo](03-decisoes-e-validacao.md#o-contrário-de-um-intervalo).

```text
const NUMERO_DE_POKEMON = 5
int pokemon = 1
bool haPokemonSemVida = false
Enquanto pokemon <= NUMERO_DE_POKEMON e não haPokemonSemVida
    Escreve: "Vida do Pokémon ", pokemon, "?"
    int vida = ler valor
    Se vida == 0
        haPokemonSemVida = true
    pokemon = pokemon + 1
Se haPokemonSemVida
    Escreve: "Há pelo menos um Pokémon sem vida"
Senão
    Escreve: "Todos os Pokémon têm vida"
```

Com as vidas 12, 0, 9, 7 e 4, o ciclo para depois do segundo Pokémon. O 9, o 7 e o 4 nem são pedidos.

Prevê porque é que o ciclo para com as vidas 12, 9, 7, 4 e 0.

| Teste | pokemon | vida | haPokemonSemVida | Condição | Durante a iteração |
| --- | ---: | ---: | --- | --- | --- |
| 1.º | 1 | sem valor | `false` | `1 <= 5 e não false` dá `true` | lê 12 |
| 2.º | 2 | 12 | `false` | `2 <= 5 e não false` dá `true` | lê 9 |
| 3.º | 3 | 9 | `false` | `3 <= 5 e não false` dá `true` | lê 7 |
| 4.º | 4 | 7 | `false` | `4 <= 5 e não false` dá `true` | lê 4 |
| 5.º | 5 | 4 | `false` | `5 <= 5 e não false` dá `true` | lê 0; `haPokemonSemVida` passa a `true` |
| 6.º | 6 | 0 | `true` | `6 <= 5 e não true` dá `false` | o ciclo termina |

No último teste, as duas partes dão `false`: o 0 apareceu no último Pokémon, e as duas razões aconteceram ao mesmo tempo. A condição falsa só diz que pelo menos uma das razões aconteceu. Por isso, a decisão do fim pergunta pela razão que interessa, a flag.

Com `Se pokemon > NUMERO_DE_POKEMON` a escrever "Todos os Pokémon têm vida", este caso dava a resposta errada. Um ciclo assim testa-se com cada razão sozinha e com as duas ao mesmo tempo.

Com a Parte 3, já podes fazer os [exercícios 14 a 18](exercicios/04-repeticao-e-padroes-exercicios.md#parte-3-os-arrays-e-a-flag). Para o 19, lê primeiro o exemplo guiado.

## Exemplo guiado: contar compras válidas e somar Poké Balls

### O enunciado

> Ao longo do dia, vais várias vezes à loja do jogo comprar Poké Balls. A loja só aceita compras de 1 a 50 bolas, porque não vende mais do que 50 de cada vez. Uma quantidade negativa é um engano de escrita e também é recusada. Escreves a quantidade de cada compra, uma de cada vez, e escreves 0 quando já não há mais compras. Cada compra recusada é assinalada no momento em que a escreves. No fim, o algoritmo mostra quantas compras válidas houve, quantas Poké Balls somam e quantas compras foram recusadas.

### O contrato

| Pergunta | Resposta |
| --- | --- |
| Entradas | Uma sequência de quantidades, números inteiros, que acaba com um 0 |
| Saídas | Uma mensagem por cada compra recusada, no momento; no fim, o número de compras válidas, o total de Poké Balls dessas compras e o número de recusadas |
| Restrições | Uma compra é válida se tiver de 1 a 50 bolas, com os dois extremos incluídos; o 0 não é uma compra, é o sinal de fim |
| Condições | Cada compra é válida ou recusada; as compras repetem-se até aparecer o 0 |

### Quatro casos, escolhidos pelo enunciado

Os casos escolhem-se antes de haver algoritmo, como no guia 03. Rever: [A árvore de casos e a tabela de casos esperados](03-decisoes-e-validacao.md#a-árvore-de-casos-e-a-tabela-de-casos-esperados).

| Caso | Quantidades escritas | Válidas | Poké Balls | Recusadas | Porque se escolheu |
| --- | --- | ---: | ---: | ---: | --- |
| A | 12, 60, 30, -4, 50, 0 | 3 | 92 | 2 | O caso normal, com válidas e recusadas dos dois lados do intervalo |
| B | 0 | 0 | 0 | 0 | O caso de zero voltas: nenhuma compra no dia |
| C | 1, 50, 51, 0 | 2 | 51 | 1 | As fronteiras: o 1 e o 50 são válidos, o 51 não. Abaixo do 1 está o 0, que é a sentinela e não se testa como compra; o inválido desse lado é o -4 do caso A |
| D | 75, 0 | 0 | 0 | 1 | Só compras recusadas |

O caso B é o que apanha mais erros: com zero compras, tem de dar zero em tudo, sem mensagens.

### As peças do ciclo

Não se sabe quantas compras vai haver: é o padrão sentinela, com `Enquanto`. As peças são as dele: a leitura antecipada, a condição e a leitura do fim do corpo. Há dois contadores e um totalizador, e os três começam em 0.

Em cada iteração, um `Se` com o intervalo de 1 a 50 decide se a compra é válida. A validade é um `Se`, e não uma validação repetida, porque o enunciado manda seguir para a compra seguinte, e não corrigir a errada.

### O pseudocódigo

O algoritmo `ContarComprasValidas`:

```text
const SENTINELA = 0
const QUANTIDADE_MINIMA = 1
const QUANTIDADE_MAXIMA = 50
int comprasValidas = 0
int comprasRecusadas = 0
int totalBolas = 0
Escreve: "Quantidade da compra (0 para terminar)?"
int quantidade = ler valor
Enquanto quantidade != SENTINELA
    Se quantidade >= QUANTIDADE_MINIMA e quantidade <= QUANTIDADE_MAXIMA
        comprasValidas = comprasValidas + 1
        totalBolas = totalBolas + quantidade
    Senão
        comprasRecusadas = comprasRecusadas + 1
        Escreve: "Compra recusada: ", quantidade, " Poké Balls"
    Escreve: "Quantidade da compra (0 para terminar)?"
    quantidade = ler valor
Escreve: "Compras válidas: ", comprasValidas
Escreve: "Total de Poké Balls: ", totalBolas
Escreve: "Compras recusadas: ", comprasRecusadas
```

A pergunta e a leitura do fim do corpo têm quatro espaços, fora do `Se`, e por isso executam-se em todas as iterações. Os resultados escrevem-se depois do ciclo. Durante ele só aparece a mensagem de compra recusada, que o enunciado pede no momento.

### A tabela de iterações do caso normal

O caso A, sem as perguntas na última coluna:

| Teste | quantidade | comprasValidas | comprasRecusadas | totalBolas | Condição | Durante a iteração |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| 1.º | 12 | 0 | 0 | 0 | `12 != 0` dá `true` | lê 60 |
| 2.º | 60 | 1 | 0 | 12 | `60 != 0` dá `true` | escreve "Compra recusada: 60 Poké Balls"; lê 30 |
| 3.º | 30 | 1 | 1 | 12 | `30 != 0` dá `true` | lê -4 |
| 4.º | -4 | 2 | 1 | 42 | `-4 != 0` dá `true` | escreve "Compra recusada: -4 Poké Balls"; lê 50 |
| 5.º | 50 | 2 | 2 | 42 | `50 != 0` dá `true` | lê 0 |
| 6.º | 0 | 3 | 2 | 92 | `0 != 0` dá `false` | o ciclo termina |

O ciclo termina depois de 5 iterações, com 3 válidas, 92 bolas e 2 recusadas. O 50 é válido, porque `50 <= 50` dá `true`. Cada compra vai para um só ramo do `Se`. Por isso, de uma linha para a seguinte, ou mudam as válidas e o total, ou só as recusadas.

Os outros três casos também dão os resultados previstos. O B tem zero iterações, o C tem 3 e o D tem uma, com o total em 0.

## Erros frequentes

### O contador fora do `Se`

No caso A, o algoritmo diz que houve 5 compras válidas, quando foram 3. No caso D, diz que houve 1 válida e, ao mesmo tempo, 1 recusada. O aumento de `comprasValidas` ficou no corpo do ciclo, com quatro espaços, antes do `Se`:

```text
Enquanto quantidade != SENTINELA
    comprasValidas = comprasValidas + 1
    Se quantidade >= QUANTIDADE_MINIMA e quantidade <= QUANTIDADE_MAXIMA
        totalBolas = totalBolas + quantidade
    (o resto fica igual)
```

Corrige-se pondo o aumento dentro do `Se`, com oito espaços.

### Uma iteração a mais ou a menos

Com `Enquanto senha < ULTIMA_SENHA`, o ciclo das senhas escreve a senha 1 e a senha 2 e para, porque `3 < 3` dá `false`. Com `int senha = 0`, a primeira senha escrita é a 0, que não existe. O ciclo acaba nos dois casos, e por isso o erro passa a quem só confirma que ele acaba.

Antes da tabela, diz quantas iterações o ciclo devia ter, e com que valores começa e acaba. Se falta ou sobra a última, corrige-se a condição; se a primeira está errada, a inicialização.

## Palavras novas deste guia

- Ciclo: uma parte de um algoritmo que se executa várias vezes seguidas.
- Iteração: cada execução do corpo de um ciclo; também se diz uma volta.
- Corpo do ciclo: as instruções indentadas debaixo do `Enquanto` ou do `Para`.
- Inicialização: a peça que dá o valor de partida às variáveis da condição, antes do ciclo.
- Atualização: a instrução do corpo que muda a variável da condição e aproxima o fim.
- Tabela de iterações: uma tabela com uma linha por cada teste da condição.
- Ciclo infinito: um ciclo cuja condição nunca chega a dar `false`.
- Ciclo contado: um ciclo em que se sabe, antes de começar, quantas iterações vai ter.
- Variável de controlo: a variável que o `Para` cria e faz avançar.
- Padrão: uma forma de resolver um pequeno problema que aparece em muitos algoritmos.
- Contador: uma variável que conta quantas vezes uma coisa aconteceu.
- Totalizador: uma variável que vai somando valores ao longo das iterações.
- Sentinela: um valor combinado que quer dizer "acabou", e que nenhum dado pode ter.
- Leitura antecipada: a leitura do primeiro valor, feita antes do ciclo.
- Validação repetida: um ciclo que volta a pedir um valor enquanto ele for inválido.
- Array: uma variável que guarda vários valores, numa ordem fixa.
- Elemento: cada valor guardado num array.
- Índice: a posição de um elemento num array, a contar de 0.
- Percorrer um array: passar por todos os elementos, um a um.
- Para cada: o ciclo que percorre um array elemento a elemento, sem índice.
- Flag: uma variável `bool` que guarda se uma coisa já aconteceu.

## O que vem a seguir

No tema seguinte, [Testar, depurar e melhorar](05-testar-depurar-e-melhorar.md), testas os teus algoritmos de forma organizada e escreves as primeiras funções.

![Rodapé](../imagens/rodape.png)
