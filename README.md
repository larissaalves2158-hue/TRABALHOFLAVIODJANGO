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







## Atividade M2 – Parte 2

### Integração com banco de dados relacional MySQL

Na segunda etapa do projeto SONORA – Minha Coleção de Álbuns, foi realizada a integração do backend Django com o banco de dados relacional MySQL, substituindo o SQLite utilizado anteriormente.

### Tecnologias utilizadas

- Python
- Django
- React
- Vite
- MySQL Server 8.4.13
- MySQL Workbench
- MySQLclient
- Python-dotenv
- Git e GitHub

### Configuração do banco de dados

1. Instalar o MySQL Server 8.4 ou superior e o MySQL Workbench.
2. Criar o banco de dados `sonora`.
3. Criar o usuário `sonora_user` e conceder permissões sobre o banco sonora.
4. Copiar o arquivo `.env.example` para um arquivo `.env` e preencher as credenciais locais.
5. Criar e ativar o ambiente virtual Python.
6. Instalar as dependências do projeto.

`python -m pip install -r requirements.txt`

### Criação das tabelas

`python config/manage.py migrate`

### Importação dos dados iniciais

Em um banco novo e vazio, executar:

`python config/manage.py loaddata config/albuns_iniciais.json`

### Inicialização do backend

`python config/manage.py runserver`

Endereço: http://127.0.0.1:8000/

### Inicialização do frontend

Em um segundo terminal, executar:

`cd frontend`

`npm install`

`npm run dev`

Endereço: http://localhost:5173/

### Testes realizados

- Conexão entre Python e MySQL.
- Integração entre Django e MySQL.
- Criação automática das tabelas por meio das migrations.
- Importação dos oito álbuns iniciais.
- Cadastro de novos álbuns pela interface React.
- Persistência dos dados após a reinicialização do sistema.

### Segurança

As credenciais de acesso ao banco de dados são armazenadas em variáveis de ambiente. O arquivo `.env` não é disponibilizado no repositório, garantindo que as senhas locais não sejam publicadas.

### Conclusão

A integração com o MySQL permite o armazenamento persistente dos registros, mantendo a comunicação entre o frontend React, o backend Django e o banco de dados relacional.