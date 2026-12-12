# INFOSYSTEM — site institucional

Pacote estático completo para publicação no Cloudflare Pages.

## Arquivos
- `index.html` — conteúdo do site
- `styles.css` — visual responsivo para computador e celular
- `script.js` — menu móvel, ano automático e formulário para WhatsApp
- `logo.jpg` — logotipo oficial fornecido

## Dados exibidos
- Santa Rosa – RS
- Telefone fixo: (55) 3520-1261
- WhatsApp: (55) 99914-8879
- Marcas informadas: WAP, WAAW, GAMA e TOOLSWORD
- Domínio pretendido: https://www.infosystem-sr.net/

## Testar no computador
Extraia o ZIP para uma pasta e abra `index.html` no navegador. Para conferir o formulário, é necessário ter WhatsApp disponível.

## Publicar no Cloudflare Pages
1. Entre na sua conta Cloudflare.
2. Abra **Workers & Pages** e selecione o projeto Pages existente.
3. Se o painel oferecer upload direto, envie os arquivos desta pasta mantendo todos na raiz. Se o projeto estiver conectado a um repositório Git, atualize os arquivos nesse repositório e faça o novo deploy.
4. Aguarde o deploy terminar e abra o endereço de visualização fornecido pelo Cloudflare.
5. Em **Custom domains** do projeto, adicione `infosystem-sr.net` e `www.infosystem-sr.net` conforme desejar usar os dois endereços. Siga as instruções de DNS mostradas pelo próprio Cloudflare.

Como o domínio está cadastrado no Cloudflare, não altere nameservers ou registros DNS por tentativa. Primeiro confira no painel do projeto as instruções específicas exibidas para o domínio.

## Limitações importantes
O formulário abre uma conversa no WhatsApp; não salva dados no site. O botão de Ordem de Serviço também encaminha a pessoa para o WhatsApp com espaço para informar o número da OS. Consulta automática de OS, cadastro de clientes, banco de dados e painel administrativo não fazem parte deste site.

## Observação
O endereço completo da loja, e-mail, horários e redes sociais não foram incluídos porque esses dados não foram fornecidos.
