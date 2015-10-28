    FROM ruby:2.1.7
    MAINTAINER Webmaster Team "web@cercomp.ufg.br"
    RUN apt-get update
    RUN apt-get install -y git imagemagick libpq-dev libncurses5-dev libffi-dev curl build-essential libssl-dev libreadline6-dev zlib1g-dev zlib1g libsqlite3-dev libmagickwand-dev libqtwebkit-dev libqt4-dev libreadline-dev libxslt-dev
    RUN git clone https://github.com/cercomp/weby
    WORKDIR /weby
    RUN gem install bundler
    RUN bundle install
    RUN cp config/secrets.yml.example config/secrets.yml
    RUN cp config/database.yml.example config/database.yml
    CMD export SECRET_KEY_BASE=`bundle exec rake secret`
    ENV RAILS_ENV=production
    RUN bundle exec rake assets:precompile --trace
    CMD ["rails","s","-b","0.0.0.0", "-p", "3000"]
    # SECRET_KEY_BASE=$(rake secret)
    # docker run -it -p 3000:3000 -e SECRET_KEY_BASE=$SECRET_KEY_BASE -e PG_DB=weby -e PG_USER=weby -e PG_PASS=password -e PG_HOST=your.database.ip -e PG_PORT=5432 faraohh/weby:latest