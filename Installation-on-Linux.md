First you need to create a new user for your Gorum instance.
> adduser --disabled-login gorum

Now go to the new user's home and switch user.
> cd /home/gorum && su gorum

Then download the latest binary file from the [releases page](https://github.com/ltheinrich/gorum/releases), just copy the URL of the chosen file.
> wget -O gorum _COPIED_URL_ && chmod +x gorum

Exit to be root again.
> exit

Finally add a systemd service file at `/etc/systemd/system/gorum.service`.

```
[Unit]
Description=Gorum (Lightweight forum software written in Go and Angular)
After=syslog.target
After=network.target
After=postgresql.service

[Service]
RestartSec=2s
Type=simple
User=gorum
Group=gorum
WorkingDirectory=/home/gorum/
ExecStart=/home/gorum/gorum
Restart=always
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

Enable it.
> systemctl enable gorum.service

Maybe you want to do some configuration. You can copy relevant options or the whole config template and save them/it in `/home/gorum/config.json`. Most important is to set the right PostgreSQL authentication data.

```
{
  "postgresql": {
    "host": "localhost",
    "port": "5432",
    "ssl": "disable",
    "database": "gorum",
    "username": "gorum",
    "password": "gorum"
  },
  "https": {
    "address": ":1813",
    "certificate": "",
    "key": "",
    "captcha": "true",
    "tls13": "false"
  },
  "data": {
    "avatar": "data/avatar",
    "page": "data/page"
  },
  "public": {
    "title": "Gorum",
    "description": "Lightweight forum software written in Go and Angular",
    "language": "de",
    "legalTerms": "/"
  },
  "limit": {
    "avatar": "1000000",
    "thread": "1000000",
    "post": "1000000",
    "tokens": "10"
  }
}
```

**You're done.** Start Gorum and have fun. :+1:
> systemctl start gorum.service

**Tip**: Restart Gorum after reconfiguring.
> systemctl restart gorum.service

If you have any questions, please let me know by opening an [Issue](https://github.com/ltheinrich/gorum/issues/new).