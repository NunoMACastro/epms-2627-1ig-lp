![Cabeçalho](../../imagens/cabecalho.png)

# Ficha de exercícios: Funções e procedimentos no mini projeto do jogo do galo

Neste mini projeto, juntas num só programa o que treinaste na [ficha principal do tema](06-funcoes-e-procedimentos-exercicios.md). Primeiro planeias o programa, e só depois o escreves. Os dois exercícios são obrigatórios. O plano fica no ficheiro `galo_plano.md` e o programa no script `galo.py`, os dois na tua pasta `lp-python`. Para rever: o [guia do tema](../06-funcoes-e-procedimentos.md) e o [laboratório](../laboratorios/06-funcoes-e-procedimentos-laboratorio.md).

## O jogo

Queremos um programa para dois jogadores jogarem ao jogo do galo no mesmo computador. O tabuleiro tem 3 linhas e 3 colunas e começa vazio. O X joga primeiro, e depois jogam à vez. Ganha quem fizer primeiro três em linha, numa linha, numa coluna ou numa diagonal. Se as nove casas ficarem ocupadas sem três em linha, é empate.

Deves poder:

- jogar à vez, até alguém ganhar ou haver empate;
- saber, no fim, quem ganhou ou que foi empate.

O programa recusa:

- uma casa que não existe;
- uma casa que já está ocupada.

Quando recusa, avisa, o tabuleiro fica igual e o mesmo jogador volta a escolher.

## Exercício 1: O plano

Antes de escreveres código, planeia o programa no ficheiro `galo_plano.md`. O plano tem três partes:

1. como se joga no teu programa, do início ao fim de um jogo: o que aparece no ecrã e o que os jogadores escrevem;
2. os dados que o programa pede aos jogadores, e que valores aceita em cada um;
3. as funções de que o programa pode precisar, cada uma com o nome, o que recebe e o que devolve.

Rever: [Ler do teclado e converter](../02-dados-e-interacao.md#ler-do-teclado-e-converter), [Passo 2: As funções que fazem falta](../06-funcoes-e-procedimentos.md#passo-2-as-funções-que-fazem-falta) e [A documentação diz o que a função recebe e devolve](../06-funcoes-e-procedimentos.md#a-documentação-diz-o-que-a-função-recebe-e-devolve).

## Exercício 2: O programa

Escreve o jogo no script `galo.py`, a partir do teu plano. Se, pelo caminho, mudares alguma coisa, muda também o plano.

Rever: [Listas de listas: uma tabela numa só variável](../05-ciclo-for-e-listas-simples.md#listas-de-listas-uma-tabela-numa-só-variável), [Mudar um elemento pelo índice](../05-ciclo-for-e-listas-simples.md#mudar-um-elemento-pelo-índice) e [As funções calculam, e a parte principal escreve](../06-funcoes-e-procedimentos.md#as-funções-calculam-e-a-parte-principal-escreve).

## Critérios de conclusão

- O `galo_plano.md` tem as três partes: como se joga, os dados que o programa pede e as funções.
- O programa funciona como o plano diz, e os dois têm as mesmas funções.
- O programa joga um jogo inteiro e acaba com o vencedor ou com o empate.
- As casas que não existem e as casas ocupadas são recusadas, e o tabuleiro fica igual.
- Cada função tem documentação, e as que devolvem um valor têm linhas de teste, desligadas com `#`.

![Rodapé](../../imagens/rodape.png)
