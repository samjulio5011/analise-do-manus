```yaml

# Como usar este documento

Este arquivo reúne os relatórios narrativos, inventário técnico, matriz de compatibilidade, experimento comum, contagens dos snapshots, proveniência e logs textuais preservados na auditoria. É Markdown em texto simples e pode ser copiado integralmente. Os arquivos de código e os ZIPs brutos não são transcritos para evitar duplicação de centenas de megabytes; estão preservados na pasta `sources/` e no ZIP geral. Nenhum solver do usuário foi escrito, modificado ou integrado.
```

# Relatório integrado e recomendação

# Auditoria técnica e experimental — Kaggle Santa 2026: The Elf Calculator

Recomendo obter os puzzles oficiais e estabelecer replay independente antes de qualquer comparação de solver. Depois, priorizar rederivação de helpers, scheduling sob 48 registradores, recombinação multi-alvo e uma comparação pareada de buscas locais. No único caso comum, oito estratégias reduziram três instruções para duas; nenhum resultado nos puzzles oficiais foi reproduzido. Esta auditoria não escreveu nem integrou o solver do usuário.

## Escopo, versões e ambiente

Foram auditados Ross Wade, Cakgwu, Zikuanqi, Raunak Dey e ZhuRunda, nessa ordem. Cakgwu e Zikuanqi foram congelados nos commits `eea75eefea0dfa823d72b806e972ca128d021bff` [2] e `6b0ae834491fe709a0342e5a8f608a9f3785bd52` [3]. Os datasets Kaggle Ross [1], Raunak [4] e ZhuRunda [5] correspondem às versões `13623850/22875348`, `13881430/25312308` e `13659223/25212657`. Hashes e datas estão em [source-lock.tsv](../source-lock.tsv). As fontes originais foram preservadas em `sources/`. O clone adicional Cataluna84 fica arquivado, mas não faz parte dos cinco projetos.

O ambiente era Linux ARM64, Python 3.12.3, GCC 13.3, seis CPUs lógicas e 9 GiB de RAM. Não havia GPU, `nvcc`, `nvidia-smi` nem dispositivos NVIDIA. Cakgwu rodou em venv isolada com SciPy/HiGHS; Zikuanqi também teve ambiente isolado.

Os endpoints de listagem e download da competição oficial [6] retornaram HTTP 401. Uma URL ZIP inicial retornou 404. O validador Zikuanqi foi executado e parou porque faltava `data/puzzles.csv`; o erro está em [`zikuanqi-full-validator.log`](../logs/zikuanqi-full-validator.log). Assim, os resultados abaixo distinguem testes locais, replay de fixtures e contagem estrutural de snapshots.

## Achados por projeto

### Ross Wade — Proved

O dataset Ross reúne busca inversa, MITM GPU, LNS, annealing/knockout e scheduling [1]. `gpu_mitm2.py` usa CuPy RawKernel para construir o pool, R1 (um passo entre valores do pool) e R2 (um passo entre R1 e o pool ou ele mesmo). A busca inverte operações em torno do alvo até as formas documentadas de profundidade cinco. A análise anexada informa cerca de 58 mil valores R1 e 13 milhões R2. Ela também relata zero ganhos em experimentos depth-5, incluindo 4,4 milhões de reparos em 11,5 horas com duas T4 [1].

No caminho CPU, `search.hpp` implementa busca inversa limitada; `sa.cpp` explora knockout e vizinhanças; `setwalk.cpp` procura no espaço de conjuntos de valores; `santa.hpp` valida e agenda. `sa.cpp` e `setwalk.cpp` compilaram em ARM64. No toy comum, `setwalk` fez 3→2; `sa` manteve 3 e contou zero pares DKO. O MITM GPU não foi executado. O arquivo `best_programs.csv` soma 127.799 instruções em 1.000 linhas [1]. O ZIP não traz licença nem README; esclarecer a licença antes de copiar código.

Detalhes e logs: [relatório Ross](projeto-ross-proved.md), [`cpu-compilation.log`](../logs/cpu-compilation.log) e [CSV sintético](../results/synthetic-comparison.csv).

### Cakgwu — ElfCalculator

O repositório reúne referee, reescrita, LNS, recombinação e busca exata pequena [2]. `validator.py` faz replay; `rewrite.py` guarda derivações alternativas e remove helpers; `swap.py` testa trocas; `lns.py` destrói/repara vizinhanças; `recombine.py` seleciona receitas em pool via MILP/HiGHS; `exact.py` explora limites pequenos [2]. A suite passou **29/29 testes em 58,711 s**. `polish` e LNS reduziram 3→2 na fixture comum. Ambos os replays aceitaram a saída.

O resultado de recombinação vale dentro do pool e das cotas fornecidas. A busca exata não inclui pressão de 48 registradores no lower bound. Os dois CSVs públicos medidos somam 130.890 instruções cada. O commit auditado não inclui LICENSE. Ver [relatório Cakgwu](projeto-cakgwu-elfcalculator.md) e [log dos testes](../logs/cakgwu-unittest.log).

### Zikuanqi — Santa 2026

O repositório inclui referee (`elfcore.py`), builder/scheduler, merge, recombinação e engines vendorizadas [3]. Sete casos do referee passaram. LNS, triwalk e hyperwalk compilaram em ARM64 e fizeram 3→2 no toy. Slow-cooling não compilou por `x86intrin.h` [3]. O builder produziu um programa válido de quatro passos na mesma fixture, acima do baseline de três.

A submissão distribuída contém 1.000 linhas e soma 123.556 instruções. O replay oficial não ocorreu porque faltava `data/puzzles.csv`. O repo declara Apache-2.0 na raiz e `NOTICE.md` lista termos das engines vendorizadas [3]. Ver [relatório Zikuanqi](projeto-zikuanqi-santa-2026.md) e [log do validador](../logs/zikuanqi-full-validator.log).

### Raunak Dey — Solver

O dataset implementa backward beam com tabelas D1/D2 em `elf_solver.cpp`, além de LNS e rederivação de helpers [4]. Os três arquivos C++ compilaram. `elf_helper_elim` e `elf_lns` fizeram 3→2 na fixture e passaram replay. O solver from-scratch gerou programas válidos de 7 e 9 instruções em duas fixtures pequenas, contra limites inferiores simples de 3 e 2. Isso não indica competitividade.

As contagens públicas foram 123.595 para `frontier_programs.csv` e 169.463 para `elf_solver_programs.csv`, iguais às cifras do README [4]. Os arquivos não foram replayados contra os puzzles oficiais. O README declara Apache-2.0; o ZIP não inclui LICENSE independente. Ver [relatório Raunak](projeto-raunak-solver.md) e [log de compilação](../logs/cpu-compilation.log).

### ZhuRunda — Register Audit

O dataset contém submissões e métricas, não código de solver [5]. Recalculamos 6.000 relações aritméticas em 1.000 linhas: comprimentos, operações, gap, soma de nós únicos e recompute tax, e faixa de registradores. Todas passaram. A média reportada de `peak_live_regs` é 34,945; 177/1.000 linhas atingem 48. No arquivo pinned, 177/235 atingem 48 e as demais ficam em 46–47 [5].

Essas verificações confirmam a consistência dos CSVs, mas não reconstroem o cálculo de liveness. Faltam starts, targets e limites para o replay. O ZIP não informa licença; `NOTICE.md` de Zikuanqi menciona CC0 para o dataset, mas não foi possível confirmar o metadado Kaggle de origem. Ver [relatório ZhuRunda](projeto-zhurunda-register-audit.md).

## Comparação controlada na fixture sintética

A fixture `toy_rederive` usa starts `{2,3}`, targets `{6,12}`, limite 1.000 e 48 registradores. O baseline é `4=2+2`, `6=4+2`, `12=4×3`, com três instruções. Uma solução de duas instruções remove o helper 4. Nove saídas foram executadas nos validadores Cakgwu e Zikuanqi; **9/9 passaram**. A tabela abaixo resume o resultado; duração, seed, logs e JSON de cada programa estão em [`synthetic-comparison.csv`](../results/synthetic-comparison.csv).

| Método | Antes → depois | Evidência observada |
| --- | --- | --- |
| Cakgwu `polish` | 3→2 | Reescrita determinística; replay válido. |
| Cakgwu LNS | 3→2 | Duas movimentações; replay válido. |
| Zikuanqi value-LNS | 3→2 | 80.352 iterações; replay válido. |
| Zikuanqi triwalk | 3→2 | Replay válido. |
| Zikuanqi hyperwalk | 3→2 | Replay válido. |
| Ross `setwalk` | 3→2 | 103.003 movimentos; replay válido. |
| Ross SA, `SA_DKO=1` | 3→3 | Zero pares DKO testados. |
| Raunak helper elimination | 3→2 | Replay válido. |
| Raunak LNS | 3→2 | 73.704 iterações; replay válido. |

O problema foi desenhado para permitir uma rederivação imediata. Essa comparação demonstra funcionamento no caso, não desempenho geral. Os tempos curtos variam com inicialização, compilador e driver. Não os extrapole para puzzles oficiais.

## Contagem dos snapshots públicos

Os oito arquivos somam comprimentos de JSON para os mesmos 1.000 IDs. Zikuanqi tem 123.556; Raunak frontier, 123.595; ZhuRunda, 123.651; Ross best, 127.799; Ross frontier, 127.802; Cakgwu frontier e live, 130.890 cada; Raunak from-scratch, 169.463. Os dados por ID estão em [`public-snapshot-lengths-by-puzzle.csv`](../results/public-snapshot-lengths-by-puzzle.csv).

São snapshots de datas e processos diferentes. Não houve validação oficial nem controle de budgets, hardware, seed ou origem de cada programa. Ver [comparação detalhada](comparacao-snapshots.md).

## Compatibilidade e conflitos

| Componentes | Interface e encaixe | Risco ou custo | Benefício observado |
| --- | --- | --- | --- |
| Validators Cakgwu / Zikuanqi | Puzzle + instruções → replay; adaptáveis ao mesmo contrato. | Usar cross-check; resolver licença Cakgwu antes de cópia. | As nove saídas sintéticas passaram ambos. |
| Cakgwu `polish` / Raunak helper elimination | DAG/receitas → rederivação e remoção de helper. | APIs distintas; escolha uma implementação canônica. | Ambos 3→2 no mesmo input. |
| Cakgwu recombine / Zik union/CP-SAT / Ross MITM | Pools/receitas → seleção ou geração de candidatos. | Solvers e garantias diferentes; ótimos limitados ao pool/forma; MITM requer CUDA. | Recombinação Cakgwu tem testes; benefício oficial não medido. |
| Cakgwu / Raunak / Zik LNS | Programa + puzzle + budget → candidato. | Adaptar formato, objetivo, seed e logs; sobreposição funcional. | Cada família reduziu o toy. |
| Zik triwalk/hyperwalk / Ross setwalk | Busca em value-sets/receitas → novo programa ou estado. | Parsers/schedulers distintos; benchmark precisa igualar budget. | Engines compiladas; as três reduziram o toy. |
| Schedulers Ross / Cakgwu / Zik / Raunak | Recipe-DAG → ordem/instruções com 48 registradores. | Separar receita de scheduling; validar pico após cada rewrite. | Zik builder gerou saída válida de 4 passos no toy; Zhu marca 177 casos no teto de 48. |
| ZhuRunda audit | IDs + métricas → conjunto de avaliação. | Não é solver; falta entrada oficial para recomputar liveness. | 6.000 checks aritméticos consistentes. |

A [matriz expandida](matriz-compatibilidade.md) detalha dependências, licenças e custo por componente. O [inventário técnico](inventario-tecnico.csv) identifica arquivos e funções.

## Arquitetura recomendada

A proposta atende ao critério “Não quero outra arquitetura genérica”. É recomendação para uma etapa futura; **não é código nem integração**, conforme “Não escreva nosso solver ainda”.

**Prioridade 0 — dados e replay.** Obter `puzzles.csv`, registrar hash e versão, e validar snapshots completos. Para cada método, usar o mesmo programa inicial por ID, regra, budget e seed. O endpoint oficial da competição continua bloqueado neste ambiente [6].

**Prioridade 1 — Recipe-DAG e rederivação.** Normalizar programas em DAGs com múltiplas receitas candidatas por valor, alvos, dependências e procedência. Separar essa representação da ordem física. Aplicar remoção/rederivação determinística antes de busca cara. `polish` e helper elimination reduziram a fixture; Cakgwu oferece o conjunto mais integrado, mas sua licença precisa ser resolvida [2] [4].

**Prioridade 2 — scheduling pressionado por registradores.** Agendar depois de escolher receitas. Medir liveness e rejeitar ou reparar qualquer candidato que exceda 48 registradores. O builder Zik produziu quatro passos válidos no toy; a auditoria Zhu identifica casos que chegam a 48 [3] [5].

**Prioridade 3 — recombinação multi-alvo.** Ingerir bancos públicos no DAG comum, deduplicar intermediários e selecionar um conjunto fechado por MILP/CP-SAT ou outra busca limitada. Guardar a origem de cada receita. Certificados devem declarar o pool e as cotas usados.

**Prioridade 4 — portfólio de buscas locais.** Comparar Cakgwu LNS, Raunak helper/LNS, Zik LNS/triwalk/hyperwalk e Ross setwalk contra o mesmo candidato. Fixar budget e seeds. Aceitar apenas melhorias com replay e scheduling válidos. Não integrar todas as variantes em paralelo antes de medir a diversidade de ganhos.

**Prioridade 5 — busca exata direcionada.** Testar backward beam/MITM em regiões onde a economia estimada justifique o custo. Começar em CPU. Só avaliar `GPUMITM2` com GPU real e profiling de memória; os experimentos depth-5 no dataset Ross foram negativos [1].

### Ordem de trabalho

| Ordem | Próxima decisão | Motivo experimental |
| --- | --- | --- |
| 0 | Acesso e manifesto dos puzzles; replay de snapshots | Hoje não há benchmark oficial reproduzível. |
| 1 | Recipe-DAG, rederivação e scheduler válido | Maior resultado controlado comum: oito estratégias fizeram 3→2. |
| 2 | Testes de pressão, incluindo IDs pinned Zhu | 177/235 linhas pinned reportam pico 48. |
| 3 | União de bancos e recombinação limitada | Mecanismo multi-alvo concreto; sem ganho oficial medido. |
| 4 | Busca local pareada | Há ganhos no toy, mas métodos se sobrepõem. |
| 5 | MITM exato e GPU | Maior custo e retorno ainda incerto; hardware indisponível. |

## Trilha de auditoria

Os cinco relatórios individuais, inventário, matriz, experimento e comparação estão listados em [docs/README.md](README.md). Evidências completas: [registro de experimentos](experimentos-evidencias.md), [logs](../logs/), [fontes preservadas](../sources/), [hashes e commits](../source-lock.tsv), [fixture sintética](../results/synthetic-comparison.csv) e [contagens por ID](../results/public-snapshot-lengths-by-puzzle.csv). As falhas e correções do harness estão em `logs/harness-corrections.txt`. Nenhum caminho de submissão automática foi chamado.

## Referências

[1]: https://www.kaggle.com/datasets/rosswade/santa-2026-elf-calculator-proved "Dataset Ross Wade Santa 2026 Elf Calculator Proved"

[2]: https://github.com/cakgwu/ElfCalculator "Repositório Cakgwu ElfCalculator"

[3]: https://github.com/zikuanqi/Santa-2026-The-Elf-Calculator "Repositório Zikuanqi Santa 2026 The Elf Calculator"

[4]: https://www.kaggle.com/datasets/raunakdey07/santa-2026-solver "Dataset Raunak Dey Santa 2026 Solver"

[5]: https://www.kaggle.com/datasets/zhurunda/santa-2026-verified-frontier-programs "Dataset ZhuRunda Santa 2026 Verified Frontier Programs"

[6]: https://www.kaggle.com/competitions/santa-2026 "Competição Kaggle Santa 2026"

---

# Relatório individual — Ross Wade

# Ross Wade — Proved

**Veredito técnico:** o material combina uma busca MITM exata de cadeia sobre um pool, uma busca local por conjuntos de valores e annealing com eliminações exatas. O MITM GPU é o componente mais específico para reconstrução curta de alvos, mas não foi executável aqui. As rotinas C++ CPU compilaram em ARM64. Em fixture de rederivação, `setwalk` reduziu o programa de 3 para 2 instruções; `sa` não produziu mudança em 0,2 s e reportou zero pares DKO examinados.

## Proveniência e arquivos

Fonte: dataset [1], versão Kaggle `13623850/22875348`, coletada em 30/12/2026. SHA-256 do ZIP: `1976981da41824d4abdbfbf41172bc26dfdef1f13b589bbc2ccbb1391671c7de`. O arquivo original foi preservado em `sources/ross-proved/archive/dataset.zip`; os 13 arquivos foram extraídos em `sources/ross-proved/extracted/`.

O arquivo não inclui licença, README ou código para baixar puzzles. Não atribuo licença permissiva com base apenas no ZIP. A origem e o conjunto baixado ficam identificados no [source-lock.tsv](../source-lock.tsv).

| Arquivo | Funções e papel observado |
| --- | --- |
| `gpu_mitm2.py` | `GPUMITM2.build`, `solve`, `chain_of`; kernels CuPy RawKernel para tabelas pool/R1/R2 e reconstrução de testemunhas. |
| `lns_gpu.py` | LNS de GPU direcionado por reconstruções exatas do MITM; importa NumPy e o solver GPU. |
| `santa.hpp` | `read_bank`, `verify_prog`, `prog_to_nodes`, `nodes_to_prog`, `reschedule`, `schedule_fit`; parser, referee e scheduler. |
| `search.hpp` | `Pool`, `inverses`, `Searcher::dfs/search`; busca inversa iterativa até encontro com pool ou tabela R1. |
| `sa.cpp` | `VG`, `Annealer`; variantes de receita, knockout de 1/2 helpers e rotação de cones curtos. |
| `setwalk.cpp` | `SetWalk`; estados como conjuntos de valores, relações aritméticas e movimentos de inserção/remoção. |
| CSV/JSON restantes | Programas, snapshot de fronteira, resultados e estatísticas por família. |

## Algoritmos implementados

`gpu_mitm2.py` constrói o pool e duas camadas de valores: R1 contém resultados de uma operação entre valores do pool; R2 contém uma operação entre um valor R1 e um valor do pool ou ele mesmo. A busca inverte operações em torno do alvo e encontra receitas de até cinco instruções, conforme as formas documentadas no código. No snapshot analisado, o JSON de análise informa R1 com cerca de 58 mil valores e R2 com cerca de 13 milhões. A capacidade da tabela R2 cresce como a próxima potência de dois de aproximadamente `1,6 × |R1| × (|pool|+1) × 5`; cada slot mantém chave e payload de 64 bits. Memória e trabalho escalam rapidamente com o tamanho do pool.

O `Searcher` CPU também usa inversões aritméticas. A profundidade é limitada pelo `maxk` passado pelo chamador. Ele testa encontro no pool e em R1, e pode usar um operando R1 adicional com custo extra. Não é o mesmo caminho do kernel CUDA.

`setwalk` procura no espaço de conjuntos de valores. Insere candidatos sustentados por múltiplas relações entre pares, remove valores dispensáveis, aceita movimentos neutros e alguns movimentos de subida para atravessar platôs. Cada estado precisa ser fechado pelas receitas e convertido em programa com scheduling de registradores. `sa.cpp` opera sobre grafo de valores e inclui recombinação local de receitas, knockout exato e rotação de cones.

O código de registradores faz liveness a partir de últimos usos. `reschedule` prioriza instruções que liberam mais operandos. `schedule_fit` tenta ordens topológicas aleatórias que respeitam a pressão de registradores e valida o programa compilado.

## Execução e resultados

| Execução | Resultado reproduzido |
| --- | --- |
| `g++ -O2 -std=c++17 .../sa.cpp` | Compilou em ARM64. |
| `g++ -O2 -std=c++17 .../setwalk.cpp` | Compilou em ARM64. |
| `sa` com `SA_DKO=1`, 0,2 s, fixture `toy_rederive` | 3→3. Log informou `dko pairs tested 0`. |
| `setwalk`, 0,2 s, mesma fixture | 3→2; 103.003 movimentos, 89.313 neutros, uma melhoria. Replay exato passou. |
| GPU MITM/LNS | Não executados: não há CUDA, CuPy, `nvcc`, `nvidia-smi` ou dispositivo NVIDIA. |

A fixture começa em `{2,3}` e precisa gerar `{6,12}`. O programa inicial calcula helper `4`, depois `6=4+2` e `12=4×3`. O resultado de dois passos rederiva `6=2×3` e `12=6×2`.

A análise incluída pelo autor relata zero melhorias para reconstrução exata de um alvo até profundidade 4 nos 1.000 puzzles, zero em formas principais de profundidade 5 numa amostra e zero após 4,4 milhões de reparos GPU de profundidade 5 em 11,5 horas com duas T4. São alegações do dataset, não reproduções locais. O mesmo arquivo relata ganhos de annealing em lotes CPU; não há dados de entrada completos para repetir esses experimentos.

A soma dos comprimentos em `best_programs.csv` foi recalculada em **127.799** para 1.000 linhas. Isso é contagem estrutural reproduzida do CSV. Não é replay do referee: os puzzles oficiais não foram obtidos.

## Decisão de reutilização

Vale preservar a formulação de inversão e as tabelas de receitas como referência para reparos curtos. O código CUDA depende de CuPy/CUDA e precisa de experimento em GPU real antes de estimar vantagem. `setwalk` merece permanecer como candidato de portfólio por ter funcionado no microcaso de rederivação. Não há evidência local para torná-lo método padrão: uma única fixture pequena não mede estabilidade nem custo em puzzles reais.

O snapshot de Ross é mais antigo e tem score 4.243 instruções acima do arquivo Zikuanqi medido em 1.000 IDs comuns. Isso compara arquivos de datas e origens distintas; não isola o algoritmo de Ross.

## Referências

[1]: https://www.kaggle.com/datasets/rosswade/santa-2026-elf-calculator-proved "Dataset Ross Wade Santa 2026 Elf Calculator Proved"

[2]: https://www.kaggle.com/competitions/santa-2026 "Competição Kaggle Santa 2026"

---

# Relatório individual — Cakgwu

# Cakgwu — ElfCalculator

**Veredito técnico:** é o pacote Python mais completo para reescrita de DAGs, recombinação limitada a pools de valores, busca exata pequena e LNS com movimentos de platô. A suite local passou integralmente. O valor comprovado nesta auditoria é de confiabilidade e operações de refinamento; nenhum ganho em puzzles oficiais pôde ser medido porque `puzzles.csv` não estava disponível.

## Proveniência e estrutura

Repositório [1], HEAD `eea75eefea0dfa823d72b806e972ca128d021bff` (`V1.7.13`, 24/12/2026). O clone foi aprofundado até histórico completo e permaneceu limpo. Não existe arquivo `LICENSE` no commit consultado nem licença explícita no README. O projeto declara Python 3.10+ e biblioteca padrão para o núcleo. SciPy é opcional para MILP; CuPy/CUDA 12 é opcional para GPU.

| Arquivo | Implementação verificada |
| --- | --- |
| `elfcalc/validator.py` | `apply_op`, `validate_program`, replay com limite de valor, 48 registradores, exatidão de divisão, cobertura, instruções e bytes. |
| `elfcalc/lns.py` | `lns`; remove helpers próximos, repara um helper por busca exaustiva e dois por amostragem, aceita platôs e insere helpers compartilhados após estagnação. |
| `elfcalc/rewrite.py` | `_Graph`, `_derivs`, `polish`, `lower`; armazena derivações alternativas, remove por rederivação e realoca por liveness. |
| `elfcalc/swap.py` | `derivation_table`, `swap_sweep`; busca exaustiva de duas helpers por uma. |
| `elfcalc/accel.py` | Variante NumPy/CuPy em lotes para troca de helpers. O backend NumPy foi exercitado pela suite; CUDA não. |
| `elfcalc/recombine.py` | União de valores de programas, expansão de helpers, MILP SciPy/HiGHS e cortes de ciclo. Prova apenas dentro do pool candidato. |
| `elfcalc/exact.py` | Iterative deepening por número de helpers, com limites inferiores e prova em puzzles pequenos. |
| `elfcalc/solver.py`, `machine.py` | Construtor multi-alvo e emissão em máquina com 48 registradores. |
| `tests/test_elfcalc.py` | 29 testes unittest. |

## Resultado de testes reproduzidos

Criada venv isolada `envs/cakgwu`. O SciPy foi instalado nessa venv para habilitar os testes de recombinação. Comando: `envs/cakgwu/bin/python -m unittest discover -s sources/cakgwu-ElfCalculator/tests -v`. Resultado: **29 testes passaram em 58,711 s**, zero falhas.

Os testes incluem validação das quatro operações, sobreposição do registrador destino com operandos, regra de registradores, busca exata, prova em caso mínimo, recombinação com expansão de helper, LNS e trocas de duas-por-uma e três-por-duas. O teste chamado `gpu_swap_matches_cpu` força `ELF_ACCEL=numpy`; portanto, ele compara backends CPU, não executa GPU.

Na fixture independente `toy_rederive`, `polish` e `lns` reduziram 3→2 instruções. O replay do validator Cakgwu e o referee de Zikuanqi passaram. A solução usa `6=3+3` e `12=6+6`.

Os arquivos `pub_frontier.csv` e `pub_live_merge.csv` contêm 1.000 linhas cada. A contagem direta de JSON em cada um é 130.890 instruções. O README registra experiências posteriores com outros stores e scores; esses números documentados não correspondem ao conteúdo dos CSVs versionados nesse checkout. O resultado local foi calculado sobre os arquivos presentes, não sobre o benchmark histórico do README.

## Busca e compatibilidade

`polish` amplia o espaço de receitas: para cada valor computado, indexa todas as derivações a partir de valores anteriores. Remove um helper se cada usuário puder ser rederivado. Depois, `lower` escolhe operandos recentes e aloca registradores pelas últimas utilizações. A redução em `toy_rederive` demonstra o princípio numa instância pequena.

`recombine` agrega receitas de bancos diferentes e seleciona o menor conjunto de valores que fecha todos os alvos. O certificado “proved” limita-se ao universo e aos helpers adicionados. Não significa ótimo global. `exact` explora limites pequenos; não incorpora a pressão de 48 registradores no bound inferior, embora o programa final seja alocado e validado.

A LNS remove helpers de vizinhança local, repara com busca e mantém movimentos iguais com probabilidade controlada. A amostragem de dois helpers não é exaustiva. A rotina `swap_sweep` é exaustiva apenas para duas-por-uma; `swap3` usa janela local e não cobre combinações globais.

## Reutilização e ressalvas

Componentes de alto valor para avaliação futura: validator; rederivação e alocador; `polish`; `swap_sweep`; recombinação limitada a pools; LNS com platôs. Não copiar diretamente antes de esclarecer a licença do projeto. A arquitetura final deve escolher uma implementação canônica para rederivação, porque Raunak possui funcionalidade sobreposta.

O score do CSV é 7.334 instruções acima do snapshot Zikuanqi para os mesmos 1.000 IDs. A comparação não controla data, origem dos programas ou condições de busca.

## Referências

[1]: https://github.com/cakgwu/ElfCalculator "Repositório Cakgwu ElfCalculator"

[2]: https://www.kaggle.com/competitions/santa-2026 "Competição Kaggle Santa 2026"

---

# Relatório individual — Zikuanqi

# Zikuanqi — Santa 2026

**Veredito técnico:** é a plataforma experimental mais abrangente do grupo e fornece um referee próprio, ferramentas de merge e engines de busca. Em ARM64, LNS, triwalk e hyperwalk compilaram e reduziram a fixture de rederivação de 3 para 2 passos, com replay independente aprovado. A engine slow-cooling não compila nesta arquitetura por incluir `x86intrin.h`. A submissão inteira não pôde ser validada sem os dados oficiais.

## Proveniência e licença

Repositório [1], commit `6b0ae834491fe709a0342e5a8f608a9f3785bd52`, de 30/12/2026. Histórico completo recuperado; HEAD relata score 123.556. Licença raiz Apache-2.0. `NOTICE.md` atribui licenças específicas às engines vendorizadas e cita datasets/notebooks públicos. As ações de download contínuo e submissão automática existem no código, mas não foram executadas.

Arquivos centrais: `scripts/elfcore.py` contém `simulate` e o carregamento/formato de submissões; `scripts/validate_submission.py` valida 1.000 linhas contra `data/puzzles.csv`; `scripts/lns_driver.py`, `scripts/engine_driver.py` e `scripts/build_program.py` adaptam resultados; `scripts/merge_public.py` junta bancos e replay-valida; `scripts/union_recombine.py` trabalha sobre uniões de valores; `scripts/cpsat_search*.py` implementa estudos CP-SAT. `vendor/lns/lns.cpp`, `vendor/triwalk/triwalk.cpp`, `vendor/hyperwalk/` e `vendor/slow_cooling/` contêm engines C++.

## Execuções locais

| Ação | Resultado |
| --- | --- |
| Referee `elfcore.simulate` | 7 casos sintéticos passaram: operações, divisão exata, subtração positiva, limite de valor e alvo já inicial. |
| `vendor/lns/lns.cpp` | Compilou com GCC 13.3 em ARM64. Em `toy_rederive`, 3→2 em 0,204 s; 80.352 iterações e replay válido. |
| `vendor/triwalk/triwalk.cpp` | Compilou em ARM64. Na mesma fixture, 3→2 em 0,203 s; replay válido. |
| `vendor/hyperwalk/hyperwalk.cpp` | Compilou em ARM64. Na mesma fixture, 3→2 em 0,203 s; replay válido. |
| `vendor/slow_cooling/gcg.cpp` | Não compilou em ARM64: `fatal error: x86intrin.h: No such file or directory`. O build oficial ainda define `-march=x86-64-v3` e exige arquivos `public/` ausentes. |
| Validador de submissão completa | Falhou antes do replay: falta `sources/zikuanqi-Santa-2026/data/puzzles.csv`. |

A fixture usa `{2,3}` como início e `{6,12}` como alvos. A entrada é o programa de três instruções `4=2+2`, `6=4+2`, `12=4×3`. Os motores encontram receitas de duas instruções. O scheduler `scripts/build_program.py` também passou `verify_build`, mas devolveu quatro instruções nessa fixture; portanto, ele demonstrou validade e scheduling, não melhoria.

O relatório `docs/analysis_en.md` afirma que os motores triwalk/LNS/hyperwalk não melhoraram a fronteira em sweeps de 12–60 s por puzzle. Também relata contribuições do slow-cooling em bancos públicos. Essas são alegações do autor. Nosso caso sintético não contradiz nem reproduz esses benchmarks.

## Resultado da submissão e replay

`submission.csv` contém 1.000 linhas. A soma recalculada a partir do JSON é **123.556**. Em comparação com os outros sete CSVs de programas coletados, este arquivo tem a menor soma; contra `raunak_frontier`, por exemplo, fica 39 instruções menor, com 978 empates e 22 IDs menores. São snapshots diferentes. Sem `puzzles.csv`, os programas não foram verificados contra os alvos oficiais nesta auditoria.

A tentativa de obter dados oficiais pela API Kaggle retornou HTTP 401 em endpoints de listagem e download. O validador foi efetivamente chamado e a mensagem registrada em `logs/zikuanqi-full-validator.log` mostra o bloqueio pelo arquivo ausente.

## Mecanismos e decisão

`build_program.py` escolhe receitas para um conjunto de valores, cria ordem topológica e tenta alocação com descarte de operandos após última leitura. Engines `triwalk` e `hyperwalk` exploram value sets e reordenações; LNS trabalha sobre valores/receitas com buscas de reparo. O workflow de atualização e merge é a parte mais reutilizável do repositório, desde que isolada das rotinas de envio automático e alimentada apenas por programas e puzzles validados.

`slow_cooling` não é opção no ambiente atual. O suporte ARM das três engines compiladas não substitui o benchmark na máquina-alvo do concurso. Prioridade: executar em fixtures e medir; depois, se houver dados oficiais, comparar contra a mesma submissão inicial e fixar seeds/tempo.

## Referências

[1]: https://github.com/zikuanqi/Santa-2026-The-Elf-Calculator "Repositório Zikuanqi Santa 2026 The Elf Calculator"

[2]: https://www.kaggle.com/competitions/santa-2026 "Competição Kaggle Santa 2026"

---

# Relatório individual — Raunak Dey

# Raunak Dey — Solver

**Veredito técnico:** o dataset oferece um solver C++ backward-beam com tabelas de receitas de uma e duas operações, além de otimizadores de DAG. Em fixtures controladas, `elf_helper_elim` e `elf_lns` reduziram de 3 para 2 instruções e passaram replay. O gerador from-scratch produziu soluções válidas, mas claramente piores que um baseline mínimo nos dois pequenos casos executados. Não há reprodução de puzzle oficial.

## Proveniência e estrutura

Dataset [1], versão Kaggle `13881430/25312308`, SHA-256 `cc897b2969e650e3faddbff2a7b4a4a7e2e771660377efd0c7b328666dee7775`, coletado em 30/12/2026. O README declara Apache 2.0; o ZIP extraído não contém arquivo LICENSE independente.

| Arquivo | Implementação |
| --- | --- |
| `elf_solver.cpp` | `Solver::buildD1/buildD2`, `solveTarget`, backward beam, mapas de estados, toolkit de valores e descarte LRU de registradores. |
| `elf_lns.cpp` | LNS que remove alvos e cone de dependências, repara com busca rasa e beam residual e exige scheduling factível. |
| `elf_helper_elim.cpp` | `G::killNode`, `altDerive`, scheduling por último uso; tenta apagar nó e rederivar usuários. |
| `santa2026_elf_solver.py` | Referee Python, runner multi-config e wrapper do C++ embutido. |
| CSVs | `frontier_programs.csv`, saída from-scratch `elf_solver_programs.csv` e comprimentos. |

## Busca e registradores

O solver gera D1 a partir de pares de valores no pool e D2 a partir de um valor D1 combinado com valor de pool. Para cada alvo, a busca inversa gera quocientes, resíduos e operandos candidatos, expande uma beam e termina quando encontra uma derivação em S/D1/D2 ou em formas compostas. O README caracteriza o encontro como MITM de uma ou duas instruções. A beam é heurística, não uma prova de otimalidade.

O pool de valores é compartilhado entre alvos. O código usa até 48 registradores e escolhe vítimas pela menor utilização recente (`lastUse`) quando precisa liberar espaço. O LNS destrói cones de dependência e tenta reconstruir alvos simples ou pares. O helper-elim verifica alternativas para rederivar consumidores antes de remover um nó.

## Compilação e experimentos

Os três arquivos C++ foram compilados com `g++ -O2 -std=c++17` para binários em `results/bin/`.

| Experimento sintético | Resultado |
| --- | --- |
| Beam solver, `toy_a` com início `{2,3}` e alvos `{5,6,10}` | 7 instruções; programa válido, mas o limite inferior trivial é 3. |
| Beam solver, `toy_b` com início `{3}` e alvos `{5,17}` | 9 instruções; válido, mas o limite inferior trivial é 2. |
| Helper elimination, baseline 3 passos para `{6,12}` | 3→2; saída passou replay independente. |
| LNS, mesmo baseline | 3→2; log registra 73.704 iterações, mas a compactação prévia removeu/reestruturou a região antes da busca e não separa ganho de pruning do repair. |

A verificação independente reexecutou as instruções geradas com a semântica do referee, conferindo alvos, limite de valor e registradores. O caso de três passos é `4=2+2`, `6=4+2`, `12=4×3`; a redução encontra `6=2×3` e `12=6×2`.

## CSVs de resultados

A soma estrutural recalculada em `frontier_programs.csv` é **123.595** em 1.000 puzzles, de acordo com o README. A soma em `elf_solver_programs.csv` é **169.463**, também igual ao declarado. A igualdade reproduz a contagem de instruções contidas nos arquivos, não o replay de seus 2.000 programas contra os puzzles, pois faltou `puzzles.csv`.

Contra a submissão Zikuanqi de 123.556, a fronteira Raunak tem 39 instruções a mais em 1.000 IDs comuns. O CSV é uma mescla best-of de outros programas, não a saída do solver from-scratch. Não atribuir esse score ao algoritmo backward-beam.

## Decisão de reutilização

`elf_helper_elim.cpp` contém uma estratégia concreta de rederivação, demonstrada no microcaso, e é candidato de alto valor. Seu comportamento sobre puzzles reais segue sem medição. O solver backward-beam pode fornecer ideias para operadores inversos e encontro com D1/D2, mas o resultado local from-scratch não justifica adotá-lo como construtor principal. O LNS se sobrepõe aos métodos de Cakgwu e Zikuanqi; antes de integrar, comparar em banco oficial comum, com mesmo orçamento e replay.

## Referências

[1]: https://www.kaggle.com/datasets/raunakdey07/santa-2026-solver "Dataset Raunak Dey Santa 2026 Solver"

[2]: https://www.kaggle.com/competitions/santa-2026 "Competição Kaggle Santa 2026"

---

# Relatório individual — ZhuRunda

# ZhuRunda — Register Audit

**Veredito técnico:** este material é um dataset de programas e métricas de pressão de registradores, não um solver. As relações aritméticas de seus CSVs foram checadas em 1.000 linhas e concordaram com os programas anexos. Sem puzzles de entrada, não foi possível recalcular independentemente liveness, recipes ou validade semântica.

## Proveniência e conteúdo

Dataset [1], versão Kaggle `13659223/25212657`, coletada em 30/12/2026. SHA-256 do ZIP: `79fd60f49d069ef91a1ac95b063fc1bb1b1aabef5fb3c6c54b444aa33b653c8b`. O arquivo contém três CSVs: `submission.csv`, `register_wall_audit.csv` e `pinned_48_puzzles.csv`. Não contém código de solver, README ou arquivo de licença. `NOTICE.md` do repositório Zikuanqi cita esse dataset como CC0, mas o metadado original de licença do Kaggle não foi recuperado neste ambiente.

## Auditoria reproduzida dos dados

Para cada uma das 1.000 linhas de `register_wall_audit.csv`, foram comparados o número de instruções com `steps`, o total de contagens por operador com `steps`, a distribuição de operadores com o programa, `gap = steps − lower_bound`, `unique_dag_nodes + recompute_tax = steps` e a faixa `0..48` de `peak_live_regs`. As **6.000 verificações passaram**.

O arquivo de submissão soma **123.651** instruções por contagem de arrays JSON. A média de `peak_live_regs` é 34,945. 177 de 1.000 linhas reportam pico igual a 48. O arquivo `pinned_48_puzzles.csv` contém 235 linhas; 177 reportam pico 48, e as demais ficam entre 46 e 47.

Esses resultados confirmam consistência aritmética entre o audit e os programas, mas não reconstroem a liveness reportada. Para replay semântico faltam `starting_values`, `targets` e `value_limit`. Para um recálculo independente de peak liveness faltam também as receitas de origem em formato não ambíguo, além de critérios sobre retenção de alvos que foram usados pelo autor.

## Implicação para scheduling

O dataset é útil para selecionar casos difíceis: programas com pico 48 e diferença grande entre `steps` e `lower_bound`. `recompute_tax` separa passos redundantes de nós únicos segundo a auditoria publicada. Isso sustenta uma política de priorização de testes, não uma conclusão de que recomputação reduz instruções: o imposto reportado é positivo em apenas uma linha na tabela auditada.

Não há implementação para reutilizar diretamente. Reutilizável: formato das colunas, IDs de casos e métricas como `gap`, pico e recompute tax, sujeitos a obtenção dos puzzles e à reprodução do cálculo do autor.

## Comparação estrutural

A soma de 123.651 fica 95 instruções acima do snapshot Zikuanqi para os mesmos 1.000 IDs. É uma comparação de dois arquivos coletados em diferentes contextos, não uma comparação controlada de scheduler.

## Referências

[1]: https://www.kaggle.com/datasets/zhurunda/santa-2026-verified-frontier-programs "Dataset ZhuRunda Santa 2026 Verified Frontier Programs"

[2]: https://www.kaggle.com/competitions/santa-2026 "Competição Kaggle Santa 2026"

---

# Matriz de compatibilidade e custo

# Matriz de compatibilidade e custo de integração

Esta matriz descreve compatibilidade conceitual e técnica observada nas versões congeladas; não significa que os componentes já foram integrados. Custos são estimativas relativas, não horas de implementação. A questão de licença é bloqueadora de cópia literal quando não determinada.

| Componente | Entrada → saída / interface | Dependências | Compatibilidade | Conflitos e riscos | Custo de adaptação | Benefício evidenciado |
| --- | --- | --- | --- | --- | --- | --- |
| Cakgwu `validator.py` | Puzzle + lista de instruções → status, erro e métricas | Python stdlib | Formato simples, adaptável a todos os programas após parser; pode ser cross-check do referee Zik | Sem licença no commit auditado; precisa ficar sem divergências semânticas do referee oficial | Baixo | Suite inclui operações/limites; aceitou os outputs sintéticos Cakgwu. |
| Zik `elfcore.py` | Starts, limite, instruções e targets → tuple de replay | Python stdlib; CSV oficial para full validator | Referee útil como segunda implementação de replay; driver Python de engines já consome formatos próprios | O contrato retorna tuple; submissão completa requer `data/puzzles.csv` | Baixo | 7 testes sintéticos passaram; outputs comuns foram aceitos. |
| Cakgwu `rewrite.py` / Raunak `elf_helper_elim.cpp` | DAG/receitas + puzzle → helper removido e programa reconstruído | Python vs C++17 | Mesma transformação de alto nível, interfaces e modelo de DAG distintos; traduzível para um Recipe-DAG compartilhado | Implementar ambos em paralelo duplica manutenção; destino pode sobrescrever operandos; sem licença explícita Cakgwu | Médio | Ambos provaram 3→2 na mesma fixture; Cakgwu polish é determinístico. |
| Cakgwu `swap.py` | Derivation table → trocas de helpers | Python; CPU; opcional acceleration | Complementa rederivação simples para trocas 2→1 | Busca exaustiva/local pode escalar mal; aceleração CuPy não exercitada | Médio | Parte da suite passou; nenhum ganho independente em puzzle oficial. |
| Cakgwu `lns.py` | Programa inicial + puzzle, seed e tempo → programa/estatísticas | Python; SciPy não necessário para LNS | Pode ser envolvido pelo mesmo adaptador de candidato de Raunak/Zik | Modelo de movimentos e budgets próprios; pós-processamento LNS sobreposto | Médio | Fixture 3→2, 2 moves; sem medida real. |
| Raunak `elf_lns.cpp` | Puzzle e programa → programa reconstruído | C++17 | Executável separado; necessita converter parser e normalizar saída | Um toy não distingue efeito de compactação/pruning do reparo; README Apache, LICENSE ausente no ZIP | Médio | Fixture 3→2; replay passou. |
| Zik LNS / triwalk / hyperwalk | Fixture do driver Zik → nova lista de operações/programa | C++17 + wrappers e formatadores | Triwalk/hyperwalk são CPU e compilam ARM64; formato pode ser adaptado à fila comum de candidatos | Licenças dos vendors e flags específicas; desempenho/toy favorável não é geral | Médio | Três engines fizeram 3→2 na fixture. |
| Ross `setwalk.cpp` | Banco/puzzle/formato Ross → arquivo de programa | C++17, `santa.hpp` | Busca por sets complementa LNS de DAGs e pode ser chamada como processo isolado | Parser e serialização Ross; resultados dependem do scheduler; licença do ZIP não declarada | Médio–alto | Toy 3→2; 103.003 movimentos em 0,2 s. |
| Ross `sa.cpp` | Banco + parâmetros/env → anneal/knockout | C++17 | Pode ser testado no portfólio se parser comum for criado | Toy não ativou DKO; dependência de formato Ross; melhoria não demonstrada nesse teste | Médio–alto | Compilação apenas; toy 3→3, zero pares examinados. |
| Cakgwu `recombine.py` / Zik `union_recombine.py` / CP-SAT | Coleção de programas/pool → conjunto fechado ou candidato compartilhado | SciPy/HiGHS em Cakgwu; CP-SAT nos estudos Zik | Mesmo objetivo alto nível: unir intermediários de várias receitas | Solvers, limites e garantias diferem; resultado ótimo apenas dentro do pool e da modelagem; necessidade de Recipe-DAG com procedência | Alto | Cakgwu suite cobre recombinação; sem avaliação pareada oficial. |
| Ross `GPUMITM2` + `lns_gpu.py` | Pool/targets + GPU → receitas exatas depth-limited e proposta LNS | Python, NumPy, CuPy, CUDA e GPU NVIDIA | Conceitualmente gera recipes para o banco comum; integração por output, não por kernel | Sem CUDA local; tabelas grandes; dependência de arquitetura; análise upstream relata ausência de ganho em milhões de reparos depth-5 | Muito alto | Nenhum run local; valores de R1/R2 apenas reportados no material. |
| Scheduling/liveness (Ross, Cakgwu, Zik, Raunak) | Recipe-DAG + ordem → instruções com limite 48 regs | C++ ou Python | Deve virar uma única camada substituível; pode comparar heurísticas no mesmo DAG | Hoje cada projeto embute scheduling; score curto pode exceder pressão e perder validade | Médio–alto | Builder Zik deu programa toy válido de 4 passos; Zhu audit relata 177/1000 picos 48, sem replay. |
| ZhuRunda Register Audit | CSV com IDs e colunas → métricas publicadas | Nenhuma; dados tabulares | Compatível como corpus de avaliação, não como software | Faltam starts/targets/limite para replay e recomputar liveness; licença Kaggle não confirmada | Baixo para ingestão; alto para validar claims | 6.000 verificações internas passaram; não mede ganho de algoritmo. |

## Contrato recomendado para intercâmbio

1. **Puzzle** versionado por `id`, `starting_values`, `targets`, `value_limit` e máximo de registradores.

1. **Recipe-DAG** mantém um ou mais produtores por valor, operação/operandos, proveniência e dependências; não presume que a ordem física está fixada.

1. **Candidato** registra método, seed, tempo, configuração e comprimento, para poder comparar sem misturar snapshots.

1. **Scheduler** transforma a receita escolhida em programa físico e relata pico de live registers; saída acima de 48 é rejeitada ou reprogramada.

1. **Referee** reproduz cada saída antes de entrar em banco/recombinação; armazenar motivo de rejeição.

Esse contrato é uma recomendação de interface, não implementação. Em particular, não se recomenda fundir os schedulers ou métodos até resolver licenças e rodar os mesmos puzzles oficiais sob orçamento igual.

## Proveniência dos componentes

Os componentes foram examinados nos datasets Ross [1], Raunak [2], ZhuRunda [3] e nos repositórios Cakgwu [4] e Zikuanqi [5].

## Referências

[1]: https://www.kaggle.com/datasets/rosswade/santa-2026-elf-calculator-proved "Dataset Ross Wade Santa 2026 Elf Calculator Proved"

[2]: https://www.kaggle.com/datasets/raunakdey07/santa-2026-solver "Dataset Raunak Dey Santa 2026 Solver"

[3]: https://www.kaggle.com/datasets/zhurunda/santa-2026-verified-frontier-programs "Dataset ZhuRunda Santa 2026 Verified Frontier Programs"

[4]: https://github.com/cakgwu/ElfCalculator "Repositório Cakgwu ElfCalculator"

[5]: https://github.com/zikuanqi/Santa-2026-The-Elf-Calculator "Repositório Zikuanqi Santa 2026 The Elf Calculator"

---

# Registro de experimentos e evidências

# Registro de experimentos e evidências

## Condições e isolamento

Ambiente Linux `aarch64`, Python 3.12.3, GCC 13.3.0, seis CPUs lógicas e 9,0 GiB de RAM disponível no ambiente. Sem `nvcc`, `nvidia-smi` ou `/dev/nvidia*`. Cakgwu e Zikuanqi utilizaram ambientes/venvs isolados; compilações C++ e fixtures ficaram em `results/`. Fontes originais não foram alteradas para corrigir harnesses. O registro ambiental fica em [environment.txt](../environment.txt), versões/hashes em [source-lock.tsv](../source-lock.tsv).

## Testes e compilação

| Projeto | Ação | Resultado e evidência |
| --- | --- | --- |
| Cakgwu | `envs/cakgwu/bin/python -m unittest discover -s sources/cakgwu-ElfCalculator/tests -v` | 29/29 testes passaram em 58,711 s; [log](../logs/cakgwu-unittest.log). SciPy/HiGHS habilitado na venv para recombinação. |
| Zikuanqi | `elfcore.simulate` em casos sintéticos | 7/7 referee cases passaram após corrigir contrato do harness; [log](../logs/zikuanqi-referee-synthetic.log). |
| Zikuanqi | compilar LNS, triwalk, hyperwalk e slow-cooling | Três primeiros compilaram em ARM64; slow-cooling falhou em `x86intrin.h`; [log](../logs/zikuanqi-arm64-compilation.log). |
| Raunak | compilar `elf_solver.cpp`, `elf_lns.cpp`, `elf_helper_elim.cpp` | Todos compilaram; [log](../logs/cpu-compilation.log). |
| Ross | compilar `sa.cpp`, `setwalk.cpp` | Ambos compilaram; [log](../logs/cpu-compilation.log). |
| Zikuanqi | `validate_submission.py` na submissão distribuída | Interrompeu com `FileNotFoundError` para `data/puzzles.csv`, antes de verificar puzzles; [log](../logs/zikuanqi-full-validator.log). |

## Comparação sintética comum

A fixture `toy_rederive` usa starts `[2,3]`, targets `[6,12]`, limite 1000 e 48 registradores. Baseline: `4=2+2`, `6=4+2`, `12=4×3`, total 3. `results/synthetic-comparison.csv` lista método, número de instruções, segundos medidos pelo harness, detalhe de execução, programa serializado e replay independente. Todos os nove outputs passam Cakgwu `validate_program` e Zikuanqi `simulate`.

| Método | Antes → depois | Observação |
| --- | --- | --- |
| Cakgwu `polish` | 3→2 | Reescrita determinística por rederivação. |
| Cakgwu LNS | 3→2 | Duas movimentações; fixado seed. |
| Zikuanqi value-LNS | 3→2 | 80.352 iterações; budget nominal 0,2 s. |
| Zikuanqi triwalk | 3→2 | budget nominal 0,2 s. |
| Zikuanqi hyperwalk | 3→2 | budget nominal 0,2 s. |
| Ross `sa` (`SA_DKO=1`) | 3→3 | Zero pares DKO testados na fixture. |
| Ross `setwalk` | 3→2 | 103.003 movimentos, 89.313 neutros, uma melhoria. |
| Raunak helper elimination | 3→2 | Duração observada de 1,8 ms, em uma fixture. |
| Raunak LNS | 3→2 | 73.704 iterações; programa passou replay. |

Os tempos de engines com `--time .2` são próximos de 0,2 s e incluem variação de inicialização. Eles não são tempos comparáveis entre plataformas/compiladores. Medidas abaixo de 2 ms e buscas que encerram ao encontrar redução também não devem ser extrapoladas. A fixture é pequena, deliberadamente favorável à rederivação; não prevê desempenho em puzzles oficiais.

Artefatos e saídas intermediárias: `results/synthetic/toy_rederive/`, `results/synthetic/zik-engines/rederive/`, `results/synthetic/bank-ross-rederive.txt`, `results/synthetic/programs-raunak-rederive.txt`. Primeira falha agregadora por `PosixPath` foi corrigida; preservada em `logs/rederive-synthetic-comparison.log`. A correção está documentada em `logs/harness-corrections.txt`.

## Dados de ZhuRunda

Foram verificados aritmeticamente 1.000 registros: `steps` versus comprimento, contagem por operador, `gap`, igualdade `unique_dag_nodes + recompute_tax = steps` e limites de pico de registradores. As 6.000 verificações passaram. `peak_live_regs` tem média 34,945 e máximo 48; 177/1.000 atingem 48. Em `pinned_48_puzzles.csv`, 177/235 atingem 48 e os demais variam de 46 a 47. O `recompute_tax` é 1 em um registro e 0 nos outros 999.

Isto reproduz consistência entre colunas/JSON, não replay do referee ou recomputação de liveness: faltam starts, targets e limite por puzzle. Os programas ZhuRunda não foram reconstruídos semanticamente.

## Snapshots de submissão — não controlados

Contagens nos oito CSVs para 1.000 IDs comuns: Ross best 127.799; Ross frontier 127.802; Cakgwu frontier/live 130.890 cada; Zikuanqi 123.556; Raunak frontier 123.595; Raunak from-scratch 169.463; ZhuRunda 123.651. Todos são snapshots de arquivos distintos. A comparação é descritiva; datas, métodos, seeds, compute budgets e validação oficial não estão equalizados. Tabela completa: [comparacao-snapshots.md](comparacao-snapshots.md) e [CSV por ID](../results/public-snapshot-lengths-by-puzzle.csv).

## Bloqueios e resultados negativos

- API Kaggle: 401 para listagem/download dos puzzles; tentativa de ZIP inicialmente retornou 404. Não havia credenciais. Evidência: `logs/competition-endpoints.tsv`.

- GPU: nenhuma disponível. O caminho CUDA de Ross não foi testado nem emulado; não há afirmação de performance local.

- Nenhum replay independente de 1.000 submissões foi possível; programa de validação completo de Zikuanqi parou por ausência de `data/puzzles.csv`.

- Ross SA não mexeu no toy case; Cakgwu/Raunak/Zikuanqi/Ross setwalk conseguiram rederivação neste toy. Não é evidência de superioridade geral.

- Solver Raunak from-scratch gerou 7 e 9 instruções em duas fixtures pequenas, embora válidas; não há evidência de competitividade.

- ZhuRunda é dataset/auditoria, não código de solver.

## Integridade

Não se executaram rotinas de download/submissão nem se modificou/integrado o solver do usuário. Os artefatos primários, logs de falhas, fontes e hashes estão preservados. A pasta mantém também o clone auxiliar Cataluna84, não avaliado como um dos cinco projetos.

---

# Comparação dos snapshots públicos

# Comparação estrutural de snapshots públicos

A tabela soma os comprimentos dos programas em oito snapshots para os mesmos 1.000 IDs `scored_0001`–`scored_1000`. São contagens JSON recalculadas. Os puzzles oficiais não estavam disponíveis para replay; as versões também não compartilham condições de coleta ou busca.

| Fonte/arquivo | Soma das instruções | Média por puzzle | Observação de identidade |
| --- | --- | --- | --- |
| Ross `best_programs.csv` [1] | 127.799 | 127,799 | Snapshot do dataset; arquivo separado da fronteira. |
| Ross `frontier_programs.csv` [1] | 127.802 | 127,802 | 3 instruções acima do arquivo best. |
| Cakgwu `pub_frontier.csv` [2] | 130.890 | 130,890 | Coincide com `pub_live_merge.csv`. |
| Cakgwu `pub_live_merge.csv` [2] | 130.890 | 130,890 | Não duplicar como amostra independente. |
| Zikuanqi `submission.csv` [3] | 123.556 | 123,556 | Menor soma observada neste conjunto. |
| Raunak `frontier_programs.csv` [4] | 123.595 | 123,595 | 39 instruções acima de Zikuanqi. |
| Raunak `elf_solver_programs.csv` [4] | 169.463 | 169,463 | CSV from-scratch; coincide com a contagem do README. |
| ZhuRunda `submission.csv` [5] | 123.651 | 123,651 | Acompanhado de auditoria de pressão; sem replay oficial. |

O [CSV por puzzle](../results/public-snapshot-lengths-by-puzzle.csv) permite análises pareadas. Zikuanqi empata em 978 IDs, fica abaixo de Raunak frontier em 22 e não fica acima em nenhum; a diferença líquida é −39 instruções.

## Referências

[1]: https://www.kaggle.com/datasets/rosswade/santa-2026-elf-calculator-proved "Dataset Ross Wade Santa 2026 Elf Calculator Proved"

[2]: https://github.com/cakgwu/ElfCalculator "Repositório Cakgwu ElfCalculator"

[3]: https://github.com/zikuanqi/Santa-2026-The-Elf-Calculator "Repositório Zikuanqi Santa 2026 The Elf Calculator"

[4]: https://www.kaggle.com/datasets/raunakdey07/santa-2026-solver "Dataset Raunak Dey Santa 2026 Solver"

[5]: https://www.kaggle.com/datasets/zhurunda/santa-2026-verified-frontier-programs "Dataset ZhuRunda Santa 2026 Verified Frontier Programs"

---

# Inventário técnico completo (CSV)

```
projeto,componente,arquivos_funcoes,entrada_saida,dependencias,estado_execucao,licenca_e_ressalva,evidencia_local
Ross Wade,MITM GPU,`gpu_mitm2.py`: GPUMITM2.build/solve/chain_of; `lns_gpu.py`: busca LNS a partir de reparos exatos,Pool de valores e alvo -> receita curta/proposta de melhoria,Python NumPy CuPy CUDA GPU NVIDIA,Não executado sem CUDA/GPU,Dataset sem LICENSE/README no ZIP; R1 reportado 58k e R2 13m por análise anexada,Sem reprodução; análise upstream reporta testes em duas T4 e resultados negativos depth-5
Ross Wade,CPU inverse search,`search.hpp`: Pool Searcher::dfs/search inversões aritméticas e limite maxk,pool + alvo + profundidade -> passos/cadeia reconstruída,C++17 STL,Compilado mas sem experimento dedicado em puzzle oficial,Sem licença explícita no ZIP,Compilação CPU do conjunto Ross passou
Ross Wade,Annealing knockout,`sa.cpp`: VG Annealer; rederivação de cones e knockout 1/2 helpers,programa e energia -> candidato ou programa melhor,C++17,Compilado; no toy SA_DKO não alterou 3 passos,Sem licença explícita no ZIP,Log dko pairs tested 0; replay baseline válido
Ross Wade,Set-walk,`setwalk.cpp`: SetWalk; moves e fechamento de value-set,starts targets e programa inicial -> programa com novos valores/receitas,C++17,Compilado e executado em ARM64; depende de parser/scheduler Ross,Sem licença explícita no ZIP,Toy 3→2; 103003 moves; independente replay passou
Ross Wade,Validação e scheduling,`santa.hpp`: verify_prog prog_to_nodes nodes_to_prog reschedule schedule_fit,programa/DAG -> replay ou instruções alocadas, C++17,Compilado junto ao setwalk/sa,Sem licença explícita no ZIP,Saídas geradas passaram referee adaptado da auditoria
Cakgwu,Validador,`elfcalc/validator.py`: apply_op validate_program,problem + programa -> válido/erro e métricas,Python 3.10+ stdlib,29 testes passaram; usado no replay sintético,Sem LICENSE no commit auditado; esclarecer antes de copiar,Próprio validator aceitou todas as saídas sintéticas Cakgwu
Cakgwu,Reescrita e rederivação,`rewrite.py`: _Graph _derivs polish lower; `swap.py`: derivation_table swap_sweep,DAG/programa -> programa com helper removido/rederivado,Python stdlib,Testado pela suite e na fixture comum,Sem LICENSE no commit auditado,Toy polish 3→2; replay Cakgwu e referee independente passaram
Cakgwu,LNS,`lns.py`: lns; `swap.py`: swap_sweep,programa + puzzle + seed/budget -> programa candidato e estatísticas,Python; SciPy opcional não é requisito deste caminho,Suite passou e toy LNS executou,Sem LICENSE no commit auditado,Toy 3→2 com 2 moves
Cakgwu,Recombinação e busca limitada,`recombine.py`; `exact.py`; MILP/HiGHS,programas ou pool de valores -> seleção fechada de helpers/candidato; busca exata pequena,Python SciPy HiGHS opcional,Suite 29/29 incluindo recombinação,Sem LICENSE no commit auditado; ótimo só dentro do pool/cotas,Testes unitários; não medido em puzzles oficiais
Zikuanqi,Referee e builder,`scripts/elfcore.py`: simulate; `scripts/build_program.py`: build/verify_build; `scripts/validate_submission.py`,puzzle + instruções -> replay; receitas -> scheduling/submission,Python 3.12; arquivos puzzles exigidos no validator,Referee 7 casos passou; builder fixture válido; full validator bloqueado,Repositório Apache-2.0; NOTICE para componentes third-party,Program builder gerou 4 passos válidos no toy; motores aceitam replay
Zikuanqi,Value-LNS,`vendor/lns/lns.cpp`; `scripts/lns_driver.py`,fixture/puzzle + programa -> receita de saída,C++17 e wrapper Python,Compilou e executou em ARM64,Licença do repo e NOTICE devem ser respeitados,Toy 3→2; ~80k iterações
Zikuanqi,Triwalk e hyperwalk,`vendor/triwalk/triwalk.cpp`; `vendor/hyperwalk/`,puzzle + program + budget -> programa candidato,C++17; CPU,Compilaram e executaram em ARM64,NOTICE enumera origem/licenças,Ambos toy 3→2 e replay passou
Zikuanqi,Slow-cooling,`vendor/slow_cooling/gcg.cpp`,entrada da engine -> programa otimizado,C++ com x86 intrinsics e `-march=x86-64-v3`,Não compilou em ARM64; nenhum run,NOTICE/terceiros,Erro `x86intrin.h`; não alegar desempenho local
Zikuanqi,Merge e união/recombinação,`scripts/merge_public.py`; `scripts/union_recombine.py`; `scripts/cpsat_search*.py`,bancos de programas -> pool/merge/recombinação/CP-SAT,Python; solver/CP-SAT conforme submódulo,Analisado em fonte; sem puzzle oficial para executar,Apache-2.0 mais dependências e NOTICE,Sem resultado quantitativo nesta auditoria
Raunak,Backward beam e tabelas D1/D2,`elf_solver.cpp`: buildD1 buildD2 solveTarget; Python wrapper/referee,starts targets limit -> programa válido por puzzle,C++17,Compilou; duas fixtures from-scratch válidas porém 7 e 9 passos,README declara Apache-2.0; ZIP sem LICENSE separado,Não demonstra competitive performance; 2 toy fixtures apenas
Raunak,Helper elimination,`elf_helper_elim.cpp`: G::killNode altDerive e scheduling,programa -> programa com helper removido ou original,C++17,Compilou e executou em fixture; replay independente passou,README declara Apache-2.0,Toy 3→2
Raunak,LNS,`elf_lns.cpp`,programa + puzzle + orçamento -> programa candidato,C++17,Compilou e executou em fixture; replay passou,README declara Apache-2.0,Toy 3→2; operação sobreposta a Cakgwu/Zikuanqi
ZhuRunda,Auditoria de registradores e fronteira,`register_wall_audit.csv`; `pinned_48_puzzles.csv`; `submission.csv`,programas/IDs -> contagens; métricas publicadas de live regs e gap,CSV/JSON apenas; sem solver/dependências,6k checks aritméticos consistentes; replay não possível,ZIP sem licença explícita; NOTICE Zikuanqi menciona CC0,177/1000 e 177/235 com peak 48; só relações internas recalculadas
```

---

# Resultado consolidado da fixture sintética (CSV)

```
method,puzzle_id,baseline_steps,result_steps,elapsed_seconds,independent_replay_valid,run_detail,program_json
Cakgwu polish,toy_rederive,3,2,0.000113,True,recipe rewrite,"[[""+"",1,1,1],[""+"",1,1,1]]"
Cakgwu LNS,toy_rederive,3,2,0.000112,True,"{'moves': 2, 'accepted': 1, 'sideways': 0, 'kicks': 0, 'start': 3, 'end': 2, 'seconds': 0.00010752677917480469}","[[""+"",1,1,1],[""+"",1,1,1]]"
Zikuanqi value-LNS,toy_rederive,3,2,0.203689,True,toy_rederive: 3 -> 2 | toy_rederive it=80352 side=50277 gain=1 regfix=0,"[[""*"",0,1,1],[""*"",0,1,1]]"
Zikuanqi triwalk,toy_rederive,3,2,0.203068,True,toy_rederive 3 -> 2,"[[""+"",1,1,0],[""+"",0,0,0]]"
Zikuanqi hyperwalk,toy_rederive,3,2,0.203042,True,,"[[""*"",0,1,0],[""+"",0,0,0]]"
Ross SA,toy_rederive,3,3,0.002081,True,toy_rederive start=3 best=3 ko=0 kh=0 rot=0 cfail=0 cross=0 total=0 cfix=0 regrej=0 |  toy_rederive dko pairs tested 0,"[[""+"",0,0,2],[""+"",2,0,3],[""*"",2,1,4]]"
Ross setwalk,toy_rederive,3,2,0.202564,True,toy_rederive start=3 best=2 moves=103003 neutral=89313 ups=333 improved=1 cfail=19439 unions=0 total=1,"[[""*"",0,1,1],[""*"",0,1,0]]"
Raunak helper-elim,toy_rederive,3,2,0.001821,True,toy_rederive 3 -> 2 | total 3 -> 2,"[[""*"",0,1,0],[""+"",0,0,0]]"
Raunak LNS,toy_rederive,3,2,0.20175,True,toy_rederive 3 -> 2 (iters 73704 acc 61443 pair 0/0) | total 3 -> 2,"[[""*"",0,1,1],[""*"",1,0,0]]"
```

---

# Comprimentos por puzzle e snapshot — 1.000 IDs (CSV)

```
id,ross_best,ross_frontier,cakgwu_frontier,cakgwu_live,zikuanqi,raunak_frontier,raunak_solver,zhurunda
scored_0001,218,218,227,227,213,213,261,213
scored_0002,237,237,245,245,227,227,287,227
scored_0003,186,186,192,192,180,180,251,180
scored_0004,204,204,211,211,199,199,243,199
scored_0005,46,46,46,46,46,46,55,46
scored_0006,107,107,108,108,107,107,144,107
scored_0007,127,127,130,130,127,127,202,127
scored_0008,102,102,102,102,102,102,144,102
scored_0009,28,28,28,28,28,28,36,28
scored_0010,174,174,176,176,167,167,205,167
scored_0011,104,104,104,104,104,104,162,104
scored_0012,169,169,179,179,164,164,204,164
scored_0013,171,171,176,176,160,161,208,161
scored_0014,24,24,24,24,24,24,31,24
scored_0015,214,214,216,216,205,205,269,205
scored_0016,120,120,120,120,120,120,208,120
scored_0017,105,105,105,105,105,105,147,105
scored_0018,108,108,108,108,108,108,146,108
scored_0019,22,22,22,22,22,22,28,22
scored_0020,236,236,238,238,228,228,283,228
scored_0021,37,37,37,37,36,36,45,36
scored_0022,100,100,101,101,100,100,138,100
scored_0023,153,153,154,154,146,146,181,146
scored_0024,28,28,28,28,28,28,32,28
scored_0025,114,114,116,116,114,114,164,114
scored_0026,177,177,179,179,164,164,214,164
scored_0027,99,99,101,101,99,99,127,99
scored_0028,117,117,117,117,116,116,173,116
scored_0029,34,34,34,34,34,34,43,34
scored_0030,184,184,187,187,173,173,228,173
scored_0031,237,237,244,244,232,232,291,232
scored_0032,97,97,99,99,97,97,123,97
scored_0033,201,201,204,204,197,197,241,197
scored_0034,163,163,163,163,156,156,192,156
scored_0035,99,99,100,100,98,98,126,98
scored_0036,223,223,228,228,214,214,270,214
scored_0037,188,188,190,190,177,178,231,179
scored_0038,136,136,140,140,131,131,161,131
scored_0039,105,105,107,107,101,101,128,101
scored_0040,166,166,166,166,158,158,200,158
scored_0041,113,113,114,114,113,113,164,113
scored_0042,160,160,161,161,154,154,191,154
scored_0043,202,202,208,208,200,200,248,200
scored_0044,72,72,73,73,71,71,87,71
scored_0045,152,152,160,160,144,144,176,144
scored_0046,27,27,27,27,27,27,37,27
scored_0047,162,162,166,166,157,157,191,157
scored_0048,138,138,141,141,127,127,169,127
scored_0049,150,150,155,155,136,136,184,136
scored_0050,26,26,26,26,26,26,30,26
scored_0051,273,273,277,277,259,259,337,259
scored_0052,98,98,108,108,97,97,123,97
scored_0053,107,107,107,107,107,107,161,107
scored_0054,181,181,192,192,168,168,224,168
scored_0055,76,76,77,77,69,69,86,69
scored_0056,24,24,24,24,24,24,30,24
scored_0057,207,207,213,213,200,200,249,200
scored_0058,254,254,263,263,245,245,312,245
scored_0059,133,133,138,138,122,122,158,122
scored_0060,248,248,251,251,238,238,299,238
scored_0061,4,4,4,4,4,4,4,4
scored_0062,141,141,147,147,132,132,161,132
scored_0063,100,100,101,101,100,100,141,100
scored_0064,107,107,109,109,107,107,145,107
scored_0065,34,34,34,34,34,34,44,34
scored_0066,36,36,36,36,36,36,41,36
scored_0067,248,248,255,255,245,245,313,245
scored_0068,114,114,115,115,114,114,171,114
scored_0069,267,267,272,272,259,259,324,259
scored_0070,113,113,113,113,113,113,165,113
scored_0071,107,107,110,110,100,100,128,100
scored_0072,99,99,99,99,99,99,151,99
scored_0073,111,111,111,111,107,107,137,107
scored_0074,201,201,203,203,194,194,240,194
scored_0075,248,248,253,253,240,240,306,240
scored_0076,139,139,140,140,128,128,163,128
scored_0077,98,98,100,100,95,95,117,95
scored_0078,99,99,104,104,96,96,118,96
scored_0079,128,128,129,129,127,127,172,127
scored_0080,140,140,143,143,132,132,168,132
scored_0081,115,115,119,119,109,109,140,109
scored_0082,92,92,92,92,92,92,140,92
scored_0083,166,166,170,170,160,160,200,160
scored_0084,38,38,38,38,37,37,49,37
scored_0085,85,85,85,85,84,84,107,84
scored_0086,95,95,96,96,95,95,133,95
scored_0087,236,236,242,242,229,229,293,229
scored_0088,189,189,193,193,189,189,251,189
scored_0089,109,109,118,118,103,103,147,103
scored_0090,168,168,172,172,161,161,230,161
scored_0091,23,23,23,23,23,23,32,23
scored_0092,33,33,33,33,33,33,42,33
scored_0093,97,97,103,103,95,95,134,95
scored_0094,243,243,250,250,233,233,303,233
scored_0095,31,31,32,32,31,31,41,31
scored_0096,167,167,170,170,160,160,217,160
scored_0097,88,88,88,88,86,86,117,86
scored_0098,176,176,182,182,171,171,227,171
scored_0099,118,118,118,118,118,118,205,118
scored_0100,116,116,117,117,116,116,192,116
scored_0101,110,110,123,123,108,108,147,108
scored_0102,112,112,113,113,112,112,195,112
scored_0103,38,38,39,39,38,38,51,38
scored_0104,221,221,223,223,215,215,281,215
scored_0105,145,145,152,152,134,134,184,134
scored_0106,208,208,212,212,202,202,274,202
scored_0107,236,236,244,244,229,229,293,229
scored_0108,173,173,176,176,171,171,221,171
scored_0109,108,108,110,110,108,108,177,108
scored_0110,158,158,166,166,151,151,211,151
scored_0111,191,191,195,195,185,185,260,185
scored_0112,201,201,212,212,200,200,254,200
scored_0113,26,26,26,26,26,26,32,26
scored_0114,161,161,171,171,155,155,211,155
scored_0115,198,198,199,199,195,195,253,195
scored_0116,81,81,84,84,79,79,103,79
scored_0117,184,184,187,187,173,174,226,174
scored_0118,96,96,103,103,95,95,126,95
scored_0119,201,201,219,219,192,192,279,192
scored_0120,180,180,187,187,173,173,239,173
scored_0121,43,43,43,43,42,42,60,42
scored_0122,149,149,149,149,146,146,194,146
scored_0123,211,211,213,213,202,202,262,202
scored_0124,24,24,24,24,24,24,32,24
scored_0125,95,95,96,96,95,95,144,95
scored_0126,4,4,4,4,4,4,4,4
scored_0127,95,95,95,95,95,95,152,95
scored_0128,98,98,98,98,98,98,151,98
scored_0129,262,262,265,265,252,252,328,252
scored_0130,22,22,22,22,22,22,31,22
scored_0131,89,89,92,92,86,86,113,86
scored_0132,93,93,98,98,91,91,126,91
scored_0133,198,198,204,204,197,197,286,197
scored_0134,26,26,26,26,26,26,38,26
scored_0135,85,85,88,88,84,84,114,84
scored_0136,95,95,96,96,95,95,182,95
scored_0137,49,49,49,49,48,48,63,48
scored_0138,88,88,90,90,86,86,112,86
scored_0139,170,170,173,173,163,163,228,163
scored_0140,156,156,160,160,146,146,195,146
scored_0141,119,119,125,125,113,113,152,113
scored_0142,109,109,113,113,105,105,142,105
scored_0143,112,112,113,113,112,112,196,112
scored_0144,106,106,113,113,103,103,141,103
scored_0145,208,208,211,211,207,207,268,207
scored_0146,253,253,255,255,243,243,313,243
scored_0147,87,87,89,89,87,87,116,87
scored_0148,163,163,166,166,153,153,214,153
scored_0149,16,16,16,16,16,16,19,16
scored_0150,157,157,164,164,150,150,204,153
scored_0151,26,26,26,26,26,26,34,26
scored_0152,104,104,112,112,103,103,147,103
scored_0153,93,93,94,94,91,91,133,91
scored_0154,153,153,163,163,140,140,199,140
scored_0155,216,216,219,219,209,209,277,209
scored_0156,109,109,110,110,108,108,169,108
scored_0157,152,152,155,155,138,139,191,139
scored_0158,143,143,145,145,136,136,183,136
scored_0159,208,208,213,213,200,200,275,200
scored_0160,175,175,184,184,166,166,227,166
scored_0161,146,146,156,156,137,137,191,137
scored_0162,132,132,132,132,131,131,229,131
scored_0163,240,240,245,245,233,233,298,233
scored_0164,110,110,116,116,106,106,150,106
scored_0165,233,233,238,238,226,226,294,226
scored_0166,197,197,200,200,194,194,260,194
scored_0167,242,242,250,250,229,229,305,229
scored_0168,263,263,263,263,253,253,333,253
scored_0169,93,93,94,94,92,92,126,92
scored_0170,206,206,212,212,199,199,279,199
scored_0171,107,107,123,123,107,107,161,107
scored_0172,153,153,158,158,145,145,200,145
scored_0173,167,167,181,181,165,166,233,166
scored_0174,117,117,124,124,115,115,168,115
scored_0175,89,89,90,90,89,89,122,89
scored_0176,97,97,97,97,96,96,147,96
scored_0177,103,103,103,103,103,103,155,103
scored_0178,100,100,104,104,96,96,129,96
scored_0179,203,203,209,209,185,185,263,185
scored_0180,77,77,80,80,77,77,104,77
scored_0181,29,29,29,29,29,29,36,29
scored_0182,118,118,119,119,118,118,196,118
scored_0183,271,271,272,272,264,264,340,264
scored_0184,110,110,111,111,110,110,166,110
scored_0185,125,125,125,125,124,124,215,124
scored_0186,107,107,108,108,107,107,171,107
scored_0187,86,86,88,88,85,85,113,85
scored_0188,89,89,93,93,87,87,117,87
scored_0189,111,111,111,111,111,111,190,111
scored_0190,106,106,108,108,106,106,155,106
scored_0191,100,100,100,100,100,100,159,100
scored_0192,111,111,112,112,111,111,188,111
scored_0193,115,115,118,118,111,111,150,111
scored_0194,147,147,148,148,140,140,189,140
scored_0195,106,106,107,107,105,105,151,105
scored_0196,24,24,24,24,24,24,32,24
scored_0197,107,107,110,110,104,104,147,104
scored_0198,201,201,206,206,190,190,266,190
scored_0199,89,89,92,92,88,88,116,88
scored_0200,98,98,98,98,98,98,163,98
scored_0201,144,144,144,144,132,132,190,132
scored_0202,108,108,110,110,107,107,152,107
scored_0203,193,193,195,195,187,187,267,187
scored_0204,193,193,199,199,187,188,257,188
scored_0205,124,124,127,127,117,117,166,117
scored_0206,151,151,157,157,138,138,190,138
scored_0207,210,210,222,222,208,208,278,208
scored_0208,206,206,210,210,201,201,267,201
scored_0209,210,210,215,215,209,209,267,209
scored_0210,82,82,86,86,82,82,105,82
scored_0211,37,37,37,37,37,37,47,37
scored_0212,19,19,19,19,19,19,23,19
scored_0213,94,94,95,95,94,94,146,94
scored_0214,123,123,124,124,123,123,212,123
scored_0215,157,157,159,159,149,149,198,149
scored_0216,109,109,110,110,109,109,200,109
scored_0217,213,213,232,232,203,203,291,203
scored_0218,271,271,276,276,260,260,339,260
scored_0219,106,106,108,108,106,106,152,106
scored_0220,106,106,107,107,99,99,134,99
scored_0221,34,34,34,34,34,34,44,34
scored_0222,32,32,32,32,32,32,42,32
scored_0223,192,192,196,196,183,183,261,183
scored_0224,175,175,175,175,164,164,219,164
scored_0225,99,99,109,109,97,97,130,97
scored_0226,113,113,115,115,107,107,154,107
scored_0227,110,110,110,110,109,109,191,109
scored_0228,100,100,101,101,100,100,157,100
scored_0229,138,138,139,139,130,130,171,131
scored_0230,202,202,210,210,197,197,259,197
scored_0231,168,168,173,173,163,163,220,163
scored_0232,156,156,162,162,149,149,195,149
scored_0233,32,32,32,32,32,32,41,32
scored_0234,174,174,174,174,168,168,220,168
scored_0235,188,188,194,194,183,183,243,183
scored_0236,102,102,102,102,97,97,130,97
scored_0237,29,29,29,29,29,29,38,29
scored_0238,137,137,137,137,127,127,174,127
scored_0239,167,167,170,170,159,159,217,159
scored_0240,100,100,109,109,100,100,141,100
scored_0241,25,25,25,25,25,25,33,25
scored_0242,154,154,159,159,144,144,197,144
scored_0243,102,102,102,102,102,102,150,102
scored_0244,179,179,183,183,168,168,239,168
scored_0245,105,105,111,111,101,101,139,101
scored_0246,108,108,108,108,108,108,167,108
scored_0247,105,105,105,105,104,104,169,104
scored_0248,166,166,169,169,160,160,217,160
scored_0249,248,248,252,252,238,238,311,238
scored_0250,20,20,20,20,20,20,29,20
scored_0251,196,196,200,200,188,188,254,188
scored_0252,64,64,64,64,61,61,76,61
scored_0253,72,72,74,74,70,70,87,70
scored_0254,204,204,207,207,194,194,262,194
scored_0255,266,266,269,269,255,255,321,255
scored_0256,78,78,81,81,77,77,94,77
scored_0257,178,178,193,193,165,165,235,165
scored_0258,264,264,270,270,254,254,321,254
scored_0259,101,101,107,107,98,98,122,98
scored_0260,81,81,85,85,81,81,97,81
scored_0261,159,159,161,161,154,154,192,154
scored_0262,198,198,203,203,190,190,249,190
scored_0263,208,208,217,217,203,203,279,203
scored_0264,193,193,201,201,190,190,254,190
scored_0265,181,181,188,188,171,171,228,171
scored_0266,99,99,100,100,99,99,128,99
scored_0267,104,104,110,110,103,103,137,103
scored_0268,188,188,190,190,178,178,236,178
scored_0269,267,267,269,269,256,256,328,256
scored_0270,112,112,114,114,105,105,137,105
scored_0271,37,37,37,37,37,37,47,37
scored_0272,21,21,21,21,21,21,25,21
scored_0273,177,177,179,179,165,165,206,165
scored_0274,129,129,130,130,128,128,195,128
scored_0275,139,139,142,142,132,132,169,133
scored_0276,70,70,70,70,65,65,83,65
scored_0277,108,108,108,108,107,107,157,107
scored_0278,77,77,81,81,74,74,91,74
scored_0279,253,253,255,255,241,241,308,241
scored_0280,109,109,109,109,109,109,160,109
scored_0281,173,173,177,177,164,164,211,164
scored_0282,42,42,42,42,41,41,51,41
scored_0283,205,205,206,206,200,200,247,200
scored_0284,115,115,115,115,115,115,162,115
scored_0285,203,203,209,209,196,196,240,196
scored_0286,108,108,109,109,108,108,157,108
scored_0287,176,176,180,180,171,171,221,171
scored_0288,117,117,117,117,116,116,153,116
scored_0289,18,18,18,18,18,18,21,18
scored_0290,139,139,144,144,130,130,166,130
scored_0291,156,156,158,158,147,147,195,147
scored_0292,48,48,48,48,46,46,59,46
scored_0293,186,186,190,190,170,170,230,173
scored_0294,145,145,156,156,135,135,178,135
scored_0295,106,106,106,106,105,105,141,105
scored_0296,38,38,38,38,37,37,45,37
scored_0297,113,113,118,118,109,109,133,109
scored_0298,91,91,94,94,88,88,109,88
scored_0299,89,89,90,90,86,86,103,86
scored_0300,37,37,37,37,37,37,47,37
scored_0301,4,4,4,4,4,4,4,4
scored_0302,115,115,116,116,115,115,186,115
scored_0303,192,192,195,195,189,189,230,189
scored_0304,119,119,120,120,119,119,186,119
scored_0305,118,118,118,118,117,117,199,117
scored_0306,251,251,257,257,243,243,317,243
scored_0307,94,94,94,94,94,94,134,94
scored_0308,29,29,29,29,29,29,39,29
scored_0309,109,109,109,109,108,108,151,108
scored_0310,105,105,105,105,103,103,134,103
scored_0311,98,98,98,98,95,95,120,95
scored_0312,240,240,245,245,232,232,288,232
scored_0313,166,166,169,169,159,159,205,159
scored_0314,175,175,182,182,165,165,220,165
scored_0315,219,219,224,224,208,208,266,208
scored_0316,104,104,107,107,99,99,122,99
scored_0317,166,166,174,174,165,165,207,165
scored_0318,173,173,177,177,160,160,206,162
scored_0319,212,212,221,221,195,195,267,195
scored_0320,27,27,27,27,27,27,35,27
scored_0321,262,262,275,275,256,256,325,256
scored_0322,171,171,173,173,161,161,203,161
scored_0323,115,115,115,115,115,115,171,115
scored_0324,161,161,165,165,152,152,209,152
scored_0325,100,100,100,100,100,100,141,100
scored_0326,121,121,121,121,120,120,180,120
scored_0327,109,109,110,110,109,109,142,109
scored_0328,207,207,213,213,195,195,269,195
scored_0329,113,113,123,123,109,109,144,109
scored_0330,118,118,118,118,117,117,186,117
scored_0331,240,240,243,243,230,230,293,230
scored_0332,136,136,145,145,125,125,167,125
scored_0333,205,205,208,208,200,200,246,200
scored_0334,213,213,226,226,199,199,276,199
scored_0335,173,173,179,179,163,163,233,171
scored_0336,146,146,149,149,135,135,191,135
scored_0337,113,113,116,116,106,106,149,106
scored_0338,173,173,176,176,164,164,214,164
scored_0339,83,83,85,85,82,82,112,82
scored_0340,95,95,96,96,95,95,133,95
scored_0341,115,115,126,126,111,111,162,111
scored_0342,200,200,207,207,190,190,268,190
scored_0343,99,99,108,108,98,98,139,98
scored_0344,157,157,158,158,148,148,191,148
scored_0345,193,193,195,195,182,182,243,182
scored_0346,162,162,167,167,157,157,206,157
scored_0347,94,94,94,94,94,94,142,94
scored_0348,3,3,3,3,3,3,3,3
scored_0349,164,164,171,171,157,157,221,157
scored_0350,53,53,53,53,48,48,64,48
scored_0351,151,151,157,157,140,140,194,140
scored_0352,218,218,219,219,208,208,283,208
scored_0353,141,141,143,143,134,134,176,134
scored_0354,114,114,114,114,114,114,200,114
scored_0355,103,103,103,103,103,103,138,103
scored_0356,77,77,79,79,76,76,100,76
scored_0357,220,220,227,227,211,211,282,211
scored_0358,114,114,114,114,114,114,195,114
scored_0359,104,104,107,107,101,101,138,101
scored_0360,117,117,123,123,113,113,155,113
scored_0361,125,125,126,126,125,125,222,125
scored_0362,95,95,95,95,95,95,136,95
scored_0363,146,146,161,161,136,136,197,136
scored_0364,115,115,116,116,115,115,219,115
scored_0365,4,4,4,4,4,4,4,4
scored_0366,105,105,105,105,104,104,149,104
scored_0367,111,111,115,115,105,105,144,105
scored_0368,28,28,28,28,28,28,37,28
scored_0369,214,214,230,230,196,196,293,196
scored_0370,254,254,260,260,248,248,320,248
scored_0371,108,108,109,109,108,108,163,108
scored_0372,106,106,114,114,100,100,136,100
scored_0373,211,211,217,217,190,190,262,190
scored_0374,198,198,203,203,191,191,267,191
scored_0375,193,193,204,204,184,184,256,184
scored_0376,23,23,23,23,23,23,30,23
scored_0377,81,81,81,81,80,80,101,80
scored_0378,81,81,84,84,76,76,100,76
scored_0379,111,111,113,113,102,102,141,102
scored_0380,147,147,153,153,138,138,192,138
scored_0381,190,190,200,200,184,188,240,188
scored_0382,134,134,138,138,127,127,171,129
scored_0383,123,123,123,123,121,121,178,121
scored_0384,136,136,142,142,131,131,178,131
scored_0385,110,110,111,111,109,109,180,109
scored_0386,174,174,185,185,164,164,241,169
scored_0387,23,23,23,23,23,23,29,23
scored_0388,18,18,18,18,18,18,24,18
scored_0389,164,164,165,165,160,160,212,160
scored_0390,89,89,89,89,89,89,125,89
scored_0391,188,188,191,191,179,179,260,179
scored_0392,93,93,94,94,93,93,131,93
scored_0393,23,23,23,23,23,23,32,23
scored_0394,114,114,115,115,113,113,170,113
scored_0395,81,81,82,82,79,79,109,79
scored_0396,34,34,34,34,33,33,45,33
scored_0397,178,178,181,181,168,168,238,168
scored_0398,198,198,204,204,193,194,249,194
scored_0399,21,21,21,21,21,21,25,21
scored_0400,211,211,217,217,207,207,271,207
scored_0401,24,24,24,24,24,24,35,24
scored_0402,84,84,84,84,82,82,107,82
scored_0403,209,209,230,230,202,202,273,202
scored_0404,96,96,98,98,94,94,130,94
scored_0405,262,262,269,269,256,256,328,256
scored_0406,111,111,111,111,111,111,166,111
scored_0407,150,150,152,152,143,143,193,143
scored_0408,152,152,161,161,140,141,204,141
scored_0409,21,21,21,21,21,21,27,21
scored_0410,174,174,176,176,168,168,227,168
scored_0411,172,172,173,173,163,163,227,163
scored_0412,172,172,175,175,162,162,217,162
scored_0413,142,142,150,150,135,139,192,139
scored_0414,103,103,103,103,103,103,156,103
scored_0415,149,149,155,155,140,140,188,140
scored_0416,123,123,123,123,122,122,230,122
scored_0417,165,165,167,167,158,158,211,158
scored_0418,111,111,115,115,107,107,148,107
scored_0419,22,22,22,22,22,22,30,22
scored_0420,120,120,120,120,118,118,189,118
scored_0421,109,109,109,109,109,109,196,109
scored_0422,159,159,162,162,153,153,204,153
scored_0423,82,82,88,88,82,82,112,82
scored_0424,198,198,206,206,192,192,276,192
scored_0425,22,22,22,22,22,22,31,22
scored_0426,136,136,139,139,127,127,168,127
scored_0427,114,114,114,114,113,113,187,113
scored_0428,190,190,195,195,186,186,255,186
scored_0429,106,106,111,111,101,101,141,101
scored_0430,81,81,83,83,80,80,103,80
scored_0431,77,77,79,79,75,75,97,75
scored_0432,107,107,107,107,106,106,164,106
scored_0433,119,119,127,127,115,115,168,115
scored_0434,99,99,102,102,95,95,129,95
scored_0435,116,116,116,116,115,115,188,115
scored_0436,105,105,105,105,105,105,180,105
scored_0437,122,122,122,122,121,121,219,121
scored_0438,181,181,184,184,170,170,237,170
scored_0439,113,113,114,114,113,113,196,113
scored_0440,177,177,178,178,165,165,230,165
scored_0441,167,167,172,172,156,156,227,156
scored_0442,166,166,170,170,155,157,215,157
scored_0443,27,27,27,27,27,27,34,27
scored_0444,233,233,237,237,226,226,287,226
scored_0445,227,227,229,229,214,214,288,214
scored_0446,236,236,242,242,229,229,300,229
scored_0447,214,214,221,221,206,206,264,206
scored_0448,195,195,203,203,191,191,250,191
scored_0449,86,86,94,94,84,84,116,84
scored_0450,264,264,272,272,256,256,336,256
scored_0451,110,110,112,112,103,103,141,103
scored_0452,199,199,205,205,190,190,247,190
scored_0453,106,106,107,107,106,106,177,106
scored_0454,203,203,203,203,194,194,259,194
scored_0455,25,25,25,25,25,25,35,25
scored_0456,105,105,109,109,102,102,148,102
scored_0457,110,110,110,110,109,109,171,109
scored_0458,138,138,143,143,132,132,177,132
scored_0459,79,79,80,80,77,77,102,77
scored_0460,158,158,159,159,151,151,203,151
scored_0461,28,28,28,28,28,28,39,28
scored_0462,107,107,113,113,104,104,140,104
scored_0463,97,97,105,105,94,94,129,94
scored_0464,72,72,72,72,71,71,101,71
scored_0465,107,107,108,108,107,107,184,107
scored_0466,177,177,180,180,168,168,229,168
scored_0467,88,88,89,89,85,85,114,85
scored_0468,148,148,149,149,135,138,189,138
scored_0469,79,79,82,82,78,78,103,78
scored_0470,247,247,251,251,237,237,312,237
scored_0471,90,90,98,98,89,89,122,89
scored_0472,21,21,21,21,21,21,25,21
scored_0473,24,24,24,24,24,24,30,24
scored_0474,82,82,84,84,79,79,107,79
scored_0475,179,179,182,182,173,173,248,173
scored_0476,195,195,202,202,187,187,255,187
scored_0477,127,127,127,127,125,125,195,125
scored_0478,78,78,78,78,74,74,93,74
scored_0479,111,111,112,112,104,104,138,104
scored_0480,142,142,150,150,129,129,185,129
scored_0481,173,173,181,181,169,169,225,169
scored_0482,173,173,181,181,167,167,225,167
scored_0483,159,159,161,161,156,156,206,156
scored_0484,115,115,117,117,114,114,172,114
scored_0485,2,2,2,2,2,2,2,2
scored_0486,96,96,102,102,95,95,130,95
scored_0487,25,25,25,25,25,25,32,25
scored_0488,128,128,142,142,121,121,171,121
scored_0489,140,140,146,146,128,128,175,128
scored_0490,4,4,4,4,4,4,4,4
scored_0491,173,173,178,178,165,165,235,165
scored_0492,31,31,31,31,31,31,38,31
scored_0493,216,216,221,221,207,207,286,207
scored_0494,199,199,207,207,195,195,263,195
scored_0495,94,94,95,95,94,94,136,94
scored_0496,104,104,104,104,104,104,163,104
scored_0497,163,163,165,165,156,156,210,156
scored_0498,113,113,114,114,113,113,197,113
scored_0499,109,109,109,109,109,109,189,109
scored_0500,75,75,75,75,75,75,97,75
scored_0501,107,107,107,107,107,107,155,107
scored_0502,154,154,155,155,148,148,183,148
scored_0503,77,77,80,80,76,76,96,76
scored_0504,173,173,178,178,162,162,214,162
scored_0505,103,103,105,105,102,102,141,102
scored_0506,107,107,111,111,103,103,131,103
scored_0507,157,157,162,162,151,151,182,151
scored_0508,183,183,185,185,173,173,232,173
scored_0509,116,116,119,119,114,114,152,114
scored_0510,83,83,85,85,81,81,103,81
scored_0511,234,234,241,241,227,227,284,227
scored_0512,118,118,119,119,117,117,168,117
scored_0513,138,138,142,142,130,130,175,130
scored_0514,201,201,207,207,199,199,252,199
scored_0515,26,26,26,26,26,26,34,26
scored_0516,145,145,151,151,134,137,177,137
scored_0517,128,128,130,130,128,128,181,128
scored_0518,184,184,193,193,173,173,221,173
scored_0519,81,81,81,81,81,81,100,81
scored_0520,164,164,168,168,160,160,205,160
scored_0521,110,110,110,110,110,110,189,110
scored_0522,81,81,84,84,80,80,97,80
scored_0523,101,101,104,104,101,101,132,101
scored_0524,107,107,107,107,106,106,140,106
scored_0525,99,99,101,101,98,98,127,98
scored_0526,207,207,210,210,196,196,241,196
scored_0527,200,200,206,206,192,192,253,192
scored_0528,126,126,131,131,120,120,156,120
scored_0529,114,114,114,114,113,113,168,113
scored_0530,151,151,152,152,142,142,174,146
scored_0531,174,174,177,177,172,172,222,172
scored_0532,72,72,74,74,72,72,85,72
scored_0533,109,109,111,111,102,102,125,102
scored_0534,104,104,104,104,104,104,149,104
scored_0535,106,106,107,107,106,106,156,106
scored_0536,239,239,240,240,228,228,290,228
scored_0537,2,2,2,2,2,2,2,2
scored_0538,164,164,172,172,159,159,198,159
scored_0539,85,85,91,91,83,83,103,83
scored_0540,162,162,163,163,154,154,197,154
scored_0541,50,50,51,51,48,48,62,48
scored_0542,98,98,100,100,96,96,123,96
scored_0543,95,95,95,95,89,89,109,89
scored_0544,169,169,175,175,160,160,207,160
scored_0545,103,103,104,104,99,99,125,99
scored_0546,142,142,146,146,133,133,171,133
scored_0547,105,105,105,105,97,97,122,97
scored_0548,33,33,33,33,33,33,40,33
scored_0549,107,107,109,109,99,99,124,99
scored_0550,87,87,87,87,87,87,119,87
scored_0551,166,166,167,167,161,161,193,161
scored_0552,209,209,212,212,204,204,260,205
scored_0553,123,123,125,125,123,123,215,123
scored_0554,95,95,96,96,95,95,124,95
scored_0555,104,104,104,104,103,103,149,103
scored_0556,25,25,25,25,25,25,34,25
scored_0557,101,101,101,101,101,101,148,101
scored_0558,107,107,113,113,104,104,131,104
scored_0559,31,31,31,31,31,31,39,31
scored_0560,31,31,31,31,31,31,43,31
scored_0561,90,90,93,93,88,88,103,88
scored_0562,84,84,85,85,82,82,102,82
scored_0563,98,98,106,106,95,95,116,95
scored_0564,24,24,24,24,24,24,32,24
scored_0565,208,208,214,214,199,199,247,199
scored_0566,21,21,21,21,21,21,26,21
scored_0567,95,95,95,95,95,95,138,95
scored_0568,102,102,102,102,101,101,138,101
scored_0569,110,110,110,110,110,110,179,110
scored_0570,79,79,79,79,77,77,92,77
scored_0571,175,175,180,180,161,161,217,169
scored_0572,217,217,225,225,209,209,266,209
scored_0573,174,174,178,178,168,168,214,168
scored_0574,95,95,99,99,92,92,115,92
scored_0575,102,102,103,103,100,100,137,100
scored_0576,154,154,161,161,147,147,183,147
scored_0577,116,116,116,116,115,115,174,115
scored_0578,96,96,96,96,96,96,143,96
scored_0579,163,163,164,164,152,152,188,152
scored_0580,207,207,212,212,203,203,264,203
scored_0581,242,242,246,246,236,236,299,236
scored_0582,163,163,165,165,152,152,204,152
scored_0583,30,30,30,30,30,30,40,30
scored_0584,41,41,41,41,41,41,50,41
scored_0585,171,171,175,175,166,166,219,166
scored_0586,79,79,84,84,77,77,101,77
scored_0587,142,142,149,149,137,137,182,137
scored_0588,132,132,134,134,121,121,170,121
scored_0589,78,78,78,78,77,77,102,77
scored_0590,106,106,106,106,106,106,165,106
scored_0591,114,114,122,122,110,110,156,110
scored_0592,192,192,199,199,182,182,247,182
scored_0593,221,221,229,229,216,216,282,216
scored_0594,205,205,212,212,196,196,277,196
scored_0595,93,93,93,93,93,93,136,93
scored_0596,92,92,92,92,92,92,145,92
scored_0597,3,3,3,3,3,3,3,3
scored_0598,75,75,78,78,74,74,98,74
scored_0599,116,116,117,117,115,115,209,115
scored_0600,3,3,3,3,3,3,3,3
scored_0601,115,115,118,118,106,106,142,106
scored_0602,91,91,92,92,91,91,127,91
scored_0603,115,115,115,115,115,115,190,115
scored_0604,104,104,104,104,103,103,156,103
scored_0605,156,156,163,163,142,142,197,142
scored_0606,151,151,159,159,142,142,200,142
scored_0607,102,102,102,102,102,102,145,102
scored_0608,143,143,144,144,133,133,180,133
scored_0609,143,143,145,145,133,133,184,133
scored_0610,261,261,263,263,249,249,328,249
scored_0611,26,26,26,26,26,26,37,26
scored_0612,251,251,256,256,242,242,311,242
scored_0613,90,90,98,98,89,89,120,89
scored_0614,19,19,19,19,19,19,25,19
scored_0615,103,103,109,109,100,100,134,100
scored_0616,111,111,112,112,111,111,192,111
scored_0617,90,90,90,90,90,90,131,90
scored_0618,100,100,100,100,95,95,122,95
scored_0619,113,113,114,114,113,113,197,113
scored_0620,31,31,31,31,31,31,43,31
scored_0621,167,167,170,170,155,155,208,155
scored_0622,159,159,163,163,151,151,209,151
scored_0623,72,72,72,72,71,71,95,71
scored_0624,103,103,103,103,98,98,138,98
scored_0625,87,87,94,94,85,85,117,85
scored_0626,155,155,158,158,147,147,210,147
scored_0627,107,107,108,108,107,107,166,107
scored_0628,197,197,199,199,194,194,255,194
scored_0629,149,149,152,152,135,135,197,135
scored_0630,25,25,25,25,25,25,35,25
scored_0631,103,103,103,103,102,102,161,102
scored_0632,177,177,182,182,169,169,228,169
scored_0633,157,157,159,159,152,152,202,152
scored_0634,158,158,162,162,150,150,203,150
scored_0635,32,32,32,32,32,32,39,32
scored_0636,242,242,251,251,234,234,304,234
scored_0637,28,28,28,28,28,28,41,28
scored_0638,262,262,268,268,247,247,321,247
scored_0639,98,98,99,99,98,98,146,98
scored_0640,195,195,197,197,184,184,252,184
scored_0641,104,104,108,108,102,102,141,102
scored_0642,112,112,120,120,107,107,146,107
scored_0643,120,120,120,120,120,120,235,120
scored_0644,133,133,140,140,128,128,177,128
scored_0645,178,178,195,195,165,165,239,165
scored_0646,122,122,122,122,121,121,205,121
scored_0647,205,205,207,207,194,194,256,194
scored_0648,91,91,92,92,88,88,121,88
scored_0649,109,109,110,110,105,105,146,105
scored_0650,26,26,26,26,26,26,37,26
scored_0651,119,119,120,120,119,119,207,119
scored_0652,88,88,91,91,87,87,118,87
scored_0653,128,128,128,128,128,128,214,128
scored_0654,30,30,30,30,30,30,38,30
scored_0655,250,250,254,254,239,239,314,239
scored_0656,30,30,30,30,30,30,39,30
scored_0657,88,88,93,93,87,87,116,87
scored_0658,159,159,167,167,155,155,208,155
scored_0659,78,78,81,81,78,78,104,78
scored_0660,165,165,171,171,158,158,213,158
scored_0661,215,215,218,218,209,209,277,209
scored_0662,157,157,167,167,151,151,200,151
scored_0663,174,174,177,177,162,162,220,162
scored_0664,202,202,203,203,197,197,254,197
scored_0665,85,85,87,87,84,84,111,84
scored_0666,145,145,147,147,136,136,181,136
scored_0667,117,117,117,117,116,116,213,116
scored_0668,99,99,99,99,98,98,142,98
scored_0669,107,107,107,107,107,107,169,107
scored_0670,166,166,171,171,154,154,220,159
scored_0671,172,172,189,189,164,165,234,165
scored_0672,52,52,52,52,48,48,62,48
scored_0673,156,156,161,161,150,150,205,150
scored_0674,101,101,101,101,101,101,153,101
scored_0675,114,114,114,114,112,112,182,112
scored_0676,6,6,6,6,6,6,6,6
scored_0677,217,217,221,221,209,209,271,209
scored_0678,152,152,160,160,150,150,199,150
scored_0679,105,105,112,112,101,101,144,101
scored_0680,179,179,191,191,175,175,237,175
scored_0681,179,179,182,182,177,177,248,177
scored_0682,252,252,261,261,245,245,322,245
scored_0683,116,116,117,117,116,116,177,116
scored_0684,93,93,94,94,93,93,133,93
scored_0685,167,167,174,174,164,164,214,164
scored_0686,87,87,91,91,85,85,113,85
scored_0687,219,219,224,224,211,211,272,211
scored_0688,153,153,161,161,147,147,199,147
scored_0689,172,172,173,173,168,168,219,168
scored_0690,255,255,260,260,245,245,321,245
scored_0691,126,126,135,135,118,118,171,118
scored_0692,188,188,193,193,184,185,243,185
scored_0693,117,117,117,117,117,117,212,117
scored_0694,149,149,152,152,138,138,192,138
scored_0695,101,101,101,101,100,100,141,100
scored_0696,73,73,73,73,71,71,98,71
scored_0697,93,93,93,93,93,93,137,93
scored_0698,211,211,218,218,200,200,285,200
scored_0699,113,113,114,114,112,112,180,112
scored_0700,166,166,169,169,155,155,209,155
scored_0701,26,26,26,26,26,26,33,26
scored_0702,205,205,208,208,197,197,252,197
scored_0703,161,161,164,164,156,156,204,156
scored_0704,108,108,118,118,107,107,152,107
scored_0705,106,106,107,107,106,106,195,106
scored_0706,178,178,180,180,162,162,223,162
scored_0707,80,80,80,80,79,79,108,79
scored_0708,143,143,145,145,132,134,186,134
scored_0709,101,101,101,101,99,99,176,99
scored_0710,104,104,113,113,99,99,141,99
scored_0711,21,21,21,21,20,20,27,20
scored_0712,176,176,183,183,164,164,224,164
scored_0713,94,94,96,96,90,90,119,90
scored_0714,135,135,138,138,135,135,240,135
scored_0715,117,117,117,117,116,116,199,116
scored_0716,110,110,112,112,104,104,138,104
scored_0717,108,108,111,111,105,105,154,105
scored_0718,108,108,111,111,108,108,164,108
scored_0719,241,241,245,245,235,235,302,235
scored_0720,29,29,29,29,29,29,36,29
scored_0721,4,4,4,4,4,4,4,4
scored_0722,114,114,115,115,114,114,203,114
scored_0723,90,90,92,92,86,86,117,86
scored_0724,156,156,162,162,151,151,199,151
scored_0725,197,197,202,202,190,190,262,190
scored_0726,141,141,143,143,132,132,180,132
scored_0727,74,74,74,74,72,72,88,72
scored_0728,249,249,255,255,237,237,311,237
scored_0729,268,268,273,273,256,256,338,256
scored_0730,104,104,104,104,104,104,157,104
scored_0731,119,119,120,120,119,119,192,119
scored_0732,108,108,108,108,106,106,152,106
scored_0733,91,91,93,93,85,85,105,85
scored_0734,138,138,140,140,128,128,170,128
scored_0735,98,98,100,100,97,97,144,97
scored_0736,108,108,108,108,108,108,205,108
scored_0737,103,103,110,110,99,99,138,99
scored_0738,97,97,97,97,96,96,146,96
scored_0739,143,143,149,149,132,134,177,134
scored_0740,125,125,126,126,112,112,160,112
scored_0741,113,113,113,113,113,113,161,113
scored_0742,174,174,178,178,165,165,226,165
scored_0743,96,96,99,99,93,93,125,93
scored_0744,268,268,271,271,257,257,331,257
scored_0745,173,173,182,182,163,163,225,163
scored_0746,112,112,112,112,112,112,181,112
scored_0747,147,147,154,154,134,134,187,134
scored_0748,221,221,225,225,212,212,284,212
scored_0749,84,84,87,87,81,81,112,81
scored_0750,99,99,102,102,99,99,138,99
scored_0751,193,193,201,201,186,186,246,186
scored_0752,88,88,91,91,87,87,106,87
scored_0753,85,85,89,89,83,83,109,83
scored_0754,167,167,168,168,156,156,200,156
scored_0755,91,91,91,91,91,91,127,91
scored_0756,145,145,150,150,133,133,170,133
scored_0757,121,121,128,128,116,116,147,116
scored_0758,103,103,103,103,95,95,120,95
scored_0759,175,175,178,178,165,165,230,165
scored_0760,100,100,102,102,96,96,124,96
scored_0761,90,90,90,90,87,87,107,87
scored_0762,262,262,273,273,248,248,322,248
scored_0763,87,87,90,90,83,83,105,83
scored_0764,187,187,192,192,179,179,221,179
scored_0765,179,179,183,183,169,169,219,169
scored_0766,203,203,205,205,195,195,243,195
scored_0767,100,100,100,100,99,99,129,99
scored_0768,92,92,92,92,92,92,142,92
scored_0769,95,95,95,95,94,94,130,94
scored_0770,109,109,109,109,109,109,165,109
scored_0771,249,249,256,256,241,241,302,241
scored_0772,107,107,107,107,104,104,140,104
scored_0773,40,40,41,41,38,38,48,38
scored_0774,266,266,272,272,256,256,326,256
scored_0775,112,112,112,112,111,111,170,111
scored_0776,209,209,221,221,205,205,264,205
scored_0777,34,34,34,34,34,34,42,34
scored_0778,113,113,117,117,109,109,145,109
scored_0779,111,111,111,111,111,111,169,111
scored_0780,252,252,255,255,243,243,316,243
scored_0781,235,235,240,240,224,224,285,224
scored_0782,146,146,149,149,137,137,169,137
scored_0783,104,104,112,112,100,100,132,100
scored_0784,214,214,215,215,208,208,268,208
scored_0785,98,98,99,99,94,94,120,94
scored_0786,235,235,241,241,225,225,282,225
scored_0787,89,89,96,96,88,88,111,88
scored_0788,207,207,213,213,200,200,261,200
scored_0789,117,117,117,117,117,117,203,117
scored_0790,201,201,212,212,192,192,263,192
scored_0791,117,117,118,118,117,117,174,117
scored_0792,108,108,108,108,107,107,159,107
scored_0793,194,194,202,202,185,185,257,185
scored_0794,115,115,115,115,114,114,202,114
scored_0795,173,173,180,180,167,167,208,167
scored_0796,217,217,219,219,204,204,258,204
scored_0797,72,72,74,74,69,69,83,69
scored_0798,2,2,2,2,2,2,2,2
scored_0799,222,222,229,229,215,215,272,215
scored_0800,70,70,72,72,70,70,87,70
scored_0801,93,93,94,94,90,90,117,90
scored_0802,168,168,181,181,156,156,211,156
scored_0803,113,113,113,113,111,111,156,111
scored_0804,107,107,111,111,100,100,128,100
scored_0805,109,109,110,110,108,108,171,108
scored_0806,83,83,89,89,81,81,102,81
scored_0807,113,113,113,113,112,112,160,112
scored_0808,243,243,246,246,230,230,298,230
scored_0809,107,107,108,108,107,107,159,107
scored_0810,29,29,29,29,29,29,38,29
scored_0811,81,81,84,84,78,78,91,78
scored_0812,96,96,99,99,92,92,119,92
scored_0813,210,210,214,214,203,203,258,203
scored_0814,117,117,117,117,116,116,201,116
scored_0815,194,194,200,200,181,181,239,181
scored_0816,94,94,100,100,94,94,122,94
scored_0817,155,155,157,157,148,148,199,148
scored_0818,21,21,21,21,21,21,25,21
scored_0819,204,204,208,208,195,195,271,195
scored_0820,195,195,202,202,193,193,255,193
scored_0821,90,90,94,94,88,88,109,88
scored_0822,30,30,30,30,30,30,40,30
scored_0823,121,121,122,122,121,121,203,121
scored_0824,117,117,132,132,114,114,156,114
scored_0825,111,111,115,115,107,107,136,107
scored_0826,187,187,192,192,184,184,249,184
scored_0827,171,171,173,173,163,164,228,164
scored_0828,31,31,31,31,31,31,39,31
scored_0829,163,163,166,166,156,156,194,156
scored_0830,91,91,94,94,91,91,112,91
scored_0831,85,85,90,90,83,83,99,83
scored_0832,171,171,172,172,167,167,205,167
scored_0833,108,108,116,116,105,105,138,105
scored_0834,205,205,213,213,200,200,244,200
scored_0835,101,101,107,107,98,98,138,98
scored_0836,177,177,180,180,169,169,230,169
scored_0837,218,218,223,223,209,209,277,209
scored_0838,136,136,137,137,128,128,170,128
scored_0839,165,165,170,170,157,157,209,157
scored_0840,221,221,223,223,213,213,284,213
scored_0841,114,114,114,114,114,114,200,114
scored_0842,25,25,25,25,25,25,32,25
scored_0843,137,137,138,138,131,131,172,131
scored_0844,243,243,248,248,240,240,309,240
scored_0845,204,204,215,215,201,201,264,201
scored_0846,90,90,96,96,87,87,115,87
scored_0847,165,165,167,167,160,160,215,160
scored_0848,242,242,245,245,232,232,305,232
scored_0849,182,182,189,189,163,163,230,174
scored_0850,170,170,174,174,163,163,214,163
scored_0851,26,26,26,26,26,26,35,26
scored_0852,117,117,118,118,115,115,185,115
scored_0853,170,170,171,171,163,163,217,163
scored_0854,151,151,155,155,149,149,199,149
scored_0855,62,62,62,62,61,61,81,61
scored_0856,205,205,212,212,202,202,271,202
scored_0857,200,200,204,204,189,189,263,189
scored_0858,32,32,32,32,32,32,44,32
scored_0859,211,211,217,217,205,205,263,205
scored_0860,133,133,138,138,126,127,170,127
scored_0861,151,151,155,155,142,142,192,142
scored_0862,104,104,104,104,104,104,157,104
scored_0863,30,30,30,30,30,30,41,30
scored_0864,172,172,176,176,166,166,221,166
scored_0865,223,223,228,228,217,217,293,217
scored_0866,25,25,25,25,25,25,34,25
scored_0867,83,83,83,83,82,82,101,82
scored_0868,28,28,28,28,28,28,36,28
scored_0869,101,101,101,101,100,100,150,100
scored_0870,195,195,201,201,184,184,266,184
scored_0871,104,104,108,108,99,99,138,99
scored_0872,99,99,103,103,96,96,130,96
scored_0873,35,35,35,35,34,34,45,34
scored_0874,27,27,27,27,27,27,36,27
scored_0875,159,159,164,164,150,150,200,150
scored_0876,193,193,195,195,181,181,239,181
scored_0877,51,51,51,51,49,49,64,49
scored_0878,148,148,155,155,137,137,194,137
scored_0879,100,100,101,101,95,95,127,95
scored_0880,32,32,32,32,32,32,42,32
scored_0881,78,78,82,82,78,78,103,78
scored_0882,23,23,23,23,23,23,28,23
scored_0883,7,7,7,7,7,7,7,7
scored_0884,97,97,105,105,95,95,128,95
scored_0885,152,152,162,162,143,143,201,143
scored_0886,117,117,117,117,116,116,193,116
scored_0887,3,3,3,3,3,3,3,3
scored_0888,112,112,112,112,111,111,155,111
scored_0889,101,101,102,102,97,97,131,97
scored_0890,82,82,86,86,80,80,108,80
scored_0891,104,104,106,106,99,99,134,99
scored_0892,16,16,16,16,16,16,18,16
scored_0893,111,111,117,117,110,110,155,110
scored_0894,105,105,107,107,105,105,158,105
scored_0895,115,115,116,116,106,106,147,106
scored_0896,129,129,130,130,127,127,209,127
scored_0897,33,33,33,33,33,33,41,33
scored_0898,77,77,78,78,73,73,95,73
scored_0899,208,208,216,216,193,193,278,193
scored_0900,159,159,165,165,144,144,200,145
scored_0901,17,17,17,17,17,17,22,17
scored_0902,204,204,209,209,199,199,257,199
scored_0903,148,148,149,149,139,139,186,139
scored_0904,106,106,106,106,106,106,158,106
scored_0905,227,227,231,231,215,215,291,215
scored_0906,197,197,201,201,193,193,246,193
scored_0907,112,112,112,112,103,103,147,103
scored_0908,28,28,28,28,28,28,36,28
scored_0909,111,111,112,112,111,111,199,111
scored_0910,30,30,31,31,30,30,40,30
scored_0911,75,75,78,78,74,74,97,74
scored_0912,203,203,206,206,196,196,251,196
scored_0913,25,25,25,25,25,25,29,25
scored_0914,36,36,36,36,35,35,45,35
scored_0915,176,176,186,186,165,166,237,166
scored_0916,218,218,224,224,208,208,282,208
scored_0917,198,198,205,205,192,192,257,192
scored_0918,206,206,208,208,198,198,259,198
scored_0919,117,117,118,118,117,117,192,117
scored_0920,136,136,139,139,128,128,176,128
scored_0921,156,156,163,163,153,153,203,153
scored_0922,21,21,21,21,21,21,28,21
scored_0923,135,135,136,136,135,135,245,135
scored_0924,104,104,104,104,101,101,138,101
scored_0925,114,114,114,114,113,113,188,113
scored_0926,20,20,20,20,20,20,26,20
scored_0927,118,118,118,118,115,115,168,115
scored_0928,28,28,28,28,28,28,36,28
scored_0929,108,108,108,108,107,107,175,107
scored_0930,77,77,77,77,76,76,101,76
scored_0931,2,2,2,2,2,2,2,2
scored_0932,202,202,206,206,199,199,274,199
scored_0933,111,111,111,111,110,110,195,110
scored_0934,136,136,138,138,130,130,175,130
scored_0935,156,156,161,161,150,153,207,153
scored_0936,143,143,154,154,134,134,187,134
scored_0937,24,24,24,24,24,24,32,24
scored_0938,99,99,99,99,99,99,155,99
scored_0939,215,215,228,228,205,205,282,205
scored_0940,114,114,127,127,111,111,160,111
scored_0941,227,227,232,232,214,214,286,214
scored_0942,109,109,109,109,108,108,175,108
scored_0943,81,81,88,88,81,81,108,81
scored_0944,195,195,204,204,189,189,263,189
scored_0945,28,28,28,28,28,28,35,28
scored_0946,204,204,206,206,200,200,263,200
scored_0947,84,84,87,87,83,83,108,83
scored_0948,120,120,127,127,113,113,151,113
scored_0949,78,78,80,80,78,78,105,78
scored_0950,107,107,107,107,107,107,157,107
scored_0951,81,81,86,86,80,80,108,80
scored_0952,203,203,205,205,200,200,262,200
scored_0953,172,172,177,177,162,165,217,165
scored_0954,70,70,73,73,70,70,91,70
scored_0955,78,78,79,79,77,77,104,77
scored_0956,215,218,226,226,209,209,265,209
scored_0957,26,26,26,26,26,26,33,26
scored_0958,24,24,24,24,24,24,32,24
scored_0959,222,222,222,222,215,215,279,215
scored_0960,110,110,118,118,107,107,148,107
scored_0961,103,103,103,103,101,101,143,101
scored_0962,30,30,30,30,30,30,39,30
scored_0963,111,111,121,121,108,108,146,108
scored_0964,190,190,201,201,182,182,247,182
scored_0965,182,182,184,184,172,172,249,172
scored_0966,78,78,81,81,78,78,105,78
scored_0967,99,99,102,102,95,95,126,95
scored_0968,154,154,158,158,148,148,198,148
scored_0969,144,144,145,145,136,136,179,136
scored_0970,223,223,229,229,215,215,288,215
scored_0971,17,17,17,17,17,17,22,17
scored_0972,108,108,118,118,107,107,149,107
scored_0973,100,100,100,100,95,95,135,95
scored_0974,223,223,227,227,213,213,285,213
scored_0975,102,102,103,103,102,102,160,102
scored_0976,95,95,95,95,95,95,132,95
scored_0977,154,154,159,159,152,152,204,152
scored_0978,93,93,103,103,93,93,127,93
scored_0979,165,165,173,173,154,154,215,154
scored_0980,119,119,124,124,115,115,158,115
scored_0981,25,25,25,25,25,25,31,25
scored_0982,266,266,271,271,252,252,340,252
scored_0983,115,115,116,116,114,114,175,114
scored_0984,116,116,122,122,113,113,161,113
scored_0985,106,106,106,106,106,106,164,106
scored_0986,164,164,169,169,157,157,208,157
scored_0987,104,104,104,104,104,104,178,104
scored_0988,112,112,112,112,110,110,170,110
scored_0989,77,77,80,80,74,74,93,74
scored_0990,171,171,179,179,161,161,211,161
scored_0991,163,163,170,170,154,154,208,154
scored_0992,249,249,256,256,239,239,309,239
scored_0993,198,198,206,206,191,191,267,191
scored_0994,117,117,117,117,117,117,192,117
scored_0995,116,116,119,119,115,115,183,115
scored_0996,104,104,104,104,104,104,160,104
scored_0997,102,102,104,104,102,102,155,102
scored_0998,186,186,189,189,174,174,248,174
scored_0999,95,95,98,98,95,95,130,95
scored_1000,225,225,228,228,218,218,289,218
```

---

# Proveniência: commits, versões Kaggle e hashes

```
source	commit_or_dataset_version	collected
cakgwu-ElfCalculator	eea75eefea0dfa823d72b806e972ca128d021bff	2026-12-24T16:41:11-05:00
zikuanqi-Santa-2026	6b0ae834491fe709a0342e5a8f608a9f3785bd52	2026-12-30T22:45:51+08:00
cataluna84-santa-2026	aa62343f88931a3afb774a555b6b51c40c91f380	2026-12-27T17:43:52+05:30
ross-proved	kaggle:13623850/22875348;sha256:1976981da41824d4abdbfbf41172bc26dfdef1f13b589bbc2ccbb1391671c7de	2026-12-30
raunak-solver	kaggle:13881430/25312308;sha256:cc897b2969e650e3faddbff2a7b4a4a7e2e771660377efd0c7b328666dee7775	2026-12-30
zhurunda-register-audit	kaggle:13659223/25212657;sha256:79fd60f49d069ef91a1ac95b063fc1bb1b1aabef5fb3c6c54b444aa33b653c8b	2026-12-30
```

---

# Ambiente de execução

```
audit_root=/home/ubuntu/santa-2026-technical-audit
architecture=aarch64
python=Python 3.12.3
g++=g++ (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0
logical_cpus=6
memory=9.0 GiB
nvcc=absent
nvidia_smi=absent
nvidia_devices=
```

---

# Hashes dos artefatos principais

```
1976981da41824d4abdbfbf41172bc26dfdef1f13b589bbc2ccbb1391671c7de  sources/ross-proved/archive/dataset.zip
cc897b2969e650e3faddbff2a7b4a4a7e2e771660377efd0c7b328666dee7775  sources/raunak-solver/archive/dataset.zip
79fd60f49d069ef91a1ac95b063fc1bb1b1aabef5fb3c6c54b444aa33b653c8b  sources/zhurunda-register-audit/archive/dataset.zip
6157941cf709a08142b8cfbe4f08cc4ea20d3396a53bbfb932cd33ad60d741c4  docs/relatorio-auditoria-tecnica-experimental.md
b4e8e940065959f5f3dd85969d194e5b53df100e28a3803c9a154a4c1cffe9f4  docs/inventario-tecnico.csv
d0ae079928668a6465cd31df99fb195aa576e941eeb7988277894252acd4a7e9  docs/matriz-compatibilidade.md
d0cff4f45c108cc096db92721d4b12cdb4f625a09f764fc1fc916aa813063d9a  results/synthetic-comparison.csv
056d2ee30fc7bc4290fb4ed78cb4e678c1983e2845db5ea86045ac8a227ac560  results/public-snapshot-lengths-by-puzzle.csv
```

---

# Log preservado — cakgwu-history-25.tsv

Arquivo de origem: `logs/cakgwu-history-25.tsv`

```
eea75eefea0dfa823d72b806e972ca128d021bff	2026-12-24T16:41:11-05:00	V1.7.13
a5d7160dd19d7455ff34f83b99957592e6251216	2026-12-24T16:09:00-05:00	V1.7.12
b376d96bff9cd6b68cfba37377253013fb901b2c	2026-12-24T16:08:40-05:00	V1.7.12
fb5a5bff91c933915cb2e0b7c70682d7dbe10e4f	2026-12-23T11:28:28-05:00	V1.7.11
ded8479be5be1a216173645ab37d4dea2f521de6	2026-12-22T20:35:27-05:00	V1.7.10
24fb4eef07a729f0c0946baf43692386c5ac0aac	2026-12-22T20:29:30-05:00	V1.7.9
2c6f7ce5e986ceb3e06af87baa3dbe4d77c8e76a	2026-12-22T19:00:09-05:00	V1.7.8
09d7702a7ad2f223fd8a7ec7575281536d142142	2026-12-22T12:01:02-05:00	V1.7.7
a0813b19106e3499cae7f36b05bb8d0de20372c9	2026-12-22T11:21:47-05:00	V1.7.6
78fec6bf76a6a9561edf11a076b7b196e208050e	2026-12-12T21:26:05-05:00	V1.7.3 (cleanup)
38298210ff4582b8c7342a1a01af2f2f585586fb	2026-12-12T21:12:29-05:00	V1.7.3
dcffdd9efdbe4bc1e7db77301b408ace8e3efb49	2026-11-29T10:59:06-05:00	V1.7.2
7be46d73888f6bfebe89d74ad26ad9b4bb2fafd7	2026-11-22T21:43:09-05:00	V1.7.1
ccf0b8e322c05b3c146ea319df9502d06e0dea85	2026-11-22T21:03:29-05:00	V1.7
e0c7aedfb2f4b7337a1b3df5747681c7dc337232	2026-11-22T20:46:59-05:00	V1.6
2f332ecb0cee837627b804f7d0d96b03bc30f9b0	2026-11-22T19:29:25-05:00	V1.6
87320fdb3dc98082e1fad613a680b3b70a0abd44	2026-11-22T19:20:01-05:00	V1.5
8dce320546a12ade1725a50cbff0ae9121abbc3d	2026-11-22T19:17:00-05:00	V1.4
576e2fb8bee211f46dfda2504e1711b94e671ff0	2026-11-22T18:14:34-05:00	V1.3
e66cdd795be95d0b858f8c602dea1dd4cbbf0131	2026-11-22T08:49:29-05:00	V1.2
b94200af07bd640546ed37c418f61f2021477653	2026-11-22T08:49:19-05:00	V1.1
```

---

# Log preservado — cakgwu-install.log

Arquivo de origem: `logs/cakgwu-install.log`

```
Requirement already satisfied: pip in ./envs/cakgwu/lib/python3.12/site-packages (24.0)
Collecting pip
  Downloading pip-26.3.1-py3-none-any.whl.metadata (4.6 kB)
Collecting scipy
  Downloading scipy-1.18.1-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl.metadata (62 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 62.4/62.4 kB 22.4 MB/s eta 0:00:00
Collecting numpy<2.8,>=2.0.0 (from scipy)
  Downloading numpy-2.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl.metadata (6.8 kB)
Downloading pip-26.3.1-py3-none-any.whl (2.0 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 2.0/2.0 MB 132.1 MB/s eta 0:00:00
Downloading scipy-1.18.1-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl (34.0 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 34.0/34.0 MB 82.7 MB/s eta 0:00:00
Downloading numpy-2.6.0-cp312-cp312-manylinux_2_27_aarch64.manylinux_2_28_aarch64.whl (15.9 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 15.9/15.9 MB 84.1 MB/s eta 0:00:00
Installing collected packages: pip, numpy, scipy
  Attempting uninstall: pip
    Found existing installation: pip 24.0
    Uninstalling pip-24.0:
      Successfully uninstalled pip-24.0
Successfully installed numpy-2.6.0 pip-26.3.1 scipy-1.18.1
```

---

# Log preservado — cakgwu-pip-freeze.txt

Arquivo de origem: `logs/cakgwu-pip-freeze.txt`

```
numpy==2.6.0
scipy==1.18.1
```

---

# Log preservado — cakgwu-synthetic-methods.log

Arquivo de origem: `logs/cakgwu-synthetic-methods.log`

```
baseline 4 True
polish length 3 valid True info 
polish_program [["+",1,0,0],["+",1,1,1],["+",0,0,0]]
lns length 3 valid True info {'moves': 2, 'accepted': 1, 'sideways': 0, 'kicks': 0, 'start': 4, 'end': 3, 'seconds': 0.0001308917999267578}
lns_program [["+",1,0,0],["+",1,1,1],["+",0,0,0]]
```

---

# Log preservado — cakgwu-unittest.log

Arquivo de origem: `logs/cakgwu-unittest.log`

```
test_roundtrip (test_elfcalc.TestIO.test_roundtrip)
Puzzles, submissions and the store survive a write/read round trip unchanged. ... ok
test_prune_keeps_validity (test_elfcalc.TestSolver.test_prune_keeps_validity)
Pruning removes dead instructions and keeps the program valid. ... ok
test_small_limits_and_tiny (test_elfcalc.TestSolver.test_small_limits_and_tiny)
Small value limits and tiny puzzles still produce valid programs. ... ok
test_synthetic_all_valid (test_elfcalc.TestSolver.test_synthetic_all_valid)
Every synthetic puzzle gets a valid program at or above the lower bound. ... ok
test_budgets_scale (test_elfcalc.TestV13.test_budgets_scale)
Bigger programs get more time; --flat gives equal time. ... ok
test_named_kits_and_hubs_valid (test_elfcalc.TestV13.test_named_kits_and_hubs_valid)
Every named kit, with a hub, gives a valid program; the planted hub is found. ... ok
test_lower_respects_register_limit (test_elfcalc.TestV14Rewrite.test_lower_respects_register_limit)
Register lowering produces a valid program on a small register file. ... ok
test_polish_and_rebuild_never_worse (test_elfcalc.TestV14Rewrite.test_polish_and_rebuild_never_worse)
Polish (with merge) and rebuild never lengthen or break a program. ... ok
test_rederive_beats_dead_code_prune (test_elfcalc.TestV14Rewrite.test_rederive_beats_dead_code_prune)
Re-derivation removes a helper that dead-code pruning cannot. ... ok
test_factor_hubs_and_move (test_elfcalc.TestV15Factor.test_factor_hubs_and_move)
Multiplication-table puzzles: all shared factors are found and the program is valid. ... ok
test_factorize (test_elfcalc.TestV15Factor.test_factorize)
Factorizations multiply back to n and contain only primes. ... ok
test_joint_valid (test_elfcalc.TestV16Joint.test_joint_valid)
Joint mode always produces valid programs. ... ok
test_shared_two_step_helper (test_elfcalc.TestV16Joint.test_shared_two_step_helper)
Targets that share one helper are solved validly in joint mode. ... ok
test_backup_file_created (test_elfcalc.TestV17.test_backup_file_created)
A backup file is created and holds the same programs. ... ok
test_reopt_never_worse_and_valid (test_elfcalc.TestV17.test_reopt_never_worse_and_valid)
The window re-optimizer never lengthens or breaks a program. ... ok
test_build_pools_skips_invalid (test_elfcalc.TestV175.test_build_pools_skips_invalid)
Invalid programs add no values; the shortest valid program is kept. ... ok
test_exact_improves_and_proves (test_elfcalc.TestV175.test_exact_improves_and_proves)
Exact search shortens the 4-instruction program and proves 3 optimal. ... ok
test_gap_rows_and_proofs (test_elfcalc.TestV175.test_gap_rows_and_proofs)
Programs at the trivial bound are optimal and ranked last; proofs persist. ... ok
test_gpu_swap_matches_cpu (test_elfcalc.TestV175.test_gpu_swap_matches_cpu)
The batched (--gpu) sweep, run on the NumPy test backend, finds the same swap. ... ok
test_lns_shortens (test_elfcalc.TestV175.test_lns_shortens)
LNS drops the needless helper 6 (30 = 25 + 5) and returns a valid program. ... ok
test_recombine_finds_shorter (test_elfcalc.TestV175.test_recombine_finds_shorter)
Recombination drops the needless helper 6 and builds 30 = 25 + 5. ... ok
test_recombine_proves_optimal_pool (test_elfcalc.TestV175.test_recombine_proves_optimal_pool)
With the optimal program as incumbent, nothing shorter exists in the pool. ... ok
test_recombine_uses_expanded_helper (test_elfcalc.TestV175.test_recombine_uses_expanded_helper)
A helper missing from every program (5) is found by expand_pool. ... ok
test_spinner_quiet_without_console (test_elfcalc.TestV175.test_spinner_quiet_without_console)
Off a console the spinner draws nothing and write() prints plain lines. ... ok
test_swap3_beats_two_for_one (test_elfcalc.TestV175.test_swap3_beats_two_for_one)
Three helpers (6, 12, 36) replaced by two, where no two-for-one swap exists. ... ok
test_swap_two_for_one (test_elfcalc.TestV175.test_swap_two_for_one)
Two helpers (4 and 6) are replaced by one (5): 10 = 5 * 2, 15 = 5 * 3. ... ok
test_basic_ops (test_elfcalc.TestValidator.test_basic_ops)
All four operations work, and a program missing a target is rejected. ... ok
test_rules (test_elfcalc.TestValidator.test_rules)
Each rule violation is rejected; a destination equal to a source is allowed. ... ok
test_target_covered_once_is_enough (test_elfcalc.TestValidator.test_target_covered_once_is_enough)
A target only has to appear once, even if overwritten later. ... ok

----------------------------------------------------------------------
Ran 29 tests in 58.711s

OK
EXIT_CODE=0
```

---

# Log preservado — competition-data-access.txt

Arquivo de origem: `logs/competition-data-access.txt`

```
endpoint=https://www.kaggle.com/api/v1/competitions/data/download/santa-2026
http_status=404
```

---

# Log preservado — competition-data-probe.bin

Arquivo de origem: `logs/competition-data-probe.bin`

```


<!DOCTYPE html>
<html lang="en">

<head>
  <title>Kaggle: Your Home for Data Science</title>
  <meta charset="utf-8" />
    <meta name="robots" content="index, follow" />
  <meta name="description" content="Discover what actually works in AI. Join millions of builders, researchers, and labs evaluating agents, models, and frontier technology through crowdsourced benchmarks, competitions, and hackathons." />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, minimum-scale=1.0">
  <meta name="theme-color" content="#008ABC" />
  <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==" type="text/javascript">
    window["pageRequestStartTime"] = 1798647853548;
    window["pageRequestEndTime"] = 1798647853551;
    window["pageUserIsAnonymous"] = true;
    window["initialPageLoadStartTime"] = new Date().getTime();
  </script>
  <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==" id="gsi-client" src="https://accounts.google.com/gsi/client" async defer></script>
  <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==">window.KAGGLE_JUPYTERLAB_PATH = "/static/assets/jupyterlab-v4/jupyterlab-index-17db070547bde99c.html";</script>
  <link rel="preconnect" href="https://www.google-analytics.com" crossorigin="anonymous" /><link rel="preconnect" href="https://stats.g.doubleclick.net" /><link rel="preconnect" href="https://storage.googleapis.com" /><link rel="preconnect" href="https://apis.google.com" />
  <link href="/static/images/favicon-new.ico" rel="shortcut icon" type="image/x-icon" id="dynamic-favicon" />
  <link href="/static/images/kaggle-k-gradient-192.png" rel="apple-touch-icon" sizes="192x192" />
  <link rel="manifest" href="/static/json/manifest.json" crossorigin="use-credentials">


  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />

  <link href="https://fonts.googleapis.com/css2?family=Google+Sans+Code:ital,wght,MONO@0,300..800,1;1,300..800,1&family=Google+Sans+Flex:opsz,wght@6..144,1..1000&family=Roboto+Mono:ital,wght@0,400..700;1,400..700&display=swap"
    rel="preload" as="style" />
  <link href="https://fonts.googleapis.com/css2?family=Google+Symbols:FILL,wght@0..1,200..700&display=block"
    rel="preload" as="style" />
  <link href="https://fonts.googleapis.com/css2?family=Google+Sans+Code:ital,wght,MONO@0,300..800,1;1,300..800,1&family=Google+Sans+Flex:opsz,wght@6..144,1..1000&family=Roboto+Mono:ital,wght@0,400..700;1,400..700&display=swap"
    rel="stylesheet" media="print" id="async-google-font-1" />
  <link href="https://fonts.googleapis.com/css2?family=Google+Symbols:FILL,wght@0..1,200..700&display=block"
    rel="stylesheet" media="print" id="async-google-font-2" />
  <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==" type="text/javascript">
    const styleSheetIds = ["async-google-font-1", "async-google-font-2"];
    styleSheetIds.forEach(function (id) {
      document.getElementById(id).addEventListener("load", function() {
        this.media = "all";
      });
    });
  </script>

    <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==" id="site-wide-recaptcha"
      src="https://www.google.com/recaptcha/enterprise.js?render=6LcVUOAUAAAAAP8nMSGuW46uJC5Zf6-PCYKN5xxv" async defer></script>
    <style>.grecaptcha-badge { visibility: hidden; }</style>

    <link rel="stylesheet" type="text/css" href="/static/assets/app.css?v=9f6626fa2e90d3fe" />

  
    
 
      <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==">
        try{(function(a,s,y,n,c,h,i,d,e){d=s.createElement("style");
        d.appendChild(s.createTextNode(""));s.head.appendChild(d);d=d.sheet;
        y=y.map(x => d.insertRule(x + "{ opacity: 0 !important }"));
        h.start=1*new Date;h.end=i=function(){y.forEach(x => x<d.cssRules.length ? d.deleteRule(x) : {})};
        (a[n]=a[n]||[]).hide=h;setTimeout(function(){i();h.end=null},c);h.timeout=c;
        })(window,document,['.site-header-react__nav'],'dataLayer',2000,{'GTM-52LNT9S':true});}catch(ex){}
    </script>
    <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==">
        window.dataLayer = window.dataLayer || [];
        function gtag() { dataLayer.push(arguments); }
        gtag('js', new Date());
        gtag('config', 'G-T7QHS60L4Q', {
            'optimize_id': 'GTM-52LNT9S',
            'displayFeaturesTask': null,
            'send_page_view': false,
            'content_group1': 'ObsoleteRedirects',
            'user_properties': {
                'logged_in': false,
            }
        });
    </script>
    <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==" async src="https://www.googletagmanager.com/gtag/js?id=G-T7QHS60L4Q"></script>


  
    


    <meta property="og:image" content="https://www.kaggle.com/static/images/kaggle-wordmark-gradient.png" />
    <meta property="twitter:image" content="https://www.kaggle.com/static/images/kaggle-wordmark-gradient-square.png" />

  <meta name="twitter:site" content="@Kaggle" /> 
  
    

  
    

  
    



    <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==">window['useKaggleAnalytics'] = true;</script>

  <script id="gapi-target" nonce="HZ/yAyCMSdM/kMIq49uUYQ==" src="https://apis.google.com/js/api.js" defer
    async></script>
  <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==" src="/static/assets/runtime.js?v=ec7c10fe3698ab75"></script>
  <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==" src="/static/assets/vendor.js?v=64fffe71e00d1ce7"></script>
  <script nonce="HZ/yAyCMSdM/kMIq49uUYQ==" src="/static/assets/app.js?v=411e8a17f3437563"></script>
</head>
<body>
  <div id="root">
    








  </div>
</body>
</html>
```

---

# Log preservado — competition-endpoints.tsv

Arquivo de origem: `logs/competition-endpoints.tsv`

```
competitions/data/list/santa-2026	HTTP 401	JSON text data	40 bytes
competitions/data/download/santa-2026/puzzles.csv	HTTP 401	JSON text data	40 bytes
competitions/data/download/santa-2026/practice_puzzles.csv	HTTP 401	JSON text data	40 bytes
competitions/data/download/santa-2026/sample_submission.csv	HTTP 401	JSON text data	40 bytes
competitions/data/download/santa-2026.zip	HTTP 404	JavaScript source, ASCII text, with CRLF line terminators	5573 bytes
```

---

# Log preservado — cpu-compilation.log

Arquivo de origem: `logs/cpu-compilation.log`

```
+ g++ -O2 -std=c++17 sources/ross-proved/extracted/sa.cpp -o results/bin/ross-sa
+ g++ -O2 -std=c++17 sources/ross-proved/extracted/setwalk.cpp -o results/bin/ross-setwalk
+ g++ -O2 -std=c++17 sources/raunak-solver/extracted/elf_solver.cpp -o results/bin/raunak-solver
+ g++ -O2 -std=c++17 sources/raunak-solver/extracted/elf_lns.cpp -o results/bin/raunak-lns
+ g++ -O2 -std=c++17 sources/raunak-solver/extracted/elf_helper_elim.cpp -o results/bin/raunak-helper-elim
```

---

# Log preservado — cpu-synthetic-runs.log

Arquivo de origem: `logs/cpu-synthetic-runs.log`

```
=== Ross SA exact knockout ===
toy_a dko pairs tested 0
toy_a start=4 best=4 ko=0 kh=0 rot=0 cfail=0 cross=0 total=0 cfix=0 regrej=0
=== Ross setwalk ===
toy_a start=4 best=4 moves=109587 neutral=76410 ups=1289 improved=0 cfail=78976 unions=0 total=0
=== Raunak backward beam ===
total 16
=== Raunak helper elimination ===
toy_a 4 -> 3
total 4 -> 3
=== Raunak LNS ===
toy_a 3 -> 3 (iters 53548 acc 38594 pair 0/0)
total 4 -> 3
```

---

# Log preservado — harness-corrections.txt

Arquivo de origem: `logs/harness-corrections.txt`

```
Harness correction notes — audit session 2026-12-30

1. Zikuanqi referee: the first harness treated simulate() as an integer return. Source inspection showed it returns (valid, error, registers, targets_seen, instruction_count). The first assertion therefore failed on the harness contract, not on solver code. The inexact-division fixture was also corrected from 5/5 (exact) to 5/3. The corrected seven-case suite passes; see zikuanqi-referee-synthetic.log.
2. Zikuanqi build_program: build() returns (program, length), not a bare program. The first validation passed the tuple to verify_build() and raised TypeError. The corrected invocation unpacks both elements and succeeds; see zikuanqi-scheduler-synthetic.log.
3. Zikuanqi engine compile: first compile probe used paths missing the vendor/ prefix. It was repeated with the checked-in paths; see zikuanqi-arm64-compilation.log.

All corrections concern audit harness invocation. No upstream project source was modified.
4. Harness de comparação sintética: o primeiro agregador falhou ao concatenar `PosixPath + str` durante a preparação do executável Zikuanqi. Corrigido convertendo o caminho composto a `str` e separando a criação do nome do binário. O harness foi reexecutado; nove saídas foram replayadas com os validadores Cakgwu e Zikuanqi e todas passaram. A tentativa anterior permanece em `rederive-synthetic-comparison.log`; resultados finais em `results/synthetic-comparison.csv`.

Nenhuma dessas falhas envolveu o solver dos projetos; nenhum fonte upstream foi editado durante as correções.
```

---

# Log preservado — headers-raunakdey07_santa-2026-solver.txt

Arquivo de origem: `logs/headers-raunakdey07_santa-2026-solver.txt`

```
HTTP/2 302 
content-length: 0
content-type: application/json
date: Wed, 30 Dec 2026 16:23:17 GMT
access-control-allow-credentials: true
access-control-allow-origin: *
location: https://storage.googleapis.com:443/kaggle-data-sets/13881430/25312308/bundle/archive.zip?<signed-query-redacted>
set-cookie: ka_sessionid=e43c7b2b06dd24e0f62042e5f03f1bf4; max-age=2626560; path=/
set-cookie: GCLB=CMDf6ee85InnOhAD; path=/; HttpOnly
vary: Accept-Encoding
x-kaggle-millisecondselapsed: 12
x-kaggle-requestid: 26124134b4fd84eefc15c8906287fdbd
x-kaggle-apiversion: 2.2.6
x-kaggle-hubversion: 1.0.4
x-frame-options: SAMEORIGIN
strict-transport-security: max-age=63072000; includeSubDomains; preload
content-security-policy: object-src 'none'; script-src 'nonce-1WihOhNV3wz0lvQtfxYG2g==' 'report-sample' 'unsafe-inline' 'unsafe-eval' 'strict-dynamic' https: http:; base-uri 'none'; report-uri https://csp.withgoogle.com/csp/kaggle/20201130; frame-src 'self' https://www.kaggleusercontent.com https://www.youtube.com/embed/ https://youtu.be https://polygraph-cool.github.io https://www.google.com/recaptcha/ https://www.docdroid.com https://www.docdroid.net https://kaggle-static.storage.googleapis.com https://kkb-production.jupyter-proxy.kaggle.net https://kkb-production.firebaseapp.com https://kaggle-metastore.firebaseapp.com https://apis.google.com https://content-sheets.googleapis.com/ https://accounts.google.com/ https://storage.googleapis.com https://docs.google.com https://drive.google.com https://calendar.google.com/ https://google.qualtrics.com/ https://player.kick.com/ https://player.twitch.tv/ https://kaggle.com http://localhost:* https://localhost:* localhost:* ;
x-content-type-options: nosniff
referrer-policy: strict-origin-when-cross-origin
via: 1.1 google
alt-svc: h3=":443"; ma=2592000

HTTP/2 200 
content-type: application/zip
x-guploader-uploadid: AEM5jnFUR3c2VDA5R7v-iWdWtfNv-1X1YytFCrkNGsLdlKY3_aqaWIKdUSGq-_8curxKXDX1rbQRf6c
expires: Wed, 30 Dec 2026 16:23:18 GMT
date: Wed, 30 Dec 2026 16:23:18 GMT
cache-control: private, max-age=0
last-modified: Mon, 28 Dec 2026 20:17:20 GMT
etag: "fa0a0d6bb4039f3bfd7634e5e305404e"
x-goog-generation: 1798489040296435
x-goog-metageneration: 1
x-goog-stored-content-encoding: identity
x-goog-stored-content-length: 1119131
x-goog-hash: crc32c=Zs9ERw==
x-goog-hash: md5=+goNa7QDnzv9djTl4wVATg==
x-goog-storage-class: MULTI_REGIONAL
accept-ranges: bytes
content-length: 1119131
access-control-allow-origin: *
access-control-expose-headers: Content-Type
access-control-expose-headers: User-Agent
server: UploadServer
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000
```

---

# Log preservado — headers-rosswade_santa-2026-elf-calculator-proved.txt

Arquivo de origem: `logs/headers-rosswade_santa-2026-elf-calculator-proved.txt`

```
HTTP/2 302 
content-length: 0
content-type: application/json
date: Wed, 30 Dec 2026 16:23:15 GMT
access-control-allow-credentials: true
access-control-allow-origin: *
location: https://storage.googleapis.com:443/kaggle-data-sets/13623850/22875348/bundle/archive.zip?<signed-query-redacted>
set-cookie: ka_sessionid=3e3c5f85bd8720b661ae7cc9b1b1a7ed; max-age=2626560; path=/
set-cookie: GCLB=CJ-K9r3QvZO-PRAD; path=/; HttpOnly
vary: Accept-Encoding
x-kaggle-millisecondselapsed: 32
x-kaggle-requestid: 4b2ceca0b47fdf9dfbe7605f6898666c
x-kaggle-apiversion: 2.2.6
x-kaggle-hubversion: 1.0.4
x-frame-options: SAMEORIGIN
strict-transport-security: max-age=63072000; includeSubDomains; preload
content-security-policy: object-src 'none'; script-src 'nonce-F18apcvmLAPvd2NktZNrjQ==' 'report-sample' 'unsafe-inline' 'unsafe-eval' 'strict-dynamic' https: http:; base-uri 'none'; report-uri https://csp.withgoogle.com/csp/kaggle/20201130; frame-src 'self' https://www.kaggleusercontent.com https://www.youtube.com/embed/ https://youtu.be https://polygraph-cool.github.io https://www.google.com/recaptcha/ https://www.docdroid.com https://www.docdroid.net https://kaggle-static.storage.googleapis.com https://kkb-production.jupyter-proxy.kaggle.net https://kkb-production.firebaseapp.com https://kaggle-metastore.firebaseapp.com https://apis.google.com https://content-sheets.googleapis.com/ https://accounts.google.com/ https://storage.googleapis.com https://docs.google.com https://drive.google.com https://calendar.google.com/ https://google.qualtrics.com/ https://player.kick.com/ https://player.twitch.tv/ https://kaggle.com http://localhost:* https://localhost:* localhost:* ;
x-content-type-options: nosniff
referrer-policy: strict-origin-when-cross-origin
via: 1.1 google
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000

HTTP/2 200 
content-type: application/zip
x-guploader-uploadid: AEM5jnFq-J7AOz354FHoD65lZwoclJfGUzrrFYmX7i9zIXPNLIjFRtPYCvP7BgmrKQb_QaKk
expires: Wed, 30 Dec 2026 16:23:16 GMT
date: Wed, 30 Dec 2026 16:23:16 GMT
cache-control: private, max-age=0
last-modified: Thu, 26 Nov 2026 14:11:15 GMT
etag: "12fda4c929f93437eefb541b923ea92a"
x-goog-generation: 1795702275335121
x-goog-metageneration: 1
x-goog-stored-content-encoding: identity
x-goog-stored-content-length: 1528670
x-goog-hash: crc32c=dy8nbg==
x-goog-hash: md5=Ev2kySn5NDfu+1Qbkj6pKg==
x-goog-storage-class: MULTI_REGIONAL
accept-ranges: bytes
content-length: 1528670
access-control-allow-origin: *
access-control-expose-headers: Content-Type
access-control-expose-headers: User-Agent
server: UploadServer
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000
```

---

# Log preservado — headers-zhurunda_santa-2026-verified-frontier-programs.txt

Arquivo de origem: `logs/headers-zhurunda_santa-2026-verified-frontier-programs.txt`

```
HTTP/2 302 
content-length: 0
content-type: application/json
date: Wed, 30 Dec 2026 16:23:20 GMT
access-control-allow-credentials: true
access-control-allow-origin: *
location: https://storage.googleapis.com:443/kaggle-data-sets/13659223/25212657/bundle/archive.zip?<signed-query-redacted>
set-cookie: ka_sessionid=00d5a84021b6eb10922997648d34266d; max-age=2626560; path=/
set-cookie: GCLB=CPnI8MXnnKmecxAD; path=/; HttpOnly
vary: Accept-Encoding
x-kaggle-millisecondselapsed: 25
x-kaggle-requestid: f2b2ac74de3bc78e0b19db43b5d1786a
x-kaggle-apiversion: 2.2.6
x-kaggle-hubversion: 1.0.4
x-frame-options: SAMEORIGIN
strict-transport-security: max-age=63072000; includeSubDomains; preload
content-security-policy: object-src 'none'; script-src 'nonce-GKkJerN3J4R+QWeVJQzuWw==' 'report-sample' 'unsafe-inline' 'unsafe-eval' 'strict-dynamic' https: http:; base-uri 'none'; report-uri https://csp.withgoogle.com/csp/kaggle/20201130; frame-src 'self' https://www.kaggleusercontent.com https://www.youtube.com/embed/ https://youtu.be https://polygraph-cool.github.io https://www.google.com/recaptcha/ https://www.docdroid.com https://www.docdroid.net https://kaggle-static.storage.googleapis.com https://kkb-production.jupyter-proxy.kaggle.net https://kkb-production.firebaseapp.com https://kaggle-metastore.firebaseapp.com https://apis.google.com https://content-sheets.googleapis.com/ https://accounts.google.com/ https://storage.googleapis.com https://docs.google.com https://drive.google.com https://calendar.google.com/ https://google.qualtrics.com/ https://player.kick.com/ https://player.twitch.tv/ https://kaggle.com http://localhost:* https://localhost:* localhost:* ;
x-content-type-options: nosniff
referrer-policy: strict-origin-when-cross-origin
via: 1.1 google
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000

HTTP/2 200 
content-type: application/zip
x-guploader-uploadid: AEM5jnEIHqpx4vBGJW6O3FOZFuBRBxUImbL0-ZKtV8d_3UMqtcRBp1KNANrhOFAKhmt7-_aS
expires: Wed, 30 Dec 2026 16:23:21 GMT
date: Wed, 30 Dec 2026 16:23:21 GMT
cache-control: private, max-age=0
last-modified: Sun, 27 Dec 2026 15:09:37 GMT
etag: "e24edcbe2bc8edbd873bc0cdd631b92b"
x-goog-generation: 1798384177231937
x-goog-metageneration: 1
x-goog-stored-content-encoding: identity
x-goog-stored-content-length: 484811
x-goog-hash: crc32c=BIXMlA==
x-goog-hash: md5=4k7cvivI7b2HO8DN1jG5Kw==
x-goog-storage-class: MULTI_REGIONAL
accept-ranges: bytes
content-length: 484811
access-control-allow-origin: *
access-control-expose-headers: Content-Type
access-control-expose-headers: User-Agent
server: UploadServer
alt-svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000
```

---

# Log preservado — kaggle-anon-access.txt

Arquivo de origem: `logs/kaggle-anon-access.txt`

```
rosswade/santa-2026-elf-calculator-proved	HTTP 200
goodpjw2008/santa-2026-dag-lns-programs	HTTP 200
raunakdey07/santa-2026-solver	HTTP 200
zhurunda/santa-2026-verified-frontier-programs	HTTP 200
```

---

# Log preservado — rederive-synthetic-comparison.log

Arquivo de origem: `logs/rederive-synthetic-comparison.log`

```
cakgwu baseline 3 True
cakgwu polish len 2 valid True info 
program [["+",1,1,1],["+",1,1,1]]
cakgwu lns len 2 valid True info {'moves': 2, 'accepted': 1, 'sideways': 0, 'kicks': 0, 'start': 3, 'end': 2, 'seconds': 0.00010633468627929688}
program [["+",1,1,1],["+",1,1,1]]
=== ROSS SA exact knockout ===
toy_rederive dko pairs tested 0
toy_rederive start=3 best=3 ko=0 kh=0 rot=0 cfail=0 cross=0 total=0 cfix=0 regrej=0
=== ROSS setwalk ===
toy_rederive start=3 best=2 moves=103249 neutral=89543 ups=333 improved=1 cfail=19439 unions=0 total=1
=== RAAUNAK helper elimination ===
toy_rederive 3 -> 2
total 3 -> 2
=== RAAUNAK LNS ===
toy_rederive 3 -> 2 (iters 73892 acc 61603 pair 0/0)
total 3 -> 2
=== ZIK LNS ===
bash: ../../../../bin/zik-lns: No such file or directory
```

---

# Log preservado — source-integrity.txt

Arquivo de origem: `logs/source-integrity.txt`

```
[cakgwu]
$ git rev-parse HEAD
eea75eefea0dfa823d72b806e972ca128d021bff
$ git status --porcelain
[zikuanqi]
$ git rev-parse HEAD
6b0ae834491fe709a0342e5a8f608a9f3785bd52
$ git status --porcelain
```

---

# Log preservado — synthetic-comparison-final.log

Arquivo de origem: `logs/synthetic-comparison-final.log`

```
Final replay-backed comparison: toy_rederive; 9 methods; Cakgwu validator AND Zikuanqi referee.
method	baseline	result	seconds	valid	detail
Cakgwu polish	3	2	0.000113	True	recipe rewrite
Cakgwu LNS	3	2	0.000112	True	{'moves': 2, 'accepted': 1, 'sideways': 0, 'kicks': 0, 'start': 3, 'end': 2, 'seconds': 0.00010752677917480469}
Zikuanqi value-LNS	3	2	0.203689	True	toy_rederive: 3 -> 2 | toy_rederive it=80352 side=50277 gain=1 regfix=0
Zikuanqi triwalk	3	2	0.203068	True	toy_rederive 3 -> 2
Zikuanqi hyperwalk	3	2	0.203042	True	
Ross SA	3	3	0.002081	True	toy_rederive start=3 best=3 ko=0 kh=0 rot=0 cfail=0 cross=0 total=0 cfix=0 regrej=0 |  toy_rederive dko pairs tested 0
Ross setwalk	3	2	0.202564	True	toy_rederive start=3 best=2 moves=103003 neutral=89313 ups=333 improved=1 cfail=19439 unions=0 total=1
Raunak helper-elim	3	2	0.001821	True	toy_rederive 3 -> 2 | total 3 -> 2
Raunak LNS	3	2	0.20175	True	toy_rederive 3 -> 2 (iters 73704 acc 61443 pair 0/0) | total 3 -> 2
Replay pass count: 9/9
Fixture starts=[2,3], targets=[6,12], limit=1000, registers=48.
```

---

# Log preservado — zikuanqi-arm64-compilation.log

Arquivo de origem: `logs/zikuanqi-arm64-compilation.log`

```
=== vendor/lns/lns.cpp -> zik-lns ===
compile_rc=0
=== vendor/triwalk/triwalk.cpp -> zik-triwalk ===
compile_rc=0
=== vendor/hyperwalk/hyperwalk.cpp -> zik-hyperwalk ===
compile_rc=0
=== vendor/slow_cooling/gcg.cpp -> zik-slowcool ===
In file included from sources/zikuanqi-Santa-2026/vendor/slow_cooling/common.h:25,
                 from sources/zikuanqi-Santa-2026/vendor/slow_cooling/simd.h:3,
                 from sources/zikuanqi-Santa-2026/vendor/slow_cooling/engine.h:5,
                 from sources/zikuanqi-Santa-2026/vendor/slow_cooling/walk.h:3,
                 from sources/zikuanqi-Santa-2026/vendor/slow_cooling/gcg.cpp:4:
sources/zikuanqi-Santa-2026/vendor/slow_cooling/clock_inc.h:3:10: fatal error: x86intrin.h: No such file or directory
    3 | #include <x86intrin.h>
      |          ^~~~~~~~~~~~~
compilation terminated.
compile_rc=1
```

---

# Log preservado — zikuanqi-engines-synthetic-corrected.log

Arquivo de origem: `logs/zikuanqi-engines-synthetic-corrected.log`

```
=== triwalk rc=0 ===
STDOUT:
R toy_a 4 3
+ 0 1 0
+ 1 1 1
+ 0 0 0

STDERR:
 toy_a 4 -> 3

=== hyperwalk rc=0 ===
STDOUT:
R toy_a 4 3
* 0 1 2
+ 0 1 1
* 0 1 0

STDERR:
```

---

# Log preservado — zikuanqi-engines-synthetic.log

Arquivo de origem: `logs/zikuanqi-engines-synthetic.log`

```
=== triwalk EXCEPTION TypeError: unsupported operand type(s) for +: 'PosixPath' and 'str' ===
=== hyperwalk EXCEPTION TypeError: unsupported operand type(s) for +: 'PosixPath' and 'str' ===
=== lns rc=0 ===
STDOUT:
toy_a 3 5 + 0 1 6 * 0 1 10 * 0 2

STDERR:
toy_a: 4 -> 3
toy_a it=67752 side=42541 gain=1 regfix=0
```

---

# Log preservado — zikuanqi-full-validator.log

Arquivo de origem: `logs/zikuanqi-full-validator.log`

```
Traceback (most recent call last):
  File "/home/ubuntu/santa-2026-technical-audit/sources/zikuanqi-Santa-2026/scripts/validate_submission.py", line 12, in <module>
    with open(os.path.join(ROOT, "data", "puzzles.csv"), encoding="utf-8") as f:
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
FileNotFoundError: [Errno 2] No such file or directory: '/home/ubuntu/santa-2026-technical-audit/sources/zikuanqi-Santa-2026/data/puzzles.csv'
EXIT_CODE=1
```

---

# Log preservado — zikuanqi-history-40.tsv

Arquivo de origem: `logs/zikuanqi-history-40.tsv`

```
6b0ae834491fe709a0342e5a8f608a9f3785bd52	2026-12-30T22:45:51+08:00	Results: 123,556; merge_public incremental cache + larger refresh timeouts (network degraded)
908b7381c0d928c20a802a8e0cbb3080a0c3ceae	2026-12-29T17:17:50+08:00	Results: 123,591; Kaggle dataset v5 + notebook v4 updated
11bdacc0eb8ad0b1a7985f9a00b6bba9df752a57	2026-12-29T17:14:03+08:00	Results: 123,591 (2026-12-29 refresh)
0110d749ab77ca7d4968ceb2bc95d834e39c3e30	2026-12-28T19:48:51+08:00	Results: 123,597; update Kaggle dataset v4 + notebook v3
5a79a5109155cc6ef9b2ae6315772541285250f5	2026-12-27T08:34:10+08:00	Docs: note Kaggle dataset v3 / notebook v2 updated to 123,699
9a69e2878b27b19f54fdacdee1286637803c8b0a	2026-12-27T08:33:57+08:00	Results: 123,699; update Kaggle dataset + notebook to v2 (123,699)
9c4dd0a6bfd98793f8ba54c2382c189c536be6a5	2026-12-26T08:35:34+08:00	Publish latest solution to Kaggle: dataset + walkthrough notebook (123,769)
b7c982194de712c08e7e150ac86b0224c20f501f	2026-12-26T08:04:17+08:00	Slow-cooling: merge frontier-lineage-bank (10k near-frontier starts) into bank source; results 123,769
d204eb38ef4227bcdec14c5353b35170825cb7ee	2026-12-25T08:21:32+08:00	Results: 123,788 (2026-12-25 refresh + slow-cooling gains)
a64df95e96dcc82e420112eb0d737cb29e3e74bb	2026-12-24T08:10:34+08:00	Results: 123,831 (2026-12-24 morning refresh)
54ffdb1052ef5396ffcf7473237e740f60b842a2	2026-12-23T20:05:15+08:00	Results: 123,871 (slow-cooling frontier gains + refresh)
0c826b57f7c0eac77fe261c91e1309fa98a32005	2026-12-23T08:12:39+08:00	Results: 123,895 (new public frontier); discover handles rc!=0 with downloaded files
7c8a8eb129ce46c288c139c9a20d89d33f6ae991	2026-12-22T19:02:10+08:00	Update results: 124,128 (slow-cooling bank round +2, refresh merge)
686939a54f6bb09ca1500ac8ce87587fa9d487c8	2026-12-22T08:21:28+08:00	Scheduler: frontier-weighted start cycle (--cycle), update docs
8e072802beadfdb2a2c3ac8f641d763a9bf903d3	2026-12-22T08:20:41+08:00	Update results: 124,146 (2026-12-22 morning) and analysis notes
a94d19680d9a280d810c2b3b0a1d892e07c8f956	2026-12-22T08:19:52+08:00	Make merge_public robust to malformed program rows
e87b8bf721569bd790af8eedbfc3760068f4d87f	2026-12-21T20:54:54+08:00	Ignore generated submission_merge.csv
4056584acc158f2a4243c1531762622ad3685734	2026-12-21T20:54:28+08:00	Docs: bilingual Chinese/English README (how to start + how to optimize)
a17b2f8f4fe4dd497784421608f808874e73735f	2026-12-21T20:50:53+08:00	Add Santa 2026 complete workflow, engines, bilingual README and docs
1480cc4007f905ac79200c1675b0f7c1d85cf78b	2026-12-21T20:46:56+08:00	Initial commit
```

---

# Log preservado — zikuanqi-rederive-engines-corrected.log

Arquivo de origem: `logs/zikuanqi-rederive-engines-corrected.log`

```
=== triwalk ===
rc 0
stdout R toy_rederive 3 2
+ 1 1 0
+ 0 0 0

stderr  toy_rederive 3 -> 2

=== hyperwalk ===
rc 0
stdout R toy_rederive 3 2
* 0 1 0
+ 0 0 0

stderr
```

---

# Log preservado — zikuanqi-rederive-engines.log

Arquivo de origem: `logs/zikuanqi-rederive-engines.log`

```
=== lns ===
rc 0 stdout toy_rederive 2 6 * 0 1 12 * 0 2
 stderr toy_rederive: 3 -> 2
toy_rederive it=80384 side=50299 gain=1 regfix=0

Traceback (most recent call last):
  File "<stdin>", line 8, in <module>
TypeError: unsupported operand type(s) for +: 'PosixPath' and 'str'
```

---

# Log preservado — zikuanqi-referee-synthetic.log

Arquivo de origem: `logs/zikuanqi-referee-synthetic.log`

```
all_ops: valid=True length=4 error='' pass=True
exact_division_reject: valid=False length=0 error='step 0: non-exact division 5/3' pass=True
inexact_division_reject: valid=False length=0 error='step 0: non-exact division 5/3' pass=True
positive_subtract: valid=True length=1 error='' pass=True
negative_subtract_reject: valid=False length=0 error='step 0: subtraction not positive (2-3)' pass=True
value_limit_reject: valid=False length=0 error='step 0: value 25 out of range [1,9]' pass=True
target_start_is_covered: valid=True length=0 error='' pass=True
ALL_CASES_PASS 7
```

---

# Log preservado — zikuanqi-scheduler-synthetic.log

Arquivo de origem: `logs/zikuanqi-scheduler-synthetic.log`

```
length 4 metadata 4 program [["*",0,0,2],["*",0,1,3],["+",0,1,0],["+",2,3,2]]
verify_build True
```

---

# Adendo — puzzles oficiais, baseline reproduzível e arquivos brutos

## Puzzles oficiais: não disponíveis nesta auditoria

Não foi encontrado `puzzles.csv` nem `practice_puzzles.csv` no workspace auditável. Os endpoints Kaggle de listagem e download de `puzzles.csv`, `practice_puzzles.csv` e `sample_submission.csv` retornaram HTTP 401. A URL ZIP testada inicialmente retornou 404. O validador completo Zikuanqi confirma a ausência local de `data/puzzles.csv` e parou antes do replay. Os códigos HTTP e a exceção estão incluídos acima nos logs preservados.

Por isso, **este documento não contém puzzles oficiais nem afirma resultados reproduzidos sobre eles**. Para completar essa parte, é necessário fornecer o CSV oficial obtido com acesso autorizado. O baseline abaixo é sintético e está identificado como tal.

## Baseline sintético exato

ID `toy_rederive`; starts `[2,3]`; targets `[6,12]`; limite de valor `1000`; limite de registradores `48`. Os registros iniciais são `r0=2` e `r1=3`.

Programa baseline de três instruções, no formato `[op, reg_a, reg_b, reg_destino]`:

```json
[["+",0,0,2],["+",2,0,3],["*",2,1,4]]
```

Ele calcula `r2=4`, `r3=6` e `r4=12`. Candidato de duas instruções usado para replay independente:

```json
[["*",0,1,2],["*",2,0,3]]
```

Ele calcula `r2=6` e `r3=12`. O baseline e o candidato passaram tanto `elfcalc.validator.validate_program` quanto `elfcore.simulate`. O trecho abaixo foi executado nesta auditoria e reproduz a verificação de ambos:

```python
from elfcalc.puzzle import Puzzle
from elfcalc.validator import validate_program
from elfcore import simulate

puzzle = Puzzle("toy_rederive", [2, 3], [6, 12], 1000, 48)
baseline = [["+", 0, 0, 2], ["+", 2, 0, 3], ["*", 2, 1, 4]]
candidate = [["*", 0, 1, 2], ["*", 2, 0, 3]]

for program in (baseline, candidate):
    assert validate_program(puzzle, program).ok
    replay = simulate([2, 3], 1000, program, 48, [6, 12])
    assert replay[0], replay
```

No diretório raiz do pacote, com as duas venvs de auditoria disponíveis, o comando de verificação é:

```bash
PYTHONPATH=sources/cakgwu-ElfCalculator:sources/zikuanqi-Santa-2026/scripts \
  envs/cakgwu/bin/python < caminho-para-o-trecho-acima.py
```

O `results/synthetic-comparison.csv` reproduz os nove resultados de motores. O `results/synthetic/` contém formatos de entrada usados pelo Ross, Raunak e Zikuanqi; as fontes compiladas e os binários da auditoria também estão no pacote compactado. Configurações usadas: Cakgwu LNS `time_limit=0.2, seed=4, k_max=3`; Zik LNS `0.2 s, seed 4`; triwalk `--time .2 --seed 4 --cap 1 --T .2 --rb .6 --deep .1`; hyperwalk `--time .2 --seed 4 --cap 2 --T .2 --rb .85 --deep .3`; Ross CPU `0.2 s`, `SA_SEED=4` e `SA_DKO=1` para SA; Raunak LNS `0.2 s`; helper elimination sem limite de tempo adicional. Os valores de tempo são budgets de execução da fixture, não benchmarks de puzzles oficiais.

## Código-fonte e arquivos brutos

Os conteúdos originais dos cinco projetos continuam em `sources/`, com os ZIPs Kaggle brutos, arquivos extraídos e históricos Git completos dos repositórios Cakgwu e Zikuanqi. O ZIP geral é `/home/ubuntu/santa-2026-technical-audit.zip`. O arquivo [`source-files-manifest.csv`](source-files-manifest.csv), transcrito integralmente no fim deste adendo, lista caminho relativo, tamanho, SHA-256 e tipo de **cada arquivo bruto dos cinco projetos**.

O manifesto cobre 172 arquivos, cerca de 25,3 MB de conteúdo textual e 28,4 MB no total, incluindo os arquivos de dataset compactados. Colar os códigos e dados brutos dentro deste documento o tornaria um arquivo de dezenas de megabytes. Por isso, este texto contém o inventário verificável, hashes, relatórios, resultados tabulares e logs; o pacote ZIP contém os arquivos de origem propriamente ditos. Os puzzles oficiais são a única fonte citada que não está incluída, pois o acesso retornou 401.

## Manifesto integral dos arquivos brutos

```
project,relative_path,bytes,sha256,kind
ross-proved,archive/dataset.zip,1528670,1976981da41824d4abdbfbf41172bc26dfdef1f13b589bbc2ccbb1391671c7de,binary/archive
ross-proved,extracted/analysis.json,15968,2a6af96daca41d9862473e470435f2fe40e1f1d5caf17e3511b41bee34cb726a,text
ross-proved,extracted/best_programs.csv,2067701,03e082d2f3c0331aec51e09c6f0b0798ff07954db1353c68dafd30f9d2ef6b8e,text
ross-proved,extracted/families.json,27608,81fabcde6bd4a1255ee90ce090e14bf4040e00a808e7a7819ce6508a684f069a,text
ross-proved,extracted/frontier_snapshot.csv,2067807,199e63b7a57401aac4cebde22f4dd44307cc0f92f59366cf3d44eb77c7612c6b,text
ross-proved,extracted/gpu_mitm2.py,20363,20ec559974b67455c797b746af558886ef04a8febe3010886ee311142eff8417,text
ross-proved,extracted/lns_gpu.py,8716,91746b7159dd0aff368ad55f31a2e1b92e663210142b6753dbf4e00060a97dc6,text
ross-proved,extracted/previous_public.csv,2086508,b0a304d123df67814574fc043af99faf2631c0c93962c77dd9800dbac40dd1f2,text
ross-proved,extracted/results.json,46597,7e8a628416792092b6983c584e32806bc1077d2e4572490bdbe818015a956906,text
ross-proved,extracted/sa.cpp,40846,49ceb2ce292b0031dbdba4de9ddc1a2fbcc5d87c87046eb408a2c4c68b2b2661,text
ross-proved,extracted/santa.hpp,13428,338e16b5b16f0709f41742ce36c68370f5f3d780e3ad64d6d7cbc665e0bd356b,text
ross-proved,extracted/search.hpp,7018,9495207dcfe9bf5efe92dec68c2023ccf9fe80adf84ed47c239b2a39affdd677,text
ross-proved,extracted/setwalk.cpp,18829,8c2c4f2f33f5291e1885bf2bf9144bd2a4d5e645d2f44a0cf35bc3b31137eea2,text
ross-proved,extracted/summary_by_family.csv,274,d49298779085fa962dd8e4216e7408790fa6161c04c508143fbea93db7b9d2b1,text
cakgwu-ElfCalculator,.csv,2108333,5477214801c7d1052bd55cc6d02733d7a0a11a75e8994b1d18754705f5f97f0d,text
cakgwu-ElfCalculator,.gitignore,103,1ac58f0c2103917f9f0af837f81e50f8d2b1b09efcdfdc2a07c93f93666836ed,text
cakgwu-ElfCalculator,.idea/.gitignore,176,0a5548b173aac0ef943bbb3af850d676f7b651ddedb9f8d7f06735bc2809b3db,text
cakgwu-ElfCalculator,.idea/ElfCalculator.iml,560,a04eeecf1dc8fde565c3e9d8a163f2f3e564eff49ea1948b0ee1570b7d25c9d5,text
cakgwu-ElfCalculator,.idea/inspectionProfiles/profiles_settings.xml,174,6172c5997eeb3cd19c9ca2b5b97d6e2983cdd1fa60b2460d7bbb74055edcaa46,text
cakgwu-ElfCalculator,.idea/misc.xml,310,5553833d0f30045b2a2cccbc4deb2163021d2642a10a73c9d96cf6a6e7f2ea8f,text
cakgwu-ElfCalculator,.idea/modules.xml,278,1d18d5fb1cf8083156bbb7eb06aa41a001f2baf3effff9278536bc6472711603,text
cakgwu-ElfCalculator,.idea/runConfigurations/Demo.xml,1058,a1a72230aa78cc76566205f18f7ab3a7c00aa3188afc98460391deabbf6b65d4,text
cakgwu-ElfCalculator,.idea/runConfigurations/Exact.xml,1067,6dd362b69c4dfefc20330efc56a0fa6a42f79bda542bceb796b63ab1db5a8fa7,text
cakgwu-ElfCalculator,.idea/runConfigurations/Export.xml,1037,cd41088b67b6bd51d0c357136619fdc90205ecb0ef428b92f47a64e9057a466e,text
cakgwu-ElfCalculator,.idea/runConfigurations/Focus.xml,1084,6edc73ae0cdeaa9472ce93b7a5265be2d6f7d335eecc3f6b18918f1814eeae20,text
cakgwu-ElfCalculator,.idea/runConfigurations/Gap.xml,1027,7c1bddf989f9f4f4536ba892824d2ad7299d797732babf7fbb4cc67a1cfeb1f3,text
cakgwu-ElfCalculator,.idea/runConfigurations/LNS.xml,1057,a1a1785235e91696a7950300a6087652e980832ad83838a390ed1c89ed9daf4a,text
cakgwu-ElfCalculator,.idea/runConfigurations/Polish.xml,1042,e83f18274eab921c1a726fe4228abba3c6bf61be71914ae4e5c920c29d06ea13,text
cakgwu-ElfCalculator,.idea/runConfigurations/Recombine.xml,1083,414b67d07eac302aded8cad23feb4b622746655b2e9ad4c95052eae0766622cf,text
cakgwu-ElfCalculator,.idea/runConfigurations/Solve_All.xml,1048,9713d56db6dfce8bf5b569bdf45ea94969135883d066fedb430dc8bc6a494a3c,text
cakgwu-ElfCalculator,.idea/runConfigurations/Solve_Worst.xml,1068,68e39fe65713c97dad3c2cd5695f727952940ee52579e8eb06ab922510ffb67a,text
cakgwu-ElfCalculator,.idea/runConfigurations/Stats.xml,1024,1dffec48e576113ccf3f3aef4dfecf182155db00a734187d2d38844f7a7c13ac,text
cakgwu-ElfCalculator,.idea/runConfigurations/Swap.xml,1043,2963420dab2b3567da9ad757b3773740ad78db2ab54a2c5f1907c6d0cdcb9d75,text
cakgwu-ElfCalculator,.idea/runConfigurations/Swap3.xml,1039,9abc663347fee362da92b4af0f88df3574ec09a1591cac4723de9c5a12d739ec,text
cakgwu-ElfCalculator,.idea/runConfigurations/Tests.xml,1030,5c5a26a6f23577eb9bb5113e5264b1ff99a5afd06f85315834ad8092bb8cc402,text
cakgwu-ElfCalculator,.idea/runConfigurations/Validate.xml,1041,8b250ebe65c0811cb572022b370564ad7ab18388c20b4b6885f6abded284b486,text
cakgwu-ElfCalculator,.idea/vcs.xml,180,55768f1f84fb117f1d0fc383e180b5d0aa5e5e6584c8c4a2995c15b4237f0972,text
cakgwu-ElfCalculator,README.md,36124,3b9c4a65e3c52823a622b14c87e7b5ee3670b028fd4fb05b13c951bdef58cc71,text
cakgwu-ElfCalculator,elfcalc/__init__.py,104,9c08497be485f76722d1ffd834ad3a4846ace88f7f812486f54ba996f36e2ce4,text
cakgwu-ElfCalculator,elfcalc/accel.py,26145,e8434e5fc94b2f28a18003a309685c453d848eef59dc673aefa5425d3822173a,text
cakgwu-ElfCalculator,elfcalc/exact.py,6912,abea6db17c352bdabeb6365f103027070d8d9997d41548f4583904fdf73ffc11,text
cakgwu-ElfCalculator,elfcalc/factor.py,3713,c9b1065ed79d94cb76f71c893b2267865ce294c9da3eec2ab826e43e112a81e0,text
cakgwu-ElfCalculator,elfcalc/focus.py,3954,4a39f9953a10bfa888b920645e4bf667c5f93997d37a2e053015df7184d1a18b,text
cakgwu-ElfCalculator,elfcalc/gapreport.py,5966,ac8db6a23db623d23473222feef6d8e3003719ef7435b34729fae437bb23269d,text
cakgwu-ElfCalculator,elfcalc/generator.py,2384,f0a1cd1bde34f3fea30ec7a3c6cd58ab7d16737680e8704e8c59e4feccd0a6f5,text
cakgwu-ElfCalculator,elfcalc/lns.py,11140,ab1015fbc9b821ee875ccffbc845c788ef36e5b790aedb0f8cd3cfa6bd46ad8d,text
cakgwu-ElfCalculator,elfcalc/machine.py,9557,b17e4cb6d3f3e8d2c2e27ce54cb441f87ab13eb3d2e1cab9f1b85f5a111c627f,text
cakgwu-ElfCalculator,elfcalc/optimize.py,5783,0b88c20fbf2137aa0d93e1a3fe074eed1e31ffe206e1d799fddbdde24f8cf576,text
cakgwu-ElfCalculator,elfcalc/puzzle.py,4416,afab01c0fe9860013a55a1ba3c0fe9e6a9e853f0d21802a3a7b60ea1127b7325,text
cakgwu-ElfCalculator,elfcalc/recombine.py,14129,392dae545756ed562b2210d7f6bb641df1064765d420485ea381cdbbb025742e,text
cakgwu-ElfCalculator,elfcalc/rewrite.py,25501,2904281a6bbd68c7d7918957e904297581a8379e9bb549b6111486a5ea57e2b9,text
cakgwu-ElfCalculator,elfcalc/solver.py,32810,30c394aff1de687c879e716428c746982920bed49ed6c8b5ca05cd8fa4786a8d,text
cakgwu-ElfCalculator,elfcalc/spinner.py,6415,96259eb7d6450d287449884e03ee570580d19eb9a1992c008d278e9cfdf79ee2,text
cakgwu-ElfCalculator,elfcalc/structure.py,4720,d74f6ace160bf861161f962433383053964c48b3c6cc987ce7184852caa67291,text
cakgwu-ElfCalculator,elfcalc/submission.py,6599,3f3f50bb531336d1a4e119be23de2bc4aec8d0b0023cc0e3a529615bc9b8a160,text
cakgwu-ElfCalculator,elfcalc/swap.py,6613,4e06be2b33891c8d22f1432ef6792cb81bfde70960c3e880589e749d88d42650,text
cakgwu-ElfCalculator,elfcalc/validator.py,6166,0d5b29e41d0f891bb64550988d2bc3a2c5e0ef3349a5121bda8ba6c5c3e0155e,text
cakgwu-ElfCalculator,main.py,54651,dd8fb7b436369c431a7b230e453e43163288821ff3ecd21a54de330df1a6aed8,text
cakgwu-ElfCalculator,output/1.2 run.txt,55296,64ef0ad1a62e8612f5fd4c0f538bdaaf1c9693a44f46d4e80895db4ecfd05472,text
cakgwu-ElfCalculator,output/1.2 worst 300.txt,13438,be7c6da8d86847186d89e1bf712085dfdd91e1cc06c0f0b26f8e2d33dadc76bb,text
cakgwu-ElfCalculator,output/1.3 run.txt,23633,00003ea10e33a38e84b05f565952410c8ef58947fe3b24bdc1048721ae345959,text
cakgwu-ElfCalculator,output/1.5 run.txt,108258,f666f078bc7725b98fe89c983ecae64e3cbe46a878807f5b2dc5cea16bf9da95,text
cakgwu-ElfCalculator,pub_frontier.csv,2108333,5477214801c7d1052bd55cc6d02733d7a0a11a75e8994b1d18754705f5f97f0d,text
cakgwu-ElfCalculator,pub_live_merge.csv,2108057,5d32cf216c9884f40a5e73c6cc3ccc53edb1763d869e336a3a5eaa2d41dd5d1b,text
cakgwu-ElfCalculator,requirements.txt,252,fdcde437dc27a93859b988f4b3ba5c62a02b92f2fc06ef6583b38509d943cf1a,text
cakgwu-ElfCalculator,tests/test_elfcalc.py,17830,6be28e1e45b473a93efaa2612100d2c9633f125ab9dca45b86351e99034ccc7d,text
zikuanqi-Santa-2026,.gitattributes,136,a9f0174449c008ee98e96b95fb68c501a7d479e7b98fcbfd7a1af3eafec200c3,text
zikuanqi-Santa-2026,.gitignore,483,2aca21512a459640d79084251e95b3c59bf242eda8dabbf02585e5c16e5db515,text
zikuanqi-Santa-2026,LICENSE,11358,cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30,text
zikuanqi-Santa-2026,NOTICE.md,3208,84aca14f43148c45b51d37cc6d0499fc8b01fd2ad1a5242a1babf91e0e36955a,text
zikuanqi-Santa-2026,README.md,21821,09740f530bac88223e47a66a515ad76c00d80125a52d87ba8e20ee1cac6a1696,text
zikuanqi-Santa-2026,docs/analysis.md,20410,172fe397dd0399d968d38a5af5da751b92d59a6bc82891bd40535a631ce3761b,text
zikuanqi-Santa-2026,docs/analysis_en.md,5328,22026137d05b1ce0bc068e446644a0e19437ad3b2bf7899f01259c8cc2664aef,text
zikuanqi-Santa-2026,docs/how_to_modify.md,14992,2bc374cfa06d413d6dd969778b2793ea2545b2bbf14d3a69ff635bc98f2b67be,text
zikuanqi-Santa-2026,docs/how_to_modify_en.md,6533,b9abf04aa628139073e8e6336ebc255562c59f78b681552940709f6a8e81ac18,text
zikuanqi-Santa-2026,kaggle_publish/dataset/README.md,3144,9254340983c254fc7fcb28d1b478ad5575034b60f008c4f1cfade883a142b0ab,text
zikuanqi-Santa-2026,kaggle_publish/dataset/dataset-metadata.json,887,75901a6e9f182a76cd78bb129116edda331f2c1ab0cb5cee115eb6f6a0e42720,text
zikuanqi-Santa-2026,kaggle_publish/dataset/submission.csv,1979077,b4eed8be3a5d4bc9aece52dfe9eef486ea5f519acdc6e3e030a07c32a9d2b843,text
zikuanqi-Santa-2026,kaggle_publish/dataset/submission_info.json,645,21e81675e163aeffb096e148473a5307a236013b1a0b440c2d63b4eda3171a06,text
zikuanqi-Santa-2026,kaggle_publish/kernel/kernel-metadata.json,502,6c388f5a6e89a5c049b8bb177c5d45e6e2ad96f9faa483fdf96badfb84362637,text
zikuanqi-Santa-2026,kaggle_publish/kernel/santa-2026-latest-solution-123769-walkthrough.ipynb,18150,c45a3780a41be1dba8c95966bd5b6fdbdc53e85acfe922f8864aed8b80942a25,text
zikuanqi-Santa-2026,requirements.txt,384,0560d29f176d3d8aebd24859798a8628981cf7baf618f40697f9c49d62870e0d,text
zikuanqi-Santa-2026,scripts/analyze.py,2691,4517a48c003f932e25a9633d83d519d05a80cf8324d904deea1ae762e2f0f089,text
zikuanqi-Santa-2026,scripts/base_case.py,1834,4e07e6f17d211b296499ade15bf05224750112c84129766835f1a7ae8ff2c809,text
zikuanqi-Santa-2026,scripts/base_detect.py,2884,05e2e97fdb8757970bfd9a59fb391b4fbbd69011ebd3a13b888f01fb06beca9e,text
zikuanqi-Santa-2026,scripts/base_lib.py,3459,0b5c367cf2e4e547cc321966c34827c9328f446d675685384ea7ac9d9b4aaca5,text
zikuanqi-Santa-2026,scripts/base_set_search.py,5799,39967b4b6ffffef36638ab8b05e21e8d407c7974cb1672263637c564c530dc3c,text
zikuanqi-Santa-2026,scripts/base_stats.py,1861,a5b853580a1ce10a20097cb03081604b1113b3cbf42bbce3a791720e8aed5fd0,text
zikuanqi-Santa-2026,scripts/build_engines.py,1262,6196b4705b45b69f2f94ba7a298c03724889e69dddfbad58bc8cdab1a23978a8,text
zikuanqi-Santa-2026,scripts/build_kaggle_notebook.py,18385,7fcb081c54edf2665091126727f329433112796a2f515f78a1a0b6b9880c56e6,text
zikuanqi-Santa-2026,scripts/build_linux.sh,2366,590b7109f7ff738c8e046a350e720727f2689ced3ce14e313c385b8a29a031fc,text
zikuanqi-Santa-2026,scripts/build_program.py,7315,d6da7962f381c0931f65a3ffb02d249c8166ec9a45d56cc5d35c74876aa3af18,text
zikuanqi-Santa-2026,scripts/continuous_optimizer.py,10905,b237c237946d65f8791b823c7e1d6c9e933ce5d43195fca8d50180a135f5f728,text
zikuanqi-Santa-2026,scripts/count_candidates.py,2931,23cf069df8acef77ff50dd262d24cc27e5c272942d4d45f262525f743b0e78a1,text
zikuanqi-Santa-2026,scripts/count_helps.py,2841,8fbe235121d4933b66892e39faa368f910af3f1b9f96988a234bc1eebf7ade7c,text
zikuanqi-Santa-2026,scripts/count_nontrivial.py,2821,34fd845e60b9c309f9e5fda2de684a5c4de0e535c349e7af8388692b52a9d55c,text
zikuanqi-Santa-2026,scripts/cpsat_parallel.py,3800,c84a3e3ef251987f5940e470139d7be0c00fb7a4ee983d3bd34b082dff61fa72,text
zikuanqi-Santa-2026,scripts/cpsat_sanity.py,1854,7454c9acfc709c5d3ff6394a16b1efd867106f2c85ea93510777594d027ed75b,text
zikuanqi-Santa-2026,scripts/cpsat_search.py,9656,6eb2d4fa5fbd92a9f268bdb5b2231809fa09ccf07535ba2460e9c54f401ae00d,text
zikuanqi-Santa-2026,scripts/cpsat_search2.py,8250,7e54a3c007049280b471b7d88d566a5dfd358c30f6b45613ceffc04feb514f09,text
zikuanqi-Santa-2026,scripts/discover_datasets.py,3267,4f5f124bc1072b982e0c4af64d37c818ca55cd2f606915f99b2e3a0efbbb6811,text
zikuanqi-Santa-2026,scripts/download_public.py,1411,e23947a8d0115e2105b96ea6a93f17facdcc60816ae7140ad9861900c9e1ffec,text
zikuanqi-Santa-2026,scripts/dump_dag.py,1982,e9574314109c805a129c960d66d6fc8ad749ffdb5393be909df660b5d579da93,text
zikuanqi-Santa-2026,scripts/elfcore.py,4360,fdf1c30854a58974dd4698b62c87b5061e492d32ef87e4f73cfd6fb0b420c319,text
zikuanqi-Santa-2026,scripts/elffunctions.py,5681,9aed0457a091a1c5a5616efa5fff3094b81ed5b33fdbaa02f1557cc74103f707,text
zikuanqi-Santa-2026,scripts/engine_driver.py,7269,116526d526f1e1c212db83ce25474d41064ff1190fccafe9cbd8127cb501a883,text
zikuanqi-Santa-2026,scripts/engine_usage.py,516,7d1a9e7258559eb4790c75a151b2952483717d8a8991c0ddd5b3bf7d81cb1c42,text
zikuanqi-Santa-2026,scripts/extract_engines.py,1046,30184500c76b261b87725cb4a0d917cbfbf967b32071e1c75cfe9a596192c6ee,text
zikuanqi-Santa-2026,scripts/fetch_pages.py,817,23f1020ffcba1594bcf50073ed7dbb912b79a5e34b0577ca114f51f8c33ee250,text
zikuanqi-Santa-2026,scripts/fetch_topics.py,2065,a40918f5856178b38cc135c47890b46065e2377ad6bc900b1743230d4ab27957,text
zikuanqi-Santa-2026,scripts/finalize.py,3149,6ac95d19901543144d6f2451679e42eefed5da7067326bab2db9d575e9439140,text
zikuanqi-Santa-2026,scripts/ipynb_to_text.py,761,06b8059636ea916f34e9e5e508ea89587d426ae4ede780c96961a9f29c157691,text
zikuanqi-Santa-2026,scripts/kaggle_dataset_create_alt.py,1682,0f5d339df7b5955bd10ac3209e4869d582f17c37326686ba087da56a058636b8,text
zikuanqi-Santa-2026,scripts/lns_driver.py,6550,ce3ed7ef45deb718fd2f017c659b326fdafa2cd6edbd6faaff4d878fb4fab701,text
zikuanqi-Santa-2026,scripts/merge_public.py,5447,77314e0f0f32756d1523983b1dd386ad00d93c105596e1548f63a88e39665b5e,text
zikuanqi-Santa-2026,scripts/oneadd_search.py,7283,17254e729f04c1c676098eb4f044f567712e3ffb914ced21d8935f43ffb738fb,text
zikuanqi-Santa-2026,scripts/plateau_build.py,5137,5c84ed2948defa66f564f6744086ae05ee136ed9e0d9d3e01aec0466a982eca2,text
zikuanqi-Santa-2026,scripts/practice_infer.py,1746,264c3caef3b88699eee54de2bc4925ec9312d12724b175daca0c98d4251d3bad,text
zikuanqi-Santa-2026,scripts/priority_ids.py,2175,ac6f491d07b48f3fb63ce8c107f9be42bab315f703a4290db0a6618786d46c16,text
zikuanqi-Santa-2026,scripts/probe_api.py,1335,6a227e7180d8f3babce704316fd5a4e09a8e128b1eaa77615adf11a798f0fe8d,text
zikuanqi-Santa-2026,scripts/pull_kernels.py,2760,3e60b2be36e916ad306951b34259467735f44cf87b23768214ddbba0dfee7659,text
zikuanqi-Santa-2026,scripts/recipe_analyze.py,2907,a6d515d3ccc5af09dca59ff69edd40aa7f9f5de9b476af24ef2d91d048edb37c,text
zikuanqi-Santa-2026,scripts/refresh_only.py,2857,d1909f3de8966416dddb55aa6b258f3aac0463385c556d575d981812fe1e421c,text
zikuanqi-Santa-2026,scripts/refresh_watch.py,4564,fcee3acab3cf271ae6457f63498b3cf00ae4be885dbc0c1c567e82ded3a1d712,text
zikuanqi-Santa-2026,scripts/run_slowcool_campaign.ps1,731,9430f10af983d637b8e1439705c2bee9296bab6297d2d0f41cd477e9083f7e1c,text
zikuanqi-Santa-2026,scripts/scan_redundancy.py,2406,4deb7a0fdd146246bcd19ed0e7434c789777b0a558aeb98d904e17338d00c6a4,text
zikuanqi-Santa-2026,scripts/shortcut_scan.py,4433,83c1de8f3a4962bcf5d0dd0919e6857d09049cce9d4e2d89dc06e02f7946b98c,text
zikuanqi-Santa-2026,scripts/show_small.py,1137,7ca9ce67a8b67faac4365a06a91721f6d59b2f31e65ddf88b0b63427e30ad98f,text
zikuanqi-Santa-2026,scripts/show_topics.py,1505,b329b51b883e84c3d39d3120eec55ddae12d26f14bbf03df1bf4ccd677e31283,text
zikuanqi-Santa-2026,scripts/slowcool_driver.py,9970,a7838eb65cea1a0d94e1aee07d0eb4dc19e6267b9cc964d499e2a9e8e061f8a1,text
zikuanqi-Santa-2026,scripts/slowcool_scheduler.py,5837,f81ed579d3e54147e41d62bc816a2ebb1d988ad90d13d387e025ad988223b154,text
zikuanqi-Santa-2026,scripts/structure.py,2704,b769c1203eead8acb7191f614e61864523dcb1795fa9ccced74b6a723e91ea3d,text
zikuanqi-Santa-2026,scripts/submit_alt.py,2611,bb8bfaa9463da2ce7f5fe7bade0a38250c91ca4b03e65b9d745c9ee1fa8fda39,text
zikuanqi-Santa-2026,scripts/submit_direct.py,1721,19a0329d87cbe366d9d16fa225ab03b4af2d6b427a3085dbc8b85057d9ae9366,text
zikuanqi-Santa-2026,scripts/test_engine.py,2625,2a56752dee5e6ec4c5af0842a0b345a5a2bed25f00386af6165a2f2c294d2dab,text
zikuanqi-Santa-2026,scripts/union_recombine.py,8466,978feaff6fee591eba8938afbedcc0e65a27ea40eadb8f4cfb24e16f98698624,text
zikuanqi-Santa-2026,scripts/validate_submission.py,1915,25eb87584d1263e6afc1bd6f1a2491d4ce233fee17ce2c35cd2eb16a914bfd13,text
zikuanqi-Santa-2026,submission.csv,1978285,a25824af6202e7a42f06963a18cbbcfe39fbdbaee3f52b933197cf0dbb7f23f7,text
zikuanqi-Santa-2026,submissions.json,154,e9f751cbe1ac31dbfcafa29bdc3d7530c2d6659e3436dedc8efafc6f9738964f,text
zikuanqi-Santa-2026,vendor/README.md,373,e079928ba963f68bfbc3fb2d6c3a9dfbfdad364d6b0f577e3f7827a1b46b5f58,text
zikuanqi-Santa-2026,vendor/hyperwalk/hyperwalk.cpp,82684,c305934dcd3b72ca25cbac22875a396039ca3aa223a3930c6b3124b9f48b02b5,text
zikuanqi-Santa-2026,vendor/hyperwalk/rb_wrs.cpp,47564,dfa0377a3d9aaf5d752f5ac5a882846e09044c9ae808ec89407ec1086edc668c,text
zikuanqi-Santa-2026,vendor/lns/lns.cpp,17671,504828c17fc2cd96fb7557c5c639296bd155d132f874b9e775acc46e3a0afd70,text
zikuanqi-Santa-2026,vendor/slow_cooling/LICENSE,11358,cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30,text
zikuanqi-Santa-2026,vendor/slow_cooling/anneal.cfg,44,f5ea73431f57645ef60e070286617b2b10c982c6f813c652b8ecc48c629815a3,text
zikuanqi-Santa-2026,vendor/slow_cooling/avx2.h,10647,7bbfbf88032cb9eb10d6f39d072c2fdabfee949ae6b21a1a92e21efb2745c1ec,text
zikuanqi-Santa-2026,vendor/slow_cooling/clock_inc.h,841,b531a2180aac131ac08910fa56242bbcfff587a0812b57421eb72deaf62ec0d8,text
zikuanqi-Santa-2026,vendor/slow_cooling/common.h,4750,1eaf2d4dd5ca106dc948b8f13cbfca96f39b995cc90af6f53881f81089776d3e,text
zikuanqi-Santa-2026,vendor/slow_cooling/deep_inc.h,11984,f315fcc552e483e5af0460fc7e25ca87870b02ad72d19cfd3c3bf194071a162e,text
zikuanqi-Santa-2026,vendor/slow_cooling/engine.h,36165,f7920dc6672675477b399cf472439cce0d12d212206ad628e9011259ff210da9,text
zikuanqi-Santa-2026,vendor/slow_cooling/gc_inc.h,11534,70c142505ff03b7ad258f2db8e1a45de1008a6658afabaeb64db7465b362404a,text
zikuanqi-Santa-2026,vendor/slow_cooling/gcg.cpp,16262,202e76b42b7c8a8547d5f59bd718092529d2e1850820600748bd8bef01223050,text
zikuanqi-Santa-2026,vendor/slow_cooling/reheat.cfg,50,9e13a67821723a58a79e870b940437ca34790e7fa797545f6bfac51cf1473dd6,text
zikuanqi-Santa-2026,vendor/slow_cooling/repair.h,5547,0c5d12a86c30537a1ec0d12ae0e40468d6709a014c1e7e3502863bc8cc2424d4,text
zikuanqi-Santa-2026,vendor/slow_cooling/sched2.h,10380,aba5f87141d3ca825b863727c801a3644c8975018214a60f005ed87683a7061f,text
zikuanqi-Santa-2026,vendor/slow_cooling/simd.h,12284,217ebaefb6fe4400cc049b3bac0b3f7dda1cefdda3299545942a0661b0b4ba3a,text
zikuanqi-Santa-2026,vendor/slow_cooling/starts.csv,458101,4de3eb7b3644b456927c1afc291ce7c1846946ef8ce25abb17ad2c8555724566,text
zikuanqi-Santa-2026,vendor/slow_cooling/walk.h,68837,f372ca456c405eeced4be891dac795b9ffdb5b74b432effdd23325c51cdb1156,text
zikuanqi-Santa-2026,vendor/triwalk/triwalk.cpp,42391,e9d8ac4e95dfa35dfb87d61662ca927e81a0da5713dd78880eeb7f9b50781dc6,text
raunak-solver,archive/dataset.zip,1119131,cc897b2969e650e3faddbff2a7b4a4a7e2e771660377efd0c7b328666dee7775,binary/archive
raunak-solver,extracted/README.md,3457,5d2b10f736d9a0af4bfdb570a3511052dc27928104e814f6e5db1ae68cf0690d,text
raunak-solver,extracted/elf_helper_elim.cpp,10117,90c757e4e9ae58ab18b3ea8c7113a705020a3855e8336344a9eb3fa98c61e724,text
raunak-solver,extracted/elf_lns.cpp,22038,bd78fdc7cc336adddf73cfe75415fc1d0b3163d0c48d2ba8cf09de2fe02c6fd9,text
raunak-solver,extracted/elf_solver.cpp,26403,1156dfefb7c9d04b88a71486a1ce1cdd334346e3fa7bfeb53d42bd2d1ee330cd,text
raunak-solver,extracted/elf_solver_programs.csv,2712323,2c6e7602898dd2fc3a9629c338cc700aaa4962897e3efe22e95543de1c44a411,text
raunak-solver,extracted/frontier_programs.csv,1979042,d0da74fa32cf6501e9df3a10fb26b4f3d50290c40c78f459423009b5210be8bf,text
raunak-solver,extracted/program_lengths.csv,35250,d315f2b7184fadf5de0a5c12e091ea313eb6d8bb6f7cafd1be24725a965f0cc9,text
raunak-solver,extracted/santa2026_elf_solver.py,36541,91482868651e1cfa65193b94dc9ac68bda3113b0518bc8192cfd55507a4393cf,text
zhurunda-register-audit,archive/dataset.zip,484811,79fd60f49d069ef91a1ac95b063fc1bb1b1aabef5fb3c6c54b444aa33b653c8b,binary/archive
zhurunda-register-audit,extracted/pinned_48_puzzles.csv,13021,47970ade7b7bbc99ce8a384b927bba99d0222dfad9e016cce40ea2fa09916965,text
zhurunda-register-audit,extracted/register_wall_audit.csv,53151,0c4b2fa7c23dce281e6d02b8e55f58924b44c66dd4b91417c1ac213da554c6f8,text
zhurunda-register-audit,extracted/submission.csv,1990333,e30d845480ae281d5aa431eda61c080df500b6da390ae62eb36cf1ae64ac4371,text
```
