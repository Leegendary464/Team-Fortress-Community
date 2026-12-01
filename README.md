# Team Fortress Community — starter prototype

This is an early browser-based 3D multiplayer arena prototype. It includes:
- A small original 3D training-yard map
- WASD movement and mouse-look
- Create-room / join-room flow with a six-character code
- Basic peer-to-peer player position sharing using PeerJS

## Run it locally

1. Install Node.js (LTS).
2. Unzip this folder.
3. Open a terminal in the project folder.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local URL Vite prints (usually `http://localhost:5173`).

## Test multiplayer

For a quick test, open the local URL in two separate browser windows. Create a room in one, then enter its six-character code in the other.

For friends on different devices/networks, deploy the built site to a static host such as Netlify or Vercel. PeerJS's public broker is used for signaling in this prototype; it is not a production game server. Peer-to-peer connections may fail on some networks, and this prototype does not yet have authoritative game logic, matchmaking, accounts, anti-cheat, weapons, or class selection.

## Important next steps

- Add a proper authoritative multiplayer server (for example, Node.js + WebSocket).
- Add original character models, animations, sound, and map art.
- Add class selection, health, teams, and game rules.
- Use original names and assets; this is an unofficial fan project and is not affiliated with Valve or Team Fortress 2.