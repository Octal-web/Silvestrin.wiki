1. [Estrutura de pastas](#estrutura-de-pastas)
2. [Fluxo de funcionamento](#fluxo-de-funcionamento)
3. [Organização do Manager](#organização-do-manager)
3. [Organização do Site Público](#organização-do-site-público)

# Estrutura de pastas

```bash
Silvestrin
│
├── app
│   ├── Http
│   │   ├── Controllers    # Controladores responsáveis pelas requisições e retornar respostas (separado por Manager)
│   │   ├── Middleware     # Interceptação, autenticação e tratamento de requisições
│   │   ├── Requests       # Validação e autorização de formulários e requisições (separado por Manager)
│   │   ├── helpers.php    # Auxiliares globais utilizados no projeto
│   ├── Models             # Representação das tabelas do banco (Eloquent)
│   ├── Providers          # Configuração de pacotes
│   ├── Services           # Regras de negócio
├── bootstrap              # Inicialização do framework
├── config                 # Arquivos de configuração
├── database               # Migrations, seeds e factories
├── public                 # Diretório público acessível pelo navegador
│   ├── admin              # Arquivos relacionados ao Manager
│   ├── content            # Arquivos relacionados as páginas e gerenciáveis pelo Manager
│   ├── site               # Arquivos do site institucional
├── resources              # Frontend e recursos
│   ├── css                # Estilização 
│   ├── js                 # Componentes, páginas, hooks e layouts (separados por Manager)
│   ├── lang               # Traduções de recursos estáticos como header, footer e etc.
│   ├── views              # Templates e views do Laravel/Inertia
├── routes                 # Definição das rotas web e Manager
├── storage                # Arquivos gerados (logs, cache e etc.)
├── tests
│

```

# Fluxo de funcionamento

O fluxo básico de uma requisição segue o seguinte processo:

```
Usuário 
   ↓ 
Rotas Laravel 
   ↓ 
Controller 
   ↓ 
Model / Banco de Dados 
   ↓ 
Inertia.js 
   ↓ 
Página React 
   ↓ 
Navegador
```

Essa abordagem elimina a necessidade de uma API tradicional para a maior parte das páginas do sistema.

# Organização do Manager
O Manager é a área administrativa responsável pelo gerenciamento dos conteúdos exibidos no site

Sua estrutura segue a separação de responsabilidades do Laravel e React, mantendo controllersm requests e páginas organizadas por contexto

## Principais páginas:
* Home
* Institucional
* Produtos
* Cultivo
* Transportadora
* Contato 
* Política de Privacidade

## Estrutura geral

```
app/ 
└── Http/ 
   ├── Controllers/ 
   │  └── Manager/ 
   └── Requests/ 
      └── Manager/

resources/ 
└── js/ 
    ├── Pages/ 
    │  └── Manager/ 
    ├── Components/ 
    │  └── Manager/ 
```

## Responsabilidades:
### Controllers:
Responsável por:
* Receber requisições
* Processar regras de negócio
* Buscar e salvar dados
* Retornar props para as páginas React

### Requests:
Responsável por:
* Validação de dados de entrada
* Mensagens de erros

### Pages
Representam as telas administrativas exibidas para o usuário

### Components:
Componentes reutilizáveis ou seções que compõem as páginas do manager

# Organização do Site Público
O site público é responsável pela apresentação institucional da marca e disponibilização dos conteúdos aos visitantes

## Principais páginas: 
* Home
* Institucional
* Produtos
* Cultivo
* Transportadora
* Contato 
* Política de Privacidade
* Rastreamento (externo)
* Euro Company (externo)

## Estrutura geral:
Semelhante ao manager, porém não está envolvida em uma pasta por contexto como o manager que está na página manager

## Responsabilidades:
Semelhante ao mencionado acima para o manager

## Internacionalização:
O site possui suporte para idiomas inglês e português, sendo maiormente traduzidos pelo manager, porém recursos estáticos estão inclusos na pasta `resources/lang`

## Recursos públicos:
Os arquivos utilizados pelo site ficam organizados em `public/site`

Já os conteúdos enviados através do Manager, ficam armazenados em `public/content`


