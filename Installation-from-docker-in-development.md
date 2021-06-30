Passos criação de ambiente do Weby em desenvolvimento.

### Observações Específicas para SO Windows

Para execução em ambiente de desenvolvimento windows, por limitações do docker, é necessário, no mínimo ter a versão Windows 10 Pro, atualização 21H1.

### Executando os comandos docker


Para criar a imagem utilizando o código fonte, execute os seguinte comando:

`sudo docker build -t weby .`

Após a criação da imagem, crie o container:

`docker-compose up -d`

## Criação do Banco de Dados

Renomeie os arquivos database.yml.example e secrets.yml.example para database.yml e secrets.yml usando os comandos especificos do seu sistema operacional

Caso você ainda não tenha o banco de dados, execute os seguintes comandos do rake para criá-lo:

`docker exec weby_ufg bundle exec rake db:create`

`docker exec weby_ufg bundle exec rake db:schema:load`

`docker exec weby_ufg bundle exec rake db:seed`

ou simplesmente

`docker exec weby_ufg bundle exec rake db:setup`

Após isso o sistema deverá estar acessível por meio do endereço http://lvh.me:3000