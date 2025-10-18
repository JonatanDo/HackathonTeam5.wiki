```
version: "3.9"
networks:
  backend:
  frontend:
services:
  qdrant:
    image: qdrant/qdrant:latest
    networks:
      - backend
    volumes:
      - ./qdrant_storage:/qdrant/storage
    expose:
      - "6333"
#    ports:
#      - "6333:6333"
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:6333/ || exit 0"]
  nginx:
    image: nginx:latest
    container_name: nginx
    networks:
      - backend
      - frontend
    ports:
      - "6335:6335"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./nginx/certs:/etc/nginx/certs
    depends_on:
      - qdrant
  app:
    build: .
    environment:
      - QDRANT_URL=https://nginx:6335
      - OPENAI_API_KEY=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
      - OPENAI_CHAT_MODEL=gpt-4o-mini
      - OPENAI_EMBED_MODEL=text-embedding-3-small
      - N2YO_API_KEY=767994-SGT965-5RWW2C-5L5O
      - MAX_UPLOAD_MB=50  
    networks:
      - frontend
    depends_on:
      - nginx
      #qdrant:
       # condition: service_healthy
  caddy:
    image: caddy:2
    networks:
      - frontend
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./caddy_data:/data
      - ./caddy_config:/config
    depends_on:
      - app
```

```
server {
    listen 6333;
    server_name team-05.hackathonasaservice.space;

    return 301 https://$host$request_uri;
}

server {
    listen 6335 ssl;
    server_name team-05.hackathonasaservice.space;

    ssl_certificate /etc/nginx/certs/team-05service-cert.pem;
    ssl_certificate_key /etc/nginx/certs/team-05service-key.pem;

    location / {
        proxy_pass http://qdrant:6333;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```
team-05@prod-vm-team-05:~/rag$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ./nginx/certs/team-05service-key.pem -out ./nginx/certs/team-05service-cert.pem
..........+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*....+....+...+..+......+.......+..+....+..+.......+.....+......+.+......+..+......+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*...+...............+..........+..+.+........+.+.........+............+..+................+..+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
.........+...+.......+...+.....+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*.....+.................+...+......+.+......+...+..+...+.+......+........+.......+..+.......+.....+.+.....+....+...+......+.........+......+...............+.....+.+...+.....+......+......+.+..+.+......+........+..........+..+......+.........+....+............+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*..+.........+.......+.....+...+.+...+..+...+......+.+.....+......+.......+..+...............+................+...............+..............+.+.....+............+.......+......+...+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:ES
State or Province Name (full name) [Some-State]:Madrid
Locality Name (eg, city) []:Madrid
Organization Name (eg, company) [Internet Widgits Pty Ltd]:Having Fun Ltd
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:team-05.hackathonasaservice.space
Email Address []:

```

```
passphrase:
cryptsetup-pass

team-05@prod-vm-team-05:~/rag$ fallocate -l 2G qdrant_storage.img
team-05@prod-vm-team-05:~/rag$ sudo cryptsetup luksFormat qdrant_storage.img

WARNING!
========
This will overwrite data on qdrant_storage.img irrevocably.

Are you sure? (Type 'yes' in capital letters): YES
Enter passphrase for qdrant_storage.img: 
Verify passphrase: 
team-05@prod-vm-team-05:~/rag$ sudo cryptsetup open qdrant_data/
.deleted/        aliases/         collections/     raft_state.json  
team-05@prod-vm-team-05:~/rag$ sudo cryptsetup open qdrant_
qdrant_data/        qdrant_storage.img  
team-05@prod-vm-team-05:~/rag$ sudo cryptsetup open qdrant_storage.img 
Command requires device and mapped name as arguments.
team-05@prod-vm-team-05:~/rag$ sudo cryptsetup open qdrant_storage.img qdrant_storage_enc
Enter passphrase for qdrant_storage.img: 
team-05@prod-vm-team-05:~/rag$ sudo mkfs.ext4 /dev/mapper/qdrant_storage_enc
mke2fs 1.47.0 (5-Feb-2023)
Creating filesystem with 520192 4k blocks and 130048 inodes
Filesystem UUID: 785d0200-124b-4346-9d61-197415f3f939
Superblock backups stored on blocks: 
        32768, 98304, 163840, 229376, 294912

Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (8192 blocks): done
Writing superblocks and filesystem accounting information: done 

team-05@prod-vm-team-05:~/rag$ sudo mkdir -p /mnt/qdrant_storage
team-05@prod-vm-team-05:~/rag$ sudo mount /dev/mapper/qdrant_storage_enc /mnt/qdrant_storage
team-05@prod-vm-team-05:~/rag$ sudo cp -r qdrant_data/* /mnt/qdrant_storage/
```

```

# ecnrypt / decrypt script - eearly draft but working
#!/bin/bash
set -e

# Paths
IMAGE="qdrant_storage.img"
MAPPER_NAME="qdrant_storage_enc"
MOUNT_POINT="/mnt/qdrant_storage"

# --- Step 1: Decrypt ---
echo "Decrypting storage..."sleep
sudo cryptsetup open "$IMAGE" "$MAPPER_NAME"

# --- Step 2: Mount ---
sudo mkdir -p "$MOUNT_POINT"
sudo mount /dev/mapper/"$MAPPER_NAME" "$MOUNT_POINT"

# --- Step 3: Run Docker Compose ---
# Make sure your docker-compose.yml uses $MOUNT_POINT as a volume
docker compose up -d

# Wait for user to stop the compose stack
echo "Docker Compose running. Press Ctrl+C to shutdown..."
trap "echo 'Stopping Docker Compose...'; docker compose down; exit" INT

# Keep script alive until Ctrl+C
while true; do sleep 1; done

# --- Step 4: Cleanup on exit ---
echo "Unmounting encrypted folder..."
sudo umount "$MOUNT_POINT"
sudo cryptsetup close "$MAPPER_NAME"

echo "Done. Storage is encrypted again."
```