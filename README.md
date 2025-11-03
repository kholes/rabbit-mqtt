🐇 RabbitMQ with Plugins (Management, MQTT, STOMP, Consistent Hash Exchange)

Repository ini berisi setup lengkap RabbitMQ menggunakan Docker Compose, dengan beberapa plugin tambahan yang sudah diaktifkan dan konfigurasi awal melalui definition.json.

🔧 Fitur

✅ rabbitmq_management — UI dashboard untuk manajemen RabbitMQ

✅ rabbitmq_management_agent — agen untuk API management

✅ rabbitmq_mqtt — dukungan protokol MQTT

✅ rabbitmq_stomp — dukungan protokol STOMP

✅ rabbitmq_consistent_hash_exchange — plugin untuk consistent hashing

✅ rabbitmq_web_mqtt — MQTT melalui WebSocket

🐳 Dijalankan sepenuhnya di dalam Docker menggunakan Docker Compose

⚙️ Konfigurasi otomatis pengguna, vhost, exchange, queue, dan binding melalui definition.json

🧱 Struktur Proyek
.
├── docker-compose.yml
├── rabbitmq
|    ├── Dockerfile
|    ├── definition.json
└── README.md

🚀 Menjalankan RabbitMQ
1. Clone repository
git clone https://github.com/kholes/rabbitmq-mqtt.git
cd rabbitmq-mqtt    

2. Build dan jalankan container
docker compose up -d --build

3. Akses Dashboard

Setelah container berjalan, buka browser dan akses:

http://localhost:15672


Default credentials:

Username: admin
Password: admin

🐳 File: docker-compose.yml
version: "3.9"

version: "3.9"
services:
  rabbitmq:
    restart: always
    build: 
      context: './rabbitmq'
    container_name: rabbitmq
    ports:
      - "5672:5672"   # AMQP
      - "15672:15672" # RabbitMQ Management
      - "1883:1883"   # MQTT TCP
      - "15675:15675" # MQTT over WebSocket
    environment:
      RABBITMQ_DEFAULT_USER: admin
      RABBITMQ_DEFAULT_PASS: 123admin456
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

🐋 File: Dockerfile
FROM rabbitmq:3.13-management-alpine

COPY ./rabbitmq.conf /etc/rabbitmq/rabbitmq.conf
COPY ./definitions.json /etc/rabbitmq/definitions.json
COPY ./enabled_plugins /etc/rabbitmq/enabled_plugins

EXPOSE 15672
RUN chmod 777 -R /etc/rabbitmq

📜 File: definition.json

Contoh konfigurasi bawaan untuk user, vhost, exchange, queue, dan binding:

{
  "users": [
    {
      "name": "admin",
      "password_hash": "yNLcPQn5h0h5YViWzKxiZZRz36bBOG46oA1x4K81mPk=", 
      "hashing_algorithm": "rabbit_password_hashing_sha256",
      "tags": "administrator"
    }
  ],
  "vhosts": [
    { "name": "/" }
  ],
  "permissions": [
    {
      "user": "admin",
      "vhost": "/",
      "configure": ".*",
      "write": ".*",
      "read": ".*"
    }
  ],
  "exchanges": [
    {
      "name": "x-hash-exchange",
      "vhost": "/",
      "type": "x-consistent-hash",
      "durable": true,
      "auto_delete": false,
      "internal": false,
      "arguments": {}
    }
  ],
  "queues": [
    {
      "name": "queue.hash.1",
      "vhost": "/",
      "durable": true,
      "auto_delete": false,
      "arguments": {}
    },
    {
      "name": "queue.hash.2",
      "vhost": "/",
      "durable": true,
      "auto_delete": false,
      "arguments": {}
    }
  ],
  "bindings": [
    {
      "source": "x-hash-exchange",
      "vhost": "/",
      "destination": "queue.hash.1",
      "destination_type": "queue",
      "routing_key": "1",
      "arguments": {}
    },
    {
      "source": "x-hash-exchange",
      "vhost": "/",
      "destination": "queue.hash.2",
      "destination_type": "queue",
      "routing_key": "2",
      "arguments": {}
    }
  ]
}


💡 Catatan:

Password disimpan dalam bentuk hash (gunakan perintah rabbitmqctl hash_password <password> untuk membuat hash baru).

File ini dapat disesuaikan untuk menambah lebih banyak queue, exchange, dan binding.

🧠 Tips Tambahan
Melihat daftar plugin aktif:
docker exec -it rabbitmq-server rabbitmq-plugins list -e

Melihat log:
docker logs -f rabbitmq-server

Menghapus semua data RabbitMQ:
docker compose down -v

📚 Referensi

RabbitMQ Official Docs

RabbitMQ Plugins

RabbitMQ Consistent Hash Exchange Plugin

RabbitMQ MQTT Plugin

🧩 Lisensi

MIT License © 2025

Apakah kamu ingin saya tambahkan contoh script producer & consumer sederhana (misalnya untuk x-consistent-hash exchange) di bagian bawah README juga? Itu bisa membantu pengujian langsung setelah container dijalankan.