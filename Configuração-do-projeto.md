## Pre-requisitos

Antes de começar as configurações necessárias para instalação do projeto, é importante que você tenha instalado em sua máquina todos os pré-requisitos necessários. Abaixo será listados todos os programas requeridos juntos com os tutoriais para sua instalação. 

### Docker

Ele será essencial para controlar todos os serviços/aplicações que o projeto utilizará. Caso você ainda não tenha o Docker instalado em sua máquina basta acessar um dos tutoriais abaixo:
- Documentação oficial: https://docs.docker.com/
- Docker Desktop (Windows): https://docs.docker.com/desktop/install/windows-install/
- Docker Desktop (Linux): https://docs.docker.com/desktop/install/linux-install/
- Docker CLI (Linux): https://docs.docker.com/engine/install/ubuntu/

### NodeJS

Nesse projeto é utilizado o NodeJS na versão 18 como engine javascript.

- Guia de instalação e download: https://nodejs.org/en/download

## Configuração

Siga o passo-a-passo da configuração inicial do projeto:

1. Clone o repositório do _finance.app_ em sua máquina.
2. Entre no diretório do repositório e execute o comando dentro dos diretórios frontend e backend: `npm install`
3. Após executar este comando, agora você terá executar o _container_ do banco de dados da aplicação. Execute o seguinte comando em seu terminal: `docker-compose up -d finance_app`
4. Com o banco de dados rodando, entre no diretório backend e execute o comando: `npm run typeorm migration:run`
4. Depois disso você executar dentro de cada diretório (frontend e backend) os comandos respectivamente: `npm run dev` e `npm run dev:server`. Cada um dos serviços irá executar em uma terminal diferente.
5. Se nenhum erro foi exibido o projeto esta pronto para ser utilizado.
