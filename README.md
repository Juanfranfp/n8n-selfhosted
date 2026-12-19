# n8n self-hosted · Docker + Caddy

Mi setup para tener **n8n** autoalojado en una VPS Linux, con **HTTPS automático** gracias a Caddy (certificados de Let's Encrypt sin configurar nada a mano).

```
Internet ──► :443 Caddy (HTTPS) ──► n8n:5678 (red interna de Docker)
```

## 🧱 Qué incluye

| Archivo | Para qué |
|---|---|
| `docker-compose.yml` | Levanta n8n + Caddy en una red interna. n8n no expone puertos al exterior |
| `Caddyfile` | Proxy inverso con HTTPS automático |
| `env.example` | Plantilla de variables (dominio, zona horaria, clave de cifrado) |

## ✅ Requisitos

- VPS con Linux (yo uso Ubuntu) y Docker + Docker Compose
- Un dominio o subdominio apuntando a la IP de la VPS (vale uno gratis de DuckDNS)
- Puertos **80** y **443** abiertos en el cortafuegos (ufw y el del proveedor)

## 🚀 Puesta en marcha

```bash
git clone https://github.com/Juanfranfp/n8n-selfhosted.git
cd n8n-selfhosted
cp env.example .env
nano .env          # pon tu dominio y genera la clave con: openssl rand -hex 32
docker compose up -d
```

Abre `https://tu-dominio` y crea el usuario administrador.

## 🔒 Seguridad

- Cortafuegos con solo lo necesario abierto:
  ```bash
  sudo ufw allow OpenSSH
  sudo ufw allow 80/tcp
  sudo ufw allow 443/tcp
  sudo ufw enable
  ```
- Acceso SSH con clave y usuario propio, sin entrar como `root`.
- El `.env` nunca se sube al repo.
- Guarda una copia de `N8N_ENCRYPTION_KEY`: sin ella no se pueden descifrar las credenciales.

## 🔄 Actualizar n8n

```bash
docker compose pull
docker compose up -d
```

## 💾 Copia de seguridad

```bash
docker run --rm -v n8n-selfhosted_n8n_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/n8n-backup-$(date +%F).tar.gz -C /data .
```

---

Hecho por [Juanfranfp](https://github.com/Juanfranfp) · estudiante de ASIR
