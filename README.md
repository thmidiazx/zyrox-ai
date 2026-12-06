# ZYROX AI v2.0

Bot de conversa com IA para Discord usando Discord.js e Google Gemini.

## O que mudou
- Removido o bloqueio por lista de servidores autorizados: o bot pode responder nos servidores em que estiver instalado.
- Conversa com contexto temporário por usuário e canal.
- Responde quando é mencionado ou quando alguém responde diretamente a uma mensagem dele.
- Comandos `/ajuda`, `/status` e `/limpar`.
- Usa `gemini-2.5-flash` por padrão; você pode trocar em `GEMINI_MODEL`.

## Configuração
Requer Node.js 20 ou superior.

1. Extraia o ZIP e abra a pasta do projeto.
2. Execute `npm install`.
3. Crie variáveis de ambiente com base em `.env.example`: `DISCORD_TOKEN`, `DISCORD_CLIENT_ID` e `GEMINI_API_KEY`. Não publique esses valores.
4. No Discord Developer Portal, abra **Bot** e ative **Message Content Intent**.
5. Execute `npm run deploy` uma vez para publicar os comandos.
6. Execute `npm start` para conectar o bot.

## Importante
- Se o token antigo foi compartilhado, redefina-o no Developer Portal e use somente o novo.
- A API Gemini e a hospedagem podem impor cotas, limites ou custos. O código não oferece mensagens ilimitadas.
- O histórico fica na memória e é apagado quando o processo reinicia.
- O bot só responde quando é mencionado ou quando alguém responde diretamente a uma mensagem dele.
