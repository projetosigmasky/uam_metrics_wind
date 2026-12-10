# UAM KPI/KPA Dashboard — condição fora da nominal: vento

Site estático (GitHub Pages) com os resultados da condição **vento** da campanha final do Produto 4
do projeto SIGMA-Sky (rodadas de 03 a 06/12/2026, com o perfil horário corrigido da demanda de eVTOL, os acessos dos
corredores na REH compartilhada e o desconflito FCFS): 24 configurações (C1.x a C8.x) × 50 réplicas, 1.200 simulações.

- Execuções do orquestrador: `20261204_214335_e2b1f028` (C1 e C2), `20261205_122853_54ad83cd` (C3 e C7) e `20261205_013427_89534786` (C4 e C8).
- Gerado com [projetosigmasky/uam_metrics](https://github.com/projetosigmasky/uam_metrics) `abfb216`
  (`generate_dashboard.py`), com LoWC de 1,0, 0,6 ou 0,3 NM conforme o perfil e 500 ft na vertical (no critério de
  0,3 NM, sem os encontros entre eVTOL em trilhas opostas dos corredores dedicados, a 0,25 NM por projeto), NMAC de
  500 ft / 100 ft, TLS de 0,89 MAC por 10^5 h de voo e P(MAC|NMAC) = 1/423 = 0,0024, calibrada nos NMAC da C0
  com esfera de colisão de 15,2 m, sem as aproximações no mesmo sentido e os encontros de partida e chegada no mesmo terminal.
- Ranking dos waypoints pelo P95 de operações por hora (`critical_waypoints.py`, 50 réplicas por configuração)
  na aba Capacidade e em `assets/data/critical_waypoints/`; versões dos assets no `index.html` dadas pelo hash do conteúdo.
- Inclui a análise eVTOL × tráfego aeroportuário (FR24, dia de pico de SBSP, 01/12/2022) na aba Segurança
  e em `assets/data/airport_traffic/`, e a ocupação das quadrículas da CIRCEA.
- As configurações sem desconflito de trajetórias (C1, C2, C5 e C9) também foram processadas com LoWC de 0,6 e 0,3 NM
  (seletor “Critérios de separação”), com o mesmo `generate_dashboard.py` e somente `--lowc-horizontal-m` alterado; no
  desconflito (C6 e C10), cada critério é uma simulação própria.
- A condição nominal correspondente está em https://projetosigmasky.github.io/uam_metrics/.
- Sem os arquivos de auditoria locais (`passage_events.jsonl`, `waypoints_by_replica.csv`,
  `assets/data/runs/`) e sem a calibração dos baselines, que pertence à condição nominal.
