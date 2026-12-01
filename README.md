# UAM KPI/KPA Dashboard — condição fora da nominal: vento

Site estático (GitHub Pages) com os resultados da condição **vento** da campanha final do Produto 4
do projeto SIGMA-Sky (rodadas de 25 a 29/11/2026, com o perfil vertical atualizado dos eVTOL):
36 configurações (C1.x a C8.x) × 50 réplicas, 1.800 simulações.

- Execuções do orquestrador: `20261128_022103_67099c62` (C1 e C2), `20261128_052824_c1d08f47` (C3 e C7) e `20261128_114440_011ae61f` (C4 e C8).
- Gerado com [projetosigmasky/uam_metrics](https://github.com/projetosigmasky/uam_metrics) `83ea889`
  (`generate_dashboard.py`), com LoWC de 1,0, 0,6 ou 0,3 NM conforme o perfil e 500 ft na vertical, NMAC de
  500 ft / 100 ft, TLS de 0,89 MAC por 10^5 h de voo e P(MAC|NMAC) = 133/698 = 0,1905, calibrada nos NMAC da C0
  com esfera de colisão de 15,2 m.
- Ranking dos waypoints pelo P95 de operações por hora (`critical_waypoints.py`, 50 réplicas por configuração)
  na aba Capacidade e em `assets/data/critical_waypoints/`; versões dos assets no `index.html` dadas pelo hash do conteúdo.
- Inclui a análise eVTOL × tráfego aeroportuário (FR24, dia de pico de SBSP, 01/12/2022) na aba Segurança
  e em `assets/data/airport_traffic/`, e a ocupação das quadrículas da CIRCEA.
- A condição nominal correspondente está em https://projetosigmasky.github.io/uam_metrics/.
- Sem os arquivos de auditoria locais (`passage_events.jsonl`, `waypoints_by_replica.csv`,
  `assets/data/runs/`) e sem a calibração dos baselines, que pertence à condição nominal.
