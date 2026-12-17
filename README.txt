CONECTA — REDE SOCIAL ONLINE COM ARQUIVOS TXT

Esta versão usa um servidor Node.js. Os registros principais ficam em arquivos TXT
que contêm JSON organizado. Senhas são armazenadas como hashes com salt (não em texto puro).
O login fica salvo no navegador por um token de sessão. As mídias são arquivos separados
na pasta public/uploads; o caminho delas fica registrado nos TXT.

RECURSOS INCLUÍDOS
- Cadastro e login online com e-mail, usuário e senha.
- Sessão persistente no aparelho.
- Perfil com nome, biografia e foto.
- Feed com texto, imagem e vídeo.
- Curtidas e comentários.
- Mensagens privadas entre usuários.
- Pesquisa simples por texto.
- Arquivos TXT para usuários, publicações, mensagens, sessões, comentários e curtidas.

IMPORTANTE SOBRE HOSPEDAGEM
GitHub Pages NÃO executa Node.js e não consegue gravar arquivos TXT. Este projeto precisa
ser hospedado em um serviço que execute Node.js e ofereça disco persistente. Exemplo:
Render com Persistent Disk. Sem disco persistente, arquivos podem sumir em reinicializações
ou novos deploys.

PUBLICAR NO RENDER (RESUMO)
1. Extraia o ZIP e envie todos os arquivos para um repositório GitHub.
2. No Render, crie um Web Service conectado ao repositório.
3. Runtime: Node. Build command: npm install. Start command: npm start.
4. Adicione um Persistent Disk com mount path /var/data.
5. Em Environment, adicione DATA_DIR=/var/data.
6. Deploy. O Render fornecerá um endereço HTTPS para abrir no celular.

TESTE LOCAL
Instale Node.js, abra terminal na pasta do projeto e execute:
npm install
npm start
Depois abra http://localhost:3000

ESTRUTURA TXT
dados/usuarios.txt
dados/publicacoes.txt
dados/mensagens.txt
dados/sessoes.txt
dados/comentarios.txt
dados/curtidas.txt

SEGURANÇA / LIMITAÇÕES
- Não reutilize senhas de outros serviços.
- Use HTTPS (Render fornece HTTPS).
- Faça backups frequentes da pasta de dados.
- Arquivos de mídia ficam em public/uploads, não dentro dos TXT.
- Este é um protótipo inicial, não um Instagram completo.
- Não inclui Stories com expiração, Reels editor, lives, chamadas, canais, notas,
  filtros, música, privacidade avançada, denúncias/moderação, recuperação de senha,
  verificação de e-mail, notificações ou painel administrativo.
- TXT/JSON em arquivo funciona para protótipo pequeno. Para muitos usuários simultâneos,
  escritas concorrentes podem causar perda de dados; uma rede social de produção deve
  migrar para banco de dados.
