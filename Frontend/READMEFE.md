# Front-end — Oversight

Esta pasta contém a interface web do Oversight. Ela permite que o usuário acesse o sistema, envie planilhas, acompanhe os lotes processados e visualize relatórios e gráficos.

## Acesso publicado

https://oversight-delta.vercel.app

A aplicação está hospedada na Vercel. A comunicação com os dados e as operações do sistema é feita pela API Java publicada na Railway; o front-end não acessa o PostgreSQL diretamente.

## Tecnologias

- **Vue 3:** construção das telas e componentes.
- **Vite:** servidor de desenvolvimento e ferramenta de build.
- **Vue Router:** navegação entre páginas.
- **Pinia:** gerenciamento dos estados de autenticação e de upload.
- **Axios:** comunicação HTTP com a API Java.
- **Tailwind CSS:** estilos e organização visual.
- **Chart.js:** criação dos gráficos.
- **XLSX:** leitura de planilhas no navegador.

O projeto utiliza Node.js 22.12 ou superior. As dependências e os comandos estão definidos em `package.json`.

## Organização das pastas

```text
Frontend/
├── src/
│   ├── components/       # Componentes reutilizáveis da interface
│   ├── layouts/          # Estrutura compartilhada das páginas internas
│   ├── router/           # Rotas e regras de navegação
│   ├── services/         # Configuração do Axios e chamadas à API
│   ├── stores/           # Estados globais com Pinia
│   ├── views/             # Páginas do sistema
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── .env.example
├── package.json
└── vercel.json
```

### Principais telas

- `Home.vue`: página inicial.
- `Login.vue` e `Cadastro.vue`: autenticação e criação de conta.
- `Upload.vue`: envio da planilha e apresentação do resultado da validação inicial.
- `Relatorios.vue`: consulta aos lotes e informações processadas.
- `Graficos.vue`: apresentação visual dos indicadores.
- `AdminUsuarios.vue`: gerenciamento de usuários por administradores.

### Stores e serviços

- `stores/auth.js`: mantém as informações da sessão, o token e os dados do usuário. O armazenamento da sessão considera a opção de manter o login.
- `stores/uploadStore.js`: concentra o estado relacionado ao arquivo enviado, aos dados lidos e ao resultado das validações.
- `services/api.js`: configura a instância do Axios, a URL base e os interceptadores que incluem o token nas requisições protegidas e tratam respostas de autenticação inválida.

## Executar localmente

### 1. Instalar os requisitos

Instale Node.js 22.12 ou superior. Depois, abra um terminal na pasta `Frontend`.

### 2. Configurar a API

Copie o arquivo de exemplo:

```powershell
Copy-Item .env.example .env
```

No arquivo `.env`, configure `VITE_API_URL` com a URL base da API Java. Para execução local:

```env
VITE_API_URL=http://localhost:8080/api
```

Para apontar para a API publicada:

```env
VITE_API_URL=https://oversight-production-decf3685.up.railway.app/api
```

### 3. Instalar dependências e iniciar

```powershell
npm ci
npm run dev
```

O Vite exibirá o endereço local para abrir no navegador, normalmente `http://localhost:5173`.

## Build de produção

Para gerar os arquivos otimizados:

```powershell
npm run build
```

Os arquivos serão gerados na pasta `dist`. Para testar localmente a versão de produção:

```powershell
npm run preview
```

## Publicação na Vercel

A configuração de publicação utiliza:

- Diretório raiz: `Frontend`;
- Comando de build: `npm run build`;
- Diretório de saída: `dist`;
- Variável de ambiente: `VITE_API_URL` apontando para a API Java e terminando em `/api`.

O arquivo `vercel.json` contém a regra de fallback para o Vue Router. Ela permite abrir diretamente rotas internas, sem que a Vercel retorne uma página não encontrada ao atualizar o navegador.

## Fluxo de comunicação

1. O usuário seleciona uma planilha na tela de upload.
2. A aplicação lê os dados no navegador e executa as validações iniciais.
3. As linhas com problemas são apresentadas para conferência; as linhas válidas são encaminhadas à API Java.
4. A API Java revalida os dados e aciona o serviço Python.
5. Após o processamento e a gravação no banco, o front-end consulta a API para apresentar os relatórios e gráficos.

### Diagrama do fluxo no front-end

```mermaid
flowchart TD
    A[Usuário acessa o Oversight] --> B{Está autenticado?}
    B -->|Não| C[Tela de login ou cadastro]
    B -->|Sim| D[Área interna do sistema]
    C -->|Login concluído| D
    D --> E[Seleciona uma planilha em Upload]
    E --> F[Leitura dos dados no navegador]
    F --> G[Validações iniciais e apresentação de problemas]
    G --> H[Envio das linhas válidas com Axios]
    H --> I[API Java]
    I --> J[Consulta de relatórios e indicadores]
    J --> K[Relatórios e gráficos exibidos na interface]
```

### Diagrama da organização interna

O front-end é dividido em partes com responsabilidades específicas. As telas ficam em `views`, os elementos reutilizáveis em `components`, o estado compartilhado em `stores`, a comunicação HTTP em `services` e o controle de navegação em `router`.

```mermaid
flowchart TD
    A[main.js] --> B[App.vue]
    B --> C[Vue Router]
    C --> D[Views - páginas do sistema]
    D --> E[Components - elementos reutilizáveis]
    D --> F[Pinia Stores]
    F --> G[auth.js - sessão e usuário]
    F --> H[uploadStore.js - arquivo e validações]
    D --> I[services/api.js]
    I --> J[Axios]
    J --> K[API Java - Railway]
```

## Cuidados

- Não coloque senhas, tokens ou chaves de integração no código do front-end.
- `VITE_API_URL` é uma configuração pública de endereço, não deve conter credenciais.
- As permissões das telas são complementadas pela proteção aplicada no back-end; esconder uma página no navegador não substitui a autorização da API.

## Verificação

Antes de publicar alterações, execute:

```powershell
npm ci
npm run build
```
