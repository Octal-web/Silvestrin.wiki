1. [O que é Internacionalização?](#o-que-é-internacionalização)
2. [Front](#front)
3. [Back](#back)

# O que é Internacionalização?
A internacionalização é o processo de desenvolver um projeto preparado para suportar múltiplos idiomas sem a necessidade de alterar a estrutura principal. Com ela, os conteúdos, textos e informações podem ser exibidos de acordo com o idioma selecionado ou detectado que o navegador utiliza

# Front
No frontend utiliza React juntamente com Inertia.js para exibição dos conteúdos.

Para textos estáticos da interface, foi criado um hook de traduções baseado em objetos JS:

```
const translations = { 
  pt: { home: "Home", sobre: "Sobre", }, 
  en: { home: "Home", sobre: "About", },
  es: { home: "Home", sobre: "Sobre", } 
}
```

A função usa `useLang()` que é responsável por identificar o idioma atual através das propriedades compartilhadas pelo Inertia `const { idioma } = usePage().props;`

A partir disso, é possível obter a tradução correspondente através de:

```
const lang = useLang();

lang('home')
```

## Back
O backend é responsável pelo gerenciamento dos idiomas e dos conteúdos traduzidos

O projeto utiliza `Laravel Localization` ppara controle de localização e rotas multilíngue

Os idiomas disponíveis são cadastrados no banco de dados através da tabela idiomas, permitindo que novos idiomas sejam adicionados e também há a necessidade de habilitar o idioma em `config/laravellocalization.php`

As mensagens de erros correspondentes as requests estão presentes em `resources/lang`