# Jogos Complexos: Frotas Dedicadas, FPS, Battle Royale, MMO e LiveOps

Aplique estas regras apenas em **frotas de servidores dedicados**, **FPS competitivo (5v5, 60 a 128 Hz)**, **Battle Royale (60 a 100 jogadores)**, **MMO / mundo persistente com zonas** ou **Live-Service F2P de grande escala**. Para jogos casuais ou multiplayer médio, use `12` e/ou `13`.

## 1. Orquestração de Frotas Dedicadas e Matchmaking

Servidores dedicados de jogo (DGS) são processos *stateful* de longa duração (15 a 45 min). Nunca use HPA padrão do Kubernetes para escalar DGS, pois o scale-down derruba partidas ativas.

- **Agones (Kubernetes):** encapsula cada DGS com sidecar SDK (`Ready`, `Allocate`, `Health`, `Shutdown`). Pods no estado `Allocated` recebem `eviction.safe: Never` para o Cluster Autoscaler nunca encerrar partidas em andamento. Use `scheduling: Packed` (bin-packing) para concentrar partidas nos mesmos nós e esvaziar nós antigos para desligamento.
- **Open Match (ou fluxo equivalente):** separe pareamento de alocação em 4 etapas: (1) Frontend mede latência real via *ping beacons* por região e cria **Ticket** (MMR, party, pings, timestamp); (2) Match Function executa a cada 1 a 5s com relaxamento progressivo de MMR/ping e suporte a **Backfill**; (3) Evaluator resolve colisões entre propostas; (4) Director aloca DGS e emite token assinado curto (30 a 60s) com `match_id`, `player_id` e `team_id`.
- **Plataformas de frota:** **Agones** (self-host em K8s/bare metal, máximo controle), **Hathora** (containers serverless cobrados por segundo), **Edgegap** (arbitragem em centenas de PoPs pela menor latência do lobby), **Rivet** (open-source com frotas + lobbies) e **AWS GameLift** (EC2/Containers + FleetIQ + FlexMatch).
- **FinOps e Deploy sem Downtime:** mantenha imagem Linux headless enxuta (< 300 MB), dimensione warm pool (`Ready`) pela taxa de entrada de lobbies e faça **Graceful Drain** roteando novas partidas apenas para a `build_version` nova enquanto partidas antigas encerram naturalmente (`terminationGracePeriodSeconds >= 3600`). Em alto CCU, rode a base 24/7 em bare metal (banda inclusa) e absorva picos em cloud elástica para cortar custo de egress.

## 2. Transporte UDP, Netcode Avançado, Lag Compensation e AOI

- **Por que evitar TCP/WebSocket em FPS/BR:** perda de 1 pacote trava toda a fila no kernel (*head-of-line blocking*), causando congelamentos de 100 a 300ms em 60 Hz. Use **UDP customizado** (**ENet**, **LiteNetLib**, **Valve GameNetworkingSockets** ou **Quinn/QUIC**) com criptografia DTLS/AEAD, cookie handshake stateless anti-flood e teto rígido de **MTU <= 1200 bytes** (evita fragmentação IP).
- **Separação de canais:** *Unreliable Sequenced* para snapshots/inputs (descarta atrasados), *Reliable Ordered* para eventos críticos (morte, troca de round, compra) e *Unreliable Unsequenced* para efeitos efêmeros. Envie os últimos 3 inputs em cada pacote UDP para mascarar perda sem retransmissão.
- **Lag Compensation (Rewind de Hitboxes com Teto):** mantenha ring buffer de 250ms de poses/hitboxes no servidor. Ao validar disparo `hitscan`, rebobine para `clientViewTick` aplicando **teto rígido de 150ms a 200ms** (impede jogadores com 350ms de ping de matar alvos já atrás de cobertura) e valide raycast contra a malha de colisão do mapa.
- **Área of Interest (AOI) e Compressão:** particione o mapa em **Spatial Hash Grid** ou **Quadtree** para evitar envio $O(N^2)$ em 60 a 100 jogadores. Escale frequência por distância/visibilidade (30 Hz perto, 5 a 10 Hz longe, *dormancy* fora do raio), comprima deltas contra o último `ackTick` de cada cliente e quantize coordenadas/ângulos para manter 4 a 12 KB/s por jogador.

## 3. Arquitetura MMO e Mundo Persistente

- **Sharding, Layers e Instâncias:** separe universos em *Realms/Shards* (5k a 15k CCU), use *Dynamic Layering* em zonas lotadas (150 a 300 jogadores/layer movendo parties juntas) e isole dungeons/raids em instâncias efêmeras.
- **Zone Servers e Entity Handoff:** mantenha faixa de borda (*ghost zone*) com histerese (ex.: 20m dentro da Zona B) para evitar ping-pong. Um **Connection Gateway** stateful mantém o socket do cliente e redireciona pacotes da Zona A para a Zona B após serialização e `ACK` com incremento de `session_epoch`, sem desconectar o jogador.
- **Persistência Write-Behind e 3 Barreiras Anti-Duping:** faça batch flush em background (30 a 60s) para posição/XP, mas exija **Write-Through ACID síncrono** para trades, Auction House, IAP e drops raros. Bloqueie duplicação de itens com: (1) `item_instance_id` UUID como `PRIMARY KEY` global; (2) **Fencing Token (`session_epoch`)** em todo `UPDATE` para descartar flushes atrasados de servidores travados; (3) transação ACID única de troca com `SELECT ... ORDER BY character_id FOR UPDATE` (evita deadlock).

## 4. LiveOps F2P, Anti-Cheat em 2 Camadas, Voz e UGC

- **Gacha/Loot Server-Side:** use apenas CSPRNG (`crypto.randomInt`, `crypto/rand`, `OsRng`), atualize o **pity counter** atomicamente na mesma transação do débito e grave log imutável (`gacha_audit_log`) para conformidade regulatória.
- **Battle Pass e Anti-Inflação:** controle temporadas via Remote Config assinado em CDN, garanta `UNIQUE(user_id, season_id, tier, track)` no resgate, balanceie *faucets* com *gold sinks* (taxa de Auction House, craft/reparo) e mantenha **kill switches** para pausar trades/leilões em segundos diante de exploits.
- **Anti-Cheat em 2 camadas:** (1) servidor válida velocidade/teleporte com *leaky bucket*, cadência de tiro, raycast de parede e AOI por oclusão (*fog-of-war* anti-wallhack), com telemetria assíncrona alimentando **ban waves** atrasadas; (2) em FPS/BR competitivos no PC, integre **Easy Anti-Cheat (EOS)** ou **BattlEye** exigindo heartbeat autenticado no DGS.
- **Voz, Social e UGC:** delegue voz a **EOS Voice**, **Vivox** ou **LiveKit** (backend apenas emite tokens curtos de canal e aplica mute). Rode presença/amigos/clãs fora dos Zone Servers. Para mods/UGC (**mod.io**, **Steam Workshop**), nunca execute código nativo arbitrário no servidor; aceite apenas assets validados por schema/SHA-256 ou scripts em sandbox WASM/Lua com teto rígido de CPU/RAM por tick.

## Checklist Mínimo

- [ ] Pods `Allocated` protegidos com `eviction.safe: Never`, graceful drain por `build_version` e `MTU <= 1200` no UDP.
- [ ] Lag compensation com teto rígido (150ms a 200ms) e AOI espacial evitando broadcast $O(N^2)$.
- [ ] Trades, drops raros e Gacha em Write-Through ACID com `session_epoch`, `FOR UPDATE` ordenado e CSPRNG no servidor.
