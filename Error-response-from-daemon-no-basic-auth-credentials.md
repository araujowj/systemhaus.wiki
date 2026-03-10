Exemplo:
```
Error response from daemon: Head "https://registry.lab.systemhaus.com.br/v2/rport-agent/manifests/3": no basic auth credentials
````

Para evitar o erro de autendicação do Docker ao rodar o `run.sh`, executar o mesmo comando `docker login` contido no `make-environment.sh`. Esse comando criará o arquivo /root/.docker/config.json com as credenciais necessárias.

```bash
docker login -u infra -p jvfjaera https://registry.lab.systemhaus.com.br/v2/traefik/manifests/1
```

Se aparecer `Login Succeeded`, pode rodar o `sh run.sh` novamente que vai funcionar.