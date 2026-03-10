# CENTRAL_IS_ON_HTTPS & CONNECT_CLIENT_JNLP_HTTPS_URL
_antara-compose-file > docker-compose.yml_

````
CENTRAL_IS_ON_HTTPS: ${USE_HTTPS:-false}  
CONNECT_CLIENT_JNLP_HTTPS_URL: ${CONNECT_CLIENT_JNLP_HTTPS_URL:-changeMeIfYouUseJNLPoverHTTPS}
````

- USE_HTTPS=false: Não é necessário setar a variável `CONNECT_CLIENT_JNLP_HTTPS_URL` no `.env`. Será utilizada a URL padrão HTTP.
- USE_HTTPS=true: É necessário setar a variável `CONNECT_CLIENT_JNLP_HTTPS_URL`, definida no `entrypoint.sh` da imagem do Connect Central, no `.env`. 
  
  <img width="1113" height="428" alt="image" src="https://github.com/user-attachments/assets/31347242-b25c-4925-bcb9-490b91cb2676" />