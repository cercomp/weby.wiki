Passos criação de ambiente do Weby em desenvolvimento.

Para criar a imagem utilizando o código fonte, execute os seguinte comando:

`sudo docker build -t weby .`

Após a criação da imagem, crie o container:

`docker-compose up -d`

## Criação do Banco de Dados
Caso você ainda não tenha o banco de dados, execute os seguintes comandos do rake para criá-lo:

`docker exec weby_ufg bundle exec rake db:create`

`docker exec weby_ufg bundle exec rake db:schema:load`

`docker exec weby_ufg bundle exec rake db:seed`

ou simplesmente

`docker exec weby_ufg bundle exec rake db:setup`