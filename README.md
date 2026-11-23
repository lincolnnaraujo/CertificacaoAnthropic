# Certificação Anthropic — Scripts de Estudo

Repositório pessoal com scripts Python usados nos estudos para a certificação Anthropic, explorando a Claude API através do SDK oficial [`anthropic`](https://pypi.org/project/anthropic/).

## Pré-requisitos

- Python 3.10 ou superior
- Uma chave de API da Anthropic ([gerar chave](https://platform.claude.com/settings/keys))

## Configuração

### 1. Clonar o repositório

```bash
git clone <url-do-repositorio>
cd CertificacaoAnthopic
```

### 2. Criar e ativar o ambiente virtual

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 4. Configurar as variáveis de ambiente

Copie o arquivo de exemplo e preencha sua chave:

```bash
cp .env.example .env
```

| Variável            | Descrição                                   | Padrão            |
| ------------------- | ------------------------------------------- | ----------------- |
| `ANTHROPIC_API_KEY` | Chave da API da Anthropic (obrigatória)     | —                 |
| `ANTHROPIC_MODEL`   | Modelo usado nos scripts de estudo          | `claude-opus-5-5` |

> **Importante:** o arquivo `.env` está no `.gitignore` e nunca deve ser commitado. Apenas o `.env.example` (sem segredos) vai para o repositório.

## Uso básico

Exemplo mínimo de como os scripts carregam o `.env` e chamam o Claude:

```python
import os

import anthropic
from dotenv import load_dotenv

load_dotenv()  # carrega as variáveis do arquivo .env

client = anthropic.Anthropic()  # lê ANTHROPIC_API_KEY do ambiente
model = os.getenv("ANTHROPIC_MODEL", "claude-opus-5-5")

response = client.messages.create(
    model=model,
    max_tokens=1024,
    messages=[{"role": "user", "content": "Olá, Claude!"}],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

Para executar um script:

```bash
python nome_do_script.py
```

## Estrutura do projeto

```
.
├── .env.example       # Modelo das variáveis de ambiente (sem segredos)
├── .gitignore
├── main.py
├── README.md
└── requirements.txt   # Dependências do projeto
```

## Referências

- [Documentação da Claude API](https://platform.claude.com/docs)
- [SDK Python da Anthropic](https://github.com/anthropics/anthropic-sdk-python)
