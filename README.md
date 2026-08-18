# BaiacuImpostor

[![Java](https://img.shields.io/badge/Java-21%20LTS-ED8B00?style=flat&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.3-6DB33F?style=flat&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![WebSocket](https://img.shields.io/badge/WebSockets-STOMP%20%2F%20SockJS-010101?style=flat&logo=socketdotio&logoColor=white)](https://stomp.github.io/)
[![Frontend](https://img.shields.io/badge/Frontend-Vanilla%20JS%20%2F%20HTML5%20%2F%20CSS3-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/)
[![Cloud Deployment](https://img.shields.io/badge/Deploy-Render%20Cloud-46E3B7?style=flat&logo=render&logoColor=black)](https://render.com)

> Plataforma web multiplayer em tempo real de dedução social e vocabulário inspirada em *Undercover / Spyfall*, projetada para grupos de amigos jogarem no navegador (desktop e dispositivos móveis) em integração com chamadas de voz.

🎮 **Acesse a aplicação em produção:** [https://baiacu-impostor.onrender.com](https://baiacu-impostor.onrender.com)

---

## Sumário Executivo

**BaiacuImpostor** é um jogo online multijogador em tempo real onde a maioria dos jogadores recebe uma palavra secreta em comum (Civis), enquanto um jogador selecionado aleatoriamente recebe uma palavra similar ou nenhuma palavra (o Baiacu Impostor). 

O sistema foi arquitetado com foco em:
- **Latência Mínima:** Comunicação full-duplex bidirecional orientada a eventos com WebSockets (protocolo STOMP e fallback SockJS).
- **Segurança Anti-Trapaça (Anti-Cheat):** Payloads individuais mascarados em nível de servidor para prevenir vazamento de informações por inspeção de tráfego de rede (*DevTools Network Tab*).
- **Leveza e Performance Frontend:** Interface construída em JavaScript puro (Vanilla JS), sem dependências pesadas de frameworks, garantindo renderização instantânea e suporte fluido em smartphones e navegadores móveis.
- **Áudio Sintetizado Nativo:** Uso da Web Audio API para reprodução de efeitos sonoros sintetizados via código, dispensando o download de assets de áudio externos.

---

## Dinâmica e Regras do Jogo

O Host cria a sala com um código alfanumérico único de 4 letras e define os parâmetros da partida:

```
                               ┌────────────────────────┐
                               │     LOBBY DA SALA      │
                               │  Configuração do Host  │
                               └───────────┬────────────┘
                                           │
                                           ▼
                               ┌────────────────────────┐
                               │     FASE DE PISTAS     │
                               │ Rodada por turnos (s)  │
                               └───────────┬────────────┘
                                           │
                                           ▼
                               ┌────────────────────────┐
                               │    FASE DE VOTAÇÃO     │
                               │  Tempo fixo de 30 seg  │
                               └─────┬────────────┬─────┘
                                     │            │
                         (Empate de Votos)   (Mais Votado)
                                     │            │
                                     ▼            ▼
                   ┌───────────────────┐    ┌────────────────────┐
                   │   MORTE SÚBITA    │    │  APURAÇÃO FINAL    │
                   │ Desempate (20 seg)│    │ Impostor vs Civis  │
                   └───────────────────┘    └────────────────────┘
```

### Modos de Jogo

| Modo | Descrição | Comportamento do Impostor |
| :--- | :--- | :--- |
| **Infiltrado Cego** *(Padrão)* | Papéis ocultos para todos. Civis recebem a palavra A e o Impostor recebe a palavra B. | Ninguém sabe quem é o impostor, nem ele mesmo. |
| **Impostor Consciente** | O papel de cada um é revelado em tela. Civis recebem a palavra principal e o Impostor recebe a palavra similar. | Sabe que é o impostor e usa a palavra parecida para orientar seu blefe. |
| **Hardcore (No Escuro)** | O papel é revelado. Civis recebem a palavra e o Impostor não recebe palavra alguma (`???`). | Sabe que é o impostor e precisa deduzir o tema às cegas ouvindo os civis. |

### Ciclo de Eliminação Progressiva e Votação

1. **Fase de Pistas (Turn-based Clues):** Cada jogador vivo possui um cronômetro individual para digitar sua pista no chat em tempo real.
2. **Fase Exclusiva de Votação (30s):** Após todos os jogadores vivos digitarem suas pistas, a partida transiciona automaticamente para a tela de votação. Se todos votarem antes do tempo limite, a apuração é antecipada imediatamente.
3. **Morte Súbita (Desempate):** Em caso de empate entre os mais votados, abre-se uma tela exclusiva de desempate (20s) contendo estritamente os candidatos empatados.
4. **Eliminação:** Caso um Civil inocente seja eliminado e ainda restem 3 ou mais jogadores vivos, o sistema exibe uma contagem regressiva intermediária de 5 segundos e inicia uma nova rodada de pistas entre os sobreviventes. Jogadores eliminados permanecem na sala como espectadores.
5. **Condições de Vitória:**
   - **Vitória dos Civis:** O Baiacu Impostor é descoberto e eliminado na votação.
   - **Vitória do Impostor:** Restam apenas 2 jogadores vivos (1 Civil + 1 Impostor) ou o tempo geral da partida se esgota.

---

## Arquitetura de Software

O backend foi estruturado em camadas no ecossistema Spring Boot 3 com Java 21, aplicando princípios de alta coesão, imutabilidade e separação de responsabilidades.

```mermaid
flowchart TD
    subgraph Frontend["Frontend Client (Navegadores Mobile / Desktop)"]
        UI[UI Responsiva Vanilla JS]
        STOMPClient[STOMP.js + SockJS Client]
        WebAudio[Web Audio API Engine]
    end

    subgraph Backend["Backend Server (Java 21 / Spring Boot 3)"]
        WSEndpoint["WebSocket STOMP Broker (/ws, /app, /topic)"]
        Controller["GameWebSocketController (@Controller, @Scheduled)"]
        RoomService["RoomService (State Machine & Logic)"]
        WordBankService["WordBankService (Dataset Manager)"]
        Domain["Domain Models & Records (GameRoom, Player, WordPair)"]
    end

    UI <--> STOMPClient
    STOMPClient <== "WebSockets Full-Duplex (JSON)" ==> WSEndpoint
    WSEndpoint --> Controller
    Controller --> RoomService
    RoomService --> WordBankService
    RoomService --> Domain
    Controller -. "Mensagens Mascaradas por Jogador" .-> UI
```

### Arquitetura de Segurança Anti-Cheat

Em jogos de dedução social para navegadores, a maior vulnerabilidade é a transmissão inadvertida de dados secretos para clientes que deveriam desconhecê-los.

No **BaiacuImpostor**:
- O servidor **nunca** realiza *broadcast* aberto com o estado interno do jogo durante a partida.
- O endpoint de WebSocket gera DTOs personalizados (`PlayerViewDto`) para cada jogador conectado.
- O campo de papel (`role`) e a palavra do impostor/civis de terceiros são filtrados no servidor antes do envio para as filas privadas (`/topic/player/{playerId}`).
- A revelação global ocorre unicamente no estado final de encerramento (`RoomState.REVEALED`).

---

## Stack Tecnológica

### Backend
- **Linguagem:** Java 21 LTS (Records, Pattern Matching, Sealed Interfaces, Virtual Threads ready)
- **Framework:** Spring Boot 3.3.3 (`spring-boot-starter-web`, `spring-boot-starter-websocket`)
- **Mensageria:** STOMP Protocol sobre WebSockets com fallback SockJS
- **Serialização:** Jackson JSON
- **Build & CI/CD:** Apache Maven 3.9+
- **Testes:** JUnit 5, Mockito

### Frontend
- **Linguagem:** JavaScript Vanilla (ES6+)
- **Estrutura & Estilo:** HTML5 Semântico, CSS3 com variáveis nativas (Tema Claro / Tema Escuro)
- **Conectividade:** SockJS Client + STOMP.js
- **Multimídia:** Web Audio API (Síntese sonora sem assets externos) e Vibration API

---

## Autor

Desenvolvido por **Lucas Araújo**  
- **GitHub:** [@lucasaraujoszz](https://github.com/lucasaraujoszz)  
- **Aplicação Online:** [https://baiacu-impostor.onrender.com](https://baiacu-impostor.onrender.com)

---

## Licença e Direitos Autorais

© 2026 Lucas Araújo. Todos os direitos reservados.  
Este repositório destina-se a fins de documentação técnica, showcase e portfólio. O código-fonte proprietário do backend e infraestrutura é mantido em repositório privado sob controle do autor.
