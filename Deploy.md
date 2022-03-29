# Deploy
To deploy simply run these commands:
```bash
docker-compose up -d
docker exec -it <frontend_container> bash
certbot --nginx --email <email> --agree-tos --no-eff-email --redirect -d <domain.com>
```