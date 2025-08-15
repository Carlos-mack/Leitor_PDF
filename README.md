# 📄 Extração de Dados de Faturas PDF para SQL

Este projeto tem como objetivo **automatizar a leitura de faturas em PDF**, extrair informações relevantes e gerar **scripts SQL** para inserção em banco de dados.  
O processamento é feito com a biblioteca [`pdfplumber`](https://github.com/jsvine/pdfplumber), garantindo maior precisão na captura de texto.

---

## 🚀 Funcionalidades

- Leitura automática de todos os arquivos **.pdf** em um diretório.
- Extração de campos como:
  - Data da fatura
  - Número da conta
  - Consumo (kWh)
  - Demanda contratada
  - Valores (energia, encargos, total)
- Geração de um **arquivo `.sql`** com comandos `INSERT` prontos para execução.
- Organização do processo para múltiplos arquivos.

---

## 📂 Estrutura do Projeto

```plaintext
SCRIPT_ER.ipynb         # Código principal em Jupyter Notebook
IMPORT.sql              # Arquivo SQL gerado
📂 PDFs/                 # Diretório com os arquivos PDF de entrada
# Leitor_PDF
