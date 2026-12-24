# deploy/ — k8s-манифесты docs.system-school.ru

Источник истины для пода-прокси. Workflow `vkcloud-k8s-s3-deploy.yaml` делает
`kubectl apply -f deploy/` на каждый пуш в main: **изменил values → пуш
применяет деплой сам**.

## Файлы

- `namespace.yaml` — ns `docs`.
- `app.yaml` — ConfigMap `docs-nginx-template` + Deployment + Service.

## Управляемые values (в app.yaml)

- `env.S3_UPSTREAM` — хост S3-бакета с контентом
  (сейчас `docs-publisher.hb.ru-msk.vkcloud-storage.ru`).
- `spec.replicas` — число реплик (1: сервис не критичный).
- `resources` — requests/limits nginx.
- `default.conf.template` — сам nginx-конфиг прокси (маппинг VitePress-URL,
  TTL кеша, health).

После правки любого из них: `git push` → Actions → apply → rollout restart.

## Схема

```
git push main → Actions: build → s3 sync --delete → kubectl apply deploy/ → rollout restart
                                                        │
browser → LB 87.239.110.17 (infra-nginx-certbot, LE) → svc docs → pod nginx → S3
```

Под stateless: контент только в S3, кеш — `emptyDir`. Подробности архитектуры
и синхры — `vkcloud-infrastracture/helm/docs/README.md`... нет, см. ниже —
описание переехало сюда из инфра-репы (декабрь 2026): TLS/DNS остаются в
`vkcloud-infrastracture/helm/infra-balancer/balancer.yaml`.
