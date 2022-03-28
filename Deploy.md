# Deploy
To deploy simply run these commands:
```bash
docker-compose up -d
docker exec -it <frontend_container> bash
certbot --nginx -d domain.com -d www.domain.com
```