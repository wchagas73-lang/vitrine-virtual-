# Vitrine Virtual

Aplicação estática demonstrativa, sem banco de dados e sem serviços pagos.

## Publicação no Cloudflare Pages
- Framework preset: None
- Production branch: main
- Build command: deixar vazio
- Build output directory: /
- Root directory: /

## Catálogo
Edite `catalog.js` para personalizar cada loja:
- `store`: nome demonstrativo
- `whatsapp`: telefone do vendedor no formato internacional, somente números (55 + DDD + número)
- `categories`: categorias, emoji e quatro produtos de exemplo por categoria

Cada nicho começa com 5 categorias e 20 produtos. As imagens atuais são ilustrações SVG geradas no navegador a partir do símbolo e do nome do item, para manter correspondência visual sem depender de links externos. Substitua os campos de imagem no app por fotos comerciais próprias quando os arquivos de cada loja forem fornecidos.

## Limitações importantes
- Pedidos não são gravados em servidor nem em histórico centralizado.
- O WhatsApp abre com a mensagem pronta; o comprador precisa tocar em Enviar.
- A taxa de entrega está indicada como "a combinar" nesta base. Configure uma tabela por bairro antes de usar comercialmente.
- Pix apenas informa a forma de pagamento. Esta versão não processa nem confirma pagamentos.
- Os dados e preços são fictícios para demonstração.
