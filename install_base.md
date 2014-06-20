# Passo a passo de instalação para Rails
Roteiro baseado em um sistema Debian 7 (jessie).

## Pré-requisitos
Instalando dependências
<pre>
# aptitude install subversion postgresql-9.3 libpgsql-ruby imagemagick libopenssl-ruby libzlib-ruby libpq-dev libncurses5-dev libreadline5-dev libqt4-dev
</pre>

Para instalar as dependências acima no Ubuntu 14.04:
<pre>
# sudo gedit /etc/apt/sources.list
Acrescente a linha:
# deb http://us.archive.ubuntu.com/ubuntu lucid main universe
Salve e execute o comando abaixo:
# sudo apt-get update
</pre>

Instale o ruby 2.1 através de um gerenciador de ambiente Ruby.
"RBenv":https://github.com/cercomp/weby/wiki/Simple-Ruby-Version-Management-(rbenv)

## Código Fonte do Weby
<pre>
$ git clone https://github.com/cercomp/weby.git
</pre>

## Configurando banco de dados

Logar como usuário root e transformar em um usuário postgres
<pre>
$ su -
# su postgres
</pre>

Como usuário postgres execute os seguintes comandos para criar o usuário e banco weby
<pre>
psql
CREATE USER weby ENCRYPTED PASSWORD 'sua_senha';
ALTER USER weby CREATEDB;
</pre>

Alterar de "ident" para "md5" a linha abaixo do arquivo /etc/postgresql/9.x/main/pg_hba.conf
<pre>
# "local" is for Unix domain socket connections only
local   all         all                               md5
</pre>

Reiniciar o banco:
<pre>
$ sudo /etc/init.d/postgresql-9.x restart
</pre>

Configurando o arquivo ../weby/conf/database.yml (As mesmas configurações devem ser aplicadas a test e production)
<pre>
development:
  adapter: postgresql
  encoding: UTF-8
  database: weby
  pool: 5
  username: weby
  password: sua_senha
</pre>

Instalar as gems necessárias para a aplicação
<pre>
$ bundle install
</pre>
Caso o comando acima não funcione, utilize o seguinte código
<pre>
$ gem install bundler
$ rbenv rehash
$ bundle install
</pre>
Criar a base de dados
<pre>
$ rake db:create
$ rake db:migrate
$ rake db:seed
</pre>

Alterar o arquivo '.git/config'

<pre>
[remote "origin"]
  fetch = +refs/heads/*:refs/remotes/origin/*
  url = https://github.com/cercomp/weby.git
</pre>

## Subir o servidor de páginas
<pre>
$ rails s -p3000
</pre>

## Verificar no navegador

Execute no seu navegador favorito
<pre>
lvh.me:3000
</pre>