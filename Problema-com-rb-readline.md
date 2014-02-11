Quando o ruby lançar o seguinte erro:

> You're running a version of ruby with no Readline support
> Please gem install rb-readline or recompile ruby --with-readline.

Faça o seguinte:

`# sudo apt-get install libreadline-dev`

`$ CONFIGURE_OPTS="--with-readline" rbenv install 2.1.0`
