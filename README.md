# 📊 Dashboard de Salários na Área de Dados

Este projeto é um **dashboard interativo** para análise de salários na área de dados, criado com **Python**, **Streamlit** e **Plotly**.

O objetivo é permitir que usuários filtrem, visualizem e explorem dados salariais por ano, nível de experiência, tipo de contrato, tamanho de empresa e modalidade de trabalho.

---

## 🚀 Tecnologias Utilizadas
- **Python 3.12+**
- **Pandas** — manipulação e análise de dados
- **Streamlit** — construção de aplicações web interativas
- **Plotly Express** — visualizações interativas
- **CSV hospedado no GitHub** — fonte de dados

---

## 📂 Estrutura do Projeto
```
.
├── app.py                           # Código principal do dashboard
├── salarios_area_dados.csv          # Base de dados (link raw no GitHub)
├── notebook_analise_salarios_dados.ipynb # Notebook com análise exploratória
├── requirements.txt                 # Dependências do projeto
└── README.md                        # Documentação
```

---

## ⚙️ Como Executar Localmente

### 1️⃣ Clonar o repositório
```bash
git clone https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
cd SEU_REPOSITORIO
```

### 2️⃣ Criar e ativar ambiente virtual

**Windows (CMD):**
```bash
python -m venv .venv
.venv\Scripts\activate.bat
```

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate
```

**Linux / macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3️⃣ Instalar dependências
```bash
pip install -r requirements.txt
```

### 4️⃣ Rodar o dashboard
```bash
streamlit run app.py
```
O dashboard abrirá automaticamente no navegador, geralmente em:
```
http://localhost:8501
```

---

## 📊 Funcionalidades
- **Filtros dinâmicos** por ano, nível de experiência, tipo de contrato e tamanho da empresa.
- **KPIs principais**:
  - Salário médio
  - Salário mediano
  - Total de registros
  - Cargo mais frequente
- **Gráficos interativos**:
  - Top 10 cargos por salário médio
  - Distribuição de salários
  - Proporção por modalidade de trabalho
  - Mapa de calor de salários para "Data Scientist" por país
- **Tabela interativa** com dados filtrados

---

## 📈 Fonte de Dados
O arquivo `salarios_area_dados.csv` está hospedado no próprio repositório e é carregado via link RAW do GitHub.

---


---

## 👨‍💻 Autor
**Igor Costa**  
Engenheiro de Dados
