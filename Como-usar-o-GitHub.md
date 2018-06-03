# Configuração dos *Remotes*

1. Abra um terminal e posicione no diretório do projeto.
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

# Sincronizando um *fork*

Devemos sincronizar um *fork* com o projeto original para mantê-lo atualizado.

1. Abra o terminal e posicione no diretório do projeto.
2. Faça o *fetch* dos *branches*.

```
$ git fetch upstream
remote: Counting objects: 75, done.
remote: Compressing objects: 100% (53/53), done.
remote: Total 62 (delta 27), reused 44 (delta 9)
Unpacking objects: 100% (62/62), done.
From https://github.com/SEU_USUARIO/SEU_FORK
* [new branch]      master     -> upstream/master
```

3. Faça o *checkout* para seu *branch* local.

```
$ git checkout master
Switched to branch 'master'
```

4. Faça o *merge* das mudanças do *upstream/master* para o seu *branch* local master. 

```
$ git merge upstream/master
Updating a422352..5fdff0f
Fast-forward
README                    |    9 -------
README.md                 |    7 ++++++
2 files changed, 7 insertions(+), 9 deletions(-)
delete mode 100644 README
create mode 100644 README.md
```

**Aviso**: Esta operação somente atualizará seu repositório local. Para atualizar seu repositório remoto, você deverá realizar um *push* com as mudanças.

**Fonte:** tradução e adaptação de <https://help.github.com/articles/syncing-a-fork/>
