# 🛠️ Self-Hosted Hytale Server (ARM64 / Docker)

This guide will help you set up a self-hosted Hytale server using Docker on ARM64 machines (like a Mac Mini M4).

⚠️ **Note:** The official Hytale downloader does **not work on ARM64**, so you’ll need to obtain the game files manually. The server itself **does work** on ARM64.

---

## 📂 Folder Structure

Your project should be organized as follows:

```
.
├── game_files        # Immutable game files (Assets.zip, Server/HytaleServer.jar, Server/HytaleServer.aot)
├── save_files        # Server data and working directory (CWD for the server)
├── machine-id        # Required for container encryption (mount to /etc)
└── compose.yml       # Docker Compose configuration
```

---

## ⚙️ Setup

### 1. Regenerate `machine-id`

For security, regenerate the machine ID before starting the server:

```bash
./regenerate_machine_id.sh
```

This ensures each container has a unique identity for encryption purposes.

---

### 2. Prepare Game Files

The Hytale downloader does not work on ARM64, so you must copy the game files manually from an existing installation.

For example, if Hytale is installed locally:

```bash
cp -r ~/.var/app/com.hypixel.HytaleLauncher/data/Hytale/install/release/package/game/latest/* game_files/
```

Alternatively, refer to the official Hytale server manual:
[Hytale Server Manual](https://support.hytale.com/hc/en-us/articles/45326769420827-Hytale-Server-Manual)

> **Important:** Place only **game files** in `game_files/`. Do not include server configuration files; those go in `save_files/`.

---

### 3. Start the Server Container

Launch the server using Docker Compose:

```bash
docker compose up -d
```

This will start the container in detached mode.

---

### 4. Attach to the Server

Find your container name:

```bash
docker container ls
```

Example output:

```
CONTAINER ID   IMAGE                   COMMAND                  CREATED         STATUS          PORTS                    NAMES
bc4344b4d2d1   eclipse-temurin:25-jre  "/__cacert_entrypoin…"   45 minutes ago  Up 45 minutes   0.0.0.0:5520->5520/udp   hytale-container-hytale-1
```

Attach to the container:

```bash
docker container attach hytale-container-hytale-1
```

---

### 5. Authenticate the Server

Run the following commands inside the container:

1. Login your server device:

```text
/auth login device
```

Follow the link provided and authorize the server using your Hytale account.

2. Enable persistent encrypted authentication:

```text
/auth persistence Encrypted
```

> To detach from the container without stopping it, press `Ctrl + P` then `Ctrl + Q`.

---

### 6. Enjoy Your Server

Your Hytale server is now running! Connect to it using your client or share the server details with friends. 🎮

---

## ⚡ Notes

* **Ports:** Default server UDP port is `5520`. Update your firewall or router as needed.
* **ARM64 Support:** Server works on ARM64, but downloader does **not**.
* **Security:** Always regenerate `machine-id` when deploying to a new machine.
* **Resources** Java is set to use max 10GB of RAM, this and others parameters need to be changed in compose.yml

# AI disclaimer
This README was rewriten using AI.