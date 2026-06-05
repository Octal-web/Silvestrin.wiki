1. [O que são componentes em React?](#o-que-são-componentes-em-react)
2. [Componentes do Site Público](#componentes-do-site-público)
3. [Componentes do Manager](#componentes-do-manager)

# O que são componentes em React?
Componentes são blocos reutilizáveis de interface utilizados para contruir páginas. Eles permitem dividir a interface em partes menores, facilitando:
* Reutilização de código
* Organização do código
* Manutenção
* Escalabilidade

No projeto Silvestrin, os componentes são divididos em seções das páginas e blocos reutilizáveis utilizando React e são divididos em pastas por manager e fora da pasta manager

# Componentes do Site Público
São componentes utilizados exclusivamente nas páginas acessadas pelos visitantes

| Nome | Utilização | Props |
|---|---|---|
| About... | Seções para a construção da interface da página Institucional | - |
| AnimatedCheckMark | SVG com keyframe | - |
| Contact... | Seções para a construção da interface da página Contato | - |
| ContactsData | Informações de contato como endereço e telefone | `apiKey`(string) - key do Google Maps |
| CookieModal | Banner para aceitar todos os cookies  | `acceptCookies`(function) - habilita o trackingEnabled. <br>`visible`(boolean) - visibilidade do cookie |
| Cultivation... | Seções para a construção da interface da página Cultivo | - |
| Home... | Seções para a construção da interface da página Home | - |
| LetterReavel | Animação reveal de letra por letra | `text`(string) - texto para reveal. <br>`className`(string) - estilos do Tailwind ou CSS. <br>`element`(string) - tag que representa o wrapper. <br>`style`(string) - estilização CSS |
| MenuItem | Representa um item do menu | `item`(object) - todas informações do item. <br>`controller` - não utilizado. <br>`isHeaderVisible`(boolean) - permite que os submenus saibam se o header está visível |
| PolicyText | Texto com a política de privacidade | - |
| Products... | Seções para a construção da interface da página Produtos | - |
| Reveal | Wrapper de animação | `children`(ReactNode) - conteúdo que será animado. <br>`direction`(string) - direção inicial da animação. <br>`delay`(number) - atraso da animação. <br>`reverse`(boolean) - define se a animação volta quando subir a página. <br>`className`(string) - estilos do Tailwind ou CSS |
| Sustainability... | Seções para a construção da interface da página Responsabilidade Socioambiental | - |
| SwiperButton | Seta para passar de imagem no carrossel | `isPrev`(boolean) - se o botão representa a navegação anterior. <br>`onClick`(function) - para avançar de slide. <br>`className`(string) - estilos do Tailwind ou CSS. |
| Transport... | Seções para a construção da interface da página Transportadora | - |
| VideoPlayer | Player de vídeo personalizado | `src`(string) - URL do vídeo. <br>`autoplay`(boolean) - define se o video inicia automaticamente. <br>`classList` - lista de classes CSS |


# Componentes do Manager
São componenetes utilizados exclusivamente no painel de gerenciamento (manager)

| Nome | Utilização | Props |
|---|---|---|
| FormGroup | Renderizador dinâmico de campos. Recebe um objeto input com configuração do campo | `input`(objeto) - configuração que define qual componente irá renderizar e suas propriedades. <br>`idioma` - contém as informações de idioma atual. <br>`imagem` - não utilizada. <br>`value` - valor atual do campo. <br>`toolbar` - não utilizada. <br>`onChange`(function) - executado quando o valor do campo é alterado. <br>`handleImageCrop`(function) - executa após a imagem ser recortada |
| Inputs... | Componentes com tipos de input | - |
| BlockContent | Responsável por exibir, adicionar e reorganizar conteúdos. Dependendo da config. recebida, apresenta os itens em formato de cards (com imagens) ou tabela. | `content`(objeto) - recebe nome, controller, imagens (boolean), imgClass, editavel, conteudos e addParametros (imagem e/ou video) |
| Breadcrumb | Responsável por mostrar o caminho da página e titulo da página atual, exemplo: Home/Imagens/Adicionar | `icon`(Font Awesome) - icone no inicio do titulo da página atual. <br>`items` - com label e link para montar o caminho. <br>`idioma` - idioma atual. <br>`idiomas` - idiomas disponíveis. <br>`id` - id do conteúdo da página atual |
| ConfirmModal | Responsável pela confirmação em formato de modal antes de executar uma exclusão ou logout | `closeModal`(function) - fechamento do modal. <br>`type`(string) - tipo do modal (logOut ou delete). <br>`confirm`(string) - rota para executar a ação. <br>`icon`(Font Awesome) - icone acima do titulo |
| CropModal | Exibe modal para recortar imagens antes do envio | `closeModal`(fuction) - fecha o modal. <br>`imageUrl`(string) - url da imagem. <br>`imageId` - identificador da imagem. <br>`cropRoute` - rota utilizada para salvar a imagem recortada. <br>`size` - tamanho do recorte |
| FlashMessage | Mensagem rápida de notificação | `type`(string) - tipo da mensagem mostrada. <br>`message`(string) - texto da mensagem |
| FormContent | Formulário dinâmico utilizado para edição de conteúdos | props recebidas se referem aos dados recebidos no bd habilitando tais campos |
| GeneralData | Formulário para alterar dados gerais | - |
| ImageUploader | Envia imagens através de drag-and-drop, realizando compressão e redimencionamento automático | `onUpload` - executa após o processamento das imagens. <br>`crop` - define se a imagem será enviada para etapa posterior de recorte. <br>`size` - tamanho de redimencionamento |
| IndividualContent | Utilizado como item do BlockContent | - |
| IndividualImage | Utilizado como item do BlockContent | - |
| IndividualItem | Utilizado como item do BlockContent | - |
| LanguagesButton | Botão para alterar idioma atual | `idioma` - idioma atual. <br>`idiomas` - idiomas disponíveis. |
| MenuItem | Representa um item do menu lateral | `id` - identificador. <br>`label`(string) - texto exibido no menu. <br>`icon` - icone exibido ao lado do texto. <br>`href` - Rota para itens. <br>`subMenu` - lista de subitens do menu. <br>`isOpen`(boolean) - define se o submenu está expandido. <br>`onToggle` - responsável por abrir/fechar. <br>`controller` - atualmente ativo. <br>`controllers` - controllers associados ao item |
| NotificationMessage | Notificação em formato de toast | `type` - tipos de notificações exibidas. <br>`message` - texto com a mensagem exibida. <br>`show` - defini se é exibido a notificação. <br>`onClose` - fechamento da notificação |
| PageSettings | Modal para alterar SEO do site | - |



