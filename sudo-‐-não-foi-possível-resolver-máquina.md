Isso acontece porque, ao [mudar o hostname com hostnamectl](https://github.com/araujowj/systemhaus/wiki/Linux:-Change-Static-Hostname), o nome da máquina muda no sistema, mas o arquivo `/etc/hosts` não é atualizado automaticamente. Então o sudo tenta resolver o hostname NOVO e não encontra um mapeamento para ele.

**SOLUÇÃO**: Atualize o nome da máquina no arquivo `/etc/hosts`.