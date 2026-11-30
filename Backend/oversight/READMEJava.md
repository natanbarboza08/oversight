# Back-end Java — Oversight

Este módulo contém a API principal do Oversight, desenvolvida em Java com Spring Boot. Ele centraliza a autenticação, as permissões de acesso, a validação dos dados recebidos do front-end e a comunicação com o serviço de processamento Python.

## Acesso publicado

- **API:** https://oversight-production-decf3685.up.railway.app
- **Verificação de saúde:** https://oversight-production-decf3685.up.railway.app/api/health
- **Verificação de prontidão e banco:** https://oversight-production-decf3685.up.railway.app/api/ready

A API está hospedada na Railway. O banco PostgreSQL utilizado pelo sistema está hospedado no Neon.

## Tecnologias

- Java 21;
- Spring Boot 3.5;
- Spring Web e Spring Security;
- Spring Data JPA e JDBC;
- PostgreSQL;
- JWT para autenticação;
- BCrypt para hash de senhas;
- Maven para gerenciamento e execução do projeto.

## Estrutura do código

O código-fonte está em `src/main/java/com/senai/oversight` e é separado por responsabilidade:

| Pacote | Responsabilidade |
|---|---|
| `config` | Configurações gerais, segurança, JWT, propriedades e inicialização do administrador. |
| `controller` | Endpoints HTTP que recebem as requisições. |
| `dto` | Objetos usados para transportar e validar os dados de entrada e saída. |
| `model` | Entidades e tipos que representam os usuários e seus estados. |
| `repository` | Acesso aos dados de usuários por meio do Spring Data JPA. |
| `service` | Regras de negócio, validações, padronização, uploads, consultas e integração com Python. |

As classes de serviço concentram as regras para que os controllers permaneçam responsáveis principalmente por receber as requisições e devolver as respostas.

## Autenticação e autorização

O login gera um token JWT, utilizado pelo front-end nas chamadas às rotas protegidas. O filtro de autenticação verifica o token e identifica o usuário da requisição. As senhas são armazenadas com hash BCrypt, e não em texto puro.

O cadastro cria usuários com status pendente. O sistema possui um administrador inicial configurado por variáveis de ambiente, que pode aprovar ou bloquear contas pela área administrativa. As rotas administrativas exigem o perfil `ADMIN`.

## Endpoints principais

A URL base é `https://oversight-production-decf3685.up.railway.app`.

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| POST | `/api/auth/register` | Público | Cria uma conta de usuário. |
| POST | `/api/auth/login` | Público | Autentica o usuário e retorna os dados da sessão/token. |
| GET | `/api/auth/me` | Autenticado | Retorna os dados do usuário da sessão. |
| GET | `/api/health` | Público | Confirma que a API está ativa. |
| GET | `/api/ready` | Público | Verifica a disponibilidade do serviço e executa uma consulta simples no banco. |
| POST | `/api/uploads/validadas` | Autenticado | Recebe as linhas validadas pelo front-end, revalida e encaminha o lote ao ETL Python. |
| GET | `/api/dashboard` | Autenticado | Retorna os indicadores do dashboard; aceita `loteId` como parâmetro opcional. |
| GET | `/api/dashboard/lotes` | Autenticado | Lista os lotes recentes. |
| GET | `/api/admin/usuarios` | Administrador | Lista os usuários cadastrados. |
| PATCH | `/api/admin/usuarios/{id}/status` | Administrador | Atualiza o status de um usuário. |

As respostas de erro são tratadas de forma centralizada pelo componente `ErroHandler`, que organiza respostas para erros de validação, requisições incorretas e falhas inesperadas.

### Diagrama da comunicação da API

O fluxo abaixo representa o caminho principal de envio de um lote. A API Java atua como intermediária entre o front-end, o serviço Python e o banco de dados.

```mermaid
sequenceDiagram
    participant U as Usuário
    participant FE as Front-end Vue
    participant J as API Java
    participant PY as Serviço Python
    participant DB as PostgreSQL / Neon

    U->>FE: Envia planilha
    FE->>J: POST /api/uploads/validadas (JWT)
    J->>J: Autentica e revalida as linhas
    J->>PY: POST /etl (X-ETL-Key)
    PY->>PY: Limpa, padroniza e calcula indicadores
    PY->>DB: Grava lote e resultados
    DB-->>PY: Confirma gravação
    PY-->>J: Retorna resultado do processamento
    J-->>FE: Resposta da operação
    FE->>J: GET /api/dashboard ou /api/dashboard/lotes (JWT)
    J->>DB: Consulta dados analíticos
    DB-->>J: Retorna resultados
    J-->>FE: Entrega indicadores para a interface
    FE-->>U: Exibe relatórios e gráficos
```

## Integração com o serviço Python

Quando recebe um lote, o Java executa validações próprias e monta a requisição encaminhada ao serviço FastAPI. A comunicação utiliza o endereço privado da Railway configurado em `ETL_URL` e o cabeçalho `X-ETL-Key`.

A variável `ETL_KEY` deve possuir exatamente o mesmo valor de `ETL_API_KEY` no serviço Python. Essa chave permite que o ETL reconheça as chamadas autorizadas da API Java.

O Java também consulta, por JDBC, os dados analíticos já gravados no PostgreSQL para montar as respostas do dashboard. O serviço Python é responsável por gravar os resultados do processamento; o Java consulta essas informações para disponibilizá-las ao front-end.

## Banco de dados

A conexão com o PostgreSQL é configurada por `DB_URL`, `DB_USER` e `DB_PASSWORD`. Para a conexão com o Neon, a URL JDBC deve utilizar TLS, normalmente com `sslmode=require`.

O arquivo `src/main/resources/schema.sql` contém a estrutura utilizada pelo sistema e é inicializado pelo projeto durante a inicialização, conforme a configuração `DB_INIT_MODE`. A aplicação utiliza JPA para os dados de usuários e JDBC para consultas relacionadas aos dados analíticos.

## Configuração local

Copie `.env.example` para `.env` e preencha os valores reais. Entre as configurações principais estão:

| Variável | Uso |
|---|---|
| `DB_URL`, `DB_USER`, `DB_PASSWORD` | Conexão com o PostgreSQL. |
| `JWT_SECRET` | Chave usada para assinar os tokens JWT. Deve ser forte e possuir pelo menos 32 bytes. |
| `JWT_EXPIRATION_MINUTES` | Tempo de validade do token. |
| `CORS_ORIGINS` | Origem autorizada do front-end. |
| `ADMIN_NOME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Dados usados para criar o primeiro administrador. |
| `ETL_URL` | Endereço do endpoint `/etl` do serviço Python. |
| `ETL_KEY` | Chave compartilhada com o serviço Python. |
| `DB_INIT_MODE` | Define o modo de inicialização do esquema. |

Para desenvolvimento local, configure `ETL_URL=http://localhost:8000/etl` e `CORS_ORIGINS=http://localhost:5173`. Use a mesma conexão PostgreSQL configurada no serviço Python.

### Executar

Com Java 21 instalado, abra o terminal nesta pasta e execute:

```powershell
.\mvnw.cmd spring-boot:run
```

A API local ficará disponível em `http://localhost:8080`.

### Executar os testes

```powershell
.\mvnw.cmd test
```

## Publicação na Railway

O serviço utiliza `Backend/oversight` como diretório raiz do projeto. As variáveis de ambiente devem ser cadastradas no painel da Railway, sem incluir credenciais no repositório.

Configure a URL do Neon, os dados do administrador, a chave JWT, a origem Vercel em `CORS_ORIGINS` e o endereço privado do serviço Python em `ETL_URL`. A variável `ETL_KEY` deve coincidir com `ETL_API_KEY` do Python.

O domínio público atual da API é:

https://oversight-production-decf3685.up.railway.app

## Segurança

Não publique arquivos `.env` nem compartilhe chaves JWT, credenciais do banco, senha do administrador ou chave ETL. Em produção, mantenha `CORS_ORIGINS` restrito ao domínio real do front-end e utilize HTTPS.
