# Weby and Rails installation HowTo
Tutorial based on a GNU/Linux Debian 7 (jessie) installation with PostgreSQL server.

## Requeriments
Installing dependencies
<pre>
# aptitude install postgresql-9.4 git imagemagick libpq-dev libncurses5-dev libffi-dev curl build-essential libssl-dev libreadline6-dev zlib1g-dev zlib1g libsqlite3-dev libmagickwand-dev libqtwebkit-dev libqt4-dev libreadline-dev libxslt-dev ghostscript ntpdate
</pre>

To install the dependecies above on Ubuntu 14.04, follow this guide:
<pre>
https://gorails.com/setup/ubuntu/14.04
</pre>

Install ruby 2.1 from a Ruby environment manager. For example, rbenv:
<pre>
https://github.com/cercomp/weby/wiki/Simple-Ruby-Version-Management-(rbenv)
</pre>

## Configuring database

Log-in as root and switch the user to postgres
<pre>
$ su -
# su postgres
</pre>

Execute the commands below to create a PostgreSQL user and give it permission to create a database. In this example, the user name is weby.
<pre>
psql
CREATE USER weby ENCRYPTED PASSWORD 'your_pass';
ALTER USER weby CREATEDB;
</pre>

For local connections, alter the "ident" column from "peer" to "md5" in the file /etc/postgresql/9.x/main/pg_hba.conf
<pre>
# "local" is for Unix domain socket connections only
local   all         all                               md5
</pre>

Restart the database daemon:
<pre>
$ sudo /etc/init.d/postgresql restart
</pre>

## Download the Weby source code from git
<pre>
$ git clone https://github.com/cercomp/weby.git
</pre>

After downloading, get in the weby directory:

<pre>
$ cd weby
</pre>

## Configuring Weby

Copy the file example to reflect the original content, in this using the environment configs (production, development or test).
<pre>
$ cp config/database.yml.example config/database.yml
$ cp config/secrets.yml.example config/secrets.yml
</pre>

Set the environment variables.
<pre>
$ export RAILS_ENV="Your env name. Ex.: production"
$ export PG_USER="Your DB user name. Ex.: weby"
$ export PG_PASS="Your DB password. Ex.: W34db#"
$ export PG_HOST="Your Host IP. Ex.: db.domain.com"
$ export PG_DB="Your DB name. Ex.: weby"
$ export PG_PORT="Your DB port. Ex.: 5432"
$ export SECRET_KEY_BASE="The secret hash, for generate using: $ rake secret. ex.: d42f89e05bca1a1..."
</pre>

Run bundle to install the required gems of Weby
<pre>
$ bundle install
</pre>

If the command above didn't work, execute these commands:
<pre>
$ gem install bundler
$ rbenv rehash
$ bundle install
</pre>

Move file the config email before create the database:
<pre>
$ mv config/initializers/email.rb config/
</pre>

Creating the database
<pre>
$ rake db:create
$ rake db:schema:load
$ rake db:seed
</pre>

For the production environment run:
<pre>
$ rake assets:precompile
</pre>

Back the email config file:
<pre>
$ mv config/email.rb config/initializers/
</pre>

If necessary, modify the file '.git/config'

<pre>
[remote "origin"]
  fetch = +refs/heads/*:refs/remotes/origin/*
  url = https://github.com/cercomp/weby.git
</pre>

## Starting the rails server
<pre>
$ rails s -p 3000 -b lvh.me
</pre>
OR
<pre>
$ rails s -p 3000 -b 0.0.0.0
</pre>

## Checking in the browser

Access the URL below from your favorite browser
<pre>
http://lvh.me:3000
</pre>