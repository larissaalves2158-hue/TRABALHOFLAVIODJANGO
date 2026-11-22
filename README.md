# SONORA - Minha coleção de Álbuns

Projeto avaliativo M2

## Integrantes
Bruno Rodrigues Silva Pires - 11261104258
Larissa Alves da Silva - 11261104176
Rafael Yamamoto Kubo Silva Vieira - 11261106029
Gabriel do Prado Teixeira - 11261103352

## Sobre o projeto
O SONORA é um sistema web para cadastrar, listar, avaliar e pesquisar álbuns musicais.

Tecnologias
- Python e Django (backend)
- React e Vite (frontend)
- SQLite (banco de dados)

## Como executar o backend

Abra o terminal na pasta principal do projeto.

Instale as dependências:

python -m pip install -r requirements.txt

Crie as tabelas do banco:

python config/manage.py migrate

Importe os álbuns iniciais:

python config/manage.py loaddata config/albuns_iniciais.json

Inicie o servidor:

python config/manage.py runserver

Acesse:
http://127.0.0.1:8000/api/albuns/

Admin:
http://127.0.0.1:8000/admin/

Para acessar o Admin, crie um administrador:

python config/manage.py createsuperuser

## Como executar o frontend

Abra outro terminal na pasta principal.

Entre na pasta frontend:

cd frontend

Instale as dependências:

npm install

Inicie o React:

npm run dev

Acesse:
http://localhost:5173/

No Windows PowerShell, se npm for bloqueado,
utilize npm.cmd no lugar de npm.

## Funcionalidades

- Cadastro de álbuns
- Listagem dos álbuns
- Validação de ano e avaliação
- Pesquisa por título
- Resumo com quantidade, média e melhor álbum
- Mensagens de erro
- Integração entre React e Django

## Observações

O arquivo db.sqlite3 não acompanha a entrega.

O banco é criado com as migrations do Django.

Os álbuns iniciais são importados pelo arquivo
config/albuns_iniciais.json.

O Django deve funcionar na porta 8000 e o
React na porta 5173.