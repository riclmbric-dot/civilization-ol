# Civilization OL para PC e Android

Versão não oficial, feita por fã, do **Civilization OL** (创世神曲) em português, para jogar no Windows e no Android
**sem Java e sem emulador**. O jogo de celular (`.jar`) foi convertido para Rust e conecta no mesmo servidor da comunidade.

**Site oficial do jogo:** https://civilization.devtechnet.org/site/index.html

## Baixar

Na página de [Releases](../../releases/latest):

| Arquivo | Para |
|---|---|
| `Civilization.exe` | Windows 10 ou 11, 64 bits. É só baixar e abrir |
| `Civilization-OL-Android.apk` | Android 5 ou mais novo, aparelhos ARM de 32 ou 64 bits |

**PC:** baixe o `Civilization.exe` e abra. Não precisa instalar nada.
O programa não tem assinatura digital paga, então o Windows pode mostrar um aviso na primeira vez.

**Android:** abra o `.apk` no celular e permita a instalação por fora da Play Store.

## 10 fps e 60 fps lado a lado

O jogo original anda a 10 quadros por segundo. Esta versão mostra 60, no mesmo ritmo de jogo.

<p><img src="imagens/60fps.webp" width="648" alt="O mesmo passeio no jogo original, a 10 fps, e nesta versão, a 60 fps"></p>

## Imagens

### PC

<p>
  <img src="imagens/pc-cidade.png" width="24%" alt="Esperança - Cidade Baixa no PC">
  <img src="imagens/pc-combate.png" width="24%" alt="Combate no PC">
  <img src="imagens/pc-caverna.png" width="24%" alt="Terra do Silêncio no PC">
  <img src="imagens/pc-deserto.png" width="24%" alt="Colina dos Ossos no PC">
</p>

### Android

<p>
  <img src="imagens/android-floresta.jpg" width="32%" alt="Costa do Pinhal no Android, com botões de toque">
  <img src="imagens/android-outono.jpg" width="32%" alt="Colina da Neve no Android, com botões de toque">
</p>

## Melhorias

### PC e Android
- **60 fps**: câmera, andar e lutas mais suaves. Já vem ligado e dá para desligar.
- **Filtro de imagem**: original, nítido ou HD. Já vem em nítido.
- **Ajuste de zoom** para os mapas pequenos.
- **Minimapa clicável**: clique ou toque nele para abrir o mapa.
- **Marcas de missão** no minimapa e no mapa, nos lugares por onde você já passou: `!` verde (nova), `?` amarelo (pronta para entregar) e `?` cinza (em andamento).

### PC
- **Tela larga 16:9** (ligue com F4) e tela cheia, sem bordas inventadas nos mapas.
- **Controle (gamepad)** de Xbox, PlayStation e outros que o Windows reconhece, com botões que você escolhe (F7).
- **Teclado e mouse**: setas ou WASD para andar, com troca de direção sem perder a tecla que já estava pressionada.

### Android
- **Interface por toque**: botões e menus do próprio jogo respondem ao dedo, e os pequenos ficaram mais fáceis de acertar.
- **Botões transparentes por cima do jogo**, sem cortar a tela. Dá para **ocultar todos** na engrenagem e jogar só tocando.
- **Sem os botões**: toque no chão ou arraste o dedo para andar, e toque num NPC para ir até ele e conversar.
- **Tela cheia em pé**: mapas, lutas e janelas do jogo ocupam a altura toda, e as listas mostram mais linhas.
- Funciona **em pé ou deitado**.
- **Controle (gamepad)** por Bluetooth ou cabo, com botões que você escolhe.

## Controles no PC

| Tecla | Função |
|---|---|
| Setas ou WASD | andar e navegar |
| Enter ou Espaço | confirmar, falar, atacar |
| Q ou Tab | menu |
| Esc ou Backspace | voltar |
| 0 a 9 | atalhos do jogo |
| Mouse | esquerdo toca, direito volta, roda rola as listas |
| Clique no minimapa | abre o mapa |
| F1 | ajuda |
| F2 | filtro de imagem |
| F3 | 60 fps: liga ou desliga |
| F4 | tela larga 16:9: liga ou desliga |
| F5 | zoom dos mapas pequenos no 16:9 |
| F7 | controle (gamepad): escolher os botões |
| F11 ou Alt+Enter | tela cheia |

## Controle (gamepad)

Conecte o controle por Bluetooth ou cabo e jogue. Para trocar a função de um botão:

- **PC:** aperte **F7**, escolha a função e aperte o botão no controle. Com mais de um jogo aberto, só a janela da frente obedece a ele.
- **Android:** toque na engrenagem, abra **Controle (gamepad)**, escolha a função e aperte o botão.

A escolha fica salva. Os botões vêm assim (no PlayStation, A = X, B = Círculo, X = Quadrado e Y = Triângulo):

| Botão | Função |
|---|---|
| Direcional ou analógico esquerdo | andar e navegar |
| A | OK: confirmar, falar, atacar |
| B | voltar |
| X | mochila (na luta, golpe 7) |
| Y | poções |
| L1 / LB | jogadores e NPCs (na luta, golpe 1) |
| R1 / RB | missões (na luta, golpe 3) |
| L2 / LT | falar no chat |
| R2 / RT | ver conversas |
| Start | menu |
| Select | abrir o mapa |
| R3 (apertar o analógico direito) | PC: tela cheia; Android: opções do aplicativo |

Os golpes 2, 4, 5 e 6 vêm sem botão; escolha um na mesma lista. No Android, nos campos de texto, os botões de atalho abrem o teclado do celular.
Se algum botão do seu controle vier trocado, ajuste ali também.

## Sua conta

Personagem, itens e ouro ficam no servidor do jogo, não neste programa.

No PC, o login lembrado fica **sem criptografia** na pasta `saves`, como no jogo original.
**Não envie essa pasta a ninguém.** Para passar o jogo a um amigo, mande o link desta página.

## Aviso

Projeto de fã, sem vínculo com os criadores do jogo nem com o site oficial. O nome, as imagens e o conteúdo do jogo
pertencem aos seus donos. Problemas desta versão devem ser relatados aqui, na aba *Issues*, e não ao site oficial.
