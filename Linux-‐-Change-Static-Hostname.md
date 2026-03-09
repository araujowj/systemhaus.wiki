O **Static Hostname** fica configurado no arquivo:

```
/etc/hostname
```

Para visualizar o conteúdo do arquivo, execute:

```bash
cat /etc/hostname

# ou

hostnamectl

```

Além disso, o nome do host também pode estar definido no arquivo `/etc/hosts`, associando o hostname ao IP local, por exemplo:

```bash
127.0.0.1   localhost
127.0.1.1   rondinha
```

Se quiser alterar o hostname, use o comando:

```bash
sudo hostnamectl set-hostname novo_nome
```

Isso atualizará o `/etc/hostname` e o nome do sistema sem necessidade de reiniciar.

***

Tags:
linux, hostname, hostnamectl