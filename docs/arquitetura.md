# Arquitetura do Sistema — Museu Mestre Bauer

## 1. Visão geral

O Museu Mestre Bauer será um sistema web para gerenciamento e catalogação do acervo do museu, permitindo cadastrar, consultar, editar e organizar informações sobre as peças.

O projeto será desenvolvido inicialmente como um **protótipo local**, com foco na apresentação à administração e na validação das funcionalidades.

## 2. Arquitetura

O sistema utilizará uma **arquitetura monolítica MVC (Model-View-Controller)**, com processamento centralizado no servidor.

As responsabilidades serão divididas em:

- **Model:** acesso ao banco de dados e manipulação dos registros.
- **View:** apresentação das páginas HTML e dos dados ao usuário.
- **Controller:** processamento das requisições, validação dos dados e comunicação entre Models e Views.

Não será necessária uma API REST nesta etapa. As páginas serão renderizadas diretamente pelo servidor, utilizando as Views do CodeIgniter.

## 3. Tecnologias

| Camada | Tecnologia | Finalidade |
|---|---|---|
| Backend | PHP + CodeIgniter 4 | Regras de negócio, rotas e processamento das requisições. |
| Frontend | HTML, CSS e JavaScript | Interface e interatividade. |
| Templates | Views do CodeIgniter | Renderização no servidor e reutilização de componentes. |
| Estilização | Bootstrap 5 / Tailwind CSS | Layout responsivo e identidade visual, com escolha final a definir. |
| Banco de dados | MySQL | Armazenamento relacional dos dados do acervo. |
| Ambiente | Docker | Execução local do MySQL em container. |
| Versionamento | Git + GitHub | Controle de versões e colaboração. |

## 4. Banco de dados

O MySQL será utilizado desde o início, com o banco `museu_mestre_bauer`.

A modelagem inicial contém cinco tabelas:

| Tabela | Responsabilidade |
|---|---|
| `pecas` | Dados principais das peças catalogadas. |
| `categorias` | Classificação das peças. |
| `localizacoes` | Localização física das peças. |
| `estados_conservacao` | Estado de conservação das peças. |
| `situacoes` | Situação atual de cada peça. |

Os relacionamentos serão estabelecidos por chaves estrangeiras, utilizando índices para facilitar consultas e filtros.

O banco poderá evoluir com migrations do CodeIgniter 4.

## 5. Funcionamento da aplicação

O navegador enviará requisições HTTP ao servidor PHP. O CodeIgniter receberá essas requisições, realizará as operações necessárias no MySQL e retornará páginas HTML renderizadas.

O JavaScript poderá ser utilizado para funcionalidades interativas, como filtros, buscas e atualizações parciais de conteúdo, sem exigir uma API REST completa.

## 6. Organização do projeto

A estrutura seguirá as convenções do CodeIgniter 4:

```text
museu-mestre-bauer/
├── app/
│   ├── Config/
│   ├── Controllers/
│   ├── Models/
│   ├── Views/
│   │   ├── layouts/
│   │   └── components/
│   └── Database/
│       └── Migrations/
├── public/
├── writable/
├── tests/
├── docs/
│   └── arquitetura.md
└── README.md
```

A organização definitiva será estabelecida durante o scaffolding do CodeIgniter.

## 7. Escopo do protótipo

**Funcionalidades previstas:**

- Cadastro de peças do acervo.
- Edição e exclusão de registros.
- Listagem e consulta detalhada das peças.
- Pesquisa e filtragem por categorias e outros atributos.
- Interface administrativa simples.

**Fora do escopo inicial:**

- Autenticação e gerenciamento de usuários.
- Upload e visualização de imagens ou anexos.
- Aplicativo desktop.
- API REST pública.
- Publicação do sistema em ambiente de produção.

O painel administrativo será disponibilizado sem autenticação apenas no ambiente local de desenvolvimento e demonstração.

## 8. Evolução futura

Após a validação do protótipo, poderão ser implementados autenticação, controle de permissões, gerenciamento de imagens e documentos, histórico de alterações e publicação do acervo.

A arquitetura deverá permitir essas evoluções sem exigir a reconstrução completa do sistema.