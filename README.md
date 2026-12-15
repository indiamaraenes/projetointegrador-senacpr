# Projeto Integrador - BelaFlor

Projeto desenvolvido no curso Programador Web - Senac PR. Site da floricultura BelaFlor, com página inicial, seção Sobre Nós, catálogo de flores, depoimentos de clientes, formulário de contato e links rápidos, com botão de suporte via WhatsApp.

## Funcionalidades

- **Página Inicial** com apresentação da floricultura.
- **Sobre Nós**, com informações sobre a BelaFlor.
- **Catálogo de Flores** com os produtos da floricultura.
- **Depoimentos de Clientes** para credibilidade e engajamento.
- **Formulário de Contato** com os campos nome, e-mail, telefone e mensagem.
- **Links rápidos** para navegação eficiente.
- **Compatibilidade com WhatsApp** para suporte direto.

## Tecnologias utilizadas

### Frontend

- **HTML5**: estrutura principal do site.
- **CSS3**: estilização do layout e dos elementos visuais.
- **Font Awesome**: ícones para melhorar a interface.
- **Google Fonts**: fontes customizadas para uma melhor apresentação.

### Scripts e backend

- **JavaScript**: validação de formulários e interatividade básica.
- **PHP**: conexão com o banco de dados e recebimento dos dados do formulário (`database.php` e `dados.php`).
- **MySQL**: banco de dados usado pela conexão em `database.php`.

### Recursos visuais

- **Favicon**: personalização do ícone do site.
- **Imagens**: elementos multimídia para atrair e engajar usuários.

## Estrutura do projeto

```plaintext
├── index.html        # Página principal do site
├── css/              # Folhas de estilo
├── js/               # Scripts JavaScript do site
├── images/           # Imagens do site
├── dados.php         # Recebe os dados do formulário e grava no banco
├── database.php      # Conexão com o banco de dados MySQL
└── README.md         # Documentação do projeto
```

## Como executar o projeto

1. **Clone o repositório**:

```bash
git clone https://github.com/indiamaraenes/projetointegrador-senacpr.git
```

2. **Abra o site estático** no navegador, abrindo o arquivo `index.html`.

3. **Para testar a parte em PHP/MySQL**, sirva os arquivos com um servidor PHP que tenha acesso a um banco MySQL. Em `database.php`, preencha as variáveis de servidor, usuário, senha e nome do banco — no repositório, essas variáveis estão vazias — e acesse `database.php` no navegador: ele exibe "Conexão realizada com sucesso!" quando a conexão funciona, ou uma mensagem de erro quando falha.

## Arquivos PHP

- **`database.php`**: conecta ao MySQL com `mysqli_connect`, usando as variáveis de servidor, usuário, senha e nome do banco definidas no arquivo.
- **`dados.php`**: inclui `database.php`, lê os campos `nome`, `email`, `telefone` e `mensagem` enviados por POST, insere esses dados na tabela `formulario` e exibe uma mensagem de sucesso ou de erro, fechando a conexão ao final.

## Melhorias futuras

- Implementação de backend para gerenciamento de pedidos e autenticação de usuários.
- Integração com sistemas de pagamento online.
- Implementação de um sistema de busca para facilitar a navegação no catálogo de produtos.

## Créditos

Este projeto foi desenvolvido como parte de um **Projeto Integrador**, visando integrar conhecimentos de desenvolvimento web.

## Licença

Este projeto está licenciado sob a licença MIT.
