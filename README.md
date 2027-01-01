## 👋 Welcome to caddy 🚀

This image runs Caddy as the web server and PHP-FPM for PHP requests. Caddy listens on
port `80`, and PHP-FPM stays available to Caddy on the container network at port `9000`.
The default site is seeded under `/data/htdocs/www` on first start.

## Install my system scripts

```shell
sudo bash -c "$(curl -q -LSsf "https://github.com/systemmgr/installer/raw/main/install.sh")"
sudo systemmgr --config && sudo systemmgr install scripts
```

## Automatic install/update

```shell
dockermgr update caddy
```

## Install and run container

```shell
dockerHome="/srv/$USER/docker/casjaysdevdocker/caddy/latest/volumes"
mkdir -p "$dockerHome/data" "$dockerHome/config"
docker run -d \
  --restart always \
  --privileged \
  --name casjaysdevdocker-caddy-latest \
  --hostname caddy \
  -e TZ="${TIMEZONE:-America/New_York}" \
  -v "$dockerHome/data:/data:z" \
  -v "$dockerHome/config:/config:z" \
  -p 80:80 \
  casjaysdevdocker/caddy:latest
```

The site files live at `/data/htdocs/www`, and Caddy's configuration is persisted in
`/config/caddy`. PHP-FPM configuration is persisted in `/config/php`.

## via docker-compose

```yaml
services:
  caddy:
    image: casjaysdevdocker/caddy:latest
    container_name: casjaysdevdocker-caddy
    environment:
      TZ: America/New_York
      HOSTNAME: caddy
    volumes:
      - "/srv/$USER/docker/casjaysdevdocker/caddy/latest/volumes/data:/data:z"
      - "/srv/$USER/docker/casjaysdevdocker/caddy/latest/volumes/config:/config:z"
    ports:
      - 80:80
    restart: always
```

## Get source files

```shell
dockermgr download src casjaysdevdocker/caddy
```

OR

```shell
git clone "https://github.com/casjaysdevdocker/caddy" "$HOME/Projects/github/casjaysdevdocker/caddy"
```

## Build container

```shell
cd "$HOME/Projects/github/casjaysdevdocker/caddy"
buildx
```

## Authors

🤖 casjay: [Github](https://github.com/casjay) 🤖
⛵ casjaysdevdocker: [Github](https://github.com/casjaysdevdocker) [Docker](https://hub.docker.com/u/casjaysdevdocker) ⛵
