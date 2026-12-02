# Apontamento Terceiros Entressafra

Formulário das empresas terceiras para a entressafra (Lins Agroindustrial). Igual ao Apontamento de Terceiros, mas na tela 3 a equipe é montada escolhendo o **recurso** (ex.: MEC-001) e marcando as pessoas da empresa; em cada ordem escolhe **Área → Sub-área → Serviço** e a ordem e a descrição vêm da base.

- `index.html` – o formulário
- `base.json` – a base de ordens, gerada da planilha de importação (aba `Tabela_Tarefas1`)
- `google-apps-script/Codigo.gs` – servidor (projeto do Apps Script separado do Apontamento de Terceiros)
- `ferramentas/gerar_base.py` – gera o `base.json` a partir da planilha: `python3 ferramentas/gerar_base.py planilha.xlsx base.json`

A coluna de ordem é reconhecida por qualquer cabeçalho que contenha "ORDEM".
O recurso `MEC-001[2]` vira o recurso `MEC-001` com 2 pessoas. Linhas com recurso "Cancelada…" e os "0.MARCOS DA PARADA" ficam de fora.
