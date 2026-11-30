# Processamento Python — Oversight

Este módulo é responsável pelo tratamento e pela análise dos dados enviados pelo back-end Java. Ele recebe as linhas do lote, realiza uma etapa adicional de limpeza e validação, calcula indicadores estatísticos e grava os resultados no PostgreSQL hospedado no Neon.

## Como o serviço é utilizado

O serviço Python é executado na Railway como um serviço privado. A API Java se comunica com ele pela rede interna da plataforma, por meio da URL configurada em `ETL_URL`. Portanto, o funcionamento normal do Oversight não depende de um domínio público para o Python.

A API Java envia uma requisição `POST` para `/etl`, incluindo o conteúdo do lote e o cabeçalho `X-ETL-Key`. O serviço compara essa chave com `ETL_API_KEY` antes de aceitar o processamento.

## Tecnologias

- **Python:** linguagem utilizada no processamento.
- **FastAPI:** disponibiliza os endpoints do serviço.
- **pandas:** organiza e transforma os dados em tabelas.
- **NumPy:** dá suporte a operações numéricas.
- **SciPy:** calcula medidas estatísticas e correlações.
- **SQLAlchemy e psycopg:** conectam o serviço ao PostgreSQL.
- **Pydantic:** valida a estrutura da requisição recebida pela API.

As dependências estão listadas em `requirements.txt`.

## Organização dos arquivos

```text
analytics-python/
├── amostras/
│   └── clientes.json       # Dados de exemplo para testes
├── analise.py              # Cálculo dos indicadores estatísticos
├── api.py                  # Endpoints FastAPI
├── banco.py                # Conexão e gravação no PostgreSQL
├── config.py               # Leitura das configurações de ambiente
├── insights.py             # Geração de observações textuais
├── limpeza.py              # Limpeza, padronização e validação dos dados
├── main.py                 # Orquestração do processamento do lote
├── testar_conexao.py       # Verificação auxiliar da conexão
├── requirements.txt        # Dependências Python
├── Dockerfile              # Imagem usada na publicação
└── railway.json             # Configuração de deploy e health check
```

## Etapas do processamento

### 1. Recebimento do lote

A rota `POST /etl` recebe o nome do arquivo, a quantidade de linhas recebidas, as contagens informadas pelo Java e a lista de linhas válidas. O endpoint exige a chave de integração no cabeçalho `X-ETL-Key`.

### 2. Limpeza e padronização

O módulo `limpeza.py` prepara os dados para a análise. Entre os tratamentos realizados estão:

- remoção de espaços desnecessários no início e no fim dos textos;
- padronização de códigos de clientes e níveis em letras maiúsculas;
- padronização dos nomes de consultores;
- reconhecimento e padronização de nomes de segmentos;
- padronização dos serviços contratados e remoção de serviços repetidos;
- conversão de valores de faturamento para formato numérico;
- conversão de datas para um formato consistente;
- verificação de campos obrigatórios, valores inválidos, níveis permitidos, faturamento negativo e códigos de cliente duplicados.

Mesmo que o Java já tenha validado as linhas, o Python repete verificações importantes. Essa segunda etapa funciona como uma proteção adicional antes de salvar e analisar os dados.

As linhas recusadas e os avisos de qualidade são considerados no resultado do tratamento. Quando há padronizações, o processamento também registra contagens e exemplos de segmentos corrigidos.

### 3. Cálculo dos indicadores

O módulo `analise.py` utiliza os dados tratados para gerar informações gerais e agrupadas. Entre os resultados calculados estão:

- total de clientes e faturamento total;
- média, mediana, desvio padrão, valores mínimo e máximo e primeiro e terceiro quartis do faturamento;
- moda do segmento, nível de cliente e serviço mais frequentes;
- média de serviços por cliente e coeficiente de variação;
- resultados agrupados por segmento, nível e consultor;
- quantidade de clientes e faturamento por mês, incluindo meses sem contratação no intervalo analisado;
- serviços mais contratados;
- correlação de Pearson e Spearman entre quantidade de serviços e faturamento, quando há dados suficientes;
- lista dos cinco clientes com maior faturamento;
- indicadores de qualidade, como linhas recebidas, válidas, inválidas e correções realizadas.

O módulo `insights.py` transforma parte desses resultados em observações textuais para facilitar a leitura dos relatórios.

### 4. Gravação dos resultados

O módulo `main.py` coordena as etapas de processamento. O módulo `banco.py` gerencia a conexão e a gravação das informações no PostgreSQL, incluindo os dados do lote e os resultados analíticos. Depois disso, a API Java consulta os dados persistidos e os disponibiliza para o front-end.

### Diagrama interno do processamento

```mermaid
flowchart TD
    A[API Java envia POST /etl] --> B[FastAPI recebe a requisição]
    B --> C{Chave X-ETL-Key válida?}
    C -->|Não| D[Rejeita a requisição]
    C -->|Sim| E[main.py inicia o processamento]
    E --> F[limpeza.py trata e valida os dados]
    F --> G{Existem linhas aproveitáveis?}
    G --> H[analise.py calcula estatísticas e agrupamentos]
    G --> I[Registra linhas recusadas e avisos]
    H --> J[insights.py gera observações textuais]
    I --> K[banco.py grava os dados do lote e resultados]
    J --> K
    K --> L[(PostgreSQL no Neon)]
    L --> M[API Java consulta os dados]
```

## Endpoints

| Método | Rota | Finalidade |
|---|---|---|
| GET | `/saude` | Informa se o serviço está ativo. |
| GET | `/pronto` | Confere a configuração da chave do ETL e testa a conexão com o banco. |
| POST | `/etl` | Recebe, processa e grava um lote. Exige `X-ETL-Key`. |
| POST | `/testar` | Executa limpeza e cálculos sem gravar um lote; fica desabilitado por padrão. |

## Documentação interativa da API

Por padrão, o FastAPI é iniciado com a documentação interativa desabilitada. Para habilitar `/docs` e `/openapi.json` em um ambiente de desenvolvimento ou validação, configure:

```env
ENABLE_API_DOCS=true
```

Depois, com o serviço em execução e acessível, abra `/docs` no endereço correspondente. Como o serviço está configurado para funcionar de forma privada na Railway, uma consulta direta pelo navegador fora da rede privada exige que seja criado um domínio público temporário ou permanente para esse serviço. Isso não é necessário para a comunicação normal com a API Java.

A rota `/redoc` não está habilitada na configuração atual. A rota de teste `/testar` também exige habilitação separada por meio de `ENABLE_ETL_TEST_ENDPOINT=true`; mantenha-a desativada em produção, salvo necessidade específica de validação controlada.

## Configuração local

Copie `.env.example` para `.env` e informe os dados do PostgreSQL. O Java e o Python devem utilizar o mesmo banco e a mesma credencial de acesso.

| Variável | Uso |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Dados de conexão com o PostgreSQL. |
| `DB_SSLMODE` | Modo de segurança da conexão; para Neon, utilize `require`. |
| `ETL_API_KEY` | Chave que deve corresponder à `ETL_KEY` configurada no Java. |
| `ENABLE_API_DOCS` | Habilita ou desabilita `/docs` e `/openapi.json`. |
| `ENABLE_ETL_TEST_ENDPOINT` | Habilita ou desabilita a rota de teste `/testar`. |

### Instalar e iniciar

Com Python 3.12 ou superior, execute na pasta `analytics-python`:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn api:app --host 0.0.0.0 --port 8000
```

Localmente, o serviço ficará disponível em `http://localhost:8000`. A verificação de prontidão pode ser acessada em `http://localhost:8000/pronto`.

## Publicação na Railway

O diretório raiz do serviço é `analytics-python`. A publicação utiliza o `Dockerfile` e as configurações de `railway.json`, incluindo a rota `/pronto` como verificação de saúde.

Cadastre as variáveis de conexão com o Neon e `ETL_API_KEY` no painel da Railway. Configure o Java para chamar o endpoint privado `/etl` deste serviço e mantenha a mesma chave nos dois serviços. Não é necessário disponibilizar um domínio público para o uso interno.

## Verificação local

Para verificar se os arquivos Python compilam corretamente:

```powershell
python -m compileall -q .
```

A rota `/testar` pode ser habilitada em ambiente local para conferir o resultado da limpeza e dos cálculos sem gravar os dados no banco. Não habilite essa rota publicamente sem avaliar a necessidade e os controles de acesso.
