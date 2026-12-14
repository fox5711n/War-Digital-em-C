# War Digital em C

Versão digital simplificada do clássico jogo War, desenvolvida em **Linguagem C** para consolidar fundamentos de programação: structs, ponteiros, alocação dinâmica de memória e organização do código em funções.

## Conceitos aplicados

- **Structs:** modelagem dos territórios (nome, cor e quantidade de exércitos).
- **Alocação dinâmica:** uso de `malloc`/`calloc` para criar o mapa conforme a quantidade de territórios escolhida pelo usuário.
- **Ponteiros e passagem por referência:** manipulação direta dos dados nas funções de cadastro e ataque.
- **Organização em funções:** cadastro, exibição, ataque e verificação de missão.
- **Aleatoriedade:** simulação de dados de batalha com `srand` e `rand`.

## Funcionalidades

- Mapa customizável: o usuário define quantos territórios o jogo terá.
- Ataque baseado em rolagem de dados (1–6).
- Dominação de território: quem vence assume a cor do defensor e transfere metade das tropas.
- Missões estratégicas sorteadas no início do jogo.
- Validação que impede ataques entre territórios da mesma cor.

## Estrutura

```text
War-Digital-em-C/
├── README.md
├── LICENSE
└── Projeto C/
    └── war_game.c
```

## Como compilar e executar

Pré-requisito: um compilador C, como o GCC.

```bash
git clone https://github.com/fox5711n/War-Digital-em-C.git
cd War-Digital-em-C
gcc "Projeto C/war_game.c" -o war
./war
```

No Windows, o executável gerado será `war.exe`; execute com `.\war.exe` no PowerShell ou `war.exe` no Prompt de Comando.

## Tecnologias

Linguagem C · structs · ponteiros · alocação dinâmica de memória

## Autor

Victor Junior Alves da Silva Matos — estudante de Análise e Desenvolvimento de Sistemas (Estácio, conclusão prevista para dezembro de 2027).

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
