# Caracterização do Tráfego de Belo Horizonte

Painel interativo do congestionamento na rede viária classificada de Belo Horizonte, versão 4.1, mantido pela Gerência de Análise de Tráfego (GEANT) da Secretaria Municipal de Mobilidade Urbana (SMMUR). O painel apoia dois usos: a triagem de corredores e segmentos para estudos e levantamentos de campo e a avaliação antes e depois de intervenções na circulação.

| Item | Situação na versão 4.1 |
|---|---|
| Dados do Waze | Exportações mensais da 4smart, de setembro de 2024 a novembro de 2026 |
| Janela de referência | Fevereiro a novembro de 2026 (175 dias úteis letivos; 188 com as férias escolares) |
| Rede analisada | 4.862 segmentos e 1.482 km de vias de ligação regional, arteriais e coletoras; 6.880 combinações de segmento e sentido; 3.657 corredores |
| Equipamentos de fiscalização | 234 radares e detectores com perfil de dias típicos, de fevereiro a novembro de 2026 |
| Última atualização | 21/12/2026 |

## Condições de uso

Este repositório é privado e de uso interno da Prefeitura de Belo Horizonte. O painel traz medidas agregadas por segmento, calculadas a partir de dados do Waze recebidos pela PBH por meio da plataforma 4smart. Os termos de uso do Waze vedam o uso comercial, o repasse de dados gerados pelo serviço sem consentimento escrito, a exibição pública do conteúdo e o uso da marca, e informam que o conteúdo colaborativo pode ser impreciso, incompleto ou desatualizado (WAZE, 2018).

Por isso:

- o repositório não deve ser tornado público nem ter o painel publicado em página aberta (GitHub Pages ou similar);
- exportações da 4smart, episódios, geometrias das filas e contagens dos equipamentos não entram no repositório;
- a divulgação externa de resultados depende de conferência com o acordo de compartilhamento de dados entre a PBH e o Waze;
- a fonte é citada em texto (dados: Waze, via 4smart), sem logotipo.
- o painel é cifrado com senha (AES-256-GCM, chave derivada por PBKDF2-SHA256); a senha é distribuída à equipe fora do repositório e nunca deve ser gravada em arquivo versionado.

## Conteúdo

```
.
├── README.md
├── painel/
│   └── painel_caracterizacao_trafego_bh_v4.1.html
├── rotina_analise_trafego/
│   └── v4.1/
│       ├── README_v4.1.md              documentação técnica da rotina
│       ├── executar_rotina.py          executa as etapas em sequência
│       ├── 20_base_episodios.py ... 29_monta_painel.py
│       ├── 21b_sentidos_circulacao.py
│       ├── 24b_equipamentos.py
│       ├── painel_v4.1_modelo.html     modelo do painel
│       ├── calendario_eventos.csv      feriados, férias escolares, greve e coleta atípica
│       └── hcm_bases.md                bases do Highway Capacity Manual usadas no método
└── manual/
    └── Manual - Painel de Congestionamento v1.2.docx
```

## Como abrir o painel

Baixe `painel/painel_caracterizacao_trafego_bh_v4.1.html` e abra o arquivo em um navegador atualizado (Chrome ou Edge). O painel é cifrado: a página pede a senha, fornecida pela GEANT, e só então decifra e monta o painel no próprio navegador. O arquivo tem cerca de 9 MB e não depende de servidor. A biblioteca de mapas (Leaflet) e os mapas base da Esri são carregados pela internet; sem conexão, os traçados e os gráficos funcionam, mas o mapa base não aparece.

O painel tem três abas:

- **Triagem**: mapa e lista ordenada por medida, período, dias e classe viária, nos níveis de corredor e de segmento, com detalhamento, perfis ao longo do dia e, quando há equipamento de fiscalização associado, o perfil de fluxo dos dias típicos e o diagrama velocidade × fluxo;
- **Antes e depois**: estimativa do efeito de uma intervenção por diferenças em diferenças, com grupo de comparação e intervalo de confiança calibrado (HAUER, 1997);
- **Cobertura e método**: cobertura mensal da exportação, perfil diário da cidade, validação do módulo antes e depois, testes de sensibilidade e texto do método.

O manual explica cada informação, filtro, tabela e gráfico.

## Método em resumo

- **Segmento**: trecho da rede classificada (BELO HORIZONTE, 2019) entre interseções com semáforo veicular, mudanças de classe ou de circulação e bifurcações, analisado por sentido de tráfego (TRANSPORTATION RESEARCH BOARD, 2022). Os sentidos seguem a camada de circulação viária da BHTrans (BELO HORIZONTE, [2026]).
- **Casamento com o mapa**: as filas do Waze são decompostas em arestas e associadas aos trechos de logradouro pela distância, pela direção e pelo nome da via (QUDDUS; OCHIENG; NOLAND, 2007).
- **Tempo**: intervalos de 15 minutos em dias úteis, sem falhas de coleta; pico da manhã das 07:00 às 09:00, entrepico das 09:00 às 17:00 e pico da tarde das 17:00 às 19:00.
- **Medidas**: índice de tempo de viagem (TTI) médio e dos percentis 80 e 95, percentual do tempo com TTI acima de 2,5, percentual do tempo com congestionamento registrado, atraso por km, TTI durante o congestionamento, percentual do tempo com cabeça de fila (DAGANZO, 1997) e velocidade média do período, com intervalos de confiança de 90% por reamostragem de dias.
- **Hipótese de leitura**: fora das filas registradas, o trecho é tratado como livre; o TTI médio é limite inferior e a velocidade média, limite superior (SMMUR, 2026).
- **Grau de confiabilidade**: baixa, média ou alta conforme o percentual dos dias com fila registrada (abaixo de 25%, de 25% a 60%, a partir de 60%).
- **Equipamentos de fiscalização**: contagens de 15 minutos da BHTrans (BHTRANS, 2026), com fluxo por percentis entre os dias típicos e regime congestionado pela velocidade, nos radares, ou pela fila do Waze, nos detectores de semáforo.

O detalhamento de cada regra está em `rotina_analise_trafego/v4.1/README_v4.1.md` e no manual.

## Atualização mensal

### Requisitos

Python 3.10 ou superior e as bibliotecas abaixo. A rotina completa leva de 50 a 70 minutos e usa até 5 GB de memória.

```
pip install pandas numpy pyarrow scipy shapely pyproj geopandas networkx orjson cryptography
```

### Dados de entrada (fora do repositório)

Os dados ficam no drive compartilhado da GEANT:

| Pasta | Conteúdo |
|---|---|
| `15.18.4. Bases\15.18.4.2. Base de Dados - Tráfego Waze` | Exportações da 4smart (`export_AAAA_MM.csv`) |
| `15.18.4. Bases\15.18.4.4. Base SIG` | Camadas da IDE-BHGeo: trecho de logradouro, classificação viária, sinalização semafórica e circulação viária |
| `15.18.1. Projetos\15.18.1.5. Dados de equipamentos de fiscalização` | Cadastro dos equipamentos e contagens agregadas em 15 minutos (`agregado_15min.parquet`, sem placa) |
| `15.18.1. Projetos\15.18.1.1. Dados de Tráfego - Waze\15.18.1.1.1. Análises` | Saídas: painel, base para Power BI e intermediários da rotina |

### Execução

Copie a exportação do mês para a pasta 15.18.4.2, defina a senha do painel na variável de ambiente `PAINEL_SENHA` (no PowerShell: `$env:PAINEL_SENHA = "..."`) e execute, a partir de `rotina_analise_trafego/v4.1`:

```
python executar_rotina.py --geant "G:/Drives compartilhados/15. SUPMOB   SUTEC/15.18. GEANT"
```

A rotina localiza as pastas pelo código do Guia Timesheet, e não pelo nome completo. As pastas também podem ser informadas uma a uma (`--exportacoes`, `--sig`, `--analise`, `--equipamentos`). A opção `--desde N` recomeça a partir da etapa N, e `--sensibilidade` acrescenta as rodadas do teste do limite do TTI.

Casos que pedem atenção:

- exportação substituída: apague `episodios_AAAA_MM.parquet` e `ep_arestas_AAAA_MM.parquet` da pasta `v4.1\base` antes de executar;
- exportação com registros fragmentados (como de 10 a 16/11/2026): acrescente o intervalo ao `calendario_eventos.csv` com o tipo `coleta_atipica` e execute com `--desde 23`;
- mudança de circulação ou troca de camada do SIG: atualize a camada e execute com `--desde 21`; os identificadores dos segmentos mudam, e cada avaliação antes e depois deve usar uma única versão;
- novo mês de contagens dos equipamentos: execute antes o diagnóstico do projeto 15.18.1.5.
- `--desde` exige os intermediários na pasta `v4.1` de saídas; numa máquina nova, rode a rotina completa. Para só remontar o painel (por exemplo, para trocar a senha), use `--desde 29`.

Depois da execução, substitua o painel em `painel/` e registre a atualização no histórico abaixo.

### Etapas

| Etapa | Script | Função |
|---|---|---|
| 20 | `20_base_episodios.py` | Leitura das exportações, episódios, TTI e decomposição das filas em arestas |
| 21b | `21b_sentidos_circulacao.py` | Sentidos permitidos em cada trecho, pela camada de circulação viária |
| 21 | `21_rede_segmentos.py` | Segmentação da rede classificada e corredores |
| 22 | `22_casamento_arestas.py` | Casamento das arestas do Waze com os trechos |
| 23 | `23_cobertura_picos.py` | Calendário, falhas de coleta, regimes de cobertura, janela de referência e picos |
| 24 | `24_ocupacao_segmentos.py` | Ocupação minuto a minuto e velocidade de fluxo livre por segmento e sentido |
| 24b | `24b_equipamentos.py` | Vínculo dos equipamentos de fiscalização aos segmentos e perfis de dias típicos |
| 25 | `25_medidas_triagem.py` | Medidas de triagem por segmento e corredor, com reamostragem de dias |
| 26 | `26_antes_depois.py` | Séries semanais e validação do módulo antes e depois |
| 27 | `27_sensibilidade.py` | Testes de sensibilidade |
| 28 | `28_exporta.py` | Dados do painel e base para Power BI |
| 29 | `29_monta_painel.py` | Montagem do HTML do painel |

## Histórico de versões

| Versão | Data | Principais mudanças |
|---|---|---|
| 1 | set/2026 | Painel de vias críticas com índice composto e trechos de 550 m derivados do Waze |
| 2 | out/2026 | Segmentos da rede oficial por sentido, TTI com fluxo livre por aresta, intervalos de confiança, módulo antes e depois e regimes de cobertura |
| 3 | nov/2026 | Velocidade média do período, sentidos de circulação da BHTrans e dados de outubro de 2026 |
| 4 | 01/12/2026 | Novo nome, dados de novembro de 2026, grau de confiabilidade, pico da manhã em janela fixa de 2 horas, escala de cores do verde ao vermelho escuro e retirada da validação com o GPS dos ônibus |
| 4.1 | 01/12/2026 | Correção de sentidos inexistentes, camada de equipamentos de fiscalização eletrônica e condições de uso dos dados do Waze |
| 4.1 | 15/12/2026 | Contagens dos equipamentos até novembro de 2026, perfil pelas faixas de registro regular e abertura dos equipamentos sem segmento no painel |
| 4.1 | 21/12/2026 | Painel cifrado com senha e localização das pastas pelo código do Guia Timesheet |

O manual v1.2 descreve a regra anterior do perfil dos equipamentos; a regra vigente está em `rotina_analise_trafego/v4.1/README_v4.1.md`.

## Limitações

- O Waze registra apenas filas detectadas a partir dos usuários do aplicativo, e a frequência registrada depende da cobertura da exportação; as medidas de frequência servem para comparar segmentos dentro da janela de referência.
- Sem volumes de tráfego, as medidas são ponderadas pelo tempo e pela extensão, e não por veículo-quilômetro.
- A referência de fluxo livre do Waze é a velocidade máxima medida; os TTI do painel são maiores que os de um estudo pelo HCM.
- A camada de circulação retrata a situação vigente na data do arquivo; 42 km da rede classificada ficaram sem informação de circulação.
- A velocidade dos radares é pontual e a dos detectores de semáforo reflete o ciclo semafórico; as duas indicam o regime de circulação, e não o tempo de viagem.
- O módulo antes e depois detecta apenas efeitos grandes; o efeito mínimo detectável é informado em cada cálculo.

## Responsável

Gerência de Análise de Tráfego (GEANT), Diretoria de Dados, Inovação e Gestão Tecnológica, Secretaria Municipal de Mobilidade Urbana, Prefeitura de Belo Horizonte.

## Referências

BELO HORIZONTE. Lei nº 11.181, de 8 de agosto de 2019. Aprova o Plano Diretor do Município de Belo Horizonte e dá outras providências. Belo Horizonte: Câmara Municipal, 2019.

BELO HORIZONTE. Prefeitura. **IDE-BHGeo**: trecho de logradouro, classificação viária, sinalização semafórica e circulação viária. Belo Horizonte: PBH, [2026]. Disponível em: https://dados.pbh.gov.br. Acesso em: 2 nov. 2026.

BHTRANS. **Dicionário de dados**: contagem classificatória (contagem_raw). Belo Horizonte: Empresa de Transportes e Trânsito de Belo Horizonte, 2026.

DAGANZO, C. F. **Fundamentals of transportation and traffic operations**. Oxford: Pergamon, 1997.

HAUER, E. **Observational before-after studies in road safety**: estimating the effect of highway and traffic engineering measures on road safety. Oxford: Pergamon, 1997.

QUDDUS, M. A.; OCHIENG, W. Y.; NOLAND, R. B. Current map-matching algorithms for transport applications: state-of-the art and future research directions. **Transportation Research Part C: Emerging Technologies**, Oxford, v. 15, n. 5, p. 312-328, 2007.

SMMUR. **Nota técnica**: análise crítica dos dados, da metodologia de coleta e dos painéis de congestionamento baseados em registros do Waze. Belo Horizonte: Secretaria Municipal de Mobilidade Urbana, 2026.

TRANSPORTATION RESEARCH BOARD. **Highway capacity manual**: a guide for multimodal mobility analysis. 7th ed. Washington, DC: The National Academies Press, 2022.

WAZE. **Terms of use**. Tel Aviv: Waze Mobile, 2018. Última modificação em 17 maio 2018. Disponível em: https://www.waze.com/pt-BR/legal/tos. Acesso em: 5 jun. 2019.
