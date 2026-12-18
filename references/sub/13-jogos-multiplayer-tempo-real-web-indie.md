# Jogos Multiplayer em Tempo Real (Web, Mobile e Indie)

Aplique estas regras em jogos **multiplayer em tempo real leves e médios** (`.io`, arenas web/mobile de 2 a 50 jogadores, co-op de 2 a 8 jogadores, jogos de cartas/tabuleiro em tempo real e indies cross-platform). Combine com `12-jogos-casuais-turnos-e-economia.md` se houver loja/IAP/ranking/cloud save; para FPS competitivo 60+ Hz, Battle Royale 60 a 100 jogadores ou MMO, carregue `14-jogos-complexos-frotas-mmo-e-liveops.md`.

## 1. Sala Autoritativa com Tick Fixo e Estado Quente em RAM

- **Servidor autoritativo:** o cliente envia exclusivamente *inputs/intenções* com número de sequência (`seq`); o servidor sanitiza limites, executa o passo de simulação em `dt` fixo (`10 a 30 Hz`) e transmite deltas de estado.
- **Separação RAM vs. Banco:** mantenha o estado da partida ativa em RAM na instância da sala. Grave no banco apenas criação da partida, resultado final, ranking e recompensas.
- **Predição e interpolação:** no jogador local, aplique *client-side prediction* e reconcilie contra `lastProcessedSeq` recebido do servidor; nas entidades remotas, interpole suavemente entre os dois últimos snapshots recebidos.

```ts
// Passo fixo autoritativo (20 Hz) com sanitização de input
const DT = 1 / 20;

function applyMove(state: RoomState, playerId: string, input: { seq: number; dx: number; dy: number }) {
  const p = state.players.get(playerId);
  if (!p || !Number.isSafeInteger(input.seq) || input.seq <= p.lastProcessedSeq) return;
  let dx = Math.max(-1, Math.min(1, Number(input.dx) || 0));
  let dy = Math.max(-1, Math.min(1, Number(input.dy) || 0));
  const len = Math.hypot(dx, dy);
  if (len > 1) { dx /= len; dy /= len; }
  p.x = clamp(p.x + dx * p.speed * DT, 0, state.mapWidth);
  p.y = clamp(p.y + dy * p.speed * DT, 0, state.mapHeight);
  p.lastProcessedSeq = input.seq;
}
```

## 2. Plataformas e Frameworks Recomendados

- **Colyseus (v0.18+, Node/TS):** padrão para jogos web/.io/indie em TypeScript. Oferece salas autoritativas (`setSimulationInterval`), delta binário via `@colyseus/schema`, inferência tipada ponta a ponta (`new Client<typeof server>()`), reconexão nativa (`await this.allowReconnection(client, 30)`), scaffolding não interativo (`create-colyseus-app --netcode fixed`) e testes em memória com `@colyseus/testing`. Consulte `docs.colyseus.io/llms.txt` e evite APIs legadas pré-0.18 (`colyseus.js`, `Room<MyState>`). Escale horizontalmente acima de 1 processo Node com `@colyseus/redis-presence` e `@colyseus/redis-driver`.
- **Cloudflare Durable Objects:** 1 Durable Object por sala de jogo no edge, sem cluster de servidores nem Redis. Use **WebSocket Hibernation API** (`ctx.acceptWebSocket` + `ws.serializeAttachment`) para não pagar duração ociosa em lobbies, SQLite embarcado para checkpoints/replays e `Alarms API` para encerrar salas vazias.
- **Nakama (Heroic Labs, Apache 2.0) e Talo (MIT):** Nakama roda em Go (módulos em Go/TS/Lua) com auth, matchmaking, partidas autoritativas, leaderboards, clãs e chat (self-host grátis ou Heroic Cloud). Talo é a opção MIT mais enxuta para indies (contas, saves, leaderboards e networking leve).
- **Suítes de Ecossistema:** **Epic Online Services (EOS)** (lobbies, matchmaking, voz e crossplay grátis em qualquer loja/engine), **Unity Gaming Services (UGS)** (Lobby/Relay/Matchmaking nativo Unity), **PlayFab** (Microsoft/Azure) e **Photon** (Fusion/Quantum/PUN cobrado por CCU).

## 3. Transporte Web de Baixa Latência (Além de WebSocket)

- **WebSocket:** suficiente para jogos de até 20 Hz, cartas em tempo real, co-op leve e `.io` tolerantes a jitter.
- **WebRTC DataChannels (`ordered: false, maxRetransmits: 0`):** elimina *head-of-line blocking* do TCP em jogos de ação rápida no navegador/mobile. Exige servidor de sinalização (WebSocket para SDP/ICE) + STUN + **TURN obrigatório** (Cloudflare TURN ou `coturn`), pois 15% a 25% das redes móveis/CGNAT bloqueiam P2P direto. Em jogos competitivos, use arquitetura cliente-servidor sobre WebRTC (`pion/webrtc` em Go ou `node-datachannel`) para não confiar autoridade a um jogador host.
- **WebTransport (HTTP/3 / QUIC):** combina datagramas não confiáveis (sem HoL blocking) e streams confiáveis na mesma conexão TLS 1.3. Sempre implemente fallback automático para WebSocket quando o navegador ou firewall corporativo bloquear UDP/443.

## 4. Reconexão, Matchmaking Glicko-2 e Controle de Custo

- **Reconexão com *Grace Period*:** emita `reconnect_token` curto vinculado a `(room_id, player_id)`. Mantenha a vaga por 15 a 60s (congelando o personagem ou delegando a um bot); ao reconectar, envie snapshot completo do estado antes de retomar os deltas.
- **Matchmaking com Glicko-2:** prefira Glicko-2 sobre Elo puro (`rating r`, incerteza `RD` e volatilidade `sigma`) para calibrar contas novas rapidamente e aumentar `RD` em jogadores inativos.
- **Expansão progressiva de fila:** `0 a 10s`: busca `±50` rating na mesma região; `10 a 25s`: `±150`; `25 a 40s`: `±350` ou região vizinha com ping aceitável; `> 40s` (em jogos casuais/.io): preenche vagas com bots para evitar abandono.
- **Higiene de custo/CCU:** em multiplayer em tempo real, o custo de hosting de salas domina a fatura. Encerre salas vazias automaticamente, limite taxa de mensagens por cliente e valide em testes automatizados com 2+ clientes reais conectados simultaneamente.

## Checklist Mínimo

- [ ] Simulação autoritativa em tick fixo no servidor validando `input.seq` monotônico e vetor normalizado (`Math.hypot`).
- [ ] Reconexão com janela de graça (`allowReconnection`/token) e encerramento limpo de salas vazias.
- [ ] Rate limit de mensagens por socket e fallback TURN/WebSocket configurado para redes restritas.
