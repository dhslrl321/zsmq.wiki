# build

[zsmq hub.docker](https://hub.docker.com/r/dhslrl321/zsmq)

## zsmq-server

### build

```shell
docker build -t dhslrl321/zsmq:server.${version} -f build-zsmq-server.Dockerfile .
```

### publish

```shell
docker push dhslrl321/zsmq:dashboard.${version}
```

## dashboard

### build

```shell
docker build -t dhslrl321/zsmq:dashboard.0.1.0 -f build-dashboard.Dockerfile .
```

### publish

```shell
docker push dhslrl321/zsmq:dashboard.${version}
```