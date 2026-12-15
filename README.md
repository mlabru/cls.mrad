# cls.mrad

**Monitor de Recepção Radar (monrad)**: acompanha se os arquivos `.mvol` dos radares meteorológicos chegam no prazo e publica um painel de status em PNG.

Cada radar envia um volume a cada 10 min. O monrad confere cada slot de 10 min esperado de cada estação (`{site}-{alcance}`, ex.: `Cangucu-250`) e o classifica pelo **atraso = chegada no servidor − horário no nome do arquivo**:

| Situação | Cor |
|---|---|
| No prazo (inclusive atraso negativo: relógio do radar adiantado) | azul |
| Atraso leve | amarelo |
| Atraso grave | laranja |
| Perdido | carmim |
| Aguardando (ainda dentro da carência de 40 min) | fundo do painel |
| Sem fonte (o 21.mvol parou, ou o banco está vazio) | cinza claro |
| Manutenção (estação desligada de propósito) | cinza escuro |

Os limites dependem do alcance: **250 km = 10/20 min, 400 km = 3/10 min**. "Aguardando", "Sem fonte" e "Manutenção" ficam fora de todas as estatísticas.

**A única fonte de dados é o `catalog.db` do 21.mvol** (tabela `vol_raw_observations`), aberto **só para leitura**. O monrad não acessa os `.mvol` nem o servidor remoto (sem ssh, sem `find`), e nunca insere, altera ou apaga nada no banco. A única outra coisa do mvol que ele lê é o heartbeat do `vol_sync.sh`, que separa "mvol parado" de "radares mudos".

A cada execução (cron, a cada 10 min) o pipeline:

1. lê do banco a janela das últimas 24 h e classifica cada estação × slot em um JSON de status (`rsmStatus.py`, escrita atômica);

2. desenha o PNG (`rsmPNG.py`): a grade estações × slots, um gráfico de barras com as porcentagens por estação e uma linha de cartões com os totais. Uma faixa de aviso no topo indica a fonte parada; o rodapé "gerado: … UTC" deixa visível um PNG congelado;

3. grava o heartbeat do `rsm_run.sh`, só se as duas etapas deram certo.

Fora do pipeline, o `rsm_check.sh` alarma (códigos Nagios) e o `rsmReport.py` gera relatórios de disponibilidade para qualquer período.

## Arquivos

- `rsm_run.sh` - ponto de entrada (cron): trava de instância (`flock -n`), venv, as duas etapas Python com timeout e o heartbeat
- `rsm_check.sh` - verificação externa: o pior entre o heartbeat do `rsm_run.sh` e o `rsmCheck.py`, numa linha no estilo Nagios
- `rsm_common.sh` - só funções: `log`, `rsm_activate_venv`, `rsm_setup`
- `rsm_cfg.sh` - só variáveis (todas `RSM_*`): caminhos, banco, janela, venv, e a trava `CLS_ENV=test`
- `apps/` - os programas:
  - `rsmStatus.py`: `catalog.db` → JSON de status
  - `rsmPNG.py`: JSON de status → PNG
  - `rsmCheck.py`: JSON de status → linha de alarme + código de saída
  - `rsmReport.py`: `catalog.db` → CSV de disponibilidade por estação, num período
- `apps/work/` - módulos de apoio, importados como `import work.rsm_xxx`:
  - `rsm_config.py`: códigos de status, cores, limites e a lista de estações (`CLST_STATIONS`, `CLST_STATIONS_MAINTENANCE`)
  - `rsm_dbase.py`: acesso só de leitura ao `catalog.db`
  - `rsm_figure.py`: o desenho (sem E/S)
  - `rsm_stats.py`: contagens e leitura do JSON, regra única para painel, alarme e relatório (sem matplotlib/numpy)
  - `rsm_files.py`: escrita atômica
- `test/` - testes (pytest)

As estações de `CLST_STATIONS` sempre aparecem (100% perdido se estiverem mudas); uma estação nova vista no banco aparece sozinha, com um aviso no log.

`cls_common.sh` (log, rotação, heartbeat, guarda de ambiente de teste) e o pacote Python `cls_common` (inclusive `cls_common.dbase.vol_catalog`, a definição da tabela do mvol) vêm do repo `cls.common`, pelo `CLS_LIB`/`CLS_PYLIB` do `cls.env` da instalação.

O guia de manutenção (`.doc/guia_manutencao.md`), as decisões (`.doc/DECISOES.md`) e o `CLAUDE.md` descrevem as regras, o mapa do código e as armadilhas.

## Dependências

`bash`, coreutils (inclusive `timeout`) e `flock`.

Python 3 com numpy e matplotlib (só o `rsmPNG.py` usa os dois; o alarme funciona sem eles). Não há `requirements.txt`: o `rsm_run.sh` ativa o venv `RSM_VENV` (padrão `~/.venv`, o mesmo do 25.oflow e do 27.nowcast) se existir, senão usa o `python3` do sistema.

O 21.mvol rodando na mesma máquina: é ele que grava o `catalog.db` e o heartbeat `vol_sync.ok`.

Para os testes: pytest, e o checkout de `cls.common` (variável `CLS_LIB` ou o diretório irmão).

## Instalação

1. Clone o repo e o `cls.common`. Copie `cls.common/etc/cls.env.example` para `~/.config/cls/cls.env` (ou aponte `CLS_ENV_FILE`) e defina `CLS_LIB` e `CLS_PYLIB`. Sem `CLS_LIB`, os scripts param com erro.

2. Ajuste `rsm_cfg.sh` se preciso. Os caminhos de execução derivam de `RSM_PATH` (padrão `/home/<usuário>/Public/cls.mrad`); o banco é `RSM_DBASE_FILE` (padrão: o do mvol, `/home/<usuário>/Public/cls.mvol/data/dbase/catalog.db`) e o heartbeat do mvol vem de `VOL_PATH`. O ambiente e o `cls.env` têm precedência.

3. Crontab, **depois** da linha do `vol_sync.sh` do mvol:

   ```
   */10 * * * * bash <repo>/rsm_run.sh > /dev/null 2>&1
   */10 * * * * bash <repo>/rsm_check.sh > /dev/null || <notificar>
   ```

   O `<notificar>` é o canal da casa (e-mail, Nagios, …); o projeto não tem um. Se a execução anterior ainda estiver rodando, a nova sai com 0 sem fazer nada.

## Saídas (`$RSM_PATH/data/`)

- `output/rsm_out.png`: o painel;
- `temp/rsm_temp.json`: o JSON de status (esquema 2), entrada do `rsmPNG.py` e do `rsmCheck.py`:

  ```json
  {
    "schema_version": 2,
    "generated_at": "2026-12-08T12:03:11+00:00",
    "last_slot": "2026-12-08T11:50:00+00:00",
    "source_last_update": "2026-12-08T12:00:42+00:00",
    "source_heartbeat": "2026-12-08T12:01:05+00:00",
    "stations": { "Cangucu-250": [[348, 4], [null, 3], ...], ... }
  }
  ```

  Cada estação é a lista dos slots, do mais antigo ao mais novo, como `[atraso em s | null, status]`, com status 0 atraso grave, 1 atraso leve, 2 aguardando, 3 perdido, 4 no prazo, 5 sem fonte, 6 manutenção (`rsm_config.CI_ST_*`); a coluna `i` de `n` começa em `last_slot − (n−1−i) × 10 min`;
- `state/rsm_run.ok`: heartbeat do último sucesso do `rsm_run.sh`, lido pelo `rsm_check.sh`.

Os logs ficam em `$RSM_PATH/logs/` (`rsm_monrad.log`, o fluxo, e `rsm_monrad.err`, o stderr dos programas), com rotação em 10 MB.

## Alarme

```bash
bash rsm_check.sh                                    # heartbeat + recepção
python3 apps/rsmCheck.py -i OUT.json [--max-age 30]  # só a recepção
```

Sai com 0 OK, 1 WARNING, 2 CRITICAL ou 3 UNKNOWN. CRITICAL: monrad parado (heartbeat ou JSON com mais de 30 min), fonte parada ou estação muda (últimos 6 slots julgados todos perdidos). WARNING: estação com mais de 10% de perdas na janela. O alarme não guarda estado: repete a cada execução enquanto o problema durar.

## Relatório de disponibilidade

```bash
python3 apps/rsmReport.py -d catalog.db -m 2026-10 [-o outubro.csv]
python3 apps/rsmReport.py -d catalog.db --start 2026-10-01 [--end 2026-10-08]
```

CSV por estação + `TOTAL` (`estacao, slots, julgados, no_prazo, atraso_leve, atraso_grave, perdidos, recebidos_pct, no_prazo_pct`), com a mesma classificação do painel. Períodos em UTC, fim exclusivo.

## Uso manual

```bash
python3 apps/rsmStatus.py -d catalog.db -w 24 -s OUT.json [--mvol-heartbeat vol_sync.ok]
python3 apps/rsmPNG.py -i OUT.json -o monrad.png -w 24
```

## Testes

```bash
~/.venv/bin/python3 -m pytest
bash -n rsm_run.sh rsm_check.sh rsm_common.sh rsm_cfg.sh
shellcheck -x -S warning rsm_run.sh rsm_check.sh
```

Para rodar de ponta a ponta sem tocar na produção (o banco é sempre aberto só para leitura):

```bash
RSM_PATH=/tmp/mrad RSM_DBASE_FILE=<cópia do catalog.db> bash rsm_run.sh
```

O ambiente de teste com dados reais é o `tst_env/` do 21.mvol (`.doc/test_env.md` de lá).
