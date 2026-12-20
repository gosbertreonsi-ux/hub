# hub

## Architecture and flow

```mermaid
flowchart LR
N0["Client"] --> N1["Express API"] --> N2["DB module and upload storage"]
```

## Actual selected project structure

```text
hub/
src/{App.tsx,assets/,components/,context/,data/,index.css,main.tsx,server/,services/,types/}
server.ts
data/
uploads/
docker/
Dockerfile
docker-compose.yml
.env.example
bun.lock
package.json
index.html
metadata.json
tsconfig.json
vite.config.ts
README.md
```

Braces group actual siblings; unexpanded directories omitted.

## Engineering findings

Routes include posts, users, auth, uploads, payment and database export. Review authorization especially export/delete routes, unrestricted CORS, 100 MB body limits, upload validation and payment sandbox. Inspect tracked data/uploads without exposing personal data.

## Local verification

Use compatible maintained Node.js and isolated test data.

```powershell
npm.cmd install
npm.cmd run lint
npm.cmd run build
```

Review security findings before startup or deployment. No verified public URL. Genuine screenshots and runtime verification pending; no application changes made.
