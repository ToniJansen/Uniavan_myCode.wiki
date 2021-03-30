# Criei este projeto para compartilhar o código de consumo da API do BB para geração de Boletos registrados e um exemplo de CRUD com Laravel.


***

Principais Links e recursos: 
* [https://laravel.com/](https://laravel.com/)
* [https://www.apachefriends.org/pt_br/index.html](https://www.apachefriends.org/pt_br/index.html)
* [https://packagist.org/packages/guzzlehttp/guzzle](https://packagist.org/packages/guzzlehttp/guzzle)
* [https://cmder.net/](https://cmder.net/)
* [https://getcomposer.org/download/](https://getcomposer.org/download/)
* [https://app.developers.bb.com.br/](https://app.developers.bb.com.br/)

principais comandos:

Criar Projeto
`composer  create-project --prefer-dist laravel/laravel crud  "5.8.*"`

Instalar o Guzzle (para fazer chamadas http na API do Banco do Brasil)
`composer require guzzlehttp/guzzle`

Ir para o diretório do Crud
`cd crud\`

ir para o diretório da API_Cobranca
`cd API_Cobranca\`

habilitar o registor de usuário
`composer -vvv require laravel/ui`

instalar bootstrap
`php artisan ui bootstrap --auth`

Ativar o NPM
`npm install && npm run dev`


Criar a estrutura de tabelas no PhpMyAdmin

`php artisan migrate`

`Migration table created successfully.`
`Migrating: 2014_10_12_000000_create_users_table`
`Migrated:  2014_10_12_000000_create_users_table (986.85ms)`
`Migrating: 2014_10_12_100000_create_password_resets_table`
`Migrated:  2014_10_12_100000_create_password_resets_table (1,177.03ms)`
`Migrating: 2019_08_19_000000_create_failed_jobs_table`
`Migrated:  2019_08_19_000000_create_failed_jobs_table (719.87ms)`


Instalar o Guzzle pra fazer requisições HTTP na API do Banco do Brasil:
`composer require guzzlehttp/guzzle`




