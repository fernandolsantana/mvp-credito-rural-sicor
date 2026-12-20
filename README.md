# MVP — Análise de Dados e Boas Práticas

**Projeto:** Estrutura de custos, perfil de financiamento e cobertura de seguro no crédito rural brasileiro (SICOR/BCB — 2025)

**Autor:** Fernando Lopes Santana (Matrícula: 4052026000013)

**Base de dados:** Microdados de Operações Básicas de Crédito Rural por Estado (SICOR 2025) e Tabelas de Domínio — Banco Central do Brasil

**Notebook (Google Colab):** [abrir no Colab](https://colab.research.google.com/drive/1XoPtIOt5FbIxDxkfS0he2B8bT9_LmjqR?usp=sharing)

**Dados (Google Drive, pasta pública):** [pasta com a base e as tabelas de domínio](https://drive.google.com/drive/folders/1dEa97nsbMQCzbTHUDW41jzuueasdt1O1?usp=sharing)

## Contextualização

Grande parte da produção agropecuária brasileira depende do crédito rural oficial para financiar o custeio da safra e investimentos produtivos, circulando desde linhas subsidiadas da agricultura familiar até recursos a custo de mercado, como a LCA. Olhar apenas para números agregados do Plano Safra mistura realidades muito distintas em juros, prazos e cobertura contra riscos climáticos.

Este estudo analisa os microdados das operações registradas no SICOR em 2025. Cada linha representa um item ou parcela individualizada de um contrato, identificada por `REF_BACEN` e `NU_ORDEM`. O objetivo é exploratório e descritivo, e a base fica estruturada para tarefas futuras de regressão (estimação da taxa nominal de juros, `VL_JUROS`) ou de classificação (adesão a seguro/Proagro, `TEM_SEGURO`).

A investigação trabalha com três hipóteses:

- **H1:** dentro de uma mesma finalidade (custeio ou investimento), as operações da agricultura familiar mantêm taxas nominais menores e prazos diferentes em relação às demais linhas, e esse padrão se repete nas cinco regiões?
- **H2:** nas principais culturas de custeio agrícola, operações de maior valor ou área têm menor proporção de adesão ao Proagro e ao seguro rural do que operações menores?
- **H3:** a participação de fontes não controladas (como a LCA de mercado) frente a recursos controlados e fundos constitucionais acompanha diferenças relevantes nas taxas nominais de juros, e essa dependência varia entre as regiões?

O escopo cobre apenas o crédito bancário formal registrado na contratação, sem incluir *barter*, mercado de capitais (CRA, FIAGRO), financiamento informal, inadimplência ou sinistros posteriores.

Os dados são públicos, sem informações pessoais, e foram obtidos no [portal de dados abertos do Banco Central do Brasil (SICOR)](https://www.bcb.gov.br/estabilidadefinanceira/tabelas-credito-rural-proagro), acompanhados do [manual oficial](https://www.bcb.gov.br/htms/sicor/manualDadosSicorCompleto.pdf). Data de obtenção: 14/12/2026.

## Análise exploratória

A base tem **2.457.315 registros** (itens ou parcelas) e **47 colunas**, correspondentes a **1.830.546 contratos únicos**. Não há linhas duplicadas, chaves (`REF_BACEN`, `NU_ORDEM`) repetidas, datas inválidas, prazos negativos ou valores de parcela menores ou iguais a zero. Das 47 colunas, 19 têm mais de 67% de ausências (16 delas acima de 80%), por se aplicarem só a certos tipos de operação, como calendário de plantio e colheita ou alíquota do Proagro.

As distribuições têm forte assimetria à direita: o valor financiado tem mediana de R$ 14.500, média de R$ 147.197,15 e máximo de R$ 3 bilhões, enquanto a taxa nominal de juros tem mediana de 0,50% a.a., com registros anômalos de até 100% a.a. (o CET chega a 984,93% a.a.).

| Variável | Mínimo | Mediana | Média | Desvio-padrão | Máximo | Ausências (%) |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| `VL_PARC_CREDITO` (reais) | 0,01 | 14.500,00 | 147.197,15 | 3.151.255,48 | 3.000.000.000,00 | 0,00% |
| `VL_JUROS` (% a.a., taxa nominal) | 0,00 | 0,50 | 3,82 | 4,66 | 100,00 | 0,00% |
| `VL_PERC_CUSTO_EFET_TOTAL` (CET, % a.a.) | 0,00 | 0,50 | 4,29 | 7,17 | 984,93 | 16,22% |
| `VL_AREA_FINANC` (ha) | 0,00 | 0,00 | 14,43 | 111,81 | 42.772,51 | 0,13% |
| `PRAZO_MESES` (meses) | 0,10 | 36,01 | 38,51 | 31,20 | 299,99 | 0,00% |

Mais da metade dos registros (53,49%) tem `VL_AREA_FINANC` igual a zero, concentrados em modalidades sem lavoura vinculada (investimento, pecuária e comercialização).

### Figura 1 — Distribuições individuais de valor, juros e prazo

<img width="1790" height="470" alt="figura1_distribuicoes" src="https://github.com/user-attachments/assets/67e9c006-ac0a-41a0-b7aa-b888a850d51c" />

Nenhuma das três variáveis é simétrica. `VL_PARC_CREDITO` se concentra perto da mediana e chega à casa dos bilhões; `VL_JUROS` tem pico em 0,50% a.a., com degraus em taxas tabeladas; `PRAZO_MESES` mostra dois blocos principais, em torno de 12 meses (custeio) e 36 meses (investimento de menor porte), além de uma cauda de financiamentos mais longos. Nos gráficos de juros e prazo, o eixo foi cortado em 30% e 150 meses só para legibilidade.

### Figura 2 — Registros versus volume financeiro, por região e por programa

<img width="1389" height="490" alt="figura2_regiao_programa" src="https://github.com/user-attachments/assets/fe0ac1a1-7930-4d74-9d6a-1573b6c93bd9" />

O retrato do setor muda quando se compara contagem de registros e volume financeiro (R$ 361,71 bilhões no total). O Nordeste concentra 52,39% dos registros, mas apenas 10,86% do montante, enquanto Sul (31,63%), Sudeste (26,66%) e Centro-Oeste (23,21%) absorvem 81,50% do dinheiro. O PRONAF representa 83,07% dos registros e 18,27% do volume, ao passo que financiamentos sem vínculo a programa específico concentram 57,40% dos recursos (R$ 207,60 bilhões) em apenas 7,79% dos registros.

### Figura 3 — Juros nominais e prazo por programa, finalidade e região (H1)

<img width="1790" height="490" alt="figura3_h1_juros_prazo" src="https://github.com/user-attachments/assets/467c3f25-9078-477c-8e0f-eb6b8413c6b4" />

| Finalidade | Grupo de programa | Registros | Juros P25 | Juros mediana | Juros P75 | Prazo mediano (meses) |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Custeio | PRONAF | 521.672 | 3,00 | 6,00 | 6,50 | 11,40 |
| Custeio | PRONAMP | 167.993 | 8,00 | 10,00 | 10,00 | 11,63 |
| Custeio | Sem Vínculo a Programa | 115.376 | 13,50 | 15,00 | 18,45 | 11,96 |
| Custeio | Outros Programas | 1.395 | 11,00 | 13,00 | 13,00 | 11,76 |
| Investimento | PRONAF | 1.519.017 | 0,50 | 0,50 | 0,50 | 36,01 |
| Investimento | PRONAMP | 20.802 | 8,00 | 10,00 | 10,00 | 94,03 |
| Investimento | Sem Vínculo a Programa | 56.082 | 7,90 | 8,63 | 12,50 | 72,18 |
| Investimento | Outros Programas | 33.429 | 10,00 | 11,50 | 12,50 | 83,84 |

O PRONAF mantém as menores taxas nominais em todas as regiões, mas os prazos só se distanciam no Investimento (mediana de 36,01 meses contra 72,18 a 94,03 meses nos demais grupos; no Custeio, todos ficam entre 11,40 e 11,96 meses). Regionalmente, destacam-se a mediana de 0,50% do PRONAF Custeio no Nordeste (6,00% nas demais regiões), o salto para 5,00% do PRONAF Investimento no Sul (0,50% nas demais) e o Custeio sem vínculo mais caro no Centro-Oeste (17,30%) e no Sudeste (17,00%). `Outros Programas` mistura linhas empresariais específicas com o Crédito Fundiário (FTRA).

### Figura 4 — Cobertura de seguro/Proagro por valor, área e cultura (H2)

<img width="1877" height="490" alt="figura4_h2_seguro" src="https://github.com/user-attachments/assets/91cfa3a1-072d-4b63-b19a-2e20e0b59b6f" />

No custeio agrícola com área positiva (403.472 registros):

| Faixa de valor | Registros | Com seguro/Proagro (%) |
| ----- | ----- | ----- |
| Até R$ 25 mil | 63.875 | 92,29% |
| R$ 25 mil a 100 mil | 174.162 | 92,48% |
| R$ 100 mil a 300 mil | 96.153 | 85,97% |
| R$ 300 mil a 1 milhão | 47.436 | 56,78% |
| Acima de R$ 1 milhão | 21.846 | 48,00% |

| Faixa de área | Registros | Com seguro/Proagro (%) |
| ----- | ----- | ----- |
| Até 5 ha | 124.027 | 89,79% |
| 5 a 20 ha | 138.621 | 89,98% |
| 20 a 100 ha | 102.707 | 80,53% |
| 100 a 500 ha | 33.187 | 56,46% |
| Acima de 500 ha | 4.930 | 51,76% |

A cobertura **tende a cair** com o porte do contrato, e o mesmo movimento aparece nas seis principais culturas (soja, milho, café, trigo, arroz e cana-de-açúcar). Há um confundidor: os contratos menores concentram operações do PRONAF, em que a adesão ao Proagro é muito alta. Mesmo assim, a queda também aparece dentro do PRONAMP (de 90,5% na faixa de R$ 25 a 100 mil para 22,3% acima de R$ 1 milhão), e o SICOR só enxerga seguro vinculado à cédula bancária.

### Figura 5 — Fontes de recursos, regime e taxas nominais por região (H3)

<img width="1489" height="540" alt="figura5_h3_fontes" src="https://github.com/user-attachments/assets/fc3ab3be-baae-42e7-a184-3d9e40b490e1" />

| Grupo de fonte | Registros | Volume (R$ bi) | Juros mediana | Juros média ponderada | % do volume |
| ----- | ----- | ----- | ----- | ----- | ----- |
| Fundos Constitucionais (FNE/FNO/FCO) | 1.448.179 | 42,90 | 0,50 | 6,23 | 11,86% |
| Outras Fontes | 24.453 | 8,55 | 0,50 | 10,99 | 2,37% |
| BNDES / FINAME | 130.093 | 27,65 | 6,00 | 7,77 | 7,64% |
| Obrigatórios (MCR 6.2) | 376.443 | 65,28 | 6,50 | 8,87 | 18,05% |
| Poupança Rural (Controlada) | 173.490 | 22,09 | 6,50 | 7,59 | 6,11% |
| LCA (Equalizada/Controlada) | 104.175 | 29,32 | 8,00 | 10,98 | 8,11% |
| Recursos Livres | 83.379 | 26,36 | 8,00 | 11,49 | 7,29% |
| Poupança Rural (Não Controlada) | 38.818 | 43,47 | 13,50 | 13,36 | 12,02% |
| LCA (Não Controlada) | 78.285 | 96,09 | 18,30 | 12,90 | 26,57% |

Fundos Constitucionais (mediana de 0,50% a.a.) e Obrigatórios MCR 6.2 (6,50%) operam muito abaixo da Poupança Rural Não Controlada (13,50%) e da LCA Não Controlada (18,30% a.a.), que sozinha responde por 26,57% do volume nacional (R$ 96,09 bilhões). Norte (75,20%) e Nordeste (75,25%) dependem majoritariamente de fontes controladas ou equalizadas, enquanto Centro-Oeste (58,55%) e Sudeste (47,30%) têm forte peso de recursos não controlados. Fonte e programa caminham juntos: as fontes não controladas concentram-se quase todas em operações sem vínculo a programa, então a análise descritiva não separa o peso de cada fator.

## Pré-processamento e decisões

O pré-processamento preservou `df_raw` intacta e documentou três decisões.

**D1 — Seleção de atributos, tipagem e ausências estruturais.** Foram selecionadas 16 colunas originais ligadas às perguntas, padronizados nomes e datas e decodificados os códigos pelas tabelas de domínio oficiais. As ausências de `CD_SUBPROGRAMA` foram verificadas por finalidade e programa e preenchidas com `0` (sem subprograma). `VL_AREA_FINANC` ganhou o indicador `TEM_AREA_FINANC`, e os nulos de `VL_PERC_CUSTO_EFET_TOTAL` e de `VL_ALIQ_PROAGRO` foram mantidos sem preenchimento artificial. A fração de células vazias caiu de 36,99% para 3,71%, sobretudo pelo descarte das colunas esparsas.

**D2 — Valores extremos e anomalias.** Comparou-se o corte mecânico por `1,5 × IQR` com a preservação dos grandes contratos combinada à sinalização de anomalias (8 registros com juros nominais > 50% e 126 com CET > 100%) e à transformação `log1p` no valor financiado. A alternativa B manteve 100% do volume e reduziu a assimetria de 519,27 para 0,18.

| Alternativa avaliada (D2) | Linhas mantidas (%) | Volume (bi reais) | Volume mantido (%) | Média (reais) | Assimetria (`skew`) |
| ----- | ----- | ----- | ----- | ----- | ----- |
| Original (`df_clean`) | 100,00% | 361,71 | 100,00% | 147.197,15 | 519,27 |
| Alt A — Corte IQR (`1,5 × IQR`) | 85,46% | 58,35 | 16,13% | 27.784,35 | 1,90 |
| **Alt B — Preservar + sinalizar + `log1p` (escolhida)** | **100,00%** | **361,71** | **100,00%** | **147.197,15** | **0,18** (após `log1p`) |

**D3 — Preparação para modelagem futura sem vazamento.** Para evitar vazamento temporal e entre contratos, aplicou-se corte cronológico em `01/10/2025` (treino: janeiro a setembro, 73,2%; teste: outubro a dezembro, 26,8%), com zero `REF_BACEN` compartilhados entre os conjuntos. Imputação, escalonamento e `OneHotEncoder` foram ajustados exclusivamente no treino. Foram comparadas três configurações para as variáveis numéricas: (A) `StandardScaler` direto; (B) `log1p` seguido de `RobustScaler`; (C) `log1p` seguido de `StandardScaler`. Foi mantida a alternativa **C**, por usar um único escalonador: o `RobustScaler` se sai melhor nas variáveis em log, mas deixa quase 7% dos registros de `PRAZO_MESES` acima de 3 unidades (contra 0,31% no `StandardScaler`), porque o IQR do prazo é estreito. Os 8 registros com juros anômalos saem do treino, e o mês de emissão não entra como preditor (o teste só teria meses nunca vistos no treino).

| Visão final | Linhas | Colunas | Finalidade |
| ----- | ----- | ----- | ----- |
| `df_raw` | 2.457.315 | 47 | Cópia fiel dos dados brutos do BCB |
| `df_clean` | 2.457.315 | 33 | Base tratada e decodificada para análise descritiva |
| `X_train_prep` | 1.798.242 | 32 | Matriz de treino preditivo (Jan–Set 2025) |
| `X_test_prep` | 659.065 | 32 | Matriz de teste preditivo (Out–Dez 2025) |

## Respostas e conclusão

O crédito rural em 2025 mostra-se estruturalmente dual: o microcrédito familiar domina a quantidade de registros, mas o crédito empresarial e as fontes de mercado comandam o volume financeiro. Os achados refletem associações descritivas do crédito bancário formal na contratação, sem inferência causal e sem dados de inadimplência posterior.

| Hipótese | Resposta apoiada pelos dados | Principal evidência | Limitação |
| ----- | ----- | ----- | ----- |
| **H1** | Parcialmente sustentada | O PRONAF tem juros nominais menores em todas as regiões, mas os prazos diferem fortemente apenas no Investimento (36,01 contra 72,18–94,03 meses), com desvios regionais marcantes. | Usa taxa nominal (`VL_JUROS`), sem os encargos do CET; `Outros Programas` junta linhas empresariais e FTRA. |
| **H2** | Sustentada no custeio agrícola com área positiva | A cobertura cai de cerca de 92% (até R$ 100 mil) para 48,00% (acima de R$ 1 milhão) e de 89,79% (até 5 ha) para 51,76% (acima de 500 ha), repetindo-se nas seis principais culturas. | Mistura efeito de porte com efeito de programa (peso do PRONAF nas faixas baixas); seguros privados contratados fora do banco não entram no SICOR. |
| **H3** | Parcialmente sustentada (associação descritiva) | Fundos Constitucionais (0,50%) e MCR 6.2 (6,50%) contrastam com Poupança Não Controlada (13,50%) e LCA Não Controlada (18,30%); a dependência de fontes não controladas vai de cerca de 25% no Norte/Nordeste a 58,55% no Centro-Oeste. | Forte sobreposição entre fonte e programa, sem separar estatisticamente o peso de cada fator; considera só a taxa prefixada, sem pós-fixados (0,25% da base). |

**Limitações gerais:** a base não informa inadimplência, produtividade obtida nem sinistros de seguro; cobre apenas crédito bancário formal; há forte colinearidade entre programa, porte e fonte; e cobre um único ano-calendário, atravessando dois Planos Safra.

**Próximos passos:** incorporar séries plurianuais do SICOR, cruzar os dados com produção municipal (IBGE/PAM) e clima (INMET) e treinar modelos de regressão (`VL_JUROS`) e classificação (`TEM_SEGURO`) sobre as matrizes cronológicas, testando também uma configuração híbrida de escalonamento (`RobustScaler` em valor e área em log, `StandardScaler` no prazo).

## Referências

- BANCO CENTRAL DO BRASIL (BCB). *Tabelas de Microdados do Crédito Rural e do Proagro (SICOR)*. Disponível em: https://www.bcb.gov.br/estabilidadefinanceira/tabelas-credito-rural-proagro. Acesso em: 14 dez. 2026.
- BANCO CENTRAL DO BRASIL (BCB). *Manual de Dados Abertos do SICOR*. Disponível em: https://www.bcb.gov.br/htms/sicor/manualDadosSicorCompleto.pdf. Acesso em: 14 dez. 2026.
