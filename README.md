# Projeto II — Capacidade de Hospedagem de PV, BESS e VEs no Alimentador IB-08

## Descrição
Estudo de capacidade de hospedagem (CH) do alimentador IB-08 (Amazonas Energia, Iranduba-AM)
modelado a partir da BDGD (ANEEL) e simulado no OpenDSS via interface Python
(`opendssdirect.py`). Avalia PV, BESS e estações de recarga de VEs em pontos não coincidentes,
com controles volt-var e volt-watt (IEEE Std 1547-2018, Categoria B).

## Estrutura
- `data/IB-08/`: arquivos DSS gerados pelo `bdgd2opendss` v1.2.5.
- `scripts/`: scripts de simulação e análise.
- `results/`: saídas em CSV.
- `figures/`: figuras do artigo.
- `docs/`: artigo em LaTeX/PDF.

## Requisitos
- Python 3.12
- OpenDSS C-API 0.14.5
- DSS-Python 0.15.7
- OpenDSSDirect.py 0.9.4
- numpy, pandas, matplotlib
- bdgd2opendss 1.2.5 (apenas para reconverter a BDGD)

Instalação:
```bash
pip install -r requirements.txt

## Scripts
- scripts que foram usados no Google Colab
https://colab.research.google.com/drive/1YUFypL8tihRrlAs1c0t-yWzU-KjMCj47?usp=sharing
## Artigo de Latex do Projeto no formato IEEE
https://www.overleaf.com/project/6b2834be323f9be3db520660/share#855db5177f2bf875e6c0c95ec3bc6a1c509821062604c55d
