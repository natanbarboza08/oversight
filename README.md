# Oversight

O **Oversight** é uma aplicação web para importar planilhas de clientes, validar e padronizar os dados e gerar relatórios e indicadores para apoiar a análise das informações. O projeto é dividido em quatro partes: interface web, API Java, serviço de processamento Python e banco de dados PostgreSQL.

## Acesso ao sistema

- **Aplicação web:** https://oversight-delta.vercel.app
- **API Java:** https://oversight-production-decf3685.up.railway.app
- **Banco de dados:** PostgreSQL hospedado no Neon.
- **Processamento Python:** serviço interno na Railway, acessado pela API Java pela rede privada da plataforma.

O serviço Python não precisa de um domínio público para participar do fluxo normal do sistema. A comunicação entre Java e Python acontece internamente na Railway.

## Como o sistema funciona

1. O usuário acessa o front-end e envia uma planilha nos formatos aceitos pela aplicação.
2. O Vue realiza a leitura e as validações iniciais, apresenta os problemas encontrados e encaminha as linhas válidas para a API Java.
3. A API Java verifica a autenticação, valida novamente os dados recebidos e encaminha o lote ao serviço Python usando uma chave compartilhada.
4. O serviço Python realiza uma nova etapa de limpeza e padronização, calcula os indicadores e grava o lote e os resultados no PostgreSQL do Neon.
5. A API Java consulta os dados persistidos e disponibiliza as informações para as telas de relatórios e gráficos.

Essa divisão permite que cada parte tenha uma responsabilidade específica: a interface cuida da interação com o usuário, o Java centraliza as regras de acesso e a comunicação entre serviços, e o Python executa o tratamento e a análise dos dados.

### Diagrama da arquitetura

O diagrama abaixo resume a comunicação entre os componentes do Oversight. O serviço Python permanece privado e recebe chamadas da API Java pela rede interna da Railway.

```mermaid
flowchart LR
    U[Usuário] --> FE[Front-end Vue na Vercel]
    FE -->|HTTPS /api| JAVA[API Java Spring Boot na Railway]
    JAVA -->|ETL_URL + X-ETL-Key
rede privada| PY[Serviço Python FastAPI na Railway]
    PY -->|Grava lotes e resultados| DB[(PostgreSQL no Neon)]
    JAVA -->|Consulta usuários e dados analíticos| DB
    JAVA -->|Respostas de relatórios e gráficos| FE
```

### Diagrama do processamento de uma planilha

```mermaid
flowchart TD
    A[Usuário seleciona a planilha] --> B[Vue lê os dados e executa validações iniciais]
    B --> C[Exibe linhas com problemas]
    B --> D[Encaminha linhas válidas à API Java]
    D --> E[Java autentica e revalida os dados]
    E --> F[Java envia o lote ao serviço Python]
    F --> G[Python limpa e padroniza os dados]
    G --> H[Python calcula indicadores e insights]
    H --> I[(PostgreSQL / Neon)]
    I --> J[Java consulta os resultados]
    J --> K[Front-end apresenta relatórios e gráficos]
```

## Tecnologias utilizadas

| Parte | Tecnologias | Responsabilidade |
|---|---|---|
| Front-end | Vue 3, Vite, Pinia, Vue Router, Axios, Tailwind CSS e Chart.js | Interface, leitura de planilhas, validações iniciais, navegação e visualização dos resultados. |
| Back-end | Java 21, Spring Boot, Spring Security, Spring Data JPA, JDBC e Maven | Autenticação, autorização, validação dos dados, comunicação com o ETL e consulta ao banco. |
| Processamento | Python, FastAPI, pandas, NumPy, SciPy e SQLAlchemy | Limpeza, padronização, cálculos estatísticos e gravação dos resultados. |
| Banco de dados | PostgreSQL no Neon | Armazenamento de usuários, lotes, clientes, contratos e informações analíticas. |
| Hospedagem | Vercel e Railway | Publicação da interface e dos serviços de back-end. |

## Estrutura do repositório

```text
oversight-main/
├── Frontend/                 # Aplicação Vue
├── Backend/
│   └── oversight/            # API Java com Spring Boot
├── analytics-python/         # API FastAPI e processamento dos dados
└── readmeGeral.md            # Documentação geral
```

Os arquivos de documentação estão nomeados como `README.md` (para a documentação geral), `Frontend/READMEFE.md` (para a documentação do frontend), `Backend/oversight/READMEJava.md` (para a documentação da API Java) e `analytics-python/READMEPython.md` (para a documentação do serviço Python).

## Executar o projeto localmente

### Requisitos

- Node.js 22.12 ou superior;
- Java 21;
- Python 3.12 ou superior;
- acesso a um banco PostgreSQL compatível. O projeto utiliza Neon como banco hospedado.

### 1. Configurar as variáveis de ambiente

Crie os arquivos `.env` a partir dos modelos `.env.example` existentes em `Backend/oversight`, `analytics-python` e `Frontend`.

Configure os dados de conexão do Neon nos serviços Java e Python, apontando ambos para o mesmo banco. No Java, configure também `JWT_SECRET`, os dados do administrador inicial, `ETL_URL` e `ETL_KEY`. No Python, configure `ETL_API_KEY` com o mesmo valor usado em `ETL_KEY`. As chaves devem ser secretas e não devem ser enviadas ao Git.

Para execução local, o endereço do ETL é `http://localhost:8000/etl` e a URL base do front-end para a API é `http://localhost:8080/api`.

### 2. Iniciar o serviço Python

No primeiro terminal:

```powershell
Set-Location analytics-python
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn api:app --host 0.0.0.0 --port 8000
```

### 3. Iniciar a API Java

No segundo terminal:

```powershell
Set-Location Backend\oversight
.\mvnw.cmd spring-boot:run
```

O Spring inicializa o esquema do banco durante a inicialização. A API fica disponível localmente em `http://localhost:8080`.

### 4. Iniciar o front-end

No terceiro terminal:

```powershell
Set-Location Frontend
Copy-Item .env.example .env
npm ci
npm run dev
```

Acesse o endereço local informado pelo Vite, normalmente `http://localhost:5173`.

## Publicação e configuração dos serviços

### Vercel — front-end

O projeto do front-end utiliza a pasta `Frontend` como diretório raiz. A variável de ambiente `VITE_API_URL` deve apontar para a API Java, incluindo o sufixo `/api`:

```text
VITE_API_URL=https://oversight-production-decf3685.up.railway.app/api
```

O comando de build é `npm run build` e a pasta gerada é `dist`. O arquivo `Frontend/vercel.json` configura o redirecionamento necessário para que as rotas do Vue Router funcionem ao acessar uma página diretamente.

### Railway — API Java

O serviço Java utiliza `Backend/oversight` como diretório raiz. As variáveis principais são `DB_URL`, `DB_USER`, `DB_PASSWORD`, `JWT_SECRET`, `JWT_EXPIRATION_MINUTES`, `CORS_ORIGINS`, `ADMIN_NOME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `ETL_URL`, `ETL_KEY` e `DB_INIT_MODE`.

`CORS_ORIGINS` deve conter a origem do front-end, sem caminho adicional. A variável `ETL_URL` deve apontar para o endereço privado do serviço Python, terminando em `/etl`. `ETL_KEY` deve ser igual a `ETL_API_KEY` configurada no Python.

### Railway — serviço Python

O serviço Python utiliza `analytics-python` como diretório raiz. Ele recebe as linhas encaminhadas pela API Java, valida a chave enviada no cabeçalho `X-ETL-Key`, executa o processamento e persiste os resultados no Neon.

A variável `ETL_API_KEY` deve corresponder à `ETL_KEY` do Java. Também são necessárias as variáveis de conexão com o banco: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` e `DB_SSLMODE`.

O serviço permanece acessível pela rede privada da Railway. Para o funcionamento normal do sistema, não é necessário criar um domínio público para o Python.

## Rotas principais da API Java

A URL base pública da API é `https://oversight-production-decf3685.up.railway.app`.

| Método | Rota | Finalidade |
|---|---|---|
| POST | `/api/auth/register` | Cadastrar usuário. |
| POST | `/api/auth/login` | Realizar login e obter o token de autenticação. |
| GET | `/api/auth/me` | Consultar os dados do usuário autenticado. |
| GET | `/api/health` | Verificar se a API está ativa. |
| GET | `/api/ready` | Verificar a disponibilidade da API e a conexão com o banco. |
| POST | `/api/uploads/validadas` | Receber e processar um lote de linhas validadas. |
| GET | `/api/dashboard` | Consultar os indicadores do dashboard; aceita o parâmetro opcional `loteId`. |
| GET | `/api/dashboard/lotes` | Consultar os lotes recentes. |
| GET | `/api/admin/usuarios` | Listar usuários (acesso administrativo). |
| PATCH | `/api/admin/usuarios/{id}/status` | Alterar o status de um usuário (acesso administrativo). |

As rotas protegidas exigem autenticação. As rotas administrativas exigem um usuário com perfil `ADMIN`.

## Documentação e testes do serviço Python

O FastAPI possui as rotas `GET /saude` e `GET /pronto`. A primeira verifica se o serviço está ativo; a segunda também verifica a chave do ETL e a conexão com o banco.

A documentação interativa em `/docs` e o esquema `/openapi.json` ficam desabilitados por padrão. Para habilitá-los em um ambiente de desenvolvimento ou validação, configure `ENABLE_API_DOCS=true`. O código atual não disponibiliza a rota `/redoc`.

A rota `POST /testar`, usada para testar limpeza e cálculos sem gravar um lote, também fica desabilitada por padrão e só é habilitada com `ENABLE_ETL_TEST_ENDPOINT=true`. Essas opções devem ser usadas de forma controlada e não substituem a comunicação privada entre Java e Python.

## Segurança e cuidados

- Não inclua arquivos `.env`, senhas, tokens ou chaves no repositório.
- Use uma chave `JWT_SECRET` forte e uma chave exclusiva para a comunicação do ETL.
- Mantenha `ETL_KEY` e `ETL_API_KEY` iguais, mas não compartilhe esses valores publicamente.
- Restrinja `CORS_ORIGINS` ao domínio do front-end.
- O cadastro cria usuários pendentes; um administrador pode aprovar ou bloquear contas pela área administrativa.

## Verificações locais

Os comandos abaixo ajudam a verificar cada parte antes de uma nova publicação:

```powershell
# Front-end
Set-Location Frontend
npm ci
npm run build

# Back-end Java
Set-Location ..\Backend\oversight
.\mvnw.cmd test

# Processamento Python
Set-Location ..\..\analytics-python
python -m compileall -q .
```
