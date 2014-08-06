h1. Simple Ruby Version Management (rbenv)

fonte: http://wiki.debian.org/Ruby

h2. Antes da instalação é preciso instalar dependências.

<pre>
# aptitude install curl build-essential libssl-dev libreadline6 libreadline6-dev zlib1g-dev zlib1g libpq-dev libsqlite3-dev libmagickwand-dev libqtwebkit-dev git libqt4-dev libreadline-dev
</pre>

h2. Dependências para o Redmine (apenas se for instalar o Redmine)

<pre>
# aptitude install libxslt-dev libmysqlclient-dev
</pre>

h2. Debian 7 - Wheezy

Instalando o rbenv.

<pre>
$ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
</pre>

Instalando o ruby-build

<pre>
$ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
$ cd ~/.rbenv/plugins/ruby-build
# ./install.sh
</pre>

Deslogue e logue novamente e proceda com a instalação do ruby.

<pre>
$ rbenv install -l
usage: rbenv install VERSION
       rbenv install /path/to/definition

Available versions:
.
.
.
  2.0.0-dev
  2.0.0-p0
  2.0.0-p195
  2.0.0-preview1
  2.0.0-preview2
  2.0.0-rc1
  2.0.0-rc2
  2.1.0
.
.
.

$ rbenv install 2.1.2
...

$ rbenv global 2.1.2
$ ruby -v
ruby 2.1.2p95 (2014-05-08 revision 45877) [x86_64-linux]
</pre>

h2. Removendo a instalação antiga do RVM [Opcional]

<pre>
$ rm -rf ~/.rvm
</pre>

h2. Solução de problemas

Caso não consiga executar o rails diretamente e precise rodar sempre com o "bundle exec"

<pre>
bundle exec rails
</pre>