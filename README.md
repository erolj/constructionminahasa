# MAINTENANCE-MINAHASA

## Preview

<p align="center">
  <img src="assets/imgs/minahasa.png" />
</p>

## Install

### Alternatif A

```
docker run -d --name maintenanceminahasa --restart unless-stopped -p 8881:80 ghcr.io/erolj/maintenanceminahasa:latest
```

### Alternatif B

```
git clone https://github.com/erolj/maintenanceminahasa.git
cd maintenanceminahasa
docker compose up -d
```

## Update

### Alternatif A

```
docker pull ghcr.io/erolj/maintenanceminahasa:latest
docker kill maintenanceminahasa
docker rm maintenanceminahasa
docker run -d --name maintenanceminahasa --restart unless-stopped -p 8881:80 ghcr.io/erolj/maintenanceminahasa:latest
```

### Alternatif B

```
git pull
docker kill maintenanceminahasa
docker rm maintenanceminahasa
docker compose up -d
```
