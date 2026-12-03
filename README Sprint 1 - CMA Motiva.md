# CMA — Centro Inteligente de Monitoramento de Ativos Rodoviários

**Enterprise Challenge — Sprint 1 | FIAP × Motiva**

## 1. Identificação da equipe

| Item              | Informação |
|---                |---|
| Equipe            | Grupo 44 |
| Integrante        | Gabriel Bela dos Santos — RM: **rm575188** |
| Curso/Trabalho    | Ciência da Computação — Challenge 2026.2 |
| Data              | 02/12/2026 |

---

## 2. Problema e contexto do desafio

A Motiva é uma das maiores empresas de infraestrutura de mobilidade do Brasil. Ela está presente em 13 estados, tem 37 ativos e mais de 16 mil colaboradores. Também lidera em extensão de rodovias (mais de 5 mil km) e recebe cerca de 2 milhões de veículos pedagiados por dia.

A operação rodoviária depende de equipamentos eletroeletrônicos como CFTV, PMV, SAT, SCA, Callbox e pesagem em movimento (HS-WIM). Esses ativos geram alarmes, registros de funcionamento e históricos de manutenção, mas os dados ficam espalhados em sistemas, relatórios e planilhas. Disso decorrem dois problemas:

- Um equipamento pode emitir vários alarmes sem representar risco imediato.
- Outro, aparentemente estável, pode estar degradando e comprometer uma operação crítica.

**Pergunta central:** como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco, por meio de um Centro Inteligente de Monitoramento de Ativos (CMA)?

**Nossa proposta:** uma plataforma que
1. reúne e trata os dados dos ativos;
2. calcula um **Índice de Saúde (IS, 0–100)**;
3. estima o risco de falha e a tendência de degradação;
4. combina esse risco com a **criticidade operacional**;
5. gera uma **fila priorizada** com recomendação de ação (monitorar, inspecionar, programar ou priorizar);
6. registra cada decisão de forma rastreável e a exibe em um painel operacional.


### Como este documento está organizado

Em cada frente, primeiro há uma contextualização e depois aprofundamos nas opções ecolhidas.

### Opções de aprofundamento escolhidas

| Frente | Opções escolhidas |
|---|---|
| 1 — Contexto e problema | **A** (análise de equipamentos) e **C** (cenários operacionais) |
| 2 — Base técnica e dados | **A** (estruturação dos dados), **B** (algoritmo de classificação) e **C** (modelagem de indicadores) |
| 3 — Arquitetura e decisão | **A** (regras de diagnóstico e priorização), **B** (tendências e previsão) e **C** (arquitetura da solução) |

---

## 3. Frente 1 — Contexto e problema

### 3.1 Principais equipamentos e sua contribuição para segurança e continuidade

| Equipamento | Função | Contribuição à operação |
|---|---|---|
| CFTV (câmeras PTZ) | Monitoramento em tempo real da via | Despacho ágil de socorro, segurança viária e verificação de incidentes |
| PMV (painéis de mensagens variáveis) | Telões de LED com informações aos motoristas | Aviso de neblina, trânsito, obras e acidentes; reduz risco de colisão |
| Callbox | Totem de emergência com comunicação direta com o Centro de Controle | Permite pedir socorro e localizar o usuário, independentemente de sinal celular |
| SAT (analisador de tráfego) | Sensores e radares de volume, velocidade e classificação veicular | Gera dados para gestão de fluxo e planejamento operacional |
| SCA (sistema ambiental) | Estações meteorológicas automatizadas | Alerta o CCO sobre mudanças bruscas de clima |
| Pedágio e free flow | Antenas, câmeras OCR e leitura de TAG | Arrecadação e fluidez do tráfego, com menos paradas |
| HS-WIM | Sensores de quartzo no asfalto | Pesagem em velocidade normal e triagem de veículos com sobrepeso |

### 3.2 Falhas, sinais de alerta e impactos

| Tipo de falha | Sinais que permitem identificar | Impacto de uma indisponibilidade |
|---|---|---|
| Perda de comunicação (rede, rádio, fibra) | Perda de *heartbeat*, timeouts, latência alta | Ativo "cego" para o CCO; atraso na detecção de incidentes |
| Falha de alimentação elétrica (nobreak, bateria, fonte) | Queda de tensão, quedas de energia frequentes, bateria degradada | Desligamento do equipamento; Callbox sem comunicação de emergência |
| Superaquecimento / ambiente (umidade, poeira) | Temperatura interna acima do nominal, alarmes térmicos | Redução da vida útil, falhas intermitentes |
| Degradação de componente óptico/LED/sensor | Perda de brilho, módulos LED apagados, imagem com ruído, deriva de calibração | PMV ilegível; CFTV sem imagem útil; SAT com contagem incorreta |
| Falha de software/firmware | Reinícios, travamentos, alarmes repetitivos | Indisponibilidade intermitente e dados incorretos |
| Dano físico (vandalismo, colisão, intempérie) | Alarme de violação, perda súbita de sinal | Perda total do ativo e risco à segurança |

**Informações que indicam problemas:** alarmes (quantidade, severidade e recorrência), disponibilidade (% de tempo operante), variáveis de funcionamento (temperatura, tensão, latência, taxa de erro), histórico de ordens de serviço e tempo desde a última manutenção.

**Impactos:**
- *Segurança:* usuários sem informação ou sem socorro.
- *Operacional:* perda de visibilidade e de fluidez.
- *Financeiro:* perda de arrecadação e multas contratuais.
- *Reputacional e regulatório.*

### 3.3 Manutenção corretiva, preventiva e preditiva

| Tipo | Quando atua | Vantagens | Limitações |
|---|---|---|---|
| Corretiva | Após a falha | Sem custo de monitoramento | Parada não planejada, maior custo e risco; ruim para ativos críticos |
| Preventiva | Em intervalos fixos de tempo ou uso | Reduz falhas, e a rotina é previsível | Pode trocar peças ainda boas ou não evitar falhas entre as visitas |
| Preditiva | Conforme a condição real, medida continuamente | Intervém no momento certo, prioriza por risco, reduz paradas e custos | Exige dados de qualidade, sensores e análise |

**Benefícios de acompanhar a condição continuamente:**
- antecipar falhas;
- priorizar equipes de campo onde há maior risco;
- reduzir deslocamentos desnecessários;
- aumentar a disponibilidade;
- gerar histórico para decisões futuras.

### 3.4 Aprofundamento — Opção A: análise de equipamentos rodoviários

| Equipamento | Função | Principais problemas | Dados a monitorar | Consequência de falha |
|---|---|---|---|---|
| **CFTV PTZ** | Vigilância e verificação de incidentes | Perda de imagem, travamento do PTZ, lente suja, queda de link | Status online, taxa de quadros, latência, temperatura, erros de movimentação | Atraso no despacho de socorro; ponto cego na rodovia |
| **PMV** | Informar o usuário em tempo real | Módulos LED queimados, falha de controladora, perda de comunicação, superaquecimento | Percentual de LEDs ativos, temperatura, tensão, status de comunicação, últimas mensagens exibidas | Mensagens de segurança não exibidas (neblina, acidente) |
| **Callbox** | Emergência e comunicação | Bateria fraca, falha de painel solar, microfone/alto-falante mudo, falha de rede | Tensão da bateria, nível de sinal, teste periódico de chamada, status online | Usuário sem canal de socorro |
| **SAT** | Contagem e classificação de tráfego | Deriva de sensor, laço ou radar descalibrado, falha de comunicação | Contagens por hora (comparadas com o histórico), taxa de erro, status, temperatura | Dados incorretos para planejamento e operação |
| **SCA** | Meteorologia local | Sensor de chuva ou visibilidade sujo ou descalibrado, falha de alimentação | Leituras (comparadas com estações vizinhas), tensão, status | Alertas de clima não emitidos ou falsos |

### 3.5 Aprofundamento — Opção C: análise de cenários operacionais

Os três cenários usam equipamentos simulados. Os mesmos casos são usados no cálculo do índice de saúde (seção 4.6) e nas regras de priorização (seção 5.4).

| | **Cenário 1 — Normal** | **Cenário 2 — Atenção** | **Cenário 3 — Crítico** |
|---|---|---|---|
| Ativo | CFTV-014 (câmera PTZ) | PMV-007 | SAT-003 |
| Disponibilidade (30 dias) | 99,8% | 96,0% | 91,5% |
| Alarmes críticos / leves (30 dias) | 0 / 2 | 2 / 6 | 5 / 10 |
| Temperatura interna | 45 °C | 58 °C | 68 °C |
| Dias desde a última manutenção (intervalo previsto) | 60 (180) | 230 (180) | 400 (180) |
| Idade / vida útil | 2 / 8 anos | 5 / 8 anos | 7,5 / 8 anos |
| **Riscos** | Baixo | Falha parcial progressiva (módulos LED e superaquecimento) | Falha iminente, dados incorretos e perda de cobertura |
| **Ação recomendada** | Monitorar | Programar manutenção em até 7 dias | Priorizar atendimento (OS urgente) |

---

## 4. Frente 2 — Base técnica e organização dos dados

Nesta frente respondemos primeiro aos três tópicos pedidos no enunciado (seções 4.1 a 4.3). Em seguida apresentamos as três opções de aprofundamento escolhidas (seções 4.4 a 4.6).

### 4.1 Cadastro e histórico dos equipamentos monitorados

O CMA precisa de dois tipos de informação sobre cada ativo. O **cadastro** reúne dados que mudam pouco. O **histórico** reúne o que acontece ao longo do tempo. Para cada grupo de informação pedido no enunciado, propomos:

| Grupo | Informações | Tipo |
|---|---|---|
| **Identificação** | `id_ativo` (ex.: `PMV-007`), fabricante, modelo, número de série, data de instalação, vida útil prevista | Cadastro |
| **Localização** | Concessionária, rodovia, km, sentido, latitude e longitude, praça ou base operacional | Cadastro |
| **Tipo** | CFTV, PMV, Callbox, SAT, SCA, HS-WIM etc., mais a família do equipamento | Cadastro |
| **Condição operacional** | Estado (operando, degradado, fora de operação), disponibilidade, temperatura, tensão, latência, índice de saúde e classe (normal, atenção, crítica) | Histórico (série temporal) |
| **Ocorrências** | Alarmes (severidade, data, se foi tratado), ordens de serviço (tipo, abertura, fechamento, causa), inspeções e manutenções realizadas | Histórico |
| **Criticidade** | Nota de 1 a 5, definida pelo impacto da falha na segurança, na fluidez e na arrecadação | Cadastro (revisado periodicamente) |

**Por que separar cadastro e histórico?** O cadastro não precisa ser repetido a cada leitura. O histórico cresce sempre e precisa ser consultado por período. Essa separação também facilita a rastreabilidade pedida no desafio.

### 4.2 Organização e consulta dos registros: estruturas de dados, busca e ordenação

Cada ativo pode ser representado como um **registro** (um dicionário com seus atributos). O conjunto de ativos fica em uma **lista de registros**. Para consultas rápidas por identificador, usamos também um **dicionário** (hash) que aponta para cada registro.

| Estrutura | Uso no CMA | Justificativa |
|---|---|---|
| Registro (dicionário) | Um ativo com seus atributos | Os campos são acessados pelo nome |
| Lista de registros | Conjunto de ativos, leituras, alarmes e OS | Simples e permite percorrer todos os itens |
| Dicionário por `id_ativo` | Acesso direto a um ativo | Busca O(1) em média |
| Lista ordenada + busca binária | Consulta por id em grandes volumes | Busca O(log n) |
| Fila ordenada | Fila de prioridade de manutenção | Mostra primeiro o ativo mais urgente |

**Algoritmos de busca e ordenação**

| Necessidade | Algoritmo | Observação |
|---|---|---|
| Listar todos os ativos de um tipo, rodovia ou classe | Busca linear com filtro | Percorre todos os registros; custo O(n) |
| Localizar um ativo pelo id | Busca binária (lista ordenada) ou acesso por dicionário | O(log n) ou O(1) |
| Montar a fila de manutenção e rankings de IS | Ordenação por critério (score ou IS) | O(n log n) no `sorted` do Python |

```python
# Busca linear com filtro (ex.: todos os ativos de um tipo)
def filtrar(ativos, tipo):
    resultado = []
    for a in ativos:
        if a["tipo"] == tipo:
            resultado.append(a)
    return resultado

# Busca binária por id (lista previamente ordenada por id_ativo)
def busca_binaria(ativos_ordenados, id_alvo):
    ini, fim = 0, len(ativos_ordenados) - 1
    while ini <= fim:
        meio = (ini + fim) // 2
        id_meio = ativos_ordenados[meio]["id_ativo"]
        if id_meio == id_alvo:
            return ativos_ordenados[meio]
        if id_meio < id_alvo:
            ini = meio + 1
        else:
            fim = meio - 1
    return None

# Ordenação da fila de prioridade (maior score primeiro)
fila = sorted(diagnosticos, key=lambda d: d["score_prioridade"], reverse=True)
```

### 4.3 Algoritmos, condicionais, repetições e funções para analisar registros e gerar indicadores

Quatro recursos da programação são usados para transformar registros em informação útil:

| Recurso | Papel no CMA |
|---|---|
| **Funções** | Encapsulam cada cálculo (triagem, subíndices, classificação) para reutilizá-lo e testá-lo separadamente |
| **Estruturas condicionais (`if/elif/else`)** | Aplicam as regras de decisão: identificam se o ativo está normal, em atenção ou crítico |
| **Repetições (`for`)** | Percorrem todos os ativos e leituras, acumulando contagens e somas |
| **Algoritmo completo** | Combina os recursos: lê o registro, valida, classifica e gera indicadores |

Exemplo ilustrativo de **triagem preliminar** de situações de atenção, com indicadores agregados. Ele usa regras simples. O cálculo formal do índice de saúde está na seção 4.6.

```python
def situacao(a):
    """Triagem preliminar de um ativo (condicionais)."""
    if a["alarmes_criticos_30d"] >= 3 or a["disp_30d"] < 95:
        return "CRITICA"
    if a["alarmes_criticos_30d"] >= 1 or a["dias_ult_manut"] > a["intervalo_preventiva_dias"]:
        return "ATENCAO"
    return "NORMAL"

def indicadores(ativos):
    """Percorre os registros (repetição) e produz indicadores agregados."""
    contagem = {"NORMAL": 0, "ATENCAO": 0, "CRITICA": 0}
    soma_disp = 0.0
    for a in ativos:
        contagem[situacao(a)] += 1
        soma_disp += a["disp_30d"]
    total = len(ativos)
    fora_do_normal = contagem["ATENCAO"] + contagem["CRITICA"]
    return {
        "contagem_por_situacao": contagem,
        "disponibilidade_media_pct": round(soma_disp / total, 2),
        "pct_ativos_fora_do_normal": round(100 * fora_do_normal / total, 1),
    }
```

Aplicado aos três ativos simulados da seção 4.4, o resultado é: CFTV-014 normal, PMV-007 em atenção e SAT-003 crítico. A disponibilidade média é de **95,77%** e **66,7%** dos ativos estão fora da condição normal.

**Indicadores produzidos nesta etapa:** contagem de ativos por situação, disponibilidade média, percentual de ativos fora do normal, alarmes por ativo e atraso de manutenção.

### 4.4 Aprofundamento — Opção A: estruturação dos dados

**Proposta de organização dos registros**

*Cadastro (dados estáticos)*

| Campo | Descrição |
|---|---|
| `id_ativo` | Identificador único (ex.: `PMV-007`) |
| `tipo` | CFTV, PMV, Callbox, SAT, SCA |
| `concessionaria`, `rodovia`, `km`, `latitude`, `longitude` | Localização |
| `data_instalacao`, `vida_util_anos` | Ciclo de vida |
| `fabricante`, `modelo` | Informação técnica |
| `criticidade` (1–5) | Importância operacional |
| `intervalo_preventiva_dias` | Periodicidade da manutenção preventiva |

*Histórico (dados dinâmicos)*

| Tabela / coleção | Conteúdo |
|---|---|
| `leituras` | `id_ativo`, `timestamp`, `variável`, `valor`, `origem`, `qualidade` |
| `alarmes` | `id_ativo`, `timestamp`, `severidade` (leve/crítico), `descrição`, `tratado` |
| `ordens_servico` | `id_os`, `id_ativo`, `tipo` (corretiva/preventiva/preditiva), `abertura`, `fechamento`, `causa` |
| `diagnosticos` | `id_ativo`, `timestamp`, `IS`, `classe`, `prob_falha`, `score_prioridade`, `ação`, `versão_da_regra` |

**Exemplo de registros simulados**

```json
[
  {"id_ativo": "CFTV-014", "tipo": "CFTV", "rodovia": "Rodovia X", "km": 120.0,
   "lat": -23.50, "lon": -46.80, "criticidade": 3, "vida_util_anos": 8,
   "idade_anos": 2.0, "intervalo_preventiva_dias": 180, "dias_ult_manut": 60,
   "disp_30d": 99.8, "alarmes_criticos_30d": 0, "alarmes_leves_30d": 2, "temp_c": 45},
  {"id_ativo": "PMV-007", "tipo": "PMV", "rodovia": "Rodovia X", "km": 87.5,
   "lat": -23.60, "lon": -46.90, "criticidade": 5, "vida_util_anos": 8,
   "idade_anos": 5.0, "intervalo_preventiva_dias": 180, "dias_ult_manut": 230,
   "disp_30d": 96.0, "alarmes_criticos_30d": 2, "alarmes_leves_30d": 6, "temp_c": 58},
  {"id_ativo": "SAT-003", "tipo": "SAT", "rodovia": "Rodovia X", "km": 45.2,
   "lat": -23.70, "lon": -47.00, "criticidade": 4, "vida_util_anos": 8,
   "idade_anos": 7.5, "intervalo_preventiva_dias": 180, "dias_ult_manut": 400,
   "disp_30d": 91.5, "alarmes_criticos_30d": 5, "alarmes_leves_30d": 10, "temp_c": 68}
]
```

*Os dados são simulados e coerentes com o funcionamento dos equipamentos*

**Como os dados serão consultados e atualizados**

- **Consulta:** por `id_ativo` (dicionário ou busca binária), por filtros (tipo, rodovia, classe) com busca linear e por intervalo de tempo nas leituras. O resultado é ordenado conforme a necessidade (ex.: por score).
- **Atualização:** novas leituras e alarmes são acrescentados (*append-only*). O cadastro é alterado por *upsert*, ou seja, atualiza o registro se ele existir e insere se não existir. Cada diagnóstico é gravado como um novo registro, o que preserva o histórico e a rastreabilidade.

### 4.5 Aprofundamento — Opção B: algoritmo de classificação (fluxograma)

**Variáveis:** disponibilidade, alarmes críticos e leves, temperatura, dias desde a última manutenção, intervalo preventivo, idade, vida útil e criticidade.
**Saída:** `IS`, classe (**Normal / Atenção / Crítica**) e ação.

![Fluxograma do algoritimo de classificação dos ativos](docs/img/fluxograma_classificacao.png)

**Regras de decisão**

| Condição | Classe | Resultado esperado |
|---|---|---|
| IS ≥ 70 | Normal | Operação regular |
| 40 ≤ IS < 70 | Atenção | Degradação em curso; intervenção planejada |
| IS < 40 | Crítica | Alto risco de falha |
| Alarme crítico de segurança ativo (ex.: Callbox sem comunicação) | Crítica (exceção) | Atendimento imediato, independentemente do IS |

```python
def classificar(IS, alarme_seguranca=False):
    if alarme_seguranca:
        return "CRITICA"
    if IS >= 70:
        return "NORMAL"
    if IS >= 40:
        return "ATENCAO"
    return "CRITICA"
```

### 4.6 Aprofundamento — Opção C: modelagem de indicadores (índice de saúde)

O **Índice de Saúde (IS)** é uma média ponderada de cinco subíndices. Cada subíndice vai de 0 a 100, em que 100 significa saudável.

**IS = 0,30·S_disp + 0,25·S_alarm + 0,20·S_param + 0,15·S_manut + 0,10·S_idade**

| Subíndice | Variável | Fórmula (limitada a 0–100) | Peso | Justificativa |
|---|---|---|---|---|
| S_disp | Disponibilidade D (%) em 30 dias | `(D − 90) / 10 × 100` | 0,30 | A indisponibilidade impacta diretamente a operação |
| S_alarm | Alarmes críticos (Ac) e leves (Al) em 30 dias | `100 − 8·Ac − 2·Al` | 0,25 | Alarmes críticos pesam mais que os leves |
| S_param | Temperatura T, nominal 40 °C, desvio máximo 30 °C | `100 × (1 − |T − 40| / 30)` | 0,20 | Desvio de parâmetro indica degradação física |
| S_manut | Dias desde a última manutenção (d) e intervalo (P) | `100 × (1 − max(0, d − P) / P)` | 0,15 | Penaliza o atraso da preventiva |
| S_idade | Idade (t) e vida útil (V) | `100 × (1 − t / V)` | 0,10 | Desgaste natural |

*Os pesos e limites são hipóteses de projeto. Mas tentam imitar a realidade*

**Aplicação em 3 equipamentos simulados**

| Equipamento | S_disp | S_alarm | S_param | S_manut | S_idade | **IS** | Classe |
|---|---|---|---|---|---|---|---|
| CFTV-014 | 98,0 | 96,0 | 83,3 | 100,0 | 75,0 | **92,6** | Normal |
| PMV-007 | 60,0 | 72,0 | 40,0 | 72,2 | 37,5 | **58,6** | Atenção |
| SAT-003 | 15,0 | 40,0 | 6,7 | 0,0 | 6,3 | **16,5** | Crítica |

Cálculo detalhado:

- **CFTV-014:** 0,30·98 + 0,25·96 + 0,20·83,3 + 0,15·100 + 0,10·75 = 29,4 + 24,0 + 16,7 + 15,0 + 7,5 = **92,6**.
- **PMV-007:** 0,30·60 + 0,25·72 + 0,20·40 + 0,15·72,2 + 0,10·37,5 = 18,0 + 18,0 + 8,0 + 10,8 + 3,8 = **58,6**.
- **SAT-003:** 0,30·15 + 0,25·40 + 0,20·6,7 + 0,15·0 + 0,10·6,3 = 4,5 + 10,0 + 1,3 + 0 + 0,6 = **16,5**.

---

## 5. Frente 3 — Arquitetura e inteligência de decisão

Nesta frente respondemos primeiro aos três tópicos pedidos no enunciado (seções 5.1 a 5.3). Em seguida apresentamos as três opções de aprofundamento escolhidas (seções 5.4 a 5.6).

### 5.1 Camadas e funcionalidades do CMA

O CMA é organizado em sete camadas. Cada uma recebe o resultado da anterior. O diagrama completo, com os componentes e o fluxo de informações, está na seção 5.6.

| Camada | Funcionalidades principais |
|---|---|
| 1. Aquisição | Receber dados de sensores IoT, SCADA e telemetria, importar histórico de alarmes e ordens de serviço, e aceitar dados simulados |
| 2. Tratamento | Tratar dados ausentes, remover duplicidades e outliers, padronizar unidades e registrar qualidade e origem do dado |
| 3. Armazenamento | Manter cadastro e histórico de cada ativo |
| 4. Modelagem | Aplicar regras de engenharia, análise de séries temporais (regressão) e, nas próximas etapas, detecção de anomalias |
| 5. Diagnóstico | Calcular o índice de saúde (0–100), estimar a probabilidade de falha e identificar a tendência |
| 6. Decisão | Calcular a prioridade (risco × criticidade), recomendar a ação e manter o registro rastreável de cada decisão |
| 7. Apresentação | Exibir o painel operacional e gerencial |

### 5.2 Como combinar condição, risco de falha e criticidade

A recomendação de manutenção nasce da combinação de três informações. O desafio da Motiva destaca que o desafio central não é só coletar dados, mas transformá-los em decisão considerando condição, probabilidade de falha e consequência operacional.

| Dimensão | O que representa | Como é obtida |
|---|---|---|
| **Condição do equipamento** | Quão saudável o ativo está agora | Índice de Saúde (IS, 0–100) |
| **Risco de falha** | Quão provável é que o ativo falhe | Probabilidade de falha (Pf), derivada do IS e da tendência |
| **Criticidade operacional** | Quão grave é a falha para a segurança e a operação | Nota de 1 a 5 do cadastro |

**Lógica de combinação:**
1. O IS é calculado a partir dos dados do ativo.
2. A Pf é estimada a partir do IS.
3. O **score de prioridade** multiplica a Pf pela criticidade.
4. O score é convertido em uma ação: monitorar, inspecionar, programar manutenção ou priorizar atendimento.
5. Regras de exceção cobrem os casos de segurança e de tendência de queda.

**Exemplo qualitativo:** um ativo de baixa criticidade com IS baixo pode ficar atrás, na fila, de um ativo de criticidade 5 com IS médio. Assim, a decisão não depende apenas do alarme. As fórmulas, os limites e os exemplos numéricos estão na seção 5.4.

### 5.3 Apresentação dos resultados aos gestores: painel operacional

O painel integra as três visões exigidas pelo desafio:

1. **Gráfico de tendência com alertas por ativo:** evolução do IS no tempo, com projeção (regressão linear) e marcação das faixas Normal, Atenção e Crítica.
2. **Comparação dos índices de saúde:** gráfico de barras com o IS de todos os ativos, ordenado e colorido por classe.
3. **Mapa georreferenciado:** localização dos ativos, com destaque visual (cor e tamanho) para os críticos.

**Funcionalidades complementares:**
- fila de prioridade (ativo, score, ação, prazo);
- filtros por rodovia, tipo e classe;
- detalhe do ativo (histórico de alarmes, OS e diagnósticos);
- histórico de recomendações, com data e origem do dado.

### 5.4 Aprofundamento — Opção A: regras de diagnóstico e priorização

**Criticidade operacional (C), de 1 a 5**

| C | Critério | Exemplos |
|---|---|---|
| 5 | Afeta diretamente a segurança ou o socorro | Callbox; PMV em trecho com neblina ou alto risco |
| 4 | Afeta fluidez, arrecadação ou dados essenciais da operação | SAT, HS-WIM |
| 3 | Importante, mas com redundância parcial | CFTV com câmeras vizinhas |
| 2 | Apoio operacional | Sensores secundários |
| 1 | Baixo impacto | Equipamentos de suporte |

**Probabilidade de falha (Pf) e score de prioridade**

- `Pf = (100 − IS) / 100` (aproximação inicial, a ser calibrada com o histórico de falhas na Sprint 2).
- `Score = Pf × C × 20`, resultando em uma escala de 0 a 100 (risco × criticidade).

**Matriz de recomendação**

| Score | Ação | Prazo sugerido |
|---|---|---|
| ≥ 60 | **Priorizar atendimento** (OS urgente) | Imediato / 24 h |
| 30 a 59,9 | **Programar manutenção** | Até 7 dias |
| 15 a 29,9 | **Inspecionar** | Até 15 dias |
| < 15 | **Monitorar** | Rotina |

**Regras de exceção:**
1. Alarme de segurança crítico (Callbox sem comunicação, CFTV offline em ponto sem cobertura) leva a priorizar atendimento, independentemente do score.
2. IS < 40 com C ≥ 4 leva a priorizar atendimento.
3. Tendência de queda acentuada (seção 5.5) eleva a ação em um nível.

**Exemplos de aplicação**

| Ativo | IS | Pf | C | Score | Ação |
|---|---|---|---|---|---|
| CFTV-014 | 92,6 | 0,074 | 3 | 4,5 | Monitorar |
| PMV-007 | 58,6 | 0,414 | 5 | 41,4 | Programar manutenção |
| SAT-003 | 16,5 | 0,835 | 4 | 66,8 | Priorizar atendimento |

*Ordem da fila priorizada: SAT-003, PMV-007, CFTV-014.*
A decisão não depende só do alarme: o PMV-007 tem menor IS que o CFTV-014 e criticidade 5, por isso sobe na fila.

### 5.5 Aprofundamento — Opção B: análise de tendências e previsão (regressão linear simples)

A regressão linear simples ajusta uma reta `IS = a + b·t` aos valores do índice ao longo do tempo.
- **Variável independente:** `t` (semana).
- **Variável dependente:** `IS`.
- **Inclinação `b`:** velocidade de degradação, em pontos por semana.
- **R²:** qualidade do ajuste.

**Dados simulados — PMV-007 (8 semanas)**

| Semana (t) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| IS | 82 | 80 | 77 | 75 | 71 | 70 | 66 | 63 |

**Resultados** (mínimos quadrados: `b = Sxy / Sxx`, `a = ȳ − b·x̄`)

- x̄ = 4,5; ȳ = 73; Sxx = 42; Sxy = −114.
- **b = −2,71 pontos/semana**; a = 85,21; **R² ≈ 0,99**.
- Projeção: semana 9 ≈ 60,8; semana 12 ≈ 52,6.
- O IS cruza 40 (limite de crítico) por volta da **semana 16,7**, ou seja, cerca de **8,7 semanas após a última leitura**.

**Uso na decisão:**
- Permite programar a manutenção antes de o ativo chegar ao estado crítico.
- A inclinação negativa acentuada aciona a regra de exceção 3 (seção 5.4).
- A previsão é uma estimativa. Ela assume tendência linear e deve ser reavaliada a cada nova leitura.

### 5.6 Aprofundamento — Opção C: arquitetura da solução

![Arquitetura do Centro Inteligente de Monitoramento de Ativos](docs/img/arquitetura_cma.png)

**Componentes e responsabilidades**

| Camada | Responsabilidade | Entrada → Saída |
|---|---|---|
| Aquisição | Receber dados de sensores, SCADA, alarmes/OS ou simulação | Fontes → dados brutos |
| Tratamento | Tratar ausentes, remover duplicidades e outliers, padronizar unidades, registrar qualidade e origem | Dados brutos → dados confiáveis |
| Armazenamento | Cadastro e histórico por ativo | Dados confiáveis → base consultável |
| Modelagem | Regras de engenharia, regressão e anomalias | Base → indicadores e tendências |
| Diagnóstico | IS (0–100), probabilidade de falha e tendência | Indicadores → diagnóstico |
| Decisão | Score, recomendação e fila priorizada, com registro rastreável | Diagnóstico → ações |
| Painel | Visualização para operação e gestão | Ações → gráficos e mapa |

**Fluxo de informações: como os dados são transformados em recomendações**

1. **Recebidos:** os dados chegam de sensores, sistemas supervisórios, histórico de alarmes e OS, ou de simulação.
2. **Organizados:** o tratamento valida, limpa e padroniza os dados, e eles são gravados no cadastro e no histórico de cada ativo.
3. **Processados:** a modelagem aplica regras de engenharia e a regressão sobre o histórico recente.
4. **Transformados em diagnóstico:** o IS e a probabilidade de falha são calculados, e a tendência é identificada.
5. **Transformados em recomendação:** o score (risco × criticidade) gera a fila priorizada e a ação sugerida.
6. **Registrados e apresentados:** cada decisão é gravada no histórico com data, versão da regra e origem do dado (rastreabilidade) e é exibida no painel.

---

## 6. Dados e indicadores para acompanhar os equipamentos

| Indicador | Definição | Uso |
|---|---|---|
| Índice de Saúde (IS) | Média ponderada dos subíndices (0–100) | Condição geral do ativo |
| Disponibilidade (%) | Tempo operante / tempo total em 30 dias | Continuidade do serviço |
| Alarmes críticos e leves | Contagem em 30 dias | Sinal de degradação |
| Desvio de parâmetro | Diferença entre o valor medido e o nominal | Detecção de anomalia |
| Atraso de manutenção | Dias além do intervalo preventivo | Risco de falha |
| Probabilidade de falha (Pf) | `(100 − IS)/100` (inicial) | Entrada do risco |
| Criticidade (C) | Escala de 1 a 5 | Consequência operacional |
| Score de prioridade | `Pf × C × 20` | Ordenação da fila |
| Tendência (b) | Inclinação da regressão do IS | Velocidade de degradação |

---

## 7. Papel da análise computacional e da Inteligência Artificial

**Análise computacional (núcleo da solução):**
- algoritmos de busca, ordenação e filtragem sobre os registros;
- estruturas condicionais para as regras de classificação;
- repetições para processar todos os ativos em lote;
- funções reutilizáveis para cálculo de subíndices, classificação e priorização;
- modelagem matemática do IS e regressão linear para tendência.

**Inteligência Artificial:**
- **Sprint 1:** regressão linear simples (aprendizado supervisionado básico) para estimar a tendência.
- **Sprint 2 e adiante:** detecção de anomalias (ex.: Isolation Forest) e, se houver dados de falha suficientes, um modelo de probabilidade de falha para substituir a aproximação `Pf = (100 − IS)/100`.

**Princípios:**
- As regras são transparentes e explicáveis: o gestor consegue entender por que um ativo foi priorizado.
- A IA apoia a decisão, mas a decisão final é humana.
- Todo diagnóstico é registrado com versão da regra, para auditoria.

**Uso de IA generativa:** ferramentas de IA foram usadas como apoio para estruturar o raciocínio e análisar os dados. As decisões técnicas (indicadores, pesos, regras, fórmulas...) foram de responsabilidade do autor e as informaçoes aresentadas pela IA foram conferidas e validadas. 

---

## 8. Plano para a Sprint 02

| Etapa | Entrega | Tecnologias |
|---|---|---|
| 1. Gerador de dados/ Coleta de dados reais | Dataset com ativos em estado normal, degradação e crítico, com alarmes, leituras e OS | Python, pandas, numpy |
| 2. Cadastro e histórico | Base estruturada (SQLite) com as tabelas da seção 4.4 | SQLite, SQL |
| 3. Tratamento | Limpeza, normalização e registro de qualidade | Python, pandas |
| 4. Cálculo do IS e classificação | Funções do IS, classes e exceções | Python |
| 5. Tendência e previsão | Regressão linear por ativo e projeção | scikit-learn ou numpy |
| 6. Priorização | Score, matriz de ação e fila ordenada | Python |
| 7. Painel | Tendência, comparativo de IS e mapa | Streamlit, Plotly, Folium |
| 8. Rastreabilidade | Registro de diagnósticos e decisões com data e versão | SQLite |
| 9. Testes e documentação | Validação com os cenários e atualização do README | pytest |

**Sequência:** 1 → 2 → 3 → 4 → 5 → 6 → 8 → 7 → 9.

---

## 9. Justificativa das decisões técnicas

- **Índice ponderado:** simples, explicável e adequado à fase inicial. Modelos de ML exigem dados de falha reais que ainda não temos.
- **Pesos maiores para disponibilidade e alarmes:** refletem o impacto direto na operação.
- **Risco × criticidade:** evita que um alarme isolado defina a prioridade e atende ao ponto central do desafio.
- **Regras de exceção:** garantem que itens de segurança nunca fiquem escondidos por uma média.
- **Regressão linear:** é o método pedido na Frente 3 e é fácil de interpretar. Tem como limite assumir uma tendência linear.
- **Separação entre cadastro e histórico:** evita repetir dados fixos e facilita a rastreabilidade.
- **Dados simulados:** permitidos pelo enunciado, e permitem testar todos os cenários.

---

## 10. Fontes consultadas

[1] Motiva: *Apresentação oficial do Challenge 2026.2* (APRESENTACAO_KICKOFF_MOTIVA_1CCON_AGOSTO_26.pdf).

**Normas e terminologia de manutenção e gestão de ativos**

[3] ABNT. *NBR 5462:1994 — Confiabilidade e mantenabilidade — Terminologia*. Texto em PDF disponível em: https://ufsb.edu.br/propa/images/dinfra/coman/Legisla%C3%A7%C3%B5es/NBR-5462.pdf.

[4] SISMETRO. *NBR 5462: termos e definições de manutenção* (material explicativo, fonte secundária). Disponível em: https://sismetro.com/guia/nbr-5462-termos/. 

[5] ISO. *ISO 55000:2024 — Asset management — Vocabulary, overview and principles*. Disponível em: https://www.iso.org/standard/83053.html. (A edição anterior, ISO 55000:2014, tem o título *Overview, principles and terminology* e corresponde à ABNT NBR ISO 55000:2014.)

**Índice de saúde de ativos e manutenção preditiva**

[6] *Review of Transformer Health Index from the Perspective of Survivability and Condition Assessment*. **Electronics** (MDPI), v. 12, n. 11, art. 2407, 2023. Disponível em: https://www.mdpi.com/2079-9292/12/11/2407. 

[7] *Clarifying the link between data, diagnosis and Asset Health indices*. IET Conference Publication (IEEE Xplore). Disponível em: https://ieeexplore.ieee.org/document/7738664. 

[8] *Predictive maintenance in Industry 4.0: a survey of planning models and machine learning techniques*. **PeerJ Computer Science**, 2024. Disponível em: https://pmc.ncbi.nlm.nih.gov/articles/PMC11157603/. 

[9] *Application-Wise Review of Machine Learning-Based Predictive Maintenance: Trends, Challenges, and Future Directions*. **Applied Sciences** (MDPI), v. 15, n. 9, art. 4898, 2025. Disponível em: https://www.mdpi.com/2076-3417/15/9/4898. 

[10] *Axis Communications AB: Monitoramento de tráfego*. Disponível em: https://www.axis.com/pt-br/insights/topics/traffic-monitoring 

**Regressão linear**

[11] SCIKIT-LEARN. *sklearn.linear_model.LinearRegression* (documentação oficial). Disponível em: https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html. 

[12] SCIKIT-LEARN. *1.1. Linear Models* (User Guide). Disponível em: https://scikit-learn.org/stable/modules/linear_model.html.

**Contexto regulatório de rodovias, ITS, CFTV e PMV**

[13] ANTT. *Resolução nº 6.000, de 1º de dezembro de 2022* — Regulamento das Concessões Rodoviárias. Disponível em: https://anttlegis.antt.gov.br/action/TematicaAction.php?acao=abrirVinculos&cod_menu=8721&cod_modulo=618&cotematica=18141784. 

[14] ANTT. *Resolução nº 2.064, de 5 de junho de 2007* — Sistema de monitoramento de tráfego por CFTV em concessões rodoviárias federais. Disponível em: https://anttlegis.antt.gov.br/action/TematicaAction.php?acao=abrirVinculos&cod_menu=8721&cod_modulo=618&cotematica=18141829. 

[15] ANTT. *Resolução nº 3.576, de 2 de setembro de 2010* — Especificações de ITS, PMV, sensoriamento meteorológico, CFTV e detecção de altura em rodovias concedidas. **Consta como revogada** no ANTTlegis; usada apenas como referência histórica. Disponível em: https://anttlegis.antt.gov.br/action/ActionDatalegis.php?acao=abrirTextoAto&cod_menu=8561&cod_modulo=161&link=S&numeroAto=00003576&orgao=DG%2FANTT%2FMT&seqAto=000&tipo=RES&valorAno=2010. 

---