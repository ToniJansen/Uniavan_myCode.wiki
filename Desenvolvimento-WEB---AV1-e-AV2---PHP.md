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


Código para requisções no BB:

`<?php`

`namespace App\Http\Controllers;`

`use Illuminate\Http\Request;`

`use GuzzleHttp\Client;`
`use Guzzle\Exception\GuzzleException;`

`class APIController extends Controller`
`{`
    
    `public function token(){`
        `try {`
            `/* Criação do objeto cliente */`
            `$guzzle = new Client([`
                `'headers' => [`
                    `'gw_dev_app_key' => config('apiCobranca.gw_dev_app_key'),`
                    `'Authorization' => config('apiCobranca.authorization'),`
                    `'Content-Type' => 'application/x-www-form-urlencoded',`
                `],`
                `/* Desativar SSL*/`
                `'verify' => false`
            `]);`
            `/* Requisição POST*/`
            `$response = $guzzle->request('POST', 'https://oauth.sandbox.bb.com.br/oauth/token?gw-dev-app-key='. config('apiCobranca.gw_dev_app_key'),`
                `array(`
                    `'form_params' => array(`
                        `'grant_type' => 'client_credentials',`
                        `'client_id' =>  config('apiCobranca.client_id'),`
                        `'client_secret' =>  config('apiCobranca.client_secret') ,`
                        `'scope' => 'cobrancas.boletos-info cobrancas.boletos-requisicao'`
                    `)));`

            `/* Recuperar o corpo da resposta da requisição */`
            `$body = $response->getBody();`

            `/* Acessar as dados da resposta - JSON */`
            `$contents = $body->getContents();`

            `/* Converte o JSON em array associativo PHP */`
            `$token = json_decode($contents);`

            `return $token->access_token;`

        `} catch (GuzzleException $e) {`
           `echo $e->getMessage();`
        `}`
    `}`

    `public function registrar(){`
        `/* Informações do Boleto */`
        `$body = array(`
            `'numeroConvenio' => 3128557,`
            `'numeroCarteira' => 17,`
            `'numeroVariacaoCarteira' => 35,`
            `'codigoModalidade' => 1,`
            `'dataEmissao' => '09.02.2021',`
            `'dataVencimento' => '12.02.2021',`
            `'valorOriginal' => 123.50,`
            `'valorAbatimento' => 0,`
            `'quantidadeDiasProtesto' => 0,`
            `'indicadorNumeroDiasLimiteRecebimento' => 'N',`
            `'numeroDiasLimiteRecebimento' => 0,`
            `'codigoAceite' => 'A',`
            `'codigoTipoTitulo' => 4,`
            `'descricaoTipoTitulo' => 'DS',`
            `'indicadorPermissaoRecebimentoParcial' => 'N',`
            `'numeroTituloBeneficiario' => '000101',`
            `'textoCampoUtilizacaoBeneficiario' => 'TESTE 1',`
            `'codigoTipoContaCaucao' => 0,`
            `'numeroTituloCliente' => '00031285579999990011',`
            `'textoMensagemBloquetoOcorrencia' => 'TESTE',`
            `'pagador' => array(`
                `'tipoRegistro' => 1,`
                `'numeroRegistro' => 71128590182,`
                `'nome' => 'Teste',`
                `'endereco' => 'Endereco',`
                `'cep' => 70675727,`
                `'cidade' => 'Sao Paulo',`
                `'bairro' => 'Centro',`
                `'uf' => 'SP',`
                `'telefone' => '999939669'`
            `),`
            `'email' => 'cliente@email.com'`
        `);`

		`/* Converte array em json */`
        `$body = json_encode($body);`

        `dd($body);`

        `try {`
            `$guzzle = new Client([`
                `'headers' => [`
                    `'Authorization' => 'Bearer ' . $this->token(),`
                    `'Content-Type' => 'application/json',`
                `],`
                `'verify' => false`
            `]);`

         
            `/* Requisição */`
            `$response = $guzzle->request('POST', 'https://api.hm.bb.com.br/cobrancas/v1/boletos?gw-dev-app-key='. config('apiCobranca.gw_dev_app_key'),`
                `[`
                    `'body' => $body`
                `]`
            `);`

            `/* Recuperar o corpo da resposta da requisição */`
            `$body = $response->getBody();`

            `/* Acessar as dados da resposta - JSON */`
            `$contents = $body->getContents();`

            `/* Conveter o JSON em array associativo PHP */`
            `$boleto = json_decode($contents);`

            `dd($boleto);`

        `} catch (ClientException $e) {`
           `echo $e->getMessage();`
        `}`
    `}`

    `public function listar(){`
        `try {`
            `$guzzle = new Client([`
                `'headers' => [`
                    `'Authorization' => 'Bearer ' . $this->token(),`
                    `'Content-Type' => 'application/json',`
                `],`
                `'verify' => false`
            `]);`

            `/* Requisição */`
            `$response = $guzzle->request('GET', 'https://api.hm.bb.com.br/cobrancas/v1/boletos?gw-dev-app-key='. config('apiCobranca.gw_dev_app_key') .`
                `'&agenciaBeneficiario=' . '452' .`
                `'&contaBeneficiario=' . '123873' .`
                `'&indicadorSituacao=' . 'B' .`
                `'&indice=' . '300' .`
                `'&codigoEstadoTituloCobranca=' . '7' .`
                `'&dataInicioMovimento=' . '01.01.2021' .`
                `'&dataFimMovimento=' . '09.02.2021'`
            `);`

            `/* Recuperar o corpo da resposta da requisição */`
            `$body = $response->getBody();`

            `/* Acessar as dados da resposta - JSON */`
            `$contents = $body->getContents();`

            `/* Converter o JSON em array associativo do PHP */`
            `$boletos = json_decode($contents);`

            `dd($boletos);`

        `} catch (GuzzleException $e) {`
            `echo $e->getMessage();`
        `}`
      
    `}`

    `public function  consultar(){`
        `$id = '00031285570000000293';`
        `try {`
            `$guzzle = new Client([`
                `'headers' => [`
                    `'Authorization' => 'Bearer ' . $this->token(),`
                    `'Content-Type' => 'application/json',`
                `],`
                `'verify' => false`
            `]);`

            `/* Requisição */`
            `$response = $guzzle->request('GET', 'https://api.hm.bb.com.br/cobrancas/v1/boletos/'.`
                `$id .`
                `'?gw-dev-app-key=' . config('apiCobranca.gw_dev_app_key') .`
                `'&numeroConvenio=' .'3128557'`
            `);`

            `/* Recuperar o corpo da resposta da requisição */`
            `$body = $response->getBody();`

            `/* Acessar as dados da resposta - JSON */`
            `$contents = $body->getContents();`

            `/* Converter o JSON em array associativo do PHP */`
            `$boleto = json_decode($contents);`

            `dd($boleto);`

        `} catch (ClientException $e) {`
            `echo $e->getMessage();`
        `}`
    `}`

    `public function baixar(){`
        
        `$id = '00031285579999990011';`

        `try {`
            `$guzzle = new Client([`
                `'headers' => [`
                    `'Authorization' => 'Bearer ' . $this->token(),`
                    `'Content-Type' => 'application/json',`
                `],`
                `'verify' => false`
            `]);`

            `/* Requisição */`
            `$response = $guzzle->request('POST', 'https://api.hm.bb.com.br/cobrancas/v1/boletos/'. `
                `$id . '/baixar?gw-dev-app-key=' . config('apiCobranca.gw_dev_app_key'),`
                `[`
                    `'body' => json_encode([`
                        `'numeroConvenio' => 3128557`
                    `])`
                `]`
            `);`

            `/* Recuperar o corpo da resposta da requisição */`
            `$body = $response->getBody();`

            `/* Acessar as dados da resposta - JSON */`
            `$contents = $body->getContents();`

            `/* Converter o JSON em array associativo do PHP */`
            `$boleto = json_decode($contents);`

            `dd($boleto);`

        `} catch (GuzzleException $e) {`
            `echo $e->getMessage();`
        `}`
    `}`

    `public function atualizar(){`

        `$id = '00031285579999990011';`

        `/* Atributos que serão alterados */`
        `$dados = array(`
            `'numeroConvenio' => 3128557,`
            `'indicadorNovaDataVencimento' => 'S',`
            `'alteracaoData' => array(`
                `'novaDataVencimento' => '10.04.2021'`
            `)`
        `);`

        `/* Converte array em json */`
         `$dados = json_encode($dados); `


        `try {`
            `$guzzle = new Client([`
                `'headers' => [`
                    `'Authorization' => 'Bearer ' . $this->token(),`
                    `'Content-Type' => 'application/json'`
                `],`
                `'verify' => false,`
               
            `]);`

            `/* Requisição */`
            `$response = $guzzle->request('PATCH', 'https://api.hm.bb.com.br/cobrancas/v1/boletos/'.$id.'?gw-dev-app-key='. config('apiCobranca.gw_dev_app_key'),`
                `[`
                    `'body' => $dados`
                `]`
            `);`

            `/* Recuperar o corpo da resposta da requisição */`
            `$body = $response->getBody();`

            `/* Acessar as dados da resposta - JSON */`
            `$contents = $body->getContents();`

            `/* Converter o JSON em array associativo do PHP */`
            `$boleto = json_decode($contents);`

            `dd($boleto);`

        `} catch (GuzzleException $e) {`
            `echo $e->getMessage();`
        `} `
    `}`
`}`


