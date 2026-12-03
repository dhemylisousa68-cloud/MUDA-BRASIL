# 🌎 Muda Brasil

Jogo de tabuleiro animado, feito para o navegador, sobre investir em cidades do Brasil. É para 2 a 4 jogadores no mesmo aparelho, e cada um pode ser humano ou computador.

Ele é um único arquivo (`index.html`), sem servidor nem instalação, e por isso roda direto no **GitHub Pages**.

## Como jogar

- Todos começam com **$1.500**. Quem passa pela 🏁 **Largada** ganha **$200**.
- Rolou os dados e caiu numa cidade livre? Pode **investir** nela. Se a cidade for de outro jogador, você **paga aluguel**.
- Quem tem as **2 cidades do mesmo grupo** recebe aluguel em dobro e pode fazer até **3 obras 🏗️**, cada uma aumentando o aluguel.
- 🚆 **Ferrovia Nacional** e ☀️ **Energia Solar** cobram 10× o valor dos dados, ou 20× se o mesmo jogador tiver as duas.
- 🔄 **Muda Brasil** sorteia uma carta, que pode trazer um bônus ou uma despesa.
- 💸 Impostos e multas vão para o 💰 **Fundo Brasil**. Quem cair lá leva tudo.
- 🔎 A **Fiscalização** manda você para a 📑 **Burocracia**, onde você perde uma rodada.
- Tirou dois dados iguais? Joga de novo.
- Quem não consegue pagar vende cidades ao banco. Se ainda faltar dinheiro, vai à falência.
- Vence o último jogador sem falir, ou quem tiver o maior patrimônio depois de 30 rodadas.

Atalho: **Espaço** ou **Enter** rola os dados.

## Publicar no GitHub Pages

1. Crie um repositório novo no GitHub (por exemplo, `muda-brasil`).
2. Envie estes arquivos para ele:
   ```powershell
   git remote add origin https://github.com/SEU-USUARIO/muda-brasil.git
   git push -u origin main
   ```
3. No GitHub, abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, depois a branch **main** e a pasta **/ (root)**, e clique em **Save**.
5. Em um ou dois minutos, o jogo fica disponível em `https://SEU-USUARIO.github.io/muda-brasil/`.

## Personalizar

Tudo fica no começo do `<script>` em `index.html`:

- `SPACES`: as casas do tabuleiro (nome, preço, grupo).
- `GROUP_COLORS` / `GROUP_NAMES`: as cores e regiões dos grupos.
- `CARDS`: as cartas Muda Brasil.
- `START_MONEY`, `PASS_BONUS` e `MAX_ROUNDS`: as regras de dinheiro e de duração.
