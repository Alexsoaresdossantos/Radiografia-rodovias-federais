# 🚧 Radiografia das Rodovias Federais (2019-2025)
### **ETL, Cloud e Análise de Risco**
#### *Como a pandemia alterou a letalidade nas estradas brasileiras*

---

## 📘 1. Sobre o Projeto

Este projeto analisa **mais de 3 milhões de registros de acidentes** em rodovias federais brasileiras, utilizando dados abertos da **Polícia Rodoviária Federal (PRF)** entre **2019 e 2025**.

O objetivo principal é investigar:

- O impacto da pandemia de COVID-19 no comportamento do trânsito.
- A evolução da letalidade nas rodovias federais.
- Padrões de risco antes, durante e após a pandemia.
- Como causa, horário e tipo de acidente influenciam a gravidade.

---

## 🛠️ 2. Stack Tecnológico

**Linguagem:**  
- Python **3.10+**

**Banco de Dados:**  
- SQLite (local)  
- Google BigQuery (cloud)

**Principais Bibliotecas:**  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- SQLAlchemy  
- Pandas-GBQ  

**Visualização:**  
- Google Looker Studio (Dashboard interativo conectado ao BigQuery https://lookerstudio.google.com/reporting/46bae38c-ecd6-49bd-9290-eb727cb8da9f)

---

## 🔄 3. O Pipeline de Dados (Engenharia)

### **📥 Coleta**
- Download dos arquivos CSV brutos da PRF (2019–2025).

### **💾 Armazenamento Local**
- Consolidação dos 7 anos de dados em um banco **SQLite**, utilizando `UNION ALL` para mesclagem eficiente.

### **🧹 ETL – Tratamento**
- Limpeza e padronização com Pandas.  
- Unificação de centenas de categorias de causas de acidentes.  
- Conversão de geolocalização (latitude/longitude).  
- Criação de variáveis temporais:
  - *pré-pandemia* (2019–mar/2020)
  - *pandemia* (mar/2020–2022)
  - *pós-pandemia* (2023–2025)

### **☁️ Cloud – BigQuery**
- Upload de **1GB+** de dados tratados para o **Google BigQuery** usando:
  - *Chunking* para reduzir consumo de memória.
  - Load particionado por ano.

### **📊 Dashboard**
- Conexão do BigQuery ao Looker Studio.  
- Construção de visualizações de:
  - Letalidade,
  - Horários críticos,
  - Causas mais letais,
  - Mapas de calor e rotas de risco.

---

## 🔎 4. Principais Insights (Análise)

### **📉 O Paradoxo da Pandemia**
- Em 2020 o número de acidentes caiu drasticamente com o lockdown.  
- Porém, **o número de mortes não caiu na mesma proporção**.

### **💥 Explosão da Letalidade**
- O Índice de Letalidade (mortes por acidente) subiu fortemente durante a pandemia.  
- Estradas vazias → maior velocidade → acidentes mais fatais.  
- O índice **permanece alto** mesmo no pós-pandemia.

### **⏰ Mapa de Risco Temporal**
- O horário mais crítico **não** é a madrugada.  
- O pico de risco ocorre no **rush** (17h–19h), principalmente durante dias úteis.

### **⚠️ Causa vs. Consequência**
- Causa mais comum: **Falta de Atenção**.  
- Causas mais mortais:
  - **Velocidade Incompatível**
  - **Ultrapassagem Indevida**

Essas categorias, apesar de menos frequentes, respondem pela maior parte das fatalidades.

---

## ▶️ 5. Como Reproduzir este Projeto

### **1️⃣ Clone o repositório**
```bash
git clone https://github.com/seu_usuario/Radiografia-rodovias-federais.git

