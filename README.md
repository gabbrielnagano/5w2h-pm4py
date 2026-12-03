# 5W2H com PM4PY — Processo de Pedidos

Mineração de processos (*process mining*) de um log de 300 pedidos usando **PM4PY**, como alternativa ao Celonis, e plano de melhorias no formato **5W2H**.

Trabalho da graduação em Ciência de Dados e Inteligência Artificial — PUC-Campinas.
Autor: **Gabbriel Vicente Hiroshi Nagano**

## Conteúdo

| Caminho | O que é |
|---|---|
| [`analise_5w2h_pm4py.ipynb`](analise_5w2h_pm4py.ipynb) | Notebook com toda a análise, executado e com as saídas |
| [`dados/celonis_base_desafios_300_pedidos.csv`](dados/celonis_base_desafios_300_pedidos.csv) | Log de eventos (1.795 eventos, 300 pedidos, ago–out/2026) |
| [`figuras/`](figuras) | Mapas do processo (DFG) e gráfico média × mediana |
| [`variantes.csv`](variantes.csv), [`transicoes_tempo.csv`](transicoes_tempo.csv), [`plano_5w2h.csv`](plano_5w2h.csv) | Tabelas geradas pelo notebook |

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook analise_5w2h_pm4py.ipynb
```

Os mapas do processo usam o Graphviz (`apt install graphviz` no Linux, `brew install graphviz` no macOS ou o instalador em graphviz.org no Windows). No Google Colab basta descomentar o `!pip install pm4py` da primeira célula e enviar a pasta `dados/`.

## O processo

Caminho ideal: **Criar Pedido → Verificar Estoque → Aprovar Crédito → Emitir Nota Fiscal → Enviar para Entrega → Pedido Entregue**

![Mapa do processo com frequências](figuras/processo_dfg_frequencia.png)

## Respostas

**1. Case Frequency — entregues × cancelados**

| Situação final | Pedidos | % |
|---|---|---|
| Entregue | 252 | 84,0% |
| Cancelado pelo cliente | 31 | 10,3% |
| Sem desfecho no log | 17 | 5,7% |

Há 43 eventos de cancelamento: 12 pedidos foram cancelados, recriados com o mesmo número e depois entregues.

**2. Activity Frequency — Verificar Estoque:** executada **344 vezes** em 290 pedidos. 42 pedidos verificaram o estoque duas vezes seguidas (retrabalho), 12 repetiram ao ser recriados e 10 pularam a etapa.

**3. Variantes:** **15 caminhos diferentes**. Só a variante principal (o caminho ideal) cobre 125 pedidos (41,7%). As demais mostram retrabalho, atividades fora de ordem, etapa extra *Preparar para Envio*, cancelamentos e pedidos parados.

**4. Throughput Time médio — maiores transições**

| Transição | Ocorrências | Média |
|---|---|---|
| Emitir Nota Fiscal → Preparar para Envio | 7 | 161 h (6,7 dias) |
| Enviar para Entrega → Pedido Entregue | 233 | 53 h |
| Verificar Estoque → Verificar Estoque | 42 | 23 h |
| Verificar Estoque → Aprovar Crédito | 242 | 21 h |
| Aprovar Crédito → Aprovar Crédito | 15 | 18 h |

**5. Mediana × média:** são bem diferentes nos gargalos, o que indica poucos pedidos muito lentos puxando a média.

| Transição | Média | Mediana |
|---|---|---|
| Verificar Estoque → Aprovar Crédito | 20,6 h | 1,9 h |
| Enviar para Entrega → Pedido Entregue | 53,2 h | 25,3 h |
| Duração total do pedido | 74,5 h | 39,1 h |

28 pedidos esperaram de 3 a 10 dias pela aprovação de crédito e 26 entregas levaram de 7 a 16 dias, enquanto a maioria dos pedidos é rápida.

![Média × mediana](figuras/media_vs_mediana.png)

## Plano 5W2H (resumo)

| Problema | O quê | Quem | Quando | Quanto (estim.) |
|---|---|---|---|---|
| Espera e retrabalho na aprovação de crédito | Aprovação automática por regras + SLA de 4 h | Financeiro + TI | jan–fev/2027 | ≈ R$ 15 mil |
| Retrabalho e etapa pulada em Verificar Estoque | Estoque em tempo real com reserva automática | Logística + TI | fev–mar/2027 | ≈ R$ 25 mil |
| Atividades fora de ordem | Travas de sequência no ERP (NF só após crédito; envio só com NF) | TI + Fiscal | jan/2027 | ≈ R$ 8 mil |
| Nota fiscal emitida 2x | Validação dos dados antes da emissão | Fiscal | fev/2027 | ≈ R$ 5 mil |
| Preparar para Envio e entrega lenta | Padronizar separação e SLA com transportadoras | Expedição + Compras | mar–abr/2027 | ≈ R$ 12 mil |
| Cancelamentos, IDs reutilizados e pedidos parados | Prazo informado ao cliente, novo ID e alerta de pedido parado | Comercial + TI | jan–mar/2027 | ≈ R$ 6 mil |

O plano completo (Why, Where e How de cada ação) está na seção 9 do notebook e em `plano_5w2h.csv`. Os custos são estimativas para fins acadêmicos.

## Ferramentas

Python 3, pandas, matplotlib e [PM4PY](https://github.com/process-intelligence-solutions/pm4py) (`format_dataframe`, `discover_dfg`, `discover_performance_dfg`, `get_variants`, `get_all_case_durations`).
