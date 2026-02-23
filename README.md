🎮 Matheus: A Dev Journey - RPG Portfólio
Este projeto é um "Docu-Game" interativo Full Stack que transforma a experiência de um currículo tradicional em uma jornada imersina em pixel art. Desenvolvido com a stack MERN (MongoDB, Express, React, Node.js) e Phaser 3, o jogo narra a trajetória de Matheus, desde suas raízes até sua atuação como Desenvolvedor Full Stack.

📖 A História e Narrativa (Lore)
O jogo é uma linha do tempo viva. A jornada começa com um prólogo na casa da avó de Matheus, onde diálogos carregados de emoção definem o tom de resiliência do protagonista. Ao explorar o mapa (uma rua estilizada), o jogador visita locais reais da carreira de Matheus:

A Origem: Casa da Vó e os primeiros conselhos de vida.

Disciplina: Empresa Fujii (Metalúrgica), onde os valores de responsabilidade foram forjados.

Resolução de Problemas: Hospital Santa Ignês e Tecnored, representando a evolução no Suporte de T.I e coordenação.

Conhecimento: A Faculdade, o portal para o mundo do desenvolvimento de software.

O Agora: O Laboratório (Quarto), onde o protagonista exerce sua paixão por código e tecnologia.

🎨 Visual e Experiência do Usuário
Estética: 2D Top-Down Retro (Pixel Art 16-bit).

Imersão: Resolução 4:3 centralizada com bordas pretas laterais, simulando a sensação de "entrar" em um console antigo.

Sistema de Skins: O personagem de Matheus evolui visualmente (muda de uniforme/roupa) conforme o progresso nas empresas e na faculdade.

Customização: O recrutador cria seu próprio personagem (avatar) ao entrar no jogo, podendo escolher visuais básicos que ficam salvos no banco de dados.

Ciclo de Tempo: Mecânica inspirada no jogo "Bully" — o tempo passa e o personagem deve retornar ao laboratório para descansar até as 03:00 AM, caso contrário, desmaia por exaustão.

🕹️ Interações e Mecânicas
Controles: Movimentação via setas do teclado ou WASD. Interação com objetos e NPCs via tecla [E] ou Espaço.

Diálogos: Sistema de chat estilo RPG clássico com portraits (fotos dos personagens em pixel) e efeito de digitação letra a letra.

UI Híbrida: O mundo é gerenciado pelo Phaser, mas janelas complexas (como a Torre de Contato e visualização de projetos) são modais modernos feitos em React e Tailwind CSS.

NPCs: Interações com membros da família (esposa, tia, sobrinho) que oferecem suporte e contexto sobre a vida de Matheus.

✨ Diferenciais e Easter Eggs
Os Gatos: No quarto, há um local dedicado aos dois gatos de Matheus, exibindo fotos reais e descrições dos "companheiros de código".

A Motinha: Um easter egg escondido que remete ao tempo de Matheus como motoboy, simbolizando o esforço e o "corre".

Rato de Academia: Halteres no cenário que permitem uma interação rápida sobre saúde e foco.

Torre de Contato: Uma estrutura visual no mapa com uma flag [!] que serve como call-to-action para LinkedIn, WhatsApp e GitHub.

Ranking e Feedback: Um sistema de ranking global para visitantes e um mural onde recrutadores podem deixar feedbacks que ficam salvos no MongoDB.

🛠️ Stack Técnica
FRONTEND:

React.js (Vite)

Phaser 3 (Engine de Jogo)

Tailwind CSS (UI e Modais)

BACKEND:

Node.js + Express.js

MongoDB Atlas (Persistência de dados, progresso e usuários)

DEPLOY E HOSPEDAGEM:

Frontend: Vercel

Backend: Render ou Railway

Banco de Dados: MongoDB Atlas Cloud

📂 Estrutura de Pastas
matheus-game-portfolio/
├── frontend/                # React + Phaser
│   ├── public/              # Tilesets e Áudios
│   ├── src/
│   │   ├── assets/          # Spritesheets e Fotos (Gatos/Projetos)
│   │   ├── components/      # UI React (Modais e HUD)
│   │   ├── game/            # Cérebro do Phaser (Scenes, Config, Physics)
│   │   └── App.jsx          # Integração React-Phaser
├── backend/                 # API Node.js
│   ├── src/
│   │   ├── models/          # Schemas (User, Stats, Feedback)
│   │   ├── routes/          # Endpoints de progresso e contato
│   │   └── server.js        # Configuração Express
└── README.md

Desenvolvido por Matheus Avila. Um projeto focado em demonstrar competência técnica Full Stack e criatividade no desenvolvimento de interfaces.