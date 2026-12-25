# Lab KQL — Fundamentos para SOC (Semana 1)

Laboratório de estudos em Kusto Query Language (KQL), linguagem de consulta
do Microsoft Sentinel e do Microsoft Defender, executado no cluster público
de demonstração do Azure Data Explorer (`help` / banco `Samples`, tabela
`StormEvents`), em preparação para a certificação SC-200.

> Ambiente de laboratório com dados públicos de estudo. Nenhum dado de
> empregador ou cliente é usado neste repositório.

## Objetivo

Dominar a sintaxe essencial do KQL — filtrar, projetar, agregar, criar
colunas, montar tabelas, cruzar tabelas com `join` e trabalhar janelas de
tempo — traduzindo cada técnica para o uso em detecção e investigação em SOC.

## O que foi executado

### Dia 1 — Operadores essenciais
- Conhecer a tabela: `count`, `take`, `getschema`
- Filtrar e selecionar: `where`, `project`, `sort by`, `top`
- Agregar: `summarize ... by`, `countif`, `bin()` para séries temporais

### Dia 2 — Join, parse e séries temporais
- Criar colunas com `extend` e categorizar com `case`
- Extrair texto com `extract`
- Reutilizar valores com `let` e `toscalar`
- Cruzar tabelas com `join kind=inner`
- Montar tabela na mão com `datatable`
- Janelas de tempo com `ago(1d)` e datas explícitas com `datetime(...)`

## Consultas

As consultas comentadas estão na pasta [`consultas/`](consultas/), cada uma
com cenário, lógica e leitura do resultado. A consulta de detecção de força
bruta em `SigninLogs` é a tradução do exercício para o Sentinel e será
executada e evidenciada na etapa do workspace de laboratório.

## Evidências

Prints das consultas executadas e dos resultados estão na pasta
[`evidencias/`](evidencias/):

1. `01-summarize.png` — dano por tipo de evento: Tornado lidera o dano total
   (cerca de 1,4 bilhão em 1.238 eventos), enquanto Hail e Thunderstorm Wind
   são os mais frequentes (mais de 12 mil eventos cada) com dano menor:
   frequência não é impacto.
2. `02-teve-feridos.png` — coluna criada com `extend`: 58.589 eventos sem
   feridos e 477 com feridos (cerca de 0,8% do total).
3. `03-datatable.png` — tabela montada com `datatable` e filtro de força
   bruta (`Falhas >= 10 and Sucesso == true`): restam alex e joao.
4. `04-join.png` — self-join por estado e dia: Texas lidera com 2.735
   combinações de eventos no mesmo dia de um evento com mortes.

## Limites honestos desta etapa

- Esta é a etapa de fundamentos (Semana 1), executada em dados públicos de
  demonstração — ainda não é um workspace Microsoft Sentinel com dados reais
  de identidade/endpoint.
- As próximas etapas do plano são: Sentinel no ar, regras de detecção
  mapeadas ao MITRE ATT&CK, Defender for Endpoint em VM de laboratório e
  automação/threat hunting.

## Aprendizados

- A lógica do pipeline ficou clara: a consulta começa numa tabela e cada
  `|` entrega o resultado para o próximo operador — filtrar, enriquecer,
  resumir, decidir.
- Os pontos que exigiram prática foram a sintaxe de montar tabela com
  `datatable`, criar coluna com `extend` e o sentido de `ago(1d)` ("há 1
  dia", últimas 24 horas) — que na tabela de treino de 2007 retorna vazio,
  exigindo datas explícitas com `datetime(...)`.
- Sintaxe se fixa digitando e executando, não só ouvindo ou copiando: cada
  consulta deste repositório foi executada e evidenciada com print.
