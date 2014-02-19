# Introdução
Git é um sistema de versionamento de código fonte. Seu maior diferencial é: ser distribuído, rápido e seguro, bem como um possuir sistema de armazenamento otimizado.

# Requisitos
``` bash
# aptitude install git
```

Criar um arquivo `~/.gitconfig` no home do seu usuário.
``` .gitconfig
[user]
  name = "Nome Sobrenome"
  email = email@domain
[alias]
  st = status
  co = checkout
  ci = commit
  br = branch -av
[pull]
  rebase = true
[branch]
  autosetuprebase = always
[push]
  default = simple
```
# Fluxo de trabalho

# Outros comandos comuns
#### Clone do projeto
```
git clone https://github.com/cercomp/weby.git
```
#### Listar ramos (branches)
```
git branch -av
```
ou se preferir o alias 
```
git br
```
#### Criar um novo ramo
```
git checkout -b nome-da-branch origin/branch-remota
```
Padronizamos o uso do número da tarefa do github seguido de traço exemplo: 13-atualizar_bootstrap

#### Ver arquivos alterados
```
git status
```
#### Adicionar os arquivos alterados que serão registrados
```
git add <nome-dos-arquivos alterados>
```
#### Registrar as alterações
```
git commit -m "Registro descritivos das alterações efetuadas."
```
#### Baixar as modificações remotas e inseri-las localmente
```
git pull --rebase
```
Para fazer rebase com a master siga as instruções em 
#### Enviar as alterações para o servidor remoto
```
git push
```
#### Voltar um arquivo para versão original
```
git checkout <nome-do-arquivo>
```
#### Ver diferenças do arquivo original com suas alterações
```
git diff <nome-do-arquivo>
```