# CONSTRUCTION-MINAHASA

## Preview

<p align="center">
  <img src="assets/imgs/minahasa.png" />
</p>

## Install

### Alternatif A

```
docker run -d --name constructionminahasa --restart unless-stopped -p 8881:80 ghcr.io/erolj/constructionminahasa:latest
```

### Alternatif B

```
git clone https://github.com/erolj/constructionminahasa.git
cd constructionminahasa
docker compose up -d
```

## Update

### Alternatif A

```
docker pull ghcr.io/erolj/constructionminahasa:latest
docker kill constructionminahasa
docker rm constructionminahasa
docker run -d --name constructionminahasa --restart unless-stopped -p 8881:80 ghcr.io/erolj/constructionminahasa:latest
```

### Alternatif B

```
git pull
docker kill constructionminahasa
docker rm constructionminahasa
docker compose up -d
```
