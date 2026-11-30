# Exercise 2.11: Containerized self-hosted monitoring stack

## What I did

I set up a small self-hosted stack with Docker Compose:

- **Uptime Kuma**: a monitoring dashboard that checks whether services are up.
- **WordPress**: a website to be monitored.
- **MySQL**: the database WordPress needs.

Everything runs in containers, so the whole environment starts with one command and can be removed just as easily. Kuma watches WordPress, so I can stop the WordPress container and see the monitor go red, then start it again and see it recover.

## docker-compose.yaml

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    restart: unless-stopped
    ports:
      - 3001:3001
    volumes:
      - ./data:/app/data:Z

  wordpress:
    image: wordpress
    restart: unless-stopped
    ports:
      - 9000:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: admin
      WORDPRESS_DB_PASSWORD: admin
      WORDPRESS_DB_NAME: my_wp_db
    volumes:
      - wordpress:/var/www/html
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: my_wp_db
      MYSQL_USER: admin
      MYSQL_PASSWORD: admin
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-uadmin", "-padmin"]
      interval: 10s
      retries: 5
      start_period: 30s
      timeout: 10s

volumes:
  wordpress:
  db:
```

## How to run

```bash
docker compose up -d
```

- Uptime Kuma: http://localhost:3001 (create an admin account on first visit)
- WordPress: http://localhost:9000 (finish the install wizard)

In Kuma, add a monitor of type **HTTP(s)** with the URL `http://wordpress/wp-login.php`. A second monitor of type **TCP Port** with host `db` and port `3306` watches the database.

To stop everything: `docker compose down` (add `-v` to also delete the data volumes).
