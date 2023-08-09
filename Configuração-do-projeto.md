## Pre-requisitos

Antes de começar as configurações necessárias para instalação do projeto, é importante que você tenha instalado em sua máquina todos os pré-requisitos necessários. Abaixo será listados todos os programas requeridos juntos com os tutoriais para sua instalação. 

### Docker

Ele será essencial para controlar todos os serviços/aplicações que o projeto utilizará. Caso você ainda não tenha o Docker instalado em sua máquina basta acessar um dos tutoriais abaixo:
- Documentação oficial: https://docs.docker.com/
- Docker Desktop (Windows): https://docs.docker.com/desktop/install/windows-install/
- Docker Desktop (Linux): https://docs.docker.com/desktop/install/linux-install/
- Docker CLI (Linux): https://docs.docker.com/engine/install/ubuntu/

## Ambiente de desenvolvimento integrado

Para a configuração do ambiente siga o passo-a-passo abaixo:

1. Clone o repositório em sua máquina
2. Abra a pasta onde você clonou o repositório no vscode
3. Em um terminal dentro do repositório que você clonou execute o seguinte comando para construir os container necessários para o desenvolvimento: `docker-compose up -d workspace api-migration api web`
3. Dentro do vscode instale a extensão `Dev Containers`
4. No vscode faça o seguinte comando: `Ctrl+Shift+P`. Procure pelo comando `Dev Containers: Open Folder in Container` e o selecione.
5. Caso apareça uma mensagem de erro informando que não foi encontrado o workspaces, clique no botão e selecione a pasta que você clonou do repositório (_finance.app_).
6. O vscode deverá abrir o ambiente do workspace localizado dentro do container Docker. Esse será seu ambiente de desenvolvimento, nele há tudo o que você precisa para programar, versão correto do node, npm, yarn, extensões do vscode, etc.
7. Para começar o desenvolvimento basta agora, dentro do container do workspace, ir nos diretórios do _backend_ e _frontend_, executar os comandos para instalar as bibliotecas (`npm i`)

Para executar a aplicação temos dois containers separados para cada dominio: api e web.

Para executar a API, siga os passos:

1. Em um terminal, acesse o diretório onde esta o clone do finance.app e execute o comando: `docker-compose up -d api-migration api`
2. Após tudo ser executado, verifique se o container esta rodando com o comando: `docker-compose ps`. O container do API deverá estar UP.

Para executar a WEB, siga os passos:

1. Em um terminal, acesse o diretório onde esta o clone do finance.app e execute o comando: `docker-compose up -d web`
2. Após tudo ser executado, verifique se o container esta rodando com o comando: `docker-compose ps`. O container do WEB deverá estar UP.
3. Na pasta do frontend, copie o conteúdo do arquivo `.env.example` para um novo arquivo `.env`

Após executar todos os comandos acima rodando novamente `docker-compose ps` deve aparecer 4 containers ativos (api, web, workspace e datasource).

A conexão com o banco de dados você pode fazer com o gerenciador de bancos de dados da sua preferência, caso queira uma recomendação utilize o dbeaver ([Instalação](https://dbeaver.io/download/)).

Segue as credenciais para ambiente de desenvolvimento:

**HOST**: localhost
**USER**: finance
**PASSWORD**: app

> Caso você tenha algum problema executando o container do _Workspace_ dentro do VSCODE também é possível executa-lo fora, basta estar dentro da pasta do repositório e em um terminal rodar o seguinte comando: `docker-compose up -d workspace`. Para entrar dentro do container: `docker-compose exec workspace zsh`
