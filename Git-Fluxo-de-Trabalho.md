# Introdução
Git é um sistema de versionamento de código fonte. Seu maior diferencial é: ser distribuído, rápido e seguro, bem como um possuir sistema de armazenamento otimizado.

# Requisitos
Em sistemas Linux GNU/Debian instale o pacote git.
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
1. Selecionar uma tarefa que deseja trabalhar caso não esteja atribuída.
1. Acessar o ramo principal (master)
1. Baixar as modificações remotas e inseri-las localmente
1. Criar um novo galho
1. Implementar as modificações/inserções/exclusões.
1. Adicionar os arquivos alterados que serão registrados
1. Registrar as alterações (commit)
1. Baixar as modificações remotas e inseri-las localmente
1. Enviar as alterações para o servidor remoto

Finalizada a tarefa fazer:

* Rebase com a master. Instruções em https://github.com/cercomp/weby/wiki/Rebase-branch-with-master

Solicitar inserção da funcionalidade no ramo principal (pull-request) colocando na descrição a referência para a tarefa. Exemplo: Resolve #13.

* Utilizar o link do github.

Feito o pull-request outros desenvolvedores revisarão o código e aprovarão o commit.

# Comandos comuns
#### Clone do projeto
```
git clone https://github.com/cercomp/weby.git
```
#### Listar galhos (branches)
```
git branch -av
```
ou se preferir o alias 
```
git br
```
#### Acessar um galho
```
git checkout <nome-do-galho>
```
#### Criar um novo galho
```
git checkout -b nome-da-branch origin/branch-remota
```
Padronizamos o uso do número da tarefa do github seguido de traço exemplo: 13_atualizar_bootstrap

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
Para fazer rebase com a master siga as instruções em https://github.com/cercomp/weby/wiki/Rebase-branch-with-master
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