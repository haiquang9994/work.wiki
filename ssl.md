```
sudo /usr/local/bin/lego --accept-tos --email=quang.nh@phuongnamdigital.com --path /var/lego --domains=[domain] --http --http.webroot=/usr/share/nginx/acme-challenge renew && \
sudo /bin/systemctl reload nginx.service
```