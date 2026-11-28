# Railway Minecraft Java Survival SMP
# The itzg image downloads and runs Paper on container startup.
FROM itzg/minecraft-server:latest

ENV EULA=TRUE \
    TYPE=PAPER \
    VERSION=1.21.11 \
    MEMORY=2G \
    USE_AIKAR_FLAGS=true \
    ONLINE_MODE=TRUE \
    MODE=survival \
    DIFFICULTY=normal \
    MAX_PLAYERS=20 \
    VIEW_DISTANCE=8 \
    SIMULATION_DISTANCE=6 \
    PVP=TRUE \
    MOTD=Welcome_to_Our_Survival_SMP! \
    ENABLE_RCON=false

# In Railway, attach a persistent volume at /data.
# Minecraft listens on TCP port 25565 inside the container.
