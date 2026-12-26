# Idle Death Gamble — Prop do Hakari

Aplicação web interativa e responsiva (mobile-first) que simula a Expansão de Domínio **坐殺博徒 (Zasatsu Bakuto / Idle Death Gamble)** de Kinji Hakari, projetada como prop de cosplay para evento de anime.

## Como usar

Abra o `index.html` no celular ou acesse a versão publicada no GitHub Pages.

1. Toque em **Iniciar Modo Cosplay** para desbloquear áudio e microfone.
2. Diga "expansão de domínio" para abrir o domínio. A roleta só gira quando você disser **"cenário"** (ou tocar em CHAMAR CENÁRIO), forçando uma tentativa de Riichi, como no mangá.
3. Durante um giro ou cena de Riichi, diga "de novo" / "continua" ou toque em **↺ CONTINUA** para o pseudo-giro e subir o multiplicador.
4. No jackpot, o cronômetro de **04:11** e a energia infinita entram em cena.

## Recursos

- 3 cilindros verticais de verdade, com fita de números 1 a 7 girando e desacelerando até alinhar; 1º e 3º param ao mesmo tempo
- Cada giro dura 20–30 segundos com suspense: cilindros param um a um desacelerando (ajuste "Giros rápidos" encurta pra testar; Modo Apresentação também usa o ritmo curto)
- Modo Riichi, com 1º e 3º cilindros parando iguais e o central girando em loop desacelerado
- Cenas de romance estilo visual novel durante o Riichi, com tempo de leitura por fala e vozinha opcional só na abertura da cena (`audios/fala.mp3`)
- Pseudo-giro com multiplicador crescente e chance maior de jackpot
- Modo Jackpot de 4 minutos e 11 segundos com aura, partículas e giros automáticos
- Comandos de voz em pt-BR e en-US via Web Speech API, com botões de plano B
- Tela cheia, wake lock, Modo Apresentação e Resetar Domínio

## Áudios

Coloque os arquivos na pasta `audios/` com estes nomes. Se algum faltar, o app ignora o erro e continua funcionando.

- `audios/expansao.mp3`
- `audios/rolando.mp3`
- `audios/riichi.mp3` (opcional)
- `audios/fala.mp3` (opcional, vozinha tipo The Sims, só na abertura da cena, sem repetir nos cards)
- `audios/pseudo_giro.mp3`
- `audios/jackpot.mp3`

## Publicação

Projeto estático, pronto para GitHub Pages: publique a branch principal na raiz do repositório.
