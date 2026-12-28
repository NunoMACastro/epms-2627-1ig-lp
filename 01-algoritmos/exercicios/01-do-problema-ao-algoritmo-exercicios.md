![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Do problema ao algoritmo

Praticas a análise de um problema antes de o resolver: passos sem dúvidas, o estado, os subproblemas e o contrato. Os exercícios 1 a 11 são obrigatórios. Resolves em papel, com os algoritmos em passos numerados, em português. Para rever: o [guia do tema](../01-do-problema-ao-algoritmo.md).

## Passos e estado

### Exercício 1: Reconhecer um algoritmo

Para cada lista, diz se é um algoritmo. Se não for, diz que parte da definição falha e explica porquê, numa frase.

a) Para três amigos escolherem um filme: cada um escreve num papel o filme que quer ver. Se dois papéis, ou os três, tiverem o mesmo filme, veem esse. Se os três filmes forem diferentes, veem o do amigo mais novo.

b) Para teres mais seguidores: publica uma fotografia boa. Espera que bastante gente a veja. Publica outra parecida.

c) Para ouvires uma lista de músicas: ouve a primeira. Quando uma música acabar, ouve a seguinte. Quando a última acabar, volta à primeira.

d) Para apanhares um Pokémon raro, que o jogo põe cada dia numa rua ao acaso: descobre hoje em que rua ele vai aparecer amanhã. Vai para essa rua e apanha-o.

e) Para abrires o cacifo: puxa a porta. Roda a chave. Mete a chave na fechadura.

Rever: [O que é um algoritmo](../01-do-problema-ao-algoritmo.md#o-que-é-um-algoritmo).

### Exercício 2: As cartas na mão

Num jogo de cartas, tens 7 cartas na mão, e o monte tem 20. As cartas que jogas ficam na mesa. Segue o estado destas quatro jogadas numa tabela, com uma linha para o início e outra para cada jogada:

1. jogas 1 carta;
2. tiras 2 cartas do monte;
3. jogas 1 carta;
4. tiras 1 carta do monte.

As colunas são a jogada, as cartas na tua mão e as cartas no monte.

Rever: [Ação e estado](../01-do-problema-ao-algoritmo.md#ação-e-estado).

### Exercício 3: Frases sem dúvidas

Reescreve cada frase de maneira a ninguém ficar com dúvidas. Inventa o que faltar.

a) "Chega cedo ao treino."

b) "As inscrições no torneio são até dia 10."

c) "O vídeo tem de ter no máximo 2."

Rever: [Instruções ambíguas](../01-do-problema-ao-algoritmo.md#instruções-ambíguas).

### Exercício 4: Carregar o telemóvel até aos 80%

Escreve os passos, numerados, para carregar um telemóvel e tirar o cabo quando a bateria chegar aos 80%. Têm de servir para um telemóvel com 35% e para um que já está com 90%.

Rever: [O que é um algoritmo](../01-do-problema-ao-algoritmo.md#o-que-é-um-algoritmo) e [As etapas para construir um algoritmo](../01-do-problema-ao-algoritmo.md#as-etapas-para-construir-um-algoritmo).

## Partes e padrões

### Exercício 5: O podcast da turma

A tua turma vai gravar um podcast sobre a escola. Decompõe esse trabalho em quatro subproblemas e escreve o objetivo de cada um numa frase.

Rever: [Decompor um problema em subproblemas](../01-do-problema-ao-algoritmo.md#decompor-um-problema-em-subproblemas).

### Exercício 6: Os mesmos passos

- As cartas: cada página de um álbum leva 9 cartas Pokémon. Quantas páginas são precisas para guardar 50 cartas?
- Os gelados: cada gelado custa 3 euros. Quantos gelados se compram com 25 euros?
- A roda gigante: cada cabine leva 4 pessoas. De quantas cabines precisa um grupo de 26 amigos?

a) Resolve os três problemas à mão. Dois deles resolvem-se com os mesmos passos: diz quais são, e o que muda de um para o outro.

b) Escreve esses passos uma só vez, numerados, de maneira a servirem para os dois problemas. Experimenta-os também com 36 cartas.

c) Explica, numa ou duas frases, porque é que esses passos dão uma resposta errada no problema que ficou de fora.

Rever: [Reconhecimento de padrões](../01-do-problema-ao-algoritmo.md#reconhecimento-de-padrões).

## Do enunciado ao contrato

### Exercício 7: Dados e contexto

> Num sábado de chuva, a Joana, de 15 anos, joga Pokémon no telemóvel. Quer que o seu Magikarp, um peixe vermelho que quase não sabe lutar, evolua, isto é, passe a um Pokémon mais forte. Deu-lhe o nome de Bolhas. A evolução gasta 400 doces, e a Joana já tem 340. Cada Magikarp que apanha dá-lhe 3 doces. A Joana está no nível 22 do jogo. Quantos Magikarp lhe falta apanhar?

a) Faz uma tabela com o pormenor do enunciado, se é um dado ou contexto, e porquê. Põe nela pelo menos sete pormenores.

b) Responde à pergunta da Joana e escreve a conta.

Rever: [Abstração](../01-do-problema-ao-algoritmo.md#abstração).

### Exercício 8: Entradas, saídas e restrições

Escreve, para cada problema, as entradas, as saídas e uma restrição. Junta a unidade ou os valores possíveis de cada entrada.

a) Uma lista só tem músicas de 3 minutos. A partir do número de músicas, queremos saber quantos minutos dura.

b) Os primeiros jogos têm 151 Pokémon diferentes. A partir dos que já apanhaste, o jogo diz quantos te faltam.

c) A partir da hora atual e da hora do próximo autocarro, uma aplicação diz quantos minutos faltam. Os autocarros só passam até às 23h00.

Rever: [Entradas e saídas](../01-do-problema-ao-algoritmo.md#entradas-e-saídas) e [Restrições e condições](../01-do-problema-ao-algoritmo.md#restrições-e-condições).

### Exercício 9: O contrato da geleira

A equipa de futsal da escola leva para os jogos uma geleira com várias bebidas. Antes de cada jogo, alguém conta as garrafas que restam de cada bebida. Sabe quantas garrafas de cada bebida cabem na geleira, e sabe que o supermercado só vende embalagens de 12 garrafas. Cada bebida tem um mínimo que deve estar sempre na geleira, e a equipa pode mudar esse mínimo quando quiser. No fim, é preciso a lista de quantas embalagens comprar de cada bebida.

a) Responde às quatro perguntas sobre este problema, numa tabela com as entradas, as saídas, as restrições e as condições. Tens de conseguir justificar porque puseste cada coisa nessa linha, e não noutra.

b) Para a água, a regra é comprar o menor número de embalagens que faz a água chegar pelo menos ao mínimo, de 20 garrafas. Na geleira cabem no máximo 30 garrafas de água. Completa a tabela à mão, com os casos em que restam 25, 12, 0, 20 e 19 garrafas. Diz se cada caso é normal, de fronteira ou extremo, e porquê. Um caso pode ter duas classificações.

| Restam | Faltam para o mínimo | Embalagens a comprar | Garrafas depois da compra | Que caso é, e porquê |
| ---: | ---: | ---: | ---: | --- |
| 5 | 15 | 2 | 5 + 24 = 29 | Normal: fica longe do mínimo, e a regra resolve-o |

c) Um destes casos obriga-te a tomar uma decisão que a regra da equipa não toma. Diz qual, onde está o problema e que decisão tomarias, com a razão.

Rever: [O contrato do problema](../01-do-problema-ao-algoritmo.md#o-contrato-do-problema-entradas-saídas-restrições-e-condições), [Exemplos concretos](../01-do-problema-ao-algoritmo.md#exemplos-concretos) e [Instruções ambíguas](../01-do-problema-ao-algoritmo.md#instruções-ambíguas).

<details>
<summary>Pista</summary>

Na alínea a), pergunta-te, dado a dado, se já existe antes de começares ou se és tu que o produzes. Pergunta-te também se pode mudar de uma vez para a outra. Na alínea b), não há meias embalagens.

</details>

## Problemas maiores

### Exercício 10: Decompor e encontrar ambiguidades

A biblioteca da escola empresta livros. Alguém escreveu estas instruções para um aluno novo que vai ficar ao balcão:

1. Recebe o cartão do aluno.
2. Confirma se o aluno pode levar mais livros.
3. Procura o livro na prateleira.
4. Regista o empréstimo.
5. Diz ao aluno quando tem de devolver.
6. Se o livro estiver emprestado, resolve a situação.

a) Decompõe o processo de empréstimo em três a cinco subproblemas, cada um com o seu objetivo numa frase. Diz também porque paraste nesse nível.

b) Encontra pelo menos quatro instruções ambíguas e escreve, para cada uma, a pergunta com que ficaste sem resposta.

c) Reescreve a instrução 2 e mais uma à tua escolha, sem deixar dúvidas. Inventa os números e os limites que forem precisos, desde que fiquem escritos. A tua instrução 2 tem de dizer o que fazer a um aluno que chega já com o número máximo de livros.

Rever: [Decompor um problema em subproblemas](../01-do-problema-ao-algoritmo.md#decompor-um-problema-em-subproblemas) e [Instruções ambíguas](../01-do-problema-ao-algoritmo.md#instruções-ambíguas).

<details>
<summary>Pista</summary>

Faz a cada instrução as perguntas da coluna "A pergunta que a apanha", na tabela das formas de ambiguidade do guia.

</details>

### Exercício 11: Os tablets da aula

A escola empresta tablets aos alunos durante as aulas. Há 15 tablets numerados, e a turma tem 15 alunos. Um aluno pede um tablet no início da aula e devolve-o no fim. Cada tablet tem de ser devolvido pelo mesmo aluno que o levou, e nenhum aluno pode ter mais do que um tablet ao mesmo tempo. No fim da aula, o responsável tem de saber se falta algum tablet e qual.

a) Faz a tabela das quatro perguntas.

b) Decompõe o problema em subproblemas.

c) Escreve o algoritmo, em passos numerados, do subproblema "emprestar um tablet".

d) Simula uma aula em que três alunos levantam tablets e um não devolve, numa tabela como a do Centro Pokémon. As colunas dizem o momento, o que acontece e o estado dos tablets: quantos estão livres e quem tem cada um dos outros. Identifica os alunos por letras, como A, B e C.

e) Explica, em duas ou três frases, uma decisão que tomaste e que podia ser outra.

Rever: [Ação e estado](../01-do-problema-ao-algoritmo.md#ação-e-estado), [As etapas para construir um algoritmo](../01-do-problema-ao-algoritmo.md#as-etapas-para-construir-um-algoritmo) e [Etapa 5: simular com um caso concreto](../01-do-problema-ao-algoritmo.md#etapa-5-simular-com-um-caso-concreto).

<details>
<summary>Pista</summary>

Começa pelo estado. Antes dos passos, escreve o que é preciso ter guardado em cada momento para se saber quem tem cada tablet. Cada passo de emprestar olha para esse estado ou muda-o.

</details>

## Desafios

### Desafio 1: Menos tablets do que alunos

Volta ao exercício 11 e muda uma só restrição: a turma passa a ter 20 alunos, e os tablets continuam a ser 15. Diz que situação passa a ser frequente, que passos do algoritmo mudam ou aparecem e quais ficam iguais, sem reescrever tudo. No fim, responde: a tua decomposição aguentou a mudança?

### Desafio 2: Verificar no fim da aula

Escreve, em passos numerados, o subproblema dos tablets que verifica, no fim da aula, se falta algum e qual. A mesma verificação repete-se para cada tablet: diz-o em português simples, como "verificar cada um dos 15 tablets, um a um".

## Critérios de conclusão

- Cada lista do exercício 1 tem uma resposta, com a parte da definição que falha quando não é um algoritmo.
- Os passos do telemóvel, no exercício 4, e os do exercício 6 servem para todos os casos do enunciado. Outra pessoa segue-os sem te perguntar nada.
- As tabelas de estado, a do exercício 2 e a dos tablets, têm uma linha por momento, também para o aluno que não devolve.
- Cada subproblema tem um objetivo, e nenhum é o problema inteiro com outro nome.
- Nos contratos, consegues justificar a linha de cada dado.
- Os casos da água têm as contas, a classificação e a decisão escrita para o caso que a regra não resolve.
- As frases e as instruções reescritas não têm palavras vagas, e onde há quantidades há números com a unidade.
- Entregas a folha com os 11 exercícios.

![Rodapé](../../imagens/rodape.png)
