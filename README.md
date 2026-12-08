# Painel da Bolsa

Painel web com dólar, euro, Bitcoin e Ibovespa.

## Abrir

Abra o arquivo `index.html` no navegador, ou publique no GitHub Pages:

1. Suba este repositório no GitHub.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. Abra o link gerado, por exemplo `https://SEU-USUARIO.github.io/painel-da-bolsa/`.

No celular, use **Adicionar à tela inicial** no navegador para instalar como PWA.

## Fontes

- Dólar, euro e Bitcoin: AwesomeAPI (`economia.awesomeapi.com.br`), ao abrir e pelo botão Atualizar.
- Ibovespa: valor editável em `CONFIG` no `index.html`, pois não há cotação gratuita e estável via AwesomeAPI. Atualize o valor e a variação do dia ali.

## App nativo (opcional)

O mesmo código pode virar app iOS/Android com Capacitor (`capacitor.config.json` incluído). A compilação e a assinatura precisam da conta do desenvolvedor.
