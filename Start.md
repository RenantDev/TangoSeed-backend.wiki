## Instalação
Primeiro instale as dependências com o comando abaixo. 
`composer install`

Renomeie o arquivo .env.example para .env e digite o seguinte comando em seu terminal.
`php artisan key:generate`

Para gerar o banco digite o comando abaixo.
`php artisan migrate --seed`

Caso precise reiniciar o banco digite o seguinte comando.
`php artisan migrate:refresh --seed `

Agora para instalar o validador Passport execute o comando abaixo.
`php artisan passaport:install`