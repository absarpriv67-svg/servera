# Survival SMP — Railway deployment files

Configured for **Minecraft Java 1.21.11**, Paper server software, Survival mode.

## Files
- `Dockerfile` — tells Railway how to build the server container.
- `plugins/README.txt` — explains where to add plugins after the first boot.

## Deploy to Railway

1. Extract this ZIP on your computer.
2. Open https://railway.com/new and create a project.
3. Choose **Deploy from GitHub repo**. Railway deploys from a GitHub repository, so first create a new GitHub repository and upload the contents of this extracted folder (not the ZIP itself).
4. In Railway, select **Deploy from GitHub Repo** and choose that repository.
5. Open the service's **Settings → Volumes** and add a volume mounted at exactly `/data`. This is essential: it preserves the world and server files when the service restarts or redeploys.
6. Open **Settings → Networking → TCP Proxy** and expose internal port `25565`. Railway will generate a public hostname and port.
7. Open the **Deployments** view and wait for the deployment to become active. Check the logs for the Paper server startup message.
8. Give friends the TCP proxy address in the form `hostname:port` (use the exact domain and port Railway generates). In Minecraft Java, go to Multiplayer → Add Server.

## Important settings already in the Dockerfile

- Minecraft version: `1.21.11`
- Server software: Paper
- Game mode: Survival
- Difficulty: Normal
- PvP: Enabled
- Maximum players: 20
- View distance: 8 chunks
- Simulation distance: 6 chunks
- Memory request: 2 GB

## Railway resource notes

This configuration requests 2 GB of Java memory. Your Railway plan must have enough RAM and usage allowance for the server. Railway is usage-based; check the current plan and usage page before inviting players. A free/trial allowance may not be enough for an always-on server.

## Adding plugins

This is a clean SMP starter; no third-party plugins are preinstalled. After the first successful boot, use a file manager/template or a safe deployment workflow to put compatible `.jar` plugin files in `/data/plugins`, then restart the service. Only install plugins explicitly compatible with Paper 1.21.11, and download them from trusted project pages.

## Important

- This is for **Minecraft Java Edition**, not Bedrock Edition.
- Do not remove the `/data` volume or you can lose the world.
- Keep `ONLINE_MODE=TRUE` to require authenticated Minecraft accounts.
- Back up your world before changing server versions. Moving a world to a newer version may prevent opening it on an older version.
- Paper 1.21.11 is an older release by November 2026. This project pins the exact version you requested rather than silently upgrading it.
