1. [Requisitos](#requisitos)
2. [Clonando o projeto](#clonando-o-projeto)
3. [Configuração do `.env`](#configuração-da-env)
4. [Instalação das dependências](#instalação-das-dependências)
5. [Executando localmente](#executando-localmente)
6. [Detalhes sobre versões das dependências](#detalhes-sobre-versões-das-dependências)

# Requisitos
Antes de começar, você precisa ter instalado em sua máquina:
* PHP 8.2
* Composer
* [Node.js](https://nodejs.org/en/download)
* Um banco de dados SQL

Recomendo o [Laravel Herd](https://herd.laravel.com/windows) pois ele já vem configurado com PHP, Laravel e Nginx.

# Clonando o projeto
Clone o repositório e acesse a pasta do projeto:

```bash
git clone https://github.com/Octal-web/Silvestrin.git
cd Silvestrin
```

# Configuração da env
Crie uma cópia do arquivo de exemplo: 

```bash
cp .env.example .env
```

Em seguida, gere a chave:

```bash
php artisan key:generate
```

Após criar o arquivo .env, configure as variáveis necessárias para o ambiente, principalmente as relacionadas ao banco de dados.

Exemplo:

```bash
DB_CONNECTION=mysql
DB_HOST=127.0.0.7
DB_PORT=3306
DB_DATABASE=pizzato
DB_USERNAME=root
DB_PASSWORD=
```

# Instalação das dependências
## Dependências do Back
Instale as dependências utilizando o Composer:

```bash
composer install
```

## Dependências do Front
Instale as dependências utilizando o NPM:

```bash
npm install
```

# Executando localmente
Inicie o servidor:

```bash
php artisan serve
```

Em outro terminal, execute o ambiente de desenvolvimento do Front:

```bash
npm run dev
```

Após a inicialização dos serviços, a aplicação estará disponível no endereço exibido pelo comando `php artisan serve`.


# Detalhes sobre versões das dependências
Para consultar todas as dependências e versões utilizadas no projeto, verifique os arquivos:
* `composer.json`
* `package.json`

O [README](https://github.com/Octal-web/Silvestrin) também apresenta uma seção com as versões utilizadas no projeto.