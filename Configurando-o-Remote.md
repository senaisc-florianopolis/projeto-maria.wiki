1. Abra um terminal.
2. Consulte a configuração atual dos *remotes* de seu repositório.

```
$ git remote -v
origin  https://github.com/SEU_USUARIO/SEU_FORK.git (fetch)
origin  https://github.com/SEU_USUARIO/SEU_FORK.git (push)
```
3. Especifique o novo *remote* para sincronização.

```
$ git remote add upstream https://github.com/senaisc-florianopolis/projeto-maria.git
```
3. Verifique se a configuração foi bem sucedida.

```
$ git remote -v
origin    https://github.com/SEU_USUARIO/SEU_FORK.git (fetch)
origin    https://github.com/SEU_USUARIO/SEU_FORK.git (push)
upstream  https://github.com/senaisc-florianopolis/projeto-maria.git (fetch)
upstream  https://github.com/senaisc-florianopolis/projeto-maria.git (push)
```

**Fonte:** tradução e adaptação de <https://help.github.com/articles/configuring-a-remote-for-a-fork/> 