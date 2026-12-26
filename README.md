# Idle Death Gamble — Prop do Hakari

Aplicação web interativa e responsiva (mobile-first) que simula a Expansão de Domínio **坐殺博徒 (Zasatsu Bakuto / Idle Death Gamble)** de Kinji Hakari, projetada como prop de cosplay para evento de anime.

## Como usar

Abra o `index.html` no celular ou acesse a versão publicada no GitHub Pages.

1. Toque em **Iniciar Modo Cosplay** para desbloquear áudio e microfone.
2. Diga "expansão de domínio" ou use o botão de plano B para ativar.
3. Durante um giro ou cena de Riichi, diga "de novo" / "continua" ou toque em **↺ CONTINUA** para o pseudo-giro e subir o multiplicador.
4. No jackpot, o cronômetro de **04:11** e a energia infinita entram em cena.

## Recursos

- 3 cilindros de 1 a 7, ímpares em destaque
- Giro rápido e modo Riichi, com 1º e 3º cilindros parando iguais e o central em suspense
- Cenas de romance estilo visual novel durante o Riichi
- Pseudo-giro com multiplicador crescente e chance maior de jackpot
- Modo Jackpot de 4 minutos e 11 segundos com aura, partículas e giros automáticos
- Comandos de voz em pt-BR e en-US via Web Speech API, com botões de plano B
- Tela cheia, wake lock, Modo Apresentação e Resetar Domínio

## Áudios

Coloque os arquivos na pasta `audios/` com estes nomes. Se algum faltar, o app ignora o erro e continua funcionando.

- `audios/expansao.mp3`
- `audios/giro.mp3`
- `audios/riichi.mp3`
- `audios/pseudo_giro.mp3`
- `audios/jackpot.mp3`

## Publicação

Projeto estático, pronto para GitHub Pages: publique a branch principal na raiz do repositório.
