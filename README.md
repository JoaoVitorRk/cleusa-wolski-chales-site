# Refúgio Wolski (nome provisório) · site dos chalés

Site feito pela RK Performance (https://rkperformance.com.br) para a Cleusa Wolski, de Prudentópolis/PR. As imagens dos chalés são ilustrativas (feitas por computador) e ficam no lugar das fotos reais até elas chegarem. A foto do Salto São Francisco é real.

- Página única em `index.html` (CSS e JS dentro dela), fontes em `fonts/`, mídia em `media/`.
- No ar: https://cleusa.rkperformance.com.br/ (GitHub Pages, branch `main`).
- Local: servidor `cleusa-chales-site` no `.claude/launch.json` da RK (porta 8832).
- Objetivo único: a pessoa chamar no WhatsApp para reservar. Um botão só, "Reservar pelo WhatsApp".

## Ligar o WhatsApp de reservas

- No fim do `index.html`, preencher `WHATS` com DDI + DDD + número, só dígitos (ex.: `5542999990000`).
- Com o número: os botões do topo, da abertura e o fixo do celular abrem a conversa direto, com a mensagem pronta. O formulário de datas manda a mensagem com entrada, saída e hóspedes.
- Sem o número (como está): os botões levam ao formulário e o formulário mostra a mensagem num aviso.
- `NOME` e `MAX_HOSPEDES` ficam no mesmo bloco.

## Trocar as imagens pelas fotos reais

Salvar a foto nova com o mesmo nome e a mesma proporção. Formato WebP, qualidade perto de 80.

| Onde aparece | Arquivo | Tamanho | Versão menor |
|---|---|---|---|
| Um dia aqui, 06h | `vista-manha.webp` | 1920 x 1086 | `vista-manha-cel.webp`, 1080 x 1350 |
| Um dia aqui, 18h | `vista-tarde.webp` | 1920 x 1086 | `vista-tarde-cel.webp`, 1080 x 1350 |
| Um dia aqui, 22h, e fundo da reserva | `vista-noite.webp` | 1920 x 1086 | `vista-noite-cel.webp`, 1080 x 1350 |
| O chalé, sala | `chale-sala.webp` | 1200 x 1500 | `chale-sala-800.webp`, 800 x 1000 |
| O chalé, quarto | `chale-quarto.webp` | 1200 x 1500 | `chale-quarto-800.webp` |
| O chalé, banho | `chale-banho.webp` | 1200 x 1500 | `chale-banho-800.webp` |
| O chalé, cozinha | `chale-cozinha.webp` | 1200 x 1500 | `chale-cozinha-800.webp` |
| Por que vir (moldura de chalé) | `lareira.webp` | 1100 x 1375 | `lareira-800.webp`, 720 x 900 |
| O que tem em cada chalé (redonda) | `cafe.webp` | 900 x 900 | `cafe-800.webp`, 640 x 640 |
| Visto de cima | `aerea.webp` | 1920 x 1086 | `aerea-1280.webp` |
| Imagem do link no WhatsApp | `og.jpg` | 1200 x 630 | |

- As três fotos de "Um dia aqui" precisam do mesmo enquadramento (tripé no mesmo lugar, de manhã, no fim da tarde e à noite): uma funde na outra.
- Ambiente novo na galeria (um deck, por exemplo): copiar um bloco `<figure class="amb rev">` dentro de `#trilho` e acertar o número.
- Com fotos reais no lugar: tirar "Imagem ilustrativa:" dos textos alternativos e a frase "As imagens dos chalés são ilustrativas" do rodapé.

## Trocar o filme da abertura

- `media/hero-16x9.mp4` (1600 x 900, tela deitada) e `media/hero-9x16.mp4` (720 x 1280, tela em pé; manter abaixo de 1,5 MB). Sem som, H.264.
- Pôsteres (primeiro quadro de cada filme): `hero-poster.jpg` e `hero-poster-cel.jpg`.
- Hoje são dois planos com corte seco: a chegada pelo lago e a sala com lareira. No script dentro de `.hero-midia`, `CORTES` guarda o segundo em que cada plano termina e `FIM` a duração; mudou o filme, mudam os dois. Um capítulo por plano na lista `#caps`.
- No iPhone o filme entra como `<img>` (toca sozinho, sem botão de play); `?ios=1` força esse caminho para teste.

## Antes de divulgar

- A página tem `noindex` e o `robots.txt` bloqueia buscadores. Tirar os dois quando as fotos e os dados forem reais.
- Foto do Salto São Francisco: Carlos Eduardo Chagas Pereira, Wikimedia Commons, CC BY-SA 4.0. O crédito na página é obrigatório enquanto a foto ficar.
- Testes: `03-materiais/_ferramentas/teste-abertura.mjs` (site inteiro, local), `prints.mjs` (prints tela a tela) e `teste-no-ar.mjs <url>`.
