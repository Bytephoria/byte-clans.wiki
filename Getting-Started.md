# Getting Started

This guide will help you get ByteClans up and running on your server.

---

## Requirements

- Java 21+
- Paper 1.19+
- PlaceholderAPI (optional)

---

## Installation

1. Download the latest **ByteClans** release from the [releases page](https://github.com/Bytephoria/byte-clans/releases).
2. Place the JAR inside your server's `plugins/` folder.
3. Start your Paper server — the following files will be generated automatically:
   - `plugins/ByteClans/config.yml`
   - `plugins/ByteClans/messages.yml`
   - `plugins/ByteClans/roles.yml`
4. Stop the server.
5. Configure the files to your liking.
6. Start the server again.

---

## Configuration Files

| File | Description |
|------|-------------|
| `config.yml` | Storage, clan defaults, chat format and invitation settings |
| `messages.yml` | All messages sent to players |
| `roles.yml` | Role definitions — names, priorities and permissions |

---

## Storage

By default, ByteClans uses **H2** — an embedded database that requires no external setup.  
No additional configuration is needed to get started.

If you want to use an external database, change the `storage.type` in `config.yml`:
```yaml
storage:
  type: H2 # H2, MYSQL
```

For MySQL, fill in the credentials:
```yaml
storage:
  credentials:
    host: localhost
    port: 3306
    database: "byteclans"
    username: "root"
    password: "yourpassword"
```

---

## First Steps

Once the server is running, players can start using ByteClans right away:
```
/clan create <name>     — create a new clan
/clan invite send <player>  — invite a player
/clan invite accept     — accept an invite
```

For a full list of commands, see the [Commands & Permissions](Commands-&-Permissions) page.

---

> If you need help, feel free to join our [Discord](https://discord.com/invite/3K9yrZQRmS).