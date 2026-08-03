# PDF RAG Assistant

Sistema de perguntas e respostas baseado em **Retrieval-Augmented Generation (RAG)** utilizando **LangChain**, **ChromaDB** e **OpenAI Embeddings**.

O projeto indexa documentos PDF de uma pasta local, gera embeddings vetoriais, armazena os vetores em um banco persistente (ChromaDB) e responde perguntas utilizando apenas o conteúdo recuperado da base de conhecimento.

## Arquitetura

Fluxo do sistema:

`PDFs -> Loader -> Text Splitter -> Embeddings -> ChromaDB -> Similarity Search -> Prompt -> OpenAI LLM -> Resposta`

## Tecnologias utilizadas

* Python
* LangChain
* ChromaDB
* OpenAI API
* python-dotenv

## Estrutura do projeto

```text
pdf-rag-assistant/
├── base/               # PDFs utilizados como base de conhecimento
├── db/                 # Banco vetorial persistente gerado pelo ChromaDB
├── criar_db.py          # Criação da base vetorial
├── main.py             # Aplicação de perguntas e respostas
├── .env                # Chave da API da OpenAI (não versionado)
├── .gitignore
├── README.md
└── requirements.txt
```

## Como funciona

### 1. Indexação dos documentos

O arquivo `criar_db.py` realiza três etapas:

* Carrega todos os PDFs da pasta `base/`
* Divide os documentos em chunks de texto
* Gera embeddings utilizando `OpenAIEmbeddings`
* Persiste os vetores em `db/`

Principais parâmetros utilizados:

* `chunk_size = 2000`
* `chunk_overlap = 500`

Esses valores permitem preservar contexto entre trechos consecutivos.

### 2. Consulta à base

O arquivo `main.py`:

* Recebe uma pergunta do usuário
* Gera o embedding da pergunta
* Realiza busca por similaridade no ChromaDB (`k=3`)
* Filtra resultados com relevância mínima de `0.7`
* Monta um prompt contendo apenas os trechos recuperados
* Envia o prompt para o modelo da OpenAI
* Exibe a resposta no terminal

## Instalação

Clone o repositório:

```bash
git clone https://github.com/SEU_USUARIO/pdf-rag-assistant.git
cd pdf-rag-assistant
```

Crie um ambiente virtual:

```bash
python -m venv .venv
```

Ative o ambiente:

### Windows

```bash
.venv\\Scripts\\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

## Configuração

Crie um arquivo `.env`:

```env
OPENAI_API_KEY=sua_chave_da_openai
```

## Adicionando documentos

Coloque os arquivos PDF dentro da pasta:

```text
base/
```

Exemplo:

```text
base/
├── manual.pdf
├── contrato.pdf
└── documentacao.pdf
```

## Criando a base vetorial

Execute:

```bash
python criar_db.py
```

Será criada a pasta:

```text
db/
```

contendo os vetores persistentes do ChromaDB.

## Executando o assistente

Após criar a base:

```bash
python main.py
```

Exemplo:

```text
Digite sua pergunta: Qual é o prazo de garantia do equipamento?
```

O sistema buscará os trechos semanticamente mais relevantes e responderá utilizando apenas o conteúdo encontrado nos documentos.

## Exemplo de funcionamento

Entrada:

```text
Digite sua pergunta: O que é um contrato de prestação de serviços?
```

Saída:

```text
Com base nos documentos fornecidos, um contrato de prestação de serviços é um acordo entre...
```

## Critério de relevância

A aplicação utiliza:

```python
db.similarity_search_with_relevance_scores(pergunta, k=3)
```

Se o melhor resultado possuir score inferior a `0.7`, o sistema informa que nenhuma informação relevante foi encontrada.

## Possíveis melhorias

* Interface Web (Streamlit ou FastAPI)
* Upload dinâmico de PDFs
* Histórico de conversas
* Memória de contexto
* Suporte a múltiplos bancos vetoriais
* Suporte a outros provedores de embeddings
* Docker
* API REST para integração externa

## Licença

Projeto desenvolvido para fins de estudo, demonstração e portfólio utilizando LangChain e ChromaDB.
