# deploy/ — k8s-манифесты docs.system-school.ru

Манифесты пода-прокси (stock nginx + ConfigMap-шаблон). Workflow
`vkcloud-k8s-s3-deploy.yaml` делает `kubectl apply -f deploy/` на каждый
пуш в main: изменил values (`S3_UPSTREAM`, `replicas`, `resources`,
nginx-конфиг) → пуш применяет деплой сам.

Кластер и endpoint'ы — в GH vars/secrets репы, здесь не дублируются.
