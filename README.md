# ZA: O Despertar — preparação Xbox 360

Este repositório é um ponto de partida independente para o projeto Xbox 360.
Ele **não modifica** o repositório original Free60Project/libxenon nem o projeto
Godot/Android.

## Primeiro teste

O workflow `ZA Xbox 360 - Teste gráfico Cube` baixa o código do libxenon,
compila o exemplo gráfico `cube` e publica os arquivos `.elf` e `.elf32`
como Artifact do GitHub Actions.

### Como usar

1. Crie um repositório vazio no GitHub chamado `ZA-O-Despertar-Xbox360`.
2. Envie os arquivos desta pasta para a branch `main`.
3. Abra a aba **Actions**.
4. Execute `ZA Xbox 360 - Teste gráfico Cube` (ou faça um push na `main`).
5. Quando terminar, baixe o Artifact `ZA-Xbox360-Cube-ELF`.

## Importante

- Este workflow ainda precisa ser executado no GitHub para validar a compilação.
- Os arquivos `.elf`/`.elf32` não são `.xex`; não presuma que a Aurora os executará.
- Não instale nem execute o resultado no console antes de identificarmos o formato
  e o carregador compatível.
- O projeto do jogo Android permanece separado e inalterado.
