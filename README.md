# 🌎 Muda Brasil 3D

Jogo de tabuleiro de negócios em 3D, feito para o navegador. É para 2 a 6 jogadores: no mesmo aparelho, contra o computador ou **online, cada um no seu aparelho**.

> **Online:** as salas usam o Supabase Realtime (as mensagens passam pelo servidor do Supabase), então funcionam com cada jogador numa rede diferente. A URL e a chave pública do projeto ficam em `SUPA_URL` / `SUPA_KEY` no `index.html`; se ficarem vazias, o jogo volta a usar o PeerJS (WebRTC direto).

- Tabuleiro 3D em forma de cidade: 81 casas num retângulo de cantos arredondados, com uma praça no meio (bandeira, chafarizes, bancos e árvores) e uma faixa de terrenos em volta. Em volta do tabuleiro há uma **cidade**: calçadas com palmeiras, uma avenida de mão dupla com carros, táxis e ônibus, faixas de pedestre e duas fileiras de prédios (os que ficam entre a câmera e o tabuleiro ficam transparentes). **Mini pessoas**, menores que os personagens, andam pelas calçadas e pela praça e entram nos estabelecimentos que já têm dono. A câmera automática acompanha o jogador da vez, vai para os dados quando eles rolam e segue quem está andando (a roda do mouse dá zoom); em Configurações dá para usar a câmera livre.
- **Cada imóvel comprado aparece no tabuleiro:** são 29 estabelecimentos 3D diferentes (floricultura com vasos, pet shop com cachorro, hamburgueria com um hambúrguer gigante, hotel com piscina, shopping com cúpula…), com a bandeira do dono. A câmera vai até o terreno, e o prédio cresce a cada estrela.
- **Personagens em 3D**: seis personagens modelados em 3D low-poly no estilo do "Personagem 01 · versão 2" (Ana, Tonho, Beto, Lucas, Marcos e Júlio), com quadris, joelhos, ombros e cotovelos articulados. Andam pelo tabuleiro com passos de verdade, olham em volta e respiram quando estão parados, erguem os braços ao comemorar e caem quando vão à falência. Os rostos dos cartões são fotos dos próprios modelos.
- **Jack, o gato pirata de massinha, em 3D:** no tabuleiro o Jack é o modelo 3D feito no Meshy (`assets/jack.glb`), com esqueleto e animações. Andando, toca a animação de caminhada do próprio arquivo no ritmo dos passos; parado, fica com os pés juntos e respira de leve. A malha, o esqueleto e as animações são os do arquivo original, sem mudança; só as texturas foram reduzidas para a web (de 4096 para 2048 px), e o arquivo caiu de 30 MB para 1,8 MB. O rosto do painel e o cartão no pedestal continuam saindo das imagens originais (`assets/jack-frente.webp` e as outras vistas).
- **Noel, o urso Papai Noel de massinha:** o 8º personagem usa as imagens originais sem retoque (`assets/noel-frente.webp`, `noel-costas.webp`, `noel-lado-esq.webp` e `noel-lado-dir.webp`, com fundo transparente). No tabuleiro ele fica sempre de frente para a câmera e mostra a vista certa conforme o ângulo; as quatro vistas são alinhadas pela altura e pelos pés, e as cores não recebem luz nem filtro.
- **Foxlin, a raposa feiticeira de massinha, em 3D:** o 9º personagem é um modelo 3D com esqueleto e 6 animações próprias (`assets/foxlin.glb`, 5 MB). Na prévia do menu de personagens faz a **dança de exibição** (tira a varinha e faz aparecer uma estrela); ao confirmar, **acena** de frente com um sorriso; no tabuleiro **anda** de casa em casa; dá **pulinhos** quando recebe dinheiro e quando compra um imóvel; fica **triste com lágrimas** quando tem de pagar a um adversário numa pegadinha; e faz a **dança da vitória** quando vence. Parado no tabuleiro, fica na **animação de espera** (`assets/foxlin-idle.json`, 120 KB: só a animação, sem repetir o modelo). No fim da partida, os três primeiros aparecem num **pódio** (com confete em cima do vencedor) e o Foxlin, se estiver nele, aparece em 3D **erguendo o troféu** se venceu (`assets/foxlin-campeao.glb`, baixado só no fim do jogo) ou com a **animação de derrota** se perdeu (`assets/foxlin-derrota.glb`, também baixado só no fim). Na tela de **quem começa**, aparece em 3D no pedestal fazendo a dança da vitória e **acena** se for quem começa. Andar interrompe qualquer gesto. A cada gesto no tabuleiro, um quadro no **canto inferior direito** mostra o personagem dos ombros para cima fazendo a reação, para todos verem. O rosto e o cartão no pedestal são fotos do próprio modelo.
- **Lumiy, a fofura mágica de massinha, em 3D:** o 10º personagem é um modelo 3D com esqueleto (`assets/lumiy.glb`). Por enquanto só tem a animação de andar; parada, fica num quadro da caminhada com os pés juntos.
- **Duelo nas pegadinhas:** quando alguém cai numa pegadinha e paga a um adversário, os dois aparecem no canto inferior direito, com a cabeça e os ombros, sem fundo: quem ganhou à esquerda (comemorando) e quem perdeu à direita. Quem ganhou fica pulando feliz. O Foxlin, quando perde, faz a raiva (`assets/foxlin-raiva.glb`, baixada depois que a partida começa).
- **Arquivos 3D mais leves:** as texturas dos modelos do Foxlin ficam em JPEG em vez de PNG (cerca de 60% menores), então baixam e abrem mais rápido e não travam o jogo quando chegam.
- **Inauguração:** ao comprar um imóvel, o personagem aparece no canto inferior direito ao lado do estabelecimento novo, com uma fita vermelha entre dois postes dourados. A tesoura corta a fita, as pontas caem, sobe confete e aparece "Inaugurado!" com o nome do lugar.
- **Imóveis de cada jogador:** clicando no cartão de um jogador no painel, abre um menu pequeno logo abaixo com a foto de cada imóvel dele e o aluguel atual. Com estrelas, aparece o aluguel inicial riscado e, embaixo, o valor com as estrelas; hipotecados avisam que não cobram aluguel.
- **Entrou e saiu dinheiro:** cada vez que o saldo de um jogador muda, aparece do lado do cartão dele um aviso verde com "+" (entrou) ou vermelho com "−" (saiu) e o valor, que some sozinho. Os cartões dos jogadores ficaram mais compactos.
- **Telas de início:** a capa leva para "Prepare sua partida" (nome, Criar sala ou Entrar com o código), com os rostos dos 10 personagens. Ao criar ou entrar numa sala abre o **menu de escolha de personagens**: o escolhido aparece grande, girando em 3D num pedestal dourado (arraste para girar), com nome, um apelido e uma frase; dá para trocar pelas setas, pelas miniaturas ou pelo teclado (Enter confirma). Na **sala**, cada jogador é um cartão com o personagem no pedestal: o seu tem o botão "Trocar personagem", e os do computador ou de quem joga no mesmo aparelho têm nome, personagem e tipo de jogador. Quem entra numa sala online vê os mesmos cartões enquanto espera.
- **Carta 3D animada** em 4 etapas: a carta vem até a câmera, gira e revela a frente com um brilho, causa um impacto de raios e faíscas e fica no meio da tela, inteira, com embaixo só quem a tirou e o botão **Continuar**. A carta só some quando quem a tirou clica em **Continuar**, e some na tela de todos ao mesmo tempo.
- **Cartas guardadas e pendências:** as cartas que o jogador guarda para usar depois ficam no canto inferior esquerdo, meio escondidas, junto com cartas vermelhas "A PAGAR" (parcelas do carro, sogra, casamento por interesse, escola particular, despesa de um amigo da onça) e azuis "A RECEBER" (amigo da onça que paga a sua despesa, metade do aluguel de alguém). Passando o mouse, a carta levanta um pouco; clicando, ela sobe e mostra o texto, sem cobrir a tela. Clicar de novo (ou fora) abaixa a carta.
- Dados 3D grandes com física simulada (o ladrão rola 3). Sons gerados pelo próprio navegador.
- **Tela inteira:** o tabuleiro ocupa a tela toda, com os jogadores no canto esquerdo, a rodada, o relógio e o Fundo Brasil no topo, a vez e o botão **ROLAR DADOS** embaixo e o zoom à esquerda. O botão ⛶ (ou Configurações) liga a **tela cheia** do navegador.
- **Catálogo de imóveis:** ao cair num imóvel livre (ou quando uma carta oferece uma compra), abre um catálogo com a foto 3D de cada estabelecimento, a categoria, o preço e o aluguel. O imóvel da vez fica destacado em verde com o botão **Comprar**; os outros ficam para consulta. O botão "Meus imóveis" mostra o que você já tem.

A capa usa a arte de `assets/capa.webp`, com os botões por cima. O "Como jogar" mostra as telas de `assets/como-jogar/` (visão geral, seu turno, imóveis e estrelas, cartas e casas, pegadinhas, hipotecas e fim da partida), trocadas pelas abas da esquerda, a tela "Prepare sua partida" usa `assets/prepare.webp` (com nome, duração da partida e código da sala por cima), e as Configurações usam `assets/configuracoes.webp` com os controles de verdade (som, câmera e tela cheia) por cima dos desenhados. As outras telas de início são feitas no próprio jogo. Na sala, cada adversário pode ser outra pessoa no mesmo aparelho ou o computador; são 10 personagens e até 6 jogadores por partida.

O jogo é um único arquivo (`index.html`) mais as imagens de `assets/`. O motor 3D, [Three.js](https://threejs.org), é carregado de uma CDN, então não precisa de servidor nem de instalação, e o jogo roda direto no **GitHub Pages**. É preciso ter internet para abrir.

## Jogar online

1. Toque em **Jogar**, escolha o nome e o personagem e toque em **Criar sala**. Aparece um **código de 5 letras**.
2. Os amigos abrem o jogo no aparelho deles, tocam em **Jogar**, digitam o código e tocam em **Entrar na sala**.
3. Quando todos aparecerem na sala, o anfitrião toca em **Começar partida**. Também dá para misturar jogadores online com o computador.

A conexão é direta entre os aparelhos (WebRTC, pela biblioteca [PeerJS](https://peerjs.com)), sem servidor próprio. O anfitrião precisa ficar com o jogo aberto até o fim. Se alguém sair, as escolhas dele passam a ser automáticas.

## Regras

- **Início:** cada jogador começa com R$ 5.000. Cada volta pela 🏁 Largada rende R$ 800.
- **Quem começa:** antes do tabuleiro, uma tela mostra todos os personagens. Cada pessoa rola dois dados e quem tirar o número maior começa; se houver empate, as pessoas empatadas jogam **pedra, papel e tesoura** até sobrar uma. Os dados do jogo caem devagar, cada um num lugar diferente de dentro do tabuleiro.
- **35 imóveis** em cinco categorias:

| Categoria | Imóveis (compra → aluguel base) |
|---|---|
| 🟢 Barato | Floricultura 500 → 100 · Barbearia 550 → 110 · Loja de sapatos 600 → 120 · Livraria 650 → 130 · Salão de beleza 700 → 140 · Pet shop 800 → 160 |
| 🔵 Intermediário | Autoescola 900 → 200 · Padaria 1.000 → 220 · Academia 1.100 → 240 · Hamburgueria 1.200 → 260 · Oficina mecânica 1.300 → 280 · Farmácia 1.400 → 310 · Saneamento básico 1.450 → 320 · Universidade 1.500 → 330 |
| 🟣 Caro | Supermercado 1.600 → 350 · Pizzaria 1.700 → 380 · Restaurante 1.800 → 400 · Cinema 1.900 → 420 · Loja de eletrônicos 2.000 → 450 · Provedora de energia 2.100 → 470 · Clínica particular 2.200 → 500 · Laboratório 2.400 → 540 |
| 🟡 Premium | Concessionária 2.600 → 600 · Estação de energia 2.800 → 650 · Hotel de luxo 3.000 → 700 · Resort 3.200 → 750 · Empresa de tecnologia 3.400 → 800 · Empresa de investimentos 3.800 → 900 · Shopping center 4.200 → 1.000 · Construtora 4.400 → 1.050 · Imobiliária 4.600 → 1.100 |
| 🚆 Transporte | Estação Rodoviária 1.800 → 220 · Estação Central 2.000 → 250 · Ferrovia 2.400 → 300 · Aeroporto 3.600 → 450. O aluguel é multiplicado por quantos transportes o dono tem (com os 4, cobra 4 vezes). |

- **⭐ Estrelas:** cada estrela soma 50% do aluguel base, até 3 estrelas. Estrelas vêm de cartas Muda Brasil ou podem ser compradas quando o jogador para no próprio imóvel, mas só por quem tem 4 imóveis ou mais e pelo menos R$ 10.000 na conta (vale para cada estrela). Não é preciso completar um grupo, e não existe aluguel dobrado por grupo.
- **13 casas especiais:**
  - 🚔 Cadeia e 🚓 Vá para a cadeia: quem cai em "Vá para a cadeia" vai preso e fica 2 rodadas sem jogar, ou paga R$ 300 de fiança (ao Fundo Brasil) no começo da vez para jogar. Quem só para na Cadeia está visitando.
  - 💸 Impostos (R$ 400), 🛡️ Previdência (R$ 200), ⛽ Posto de combustível (R$ 200), 📶 Internet e Telefonia (R$ 150) e 🚌 Transporte (R$ 150) mandam o dinheiro para o 💰 **Fundo Brasil**. Quem cair na 🍀 Lotérica leva o Fundo. Tudo que se paga ao banco (cartas, pegadinhas, ladrão, pensão…) também vai para o Fundo Brasil.
  - 🏦 Banco dá R$ 300 de rendimento.
  - ✈️ Agência de turismo leva o jogador 3 casas à frente.
  - ✉️ Correios sorteia uma carta Muda Brasil.
  - 🎡 Parque é descanso: nada acontece.
  - 🎒 Escola particular faz o jogador perder a próxima rodada.
- **❓ Evento (13 casas)** sorteia uma carta Muda Brasil.
- **Pegadinhas (24 casas coloridas, 3 de cada cor, espalhadas ao acaso):** cada cor tem um evento especial animado, que aparece na tela de todos. Quando o especial não está disponível, a casa sorteia uma pegadinha comum da mesma cor (os valores são calculados na hora).
  - 🟢 **Ladrão:** disponível depois de 3 voltas completas (do jogador mais adiantado); a primeira casa verde chama o ladrão, e ele volta a ficar disponível 3 ou 4 voltas depois. A sirene pisca em vermelho, o ladrão algemado aparece no canto, o caça-níquel sorteia quem será roubado e 3 dados dizem o valor: cada ponto vale R$ 50 (de R$ 150 a R$ 900). Comuns: golpe do Pix, carteira roubada, cofrinho fugitivo.
  - 🟠 **Pensão surpresa:** a partir da 2ª volta. A mãe chega com os dois filhos e pergunta "Quem é o pai?"; o caça-níquel sorteia um jogador, que paga R$ 300 nas próximas 3 passagens pela Largada. Ela volta 3 a 5 voltas depois. Comuns: divórcio, casamento, sogra, ex cobrando dívida.
  - 🔵 **Processo judicial:** o juiz sorteia um autor e um réu; no dado, 1 a 3 ganha o autor e 4 a 6 ganha o réu. O perdedor paga R$ 600 ao vencedor. Comuns: briga de vizinhos, acordo na justiça, rivalidade.
  - 🟣 **Vidente maluca:** a bola de cristal brilha e treme, e sai um acontecimento bom (+R$ 400 a +R$ 800) ou ruim (−R$ 300 a −R$ 500). Comuns: mala misteriosa, gênio da lâmpada, mau-olhado.
  - 🩷 **Carnaval fora de época:** confete, música e dança; o jogador mais rico paga R$ 150 a cada adversário. Comuns: aniversário, amigo secreto, festa junina.
  - ⚫ **Abdução empresarial:** um disco voador para sobre um imóvel de quem caiu na casa (sorteado entre os dele que têm estrela) e abduz uma estrela com o raio; se ele não tiver estrela, sai uma pegadinha comum. Comuns: falha tecnológica, crise econômica, apagão.
  - 🟡 **Herança inesperada:** a vovó aparece com o testamento e o baú; o caça-níquel sorteia o herdeiro, que escolhe R$ 1.000 ou um imóvel livre de até esse valor. Comuns: dinheiro encontrado, raspadinha, bônus de vendas.
  - 🔴 **Despesas obrigatórias** (só comuns): impostos atrasados, multa de trânsito, fiscalização (R$ 100 por imóvel), acidente de carro.
  - Depois de acontecer, os especiais azul, roxo, rosa, preto e amarelo descansam até o jogador mais adiantado completar mais uma volta, para não ficarem repetitivos. Durante as animações a câmera fica travada.
- **Baralho de 100 cartas**, embaralhado (quando acaba, as cartas usadas voltam). Cada carta é uma arte inteira em `assets/cartas/NNN.webp` (com o número dela e fundo transparente):
  - 20 clássicas (001 a 020): o Pix caiu, carro por impulso, compras nos estabelecimentos, empresário por acidente, leilão, estrelas ganhas e perdidas, quem ostenta paga, bico de fim de semana, Caramelo trouxe a carteira, reforma que nunca termina e feirão de bairro.
  - 20 de caos (021 a 040): casou por interesse, divórcio com planilha, a sogra trouxe as malas, amigo da onça, rei do camarote, meme nacional, fofoqueiro, dança das cadeiras, redistribuição do churrasco, milionário de internet, Pix para a pessoa errada, aniversário no grupo da família, churrasco em que ninguém levou nada, festa na garagem, troca de endereço, vizinho com furadeira, amigo secreto, dono do carregador, Caramelo roubou o lanche e paz no grupo.
  - 20 de estabelecimentos (041 a 060): despesas pagas ao dono (pet shop, salão, academia, eletrônicos, restaurante, floricultura, hotel, shopping, tecnologia, concessionária, autoescola, livraria, rodoviária), barata no hambúrguer, pão gourmetizado, pet influencer, rodízio de respeito, overbooking premiado, carga da ferrovia e movimento na Estação Central.
  - 20 de risco (061 a 080): vendedor de ovo, consulta com a vidente (revela outra carta e você escolhe resolver ou descartar), mala misteriosa, dinheiro ou patrimônio, investimento duvidoso, botão vermelho, proposta indecente, informação privilegiada, raspadinha, duzentos ou surpresa, envelopes do Caramelo, obra sem orçamento, corrida contra o boleto, duelo de patinhas (pedra, papel e tesoura), moeda no chafariz, frete surpresa, Plano B, lote de devoluções, atalho suspeito e vai que é sua.
  - 20 raras (081 a 100): o mundo girou, crise mundial, golpe de mestre, Operação Federal, herdeiro secreto, vingança, imperador do bairro, carta reversa, Caramelo da sorte, seguro contra o caos, mutirão de recuperação, patrocínio milionário, cliente VIP, alvará relâmpago, segunda chance, o pequeno cresceu, prêmio de inovação, carona do Caramelo, rebranding nacional e final feliz.
  - Cartas guardadas (valem uma única vez): Feirão de bairro, Amigo da onça, Paz no grupo, Plano B (repete um dado de carta de Risco), Golpe de mestre, Vingança, Carta reversa, Seguro contra o caos (cancela até R$ 800 de uma despesa de carta), Cliente VIP (bônus igual ao próximo aluguel recebido, até R$ 600) e Segunda chance (R$ 800 antes de uma falência ou resgate).
  - Nas despesas com estabelecimentos, o dinheiro vai ao dono. Se não houver dono, não paga nada. Se o estabelecimento for seu, você paga metade ao banco.
  - Nenhuma carta elimina um jogador nos primeiros 60 minutos.
- **Duração:** 90 minutos por padrão (dá para escolher 60, 45 ou 20). Quando o tempo acaba, a rodada em andamento termina.
- **🏦 Hipoteca e proteção:** sem dinheiro para pagar, o jogador escolhe quais imóveis hipotecar (o computador hipoteca do mais barato ao mais caro). O banco paga metade do valor do imóvel (com estrelas); o imóvel continua do jogador, com uma placa vermelha "HIPOTECADO", mas não cobra aluguel. No fim de cada turno dá para recuperar pagando o valor recebido + 10%. O patrimônio desconta o que se deve ao banco. Se mesmo com tudo hipotecado faltar dinheiro: nos primeiros 2/3 da partida (60 dos 90 minutos), o jogador escolhe um imóvel para entregar, tem as dívidas quitadas e fica com R$ 800; depois disso, a falência elimina. A partida termina antes do tempo se sobrar só um jogador.
- **Vitória:** maior patrimônio (dinheiro + imóveis + estrelas, descontadas as dívidas). O botão 🏁 (canto superior direito) encerra a partida a qualquer momento e mostra o ranking com 🥇🥈🥉; online, só o anfitrião encerra, e acaba para todos.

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
- `SPACES`: as 81 casas (nome, tipo, categoria, preço, aluguel). O formato do caminho fica em `PATH`/`pathAt()`, e os objetos das casas especiais em `PROPS`.
- `CARDS`: as 50 cartas (categoria, título, texto e efeito).
- `PIECES`: nome, cor e modelo (`build`) de cada personagem; os modelos ficam em `buildPerson()`, com a pose de caminhada em `setPose()`.
- `BIZ`: o modelo 3D de cada estabelecimento.
