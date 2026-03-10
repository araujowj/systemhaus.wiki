# CENTRAL_IS_ON_HTTPS & CONNECT_CLIENT_JNLP_HTTPS_URL
_antara-compose-file > docker-compose.yml_

````
CENTRAL_IS_ON_HTTPS: ${USE_HTTPS:-false}  
CONNECT_CLIENT_JNLP_HTTPS_URL: ${CONNECT_CLIENT_JNLP_HTTPS_URL:-changeMeIfYouUseJNLPoverHTTPS}
````

- `USE_HTTPS=false`  
Não é necessário setar a variável `CONNECT_CLIENT_JNLP_HTTPS_URL` no `.env`. Será utilizada a URL padrão HTTP.
- `USE_HTTPS=true`  
É necessário setar a variável `CONNECT_CLIENT_JNLP_HTTPS_URL`, definida no `entrypoint.sh` da imagem do Connect Central, no `.env`. 


_DockerImages > connect-central > java21 > entrypoint.sh_

````shell
[...]

cd /Antara.ear/AntaraConnect/Central/


if [ "$CENTRAL_IS_ON_HTTPS" = "true" ]; then
    JAR_FILE="connect-central-0.0.1-SNAPSHOT.jar"
    JNLP_PATH="BOOT-INF/classes/connect-client/connectClient.jnlp"
    
    # Extrai o JNLP
    unzip -q "$JAR_FILE" "$JNLP_PATH" -d /tmp/jar_edit
    
    # Substitui $$codebase pela URL
    sed -i "s|\$\$codebase|$CONNECT_CLIENT_JNLP_HTTPS_URL|g" "/tmp/jar_edit/$JNLP_PATH"
    
    # Atualiza o JAR com o arquivo modificado
    cd /tmp/jar_edit
    zip -q "$OLDPWD/$JAR_FILE" "$JNLP_PATH"
    cd "$OLDPWD"
    
    # Limpa arquivos temporários
    rm -rf /tmp/jar_edit
fi

[...]
````