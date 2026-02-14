# Detective Quest em C

Este projeto foi desenvolvido como atividade do curso de **Análise e Desenvolvimento de Sistemas (ADS)**, em uma etapa inicial da disciplina de algoritmos/estrutura de dados. Foi um dos meus primeiros contatos com a linguagem **C** e com programação no geral, então o objetivo foi praticar lógica, organização do código e uso de estruturas clássicas.

## Intuito do exercício

A proposta do exercício foi simular uma investigação em uma mansão usando estruturas de dados para representar o jogo:

- **Árvore binária de salas** para a navegação pelo mapa.
- **Árvore binária de busca (BST)** para armazenar pistas em ordem alfabética.
- **Tabela hash com encadeamento** para relacionar suspeitos às pistas.

Mais do que “fazer um jogo”, a atividade buscou mostrar como cada estrutura resolve um tipo diferente de problema:

- Navegação entre ambientes;
- Organização e consulta de dados;
- Associação rápida entre informações.

## O que foi implementado no programa

### 1) Mapa da mansão (árvore binária)

Foi criada uma estrutura `struct sala`, com ponteiros para:

- sala à esquerda;
- sala à direita;
- sala pai (para permitir voltar).

No `main`, as salas são montadas e conectadas para formar o mapa inicial:

- Hall de Entrada
  - Biblioteca
    - Escritório
    - Jardim
  - Cozinha
    - Despensa
    - Sótão

A exploração acontece de forma interativa no terminal, com comandos para ir à esquerda, direita, voltar ou sair.

### 2) Sistema de pistas (BST)

As pistas foram modeladas em `struct Pista` e inseridas em uma árvore de busca por ordem alfabética.

Funções principais:

- criação de pista;
- inserção na BST;
- listagem em ordem (`in-order`);
- contagem total de pistas;
- verificação para não repetir pista já coletada.

Algumas pistas são coletadas automaticamente quando o jogador entra em salas específicas (como Biblioteca, Cozinha e Sótão).

### 3) Suspeitos e evidências (tabela hash)

Foi criada `struct Suspeito`, com:

- nome do suspeito;
- árvore de pistas associadas a ele;
- ponteiro `proximo` para tratar colisões (encadeamento).

A tabela hash usa o primeiro caractere do nome para definir o índice. Quando há colisão, os suspeitos ficam ligados em lista.

Com isso, o programa permite:

- inserir associação **pista → suspeito**;
- listar suspeitos e suas pistas;
- calcular quem é o suspeito mais provável com base na quantidade de pistas vinculadas.

### 4) Interação do jogador

Durante a exploração, o jogador pode:

- navegar entre salas;
- visualizar pistas coletadas;
- visualizar suspeitos e associações;
- fazer uma acusação final.

Se a acusação estiver correta, o jogo informa sucesso; caso contrário, o jogador pode continuar investigando.

### 5) Boas práticas trabalhadas no exercício

Mesmo sendo um projeto inicial, foram praticados pontos importantes:

- uso de `malloc` e organização de structs;
- validação básica de entrada do usuário;
- modularização em funções;
- liberação de memória ao final (`free`) para salas, pistas e suspeitos.

## Como compilar e executar

```bash
gcc algoritmos_avancados.c -o detective-quest
./detective-quest
```

## Conclusão

Este projeto representa uma evolução importante no início da minha formação: foi uma forma prática de entender ponteiros, recursão e estruturas de dados em C dentro de um contexto lúdico.

Além de cumprir o exercício da faculdade, ele serviu para consolidar fundamentos que são essenciais para projetos maiores no curso de ADS.
