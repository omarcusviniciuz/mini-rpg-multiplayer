# ⚔️ Mini RPG Multiplayer — WebSocket

Jogo de batalha por turnos multiplayer em tempo real com WebSocket puro.

## Como rodar

### 1. Instale as dependências
```bash
npm install
```

### 2. Inicie o servidor
```bash
npm start
```

Você verá:
```
🎮 Mini RPG Multiplayer Server
   HTTP  → http://localhost:3000
   WS    → ws://localhost:3000
```

### 3. Jogue!
Abra **duas abas** (ou dois navegadores) em `http://localhost:3000`

- Em cada aba, coloque um nome diferente
- Use a **mesma sala** (ex: `sala1`) nos dois
- A batalha começa automaticamente quando 2 jogadores entram!

---

## Estrutura do projeto
```
mini-rpg-multiplayer/
├── server/
│   └── server.js      ← Servidor WebSocket + HTTP (Node.js)
├── client/
│   └── index.html     ← Cliente do jogo (HTML/CSS/JS puro)
├── package.json
└── README.md
```

---

## Mecânicas de jogo

| Ação     | Efeito |
|----------|--------|
| ⚔ Atacar  | 12–25 de dano. 20% de chance de crítico (×1.8x) |
| 🛡 Defender | Reduz o próximo dano recebido em 65% |
| 🔄 Revanche | Ambos devem pedir para reiniciar |

- HP inicial: **100 para cada jogador**
- Turnos alternados: jogador 1 → jogador 2 → ...
- Quem zerar o HP do oponente vence

---

## Eventos WebSocket transmitidos

| Tipo | Descrição |
|------|-----------|
| `CONNECTED` | Cliente conectou ao servidor |
| `JOINED` | Entrou em uma sala |
| `WAITING` | Aguardando oponente |
| `BATTLE_START` | Batalha iniciada com os dois fighters |
| `ACTION` | Ataque ou defesa executada (com damage, crit, blocked) |
| `GAME_OVER` | Fim de jogo com vencedor |
| `REMATCH_VOTE` | Um jogador pediu revanche |
| `CHAT` | Mensagem de chat entre jogadores |
| `PLAYER_LEFT` | Oponente desconectou |
| `SERVER_EVENT` | Eventos globais do servidor |
| `ERROR` | Erros (sala cheia, turno incorreto, etc.) |

---

## Requisitos
- Node.js v16+
- Apenas 1 dependência: `ws` (WebSocket library)
