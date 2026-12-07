# Catálogo MOP Auto Peças

Site de catálogo da MOP Auto Peças (Mauá - SP). Os clientes consultam as peças e pedem orçamento pelo WhatsApp.

## Arquivos

- `index.html`: o site inteiro (visual, peças e busca).
- `fotos/`: fotos das peças em mosaicos `lote-00.webp` a `lote-30.webp`, mais `mapa.webp`.

## Como publicar

**Vercel (recomendado):** crie o repositório no GitHub com estes arquivos e, em vercel.com, use "Add New > Project", escolha o repositório e clique em "Deploy". Não precisa de configuração.

**GitHub Pages:** no repositório, vá em Settings > Pages, escolha a branch `main` e a pasta `/ (root)`, e salve.

## Onde mudar os dados da loja

No `index.html`, procure `const LOJA = {` para trocar WhatsApp, telefone, endereço e link do mapa.
