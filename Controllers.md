1. [O que é um Controller?](#o-que-é-um-controller)
2. [Manager Controllers](#manager-controllers)
3. [Público Controllers](#público-controllers)

# O que é um Controller?
Controllers são responsáveis por receber as requisições, processar as regras de negócio e retornar uma resposta para o usuário

# Manager Controllers

| Nome | Objetivo | CRUD | Edita Visibilidade | Edita Ordem |
|---|---|---|---|---|
| CategoriasController | Gerenciar as categorias dos produtos. Ex. de categoria: Frutas exótica | X | X | X |
| ContatoController | Carregar dados para excluir e visualizar contatos | | | |
| ConteudosController | Gerenciar tudo aquilo que não estiver linkado a um conteúdo específico, textos genéricos e não repetidos | | | |
| CultivoController | Renderizar a página de cultivo | | | |
| HomeController | Carregar a home com dados gerais, slides e valores. Atualizar informações de dados ggerais | | | |
| ImagensController | Gerenciar imagens de carrossel | X | X | X |
| InstitucionalController | Renderizar página institucional e sustentabilidade | | | |
| MarcasController | Gerenciar as marcas de produtos | X | X | X |
| PaginasController | Editar SEO de cada página | | | |
| ParceriasController | Gerenciar parcerias | X | X | X |
| PoliticasController | Renderizar a política | | | |
| ProdutosController | Gerenciar os produtos | X | X | X |
| SlidesController | Gerenciar os slides | X | X | X |
| TransportadoraController | Renderizar a página transportadora | | | |
| UsuariosController | Autenticação de usuário | | | |
| ValoresController | Gerenciar os valores da Silvestrin | X | X | X |

# Público Controllers
| Nome | Objetivo |
|---|---|
| ContatoController | Renderizar e enviar contato |
| Controller | Controller base que compartilha propriedades da rota atual |
| CultivoController | Renderizar a página de cultivo |
| HomeController | Renderizar a página home com `slides`, `valores`, `marcas` e `tradicaoVideo` propriedades |
| InstitucionalController | Renderizar as páginas de sustentabilidade e institucional |
| PoliticasController | Renderizar a política de privacidade |
| ProdutosController | Renderizar a página produtos com `todasMarcas`, `marca`, `todasCategorias` e `produtos` |
| TransportadoraController | Renderizar a página transportadora |





