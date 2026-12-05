# Biblioteca Python SQL

Aplicação de terminal para cadastrar e gerenciar livros. O projeto utiliza Python e SQLite para praticar operações CRUD e consultas SQL.

## Funcionalidades

- Cadastrar livros com título, gênero, ano e autor.
- Consultar todos os registros.
- Buscar um livro pelo título.
- Listar livros de um autor.
- Atualizar os dados de um livro.
- Excluir registros.

## Tecnologias

- Python
- SQLite
- InquirerPy

O SQLite mantém os dados em um arquivo local. O InquirerPy fornece os menus interativos utilizados no terminal.

## Como executar

É necessário ter Python instalado. Na pasta do projeto, instale a dependência:

```bash
pip install InquirerPy
```

Execute o programa:

```bash
python biblioteca.py
```

O arquivo `biblioteca.db` é criado na pasta do projeto quando necessário.

## Como o código funciona

O módulo `sqlite3` estabelece a conexão com o banco e executa as instruções SQL. As funções de cadastro, consulta, atualização e exclusão manipulam os registros da tabela `livros`.

O módulo `os` é utilizado para localizar o banco junto ao arquivo Python, evitando que o caminho dependa da pasta atual do terminal.

## Arquivos

- `biblioteca.py`: menus, consultas e operações CRUD.
- `biblioteca.db`: banco de dados SQLite local, criado ou utilizado pelo programa.
- `LICENSE`: licença do projeto.

## Referências

- [Documentação do sqlite3](https://docs.python.org/3/library/sqlite3.html)
- [Documentação do InquirerPy](https://inquirerpy.readthedocs.io/en/latest/)

## Licença

Este projeto utiliza a licença MIT. Consulte o arquivo [LICENSE](LICENSE).
