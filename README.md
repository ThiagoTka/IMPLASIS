# Implasis API

Projeto de estudo para aprender:
- FastAPI
- Versionamento com Git/GitHub
- Deploy de aplicações
- Passagem de ambientes (dev / hml / prd)

## Como rodar o projeto

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn
uvicorn app.main:app --reload
