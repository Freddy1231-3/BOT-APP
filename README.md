# 🇧🇷 BFE — Bot Oficial de Tickets para Discord

Bot próprio de atendimento do BFE, desenvolvido com Node.js e Discord.js v14.

## Funções incluídas

- Painel de tickets com menu de categorias.
- Criação de canais privados.
- Um ticket aberto por usuário por servidor.
- Cargos da equipe com acesso aos tickets.
- Botão para assumir atendimento.
- Botão para adicionar membro pelo ID.
- Fechamento por equipe ou pelo autor.
- Transcrição HTML enviada ao canal de logs.
- DM automática após o fechamento solicitando nota de 0 a 10.
- Campo opcional para comentário da avaliação.
- Comando de estatísticas e ajuda.
- Persistência simples em arquivo JSON.

## 1. Criar a aplicação Discord

1. Acesse https://discord.com/developers/applications
2. Clique em **New Application** e dê um nome, por exemplo `BFE | Central de Atendimento`.
3. Entre em **Bot** e crie o bot.
4. Copie o token e guarde em segredo. Nunca publique nem envie o token em conversas.
5. Em **OAuth2 > General**, copie o Application ID.
6. Em **OAuth2 > URL Generator**, marque os escopos `bot` e `applications.commands`.
7. Nas permissões do bot, marque:
   - View Channels
   - Send Messages
   - Read Message History
   - Manage Channels
   - Manage Roles (necessário para gerenciar permissões dos canais)
   - Attach Files
   - Embed Links
8. Use o link gerado para adicionar o bot ao servidor BFE.

O bot não precisa de Message Content Intent, pois trabalha com comandos, botões e menus de interação.

## 2. Preparar as configurações

1. Renomeie `.env.example` para `.env` no computador (não envie o `.env` ao GitHub).
2. Preencha:
   - `DISCORD_TOKEN`: token do bot.
   - `CLIENT_ID`: Application ID.
   - `GUILD_ID`: ID do servidor BFE.
   - `STAFF_ROLE_IDS`: IDs dos cargos que podem atender, separados por vírgula.
   - `LOG_CHANNEL_ID`: ID do canal para logs e transcrições.
   - `TICKET_CATEGORY_ID`: ID da categoria onde os tickets serão criados (opcional).
3. Ative o Modo Desenvolvedor no Discord em Configurações > Avançado para copiar IDs.

## 3. Testar localmente

Instale Node.js 20 ou superior: https://nodejs.org/

No terminal, dentro da pasta do projeto:

```bash
npm install
npm run commands
npm start
```

Depois, no Discord:
- Use `/painel-tickets` em um canal onde o bot possa enviar mensagens.
- Use `/ticket-stats` para consultar as avaliações.
- Use `/ticket-ajuda` para ver os comandos.

## 4. Hospedar 24 horas no Railway

1. Crie uma conta em https://railway.com/
2. Crie um repositório privado no GitHub e envie os arquivos do projeto, sem `.env`.
3. No Railway, crie um projeto e escolha **Deploy from GitHub Repo**.
4. Selecione o repositório.
5. Em **Variables**, adicione as variáveis listadas no `.env.example`.
6. Em **Settings**, confirme que o comando de inicialização é `npm start`.
7. Faça o deploy e confira os logs. Quando aparecer `BFE Ticket Bot online`, ele conectou ao Discord.

### Persistência no Railway

O banco deste primeiro modelo fica em `data/database.json`. Para preservar os dados entre deploys, adicione um **Volume** no Railway montado em `/app/data` (confirme o diretório de trabalho exibido pelo serviço; se for diferente, monte no caminho equivalente). Sem volume persistente, os dados podem ser perdidos em novos deploys.

## Observações importantes

- O bot precisa ter permissão para ver e gerenciar canais na categoria de tickets e para enviar mensagens no canal de logs.
- O cargo do bot deve ficar acima dos cargos que ele precisa gerenciar, se aplicável.
- Se o usuário bloquear DMs de membros do servidor, a avaliação privada não poderá ser entregue; o ticket ainda será encerrado e registrado.
- O comando `/painel-tickets` é restrito a administradores.
- `/ticket-stats` mostra a média das notas e a quantidade de avaliações registradas. O ranking inicial conta atendimentos assumidos; as avaliações ainda não são vinculadas ao atendente porque o fluxo de DM usa apenas o usuário e a nota.
- Faça backups periódicos do volume.
- Este é o primeiro pacote funcional. Antes de usar em produção, teste com um canal e cargos de teste.

## Segurança

Nunca compartilhe o token do bot. Se ele for exposto, redefina-o imediatamente na página **Bot** do Discord Developer Portal e atualize a variável `DISCORD_TOKEN` no Railway.
