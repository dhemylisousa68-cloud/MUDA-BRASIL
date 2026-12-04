# 🌎 Muda Brasil 3D

Jogo de tabuleiro de negócios em 3D, feito para o navegador. É para 2 a 4 jogadores: no mesmo aparelho, contra o computador ou **online, cada um no seu aparelho**.

- Tabuleiro 3D em forma de cidade: 75 casas num retângulo de cantos arredondados, com uma praça no meio (bandeira, chafarizes, bancos e árvores) e uma faixa de terrenos em volta. A câmera pode girar e dar zoom.
- **Cada imóvel comprado aparece no tabuleiro:** são 25 estabelecimentos 3D diferentes (floricultura com vasos, pet shop com cachorro, hamburgueria com um hambúrguer gigante, hotel com piscina, shopping com cúpula…), com a bandeira do dono. A câmera vai até o terreno, e o prédio cresce a cada estrela.
- **Personagens em 3D**: seis personagens modelados em 3D low-poly no estilo do "Personagem 01 · versão 2" (Ana, Tonho, Beto, Lucas, Marcos e Júlio), com quadris, joelhos, ombros e cotovelos articulados. Andam pelo tabuleiro com passos de verdade, olham em volta e respiram quando estão parados, erguem os braços ao comemorar e caem quando vão à falência. Os rostos dos cartões são fotos dos próprios modelos.
- **Carta 3D animada** em 4 etapas: a carta vem até a câmera, gira e revela a frente com um brilho, causa um impacto de raios e faíscas, e o painel com o efeito aparece ao lado.
- Dados 3D grandes com física simulada (o ladrão rola 3). Sons gerados pelo próprio navegador.
- **Tela inteira:** o tabuleiro ocupa a tela toda, com os jogadores no canto esquerdo, a rodada, o relógio e o Fundo Brasil no topo, a vez e o botão **ROLAR DADOS** embaixo, os últimos acontecimentos à direita e o zoom à esquerda. O botão ⛶ (ou Configurações) liga a **tela cheia** do navegador.
- **Catálogo de imóveis:** ao cair num imóvel livre (ou quando uma carta oferece uma compra), abre um catálogo com a foto 3D de cada estabelecimento, a categoria, o preço e o aluguel. O imóvel da vez fica destacado em verde com o botão **Comprar**; os outros ficam para consulta. O botão "Meus imóveis" mostra o que você já tem.

A capa e o painel "Prepare sua partida" usam a arte de `assets/` (`capa.webp` e `painel.webp`), com os botões e campos por cima. Em "Escolha seu personagem", os seis cartões mostram os próprios personagens 3D do jogo, fotografados em cima de um pedestal dourado. Na sala, cada adversário pode ser outra pessoa no mesmo aparelho ou o computador; são 6 personagens.

O jogo é um único arquivo (`index.html`) mais as imagens de `assets/`. O motor 3D, [Three.js](https://threejs.org), é carregado de uma CDN, então não precisa de servidor nem de instalação, e o jogo roda direto no **GitHub Pages**. É preciso ter internet para abrir.

## Jogar online

1. Toque em **Jogar**, escolha o nome e o personagem e toque em **Criar sala**. Aparece um **código de 5 letras**.
2. Os amigos abrem o jogo no aparelho deles, tocam em **Jogar**, digitam o código e tocam em **Entrar na sala**.
3. Quando todos aparecerem na sala, o anfitrião toca em **Começar partida**. Também dá para misturar jogadores online com o computador.

A conexão é direta entre os aparelhos (WebRTC, pela biblioteca [PeerJS](https://peerjs.com)), sem servidor próprio. O anfitrião precisa ficar com o jogo aberto até o fim. Se alguém sair, as escolhas dele passam a ser automáticas.

## Regras

- **Início:** cada jogador começa com R$ 5.000. Cada volta pela 🏁 Largada rende R$ 800.
- **25 imóveis** em quatro categorias:

| Categoria | Imóveis (compra → aluguel base) |
|---|---|
| 🟢 Barato | Floricultura 500 → 100 · Loja de sapatos 600 → 120 · Livraria 650 → 130 · Salão de beleza 700 → 140 · Pet shop 800 → 160 |
| 🔵 Intermediário | Autoescola 900 → 200 · Padaria 1.000 → 220 · Academia 1.100 → 240 · Hamburgueria 1.200 → 260 · Oficina mecânica 1.300 → 280 · Universidade 1.500 → 330 |
| 🟣 Caro | Supermercado 1.600 → 350 · Pizzaria 1.700 → 380 · Restaurante 1.800 → 400 · Loja de eletrônicos 2.000 → 450 · Clínica particular 2.200 → 500 · Laboratório 2.400 → 540 |
| 🟡 Premium | Concessionária 2.600 → 600 · Hotel de luxo 3.000 → 700 · Resort 3.200 → 750 · Empresa de tecnologia 3.400 → 800 · Empresa de investimentos 3.800 → 900 · Shopping center 4.200 → 1.000 · Construtora 4.400 → 1.050 · Imobiliária 4.600 → 1.100 |

- **⭐ Estrelas:** cada estrela soma 50% do aluguel base, até 3 estrelas. Estrelas só se ganham com cartas Muda Brasil (não dá mais para comprar). Não é preciso completar um grupo, e não existe aluguel dobrado por grupo.
- **12 casas especiais:**
  - 💸 Impostos (R$ 400), 🛡️ Previdência (R$ 200), ⛽ Posto de combustível (R$ 200), 📶 Internet e Telefonia (R$ 150) e 🚌 Transporte (R$ 150) mandam o dinheiro para o 💰 **Fundo Brasil**. Quem cair na 🍀 Lotérica leva o Fundo.
  - 🏦 Banco dá R$ 300 de rendimento.
  - ✈️ Agência de turismo leva o jogador 3 casas à frente.
  - ✉️ Correios sorteia uma carta Muda Brasil.
  - 🎬 Cinema e 🎡 Parque são descanso: nada acontece.
  - 🎒 Escola particular faz o jogador perder a próxima rodada.
- **❓ Evento (7 casas)** sorteia uma carta Muda Brasil.
- **Pegadinhas (30 casas coloridas):** por enquanto não fazem nada; as regras ainda vão ser criadas.
- Dados iguais dão jogada extra.
- **🚨 Ladrão:** a cada 3 ou 4 voltas completas (contadas pelo jogador mais adiantado), a sirene pisca em vermelho na tela de todos, o ladrão algemado aparece no canto e um caça-níquel no meio da tela sorteia quem será roubado. Depois rolam 3 dados no tabuleiro: cada ponto vale R$ 50 (por exemplo, 4 + 3 + 4 = 11 pontos = R$ 550), e o sorteado paga esse valor ao banco.
- **👩‍👧‍👦 Mãe solteira:** a cada 3 a 5 voltas completas ela chega na cidade. Na rodada seguinte aparece 3 vezes, em momentos sorteados, e cobra pensão de quem estiver jogando: 1 dado × R$ 50 (de R$ 50 a R$ 300), pago ao banco.
- **Baralho de 50 cartas**, embaralhado (quando acaba, as cartas usadas voltam):
  - 12 clássicas: carro por impulso, compras-surpresa, golpe, estrelas ganhas e perdidas, "o mais rico banca a festa"…
  - 10 de caos: casou por interesse, divórcio milionário, a sogra veio morar com você, amigo da onça, rei do camarote, virou meme nacional, fofoqueiro profissional, dança das cadeiras, inimigo do capitalismo e falso milionário.
  - 12 de estabelecimentos: despesas pagas ao dono (pet shop, salão, academia, eletrônicos, restaurante, floricultura, hotel, shopping, tecnologia, concessionária), barata no hambúrguer e pão como artigo de luxo.
  - 8 de risco: vendedor de ovo, vidente, mala misteriosa, dinheiro ou patrimônio, investimento duvidoso, botão vermelho, proposta indecente e informação privilegiada.
  - 8 raras (uma de cada): o mundo girou, crise mundial, golpe de mestre, Operação Federal, herdeiro secreto, vingança, imperador e carta reversa.
  - Golpe de mestre, Vingança e Carta reversa ficam guardadas com o jogador e valem uma única vez.
  - Nas despesas com estabelecimentos, o dinheiro vai ao dono. Se não houver dono, vai ao banco. Se o estabelecimento for seu, você paga metade ao banco.
  - Nenhuma carta elimina um jogador nos primeiros 60 minutos.
- **Duração:** 90 minutos por padrão (dá para escolher 60, 45 ou 20). Quando o tempo acaba, a rodada em andamento termina.
- **🛟 Proteção:** nos primeiros 2/3 da partida (60 dos 90 minutos), ninguém é eliminado. Quem não consegue pagar entrega o imóvel mais valioso, tem as dívidas quitadas e fica com R$ 800. Depois disso, a falência elimina. A partida termina antes do tempo se sobrar só um jogador.
- **Vitória:** maior patrimônio (dinheiro + imóveis + estrelas, descontadas as dívidas).

Controles: arraste para girar a câmera, use a roda do mouse ou os botões ＋ e － para o zoom (⌖ centraliza), passe o mouse sobre as casas para ver os detalhes, e aperte **Espaço** para rolar os dados.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `muda-brasil`).
2. Envie os arquivos:
   ```powershell
   git remote add origin https://github.com/SEU-USUARIO/muda-brasil.git
   git push -u origin main
   ```
3. No GitHub, abra **Settings → Pages**. Em **Deploy from a branch**, escolha a branch **main** e a pasta **/ (root)**, e salve.
4. Em um ou dois minutos, o jogo fica disponível em `https://SEU-USUARIO.github.io/muda-brasil/`.

## Personalizar

Tudo fica no começo do `<script type="module">` em `index.html`:

- `START_MONEY`, `PASS_BONUS`, `RECOVERY_MONEY`: valores de dinheiro.
- `STAR_BONUS`, `STAR_COST`, `MAX_STARS`: regras das estrelas.
- `SPACES`: as 75 casas (nome, tipo, categoria, preço, aluguel). O formato do caminho fica em `PATH`/`pathAt()`, e os objetos das casas especiais em `PROPS`.
- `CARDS`: as 50 cartas (categoria, título, texto e efeito).
- `PIECES`: nome, cor e modelo (`build`) de cada personagem; os modelos ficam em `buildPerson()`, com a pose de caminhada em `setPose()`.
- `BIZ`: o modelo 3D de cada estabelecimento.
