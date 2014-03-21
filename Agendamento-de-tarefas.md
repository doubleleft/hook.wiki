1 - Crie a rota customizada para a tarefa:

```bash
dl-api generate:route get update_channels
```

2 - Defina um `schedule` manualmente ou gere utilizando `dl-api generate:schedule`.

```yaml
# dl-ext/schedule.yaml
schedule:
  - task: update_channels
    schedule: hourly
```

3 - Faça o upload do schedule.

```bash
dl-api schedule:upload
```