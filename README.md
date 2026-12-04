# ObraShare API — Marketplace de Locação de Máquinas de Construção

Plataforma backend para locação de máquinas de construção civil (diária, semanal, mensal ou período personalizado), inspirada em modelos de economia compartilhada e locadoras de veículos, com foco em:

- **Precificação equilibrada + taxa de risco embutida:** transparência no valor base do período e na reserva de proteção contra danos/quebra, reduzindo atritos entre cliente e fornecedor.
- **Padrão de qualidade e revisão periódica:** bloqueio de locação se a máquina exceder o limite de horas de uso ou estiver com revisão vencida.
- **Eficiência logística por geolocalização:** cálculo de distância entre fornecedor e cliente para estimar deslocamento e priorizar contratos geograficamente próximos.

## Stack inicial

- **Python 3.11+**
- **FastAPI** + **Pydantic**
- **Uvicorn**

## Como executar localmente

```bash
python -m venv .venv
source .venv/bin/activate  # No Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
