# Atividade Final — GeekStore

## Informações gerais

| Item | Descrição |
|---|---|
| Curso | Técnico em Desenvolvimento de Sistemas |
| Unidade curricular | Linguagem de Marcação (LIMA) |
| Avaliação sugerida | VPS02 |
| Modalidade | Individual |
| Tempo sugerido | 12 horas |
| Pontuação | 100 pontos |

## 1. Contextualização

Uma empresa especializada na comercialização de produtos do universo geek está expandindo seus negócios e identificou a necessidade de desenvolver uma plataforma web para divulgação e gerenciamento de seus produtos.

Atualmente, a empresa realiza o controle de seus produtos manualmente, utilizando planilhas, o que dificulta a atualização das informações, a organização do estoque e a divulgação dos produtos aos clientes.

Você foi contratado como desenvolvedor de sistemas para criar uma aplicação web que possibilite a apresentação dos produtos e o gerenciamento das informações de maneira dinâmica, intuitiva e organizada.

A empresa deseja uma aplicação com identidade visual própria, interface responsiva e integração com um banco de dados.

## 2. Desafio

Desenvolver uma aplicação web completa que permita cadastrar, consultar, editar e excluir produtos, utilizando os conhecimentos adquiridos durante as aulas.

O aluno terá liberdade para definir o nome da empresa, sua identidade visual e seu segmento de atuação. Exemplos: periféricos gamer, colecionáveis, games e consoles, mangás e HQs, roupas geek e hardware.

## 3. Requisitos do projeto

### Etapa 01 — Planejamento e identidade visual

- Definir nome, logotipo, paleta de cores, tipografia e público-alvo.
- Elaborar wireframes das páginas inicial e administrativa.
- Organizar e otimizar as imagens utilizadas.

### Etapa 02 — Página inicial

- Cabeçalho com logotipo e menu de navegação, incluindo acesso direto ao painel administrativo.
- Banner de apresentação da empresa.
- Títulos, subtítulos, parágrafos e diferentes formatações de texto.
- Lista de categorias de produtos e lista numerada explicando como realizar uma compra.
- Imagens com textos alternativos e links internos e externos.
- Catálogo de produtos em cards, carregado dinamicamente pela API.
- Rodapé com informações da empresa.
- Utilizar elementos semânticos HTML, como `header`, `nav`, `main`, `section` e `footer`.

### Etapa 03 — Painel administrativo

- Listar produtos em uma tabela HTML dinâmica.
- Cadastrar, editar e excluir produtos.
- Pesquisar produtos pelo nome.
- Atualizar a listagem após cada operação.
- Exibir mensagem quando não existirem produtos cadastrados.
- Solicitar confirmação antes de excluir um produto.
- Exibir mensagens de sucesso ou erro nas operações.

### Etapa 04 — Formulário de cadastro e edição

Utilizar uma janela modal com a tag `dialog`. O mesmo formulário deverá ser utilizado para cadastro e edição.

| Campo | Tipo de entrada |
|---|---|
| Nome do produto | text |
| Categoria | select |
| Descrição | textarea |
| Marca | text |
| Preço | number |
| Quantidade em estoque | number |
| URL da imagem | url |
| Data de lançamento | date |
| Condição (novo ou usado) | radio |
| Produto em destaque | checkbox |

Utilizar labels, placeholders quando aplicáveis, validação dos campos obrigatórios e botões para salvar e cancelar. Preço e quantidade não podem ser negativos; a quantidade deve ser inteira.

### Etapa 05 — Estilização CSS

Utilizar arquivos CSS externos e contemplar:

- Seletores por classe, ID e tag.
- Cores, fontes e imagens.
- Margin, padding e border.
- Flexbox e CSS Grid.
- Posicionamento de elementos.
- Border-radius e sombras.
- Pseudoclasse `:hover`, transições e efeitos visuais.
- Estilização de tabelas, formulários e modais.
- Responsividade para computadores e celulares.

### Etapa 06 — JavaScript

Utilizar os seguintes conhecimentos na implementação:

- Variáveis, constantes, funções e estruturas condicionais.
- Eventos com `addEventListener()`.
- Seleção de elementos com `querySelector()` ou `getElementById()`.
- Criação de elementos com `createElement()` e manipulação do DOM.
- Captura dos dados dos formulários e `preventDefault()`.
- Abertura e fechamento de modais com `showModal()` e `close()`.
- Formatação monetária com `toLocaleString()`.
- Requisições com `fetch()`, `async` e `await`.
- Tratamento de erros com `try` e `catch`, verificando também o status das respostas HTTP.

### Etapa 07 — Banco de dados MySQL

Criar o banco `db_geekstore` e a tabela `produtos`.

| Campo | Tipo | Restrição |
|---|---|---|
| id | INT | PRIMARY KEY, AUTO_INCREMENT |
| nome | VARCHAR(100) | NOT NULL |
| categoria | VARCHAR(50) | NOT NULL |
| descricao | TEXT | NOT NULL |
| marca | VARCHAR(100) | NOT NULL |
| preco | DECIMAL(10,2) | NOT NULL |
| quantidade | INT | NOT NULL |
| imagem_url | TEXT | NOT NULL |
| data_lancamento | DATE | Opcional |
| condicao | VARCHAR(10) | NOT NULL |
| destaque | BOOLEAN | DEFAULT FALSE |
| data_cadastro | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

Criar um arquivo `schema.sql` com a criação do banco, da tabela e a inserção de pelo menos cinco produtos iniciais.

### Etapa 08 — Desenvolvimento da API

Desenvolver uma API utilizando Node.js, Express, Cors e MySQL2, seguindo o modelo do projeto Discoteca.

```mermaid
flowchart TD
    A[Front-end: HTML, CSS e JavaScript] <-->|Fetch API e JSON| B[Back-end: Node.js e Express]
    B <-->|Consultas SQL e MySQL2| C[Banco de dados MySQL]
```

| Método | Rota | Funcionalidade |
|---|---|---|
| GET | `/listar` | Listar produtos |
| POST | `/cadastrar` | Cadastrar produto |
| PUT | `/atualizar/:id` | Atualizar produto |
| DELETE | `/deletar/:id` | Excluir produto |

Todas as operações deverão refletir diretamente no banco de dados. Os dados não poderão desaparecer ao atualizar a página. Validar os dados recebidos pela API, utilizar consultas parametrizadas e não publicar senhas do banco de dados no GitHub.

## 4. Organização dos arquivos

Estrutura sugerida:

```text
geekstore/
├── frontend/
│   ├── index.html
│   ├── admin.html
│   ├── css/
│   │   ├── style.css
│   │   └── admin.css
│   ├── js/
│   │   ├── script.js
│   │   └── admin.js
│   └── img/
│       ├── logo.png
│       └── banner.png
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── schema.sql
├── documentacao/
│   └── wireframe.png
├── .gitignore
└── README.md
```

O README do projeto deverá apresentar descrição, tecnologias, instruções para configurar o banco, instalar dependências, iniciar a API e acessar o front-end. Não incluir `node_modules` ou credenciais no repositório.

## 5. Critérios de avaliação

| Critério | Indicadores de desempenho | Pontos |
|---|---|---:|
| Planejamento e identidade visual | Wireframes, identidade própria e organização das imagens | 10 |
| Estrutura e semântica HTML | Páginas estruturadas, navegação, listas, imagens e tabelas | 10 |
| Formulários e validações | Campos adequados, modal e validação | 10 |
| CSS e responsividade | Estilização, organização visual e adaptação de tela | 15 |
| JavaScript e DOM | Eventos, renderização dinâmica, pesquisa e tratamento de erros | 15 |
| Banco de dados | Schema, tipos, restrições e registros iniciais | 10 |
| API e CRUD | Listagem (5), cadastro (5), edição (5), exclusão (5), integração com o front-end (5) | 25 |
| Organização e documentação | Estrutura, README e repositório | 5 |
| **Total** | | **100** |

## 6. Relação com as aulas ministradas

| Aula | Conhecimento | Aplicação |
|---|---|---|
| 01 | Estrutura básica HTML | Estrutura das páginas |
| 02 | Textos, imagens, links, listas e tabelas | Página inicial e painel |
| 03 | Formulários | Cadastro e edição |
| 04 | CSS e identidade visual | Leiaute e personalização |
| 05 | Estilização de interfaces | Estilização do painel e componentes |
| 06 | JavaScript e DOM | Tabela dinâmica e eventos |
| 07 | Modal, Fetch, API, MySQL e CRUD | Integração completa |

## 7. Checklist de entrega

- [ ] Identidade visual própria.
- [ ] Wireframes das páginas.
- [ ] Página inicial funcional.
- [ ] Catálogo de produtos em cards integrado à API.
- [ ] Painel administrativo com tabela dinâmica.
- [ ] Formulário de cadastro e edição em modal.
- [ ] Validação dos formulários.
- [ ] Interface responsiva.
- [ ] Cadastro de produtos funcionando.
- [ ] Listagem de produtos funcionando.
- [ ] Edição de produtos funcionando.
- [ ] Exclusão de produtos funcionando.
- [ ] Pesquisa de produtos funcionando.
- [ ] Banco de dados com cinco registros iniciais.
- [ ] API integrada ao front-end.
- [ ] README com instruções de instalação e execução.
- [ ] Repositório publicado no GitHub.

## 8. Capacidades avaliadas

### Capacidades técnicas

- Identificar as características e tipos de linguagem de marcação.
- Desenhar leiautes de tela para ambientes web.
- Utilizar linguagem de marcação para desenvolvimento de páginas web.
- Codificar leiautes de página web.
- Utilizar semântica de linguagem de marcação conforme normas.
- Elaborar formulários de página web.
- Aplicar técnicas de estilização de páginas web.
- Utilizar ferramentas gráficas para interface web e mobile.
- Otimizar imagens para aplicação em ambientes web e mobile.

### Capacidades socioemocionais propostas

- Demonstrar autogestão.
- Demonstrar pensamento analítico.
- Demonstrar inteligência emocional.
- Demonstrar autonomia.

## 9. Orientações finais

- A consulta aos materiais desenvolvidos durante as aulas é permitida.
- Cada aluno deverá produzir sua própria solução e compreender o código entregue.
- Testar todas as funcionalidades antes da entrega.
- Entregar o link do repositório GitHub ao professor, conforme o prazo informado em sala.
- A publicação online da API e do banco não é obrigatória; o sistema deverá funcionar localmente para avaliação.

O objetivo desta atividade é demonstrar a capacidade de transformar uma necessidade de negócio em uma aplicação web funcional, organizada e integrada.
