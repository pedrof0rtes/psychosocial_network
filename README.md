# Uma análise sobre a estrutura de saúde mental no SUS

Projeto de análise de dados sobre a distribuição territorial dos Centros de Atenção Psicossocial (CAPS) e a disponibilidade de carga horária ambulatorial de profissionais especializados em saúde mental na rede pública brasileira.

**Período analisado:** janeiro de 2017 e outubro de 2026  
**Fonte principal:** Cadastro Nacional de Estabelecimentos de Saúde (CNES), disponibilizado pelo DATASUS.

## Objetivo

Investigar como a estrutura pública de atenção à saúde mental se distribui entre as unidades federativas brasileiras e como essa estrutura mudou entre 2017 e 2026. O projeto examina duas dimensões complementares:

1. Cobertura e distribuição dos CAPS.
2. Disponibilidade de carga horária ambulatorial de psiquiatras e psicólogos especializados, em relação à população.

Também investiga se a expansão da rede de CAPS acompanha o aumento da disponibilidade de profissionais especializados.

## Perguntas de pesquisa

1. Qual é a taxa de CAPS por 100 mil habitantes em cada unidade federativa?
2. Qual é a carga horária ambulatorial especializada por 100 mil habitantes em cada unidade federativa?
3. Como esses indicadores mudaram entre 2017 e 2026?
4. A cobertura de CAPS e a disponibilidade de carga horária especializada apresentam trajetórias semelhantes?

## Dados

Os dados foram obtidos do CNES/DATASUS, considerando os registros de **janeiro de 2017** e **outubro de 2026**. Foram utilizadas cinco tabelas de cada período:

- `tbEstabelecimento`
- `rlEstabSubTipo`
- `tbSubTipo`
- `tbAtividadeProfissional`
- `tbCargaHorariaSus`

As bases selecionadas foram disponibilizadas no Zenodo para facilitar a reprodução da análise:

- [Conjunto de dados do projeto — Zenodo](https://zenodo.org/records/25136284)
- [Arquivos de bases de dados do CNES — DATASUS](https://cnes.datasus.gov.br/pages/downloads/arquivosBaseDados.jsp)
- [Documentação do CNES/SCNES — DATASUS](https://cnes.datasus.gov.br/pages/downloads/documentacao.jsp)

O dicionário de dados e a descrição das variáveis utilizadas estão documentados no notebook.

## Procedimentos

O projeto foi desenvolvido em Python e organizado nas seguintes etapas:

1. **Carregamento e inspeção:** leitura das tabelas, seleção de colunas relevantes e verificação de dimensões, tipos de dados, valores ausentes e duplicidades.
2. **Identificação dos CAPS:** seleção dos estabelecimentos classificados como CAPS e identificação de suas modalidades.
3. **Análise territorial:** organização dos indicadores por unidade federativa e comparação entre os períodos.
4. **Indicadores populacionais:** cálculo da cobertura de CAPS e da carga horária especializada por 100 mil habitantes, utilizando estimativas populacionais do IBGE.
5. **Análise de profissionais:** seleção de vínculos de psiquiatras, psicólogos clínicos, psicólogos hospitalares e neuropsicólogos com atendimento ao SUS.
6. **Análise de associação:** avaliação da relação entre a cobertura de CAPS e a disponibilidade de carga horária especializada por meio das correlações de Pearson e Spearman.
7. **Visualização:** elaboração de gráficos e mapas para examinar distribuições, diferenças regionais e mudanças temporais.

## Decisões metodológicas relevantes

As principais decisões de pré-processamento estão justificadas no notebook:

- **Carga horária:** vínculos com carga horária ambulatorial superior a 60 horas foram excluídos, por poderem representar inconsistências de registro. Os valores não foram truncados ou corrigidos arbitrariamente.
- **Profissionais incluídos:** o indicador considera psiquiatras, psicólogos clínicos, psicólogos hospitalares e neuropsicólogos, conforme os códigos CBO definidos no projeto.
- **Correlação das variações:** os 27 estados são mantidos na análise principal. A influência do Acre e do Amapá é examinada adicionalmente, sem exclusão desses estados do resultado principal.
- **Preservação dos dados:** as tabelas originais são mantidas separadas dos objetos derivados durante as transformações.

## Principais resultados

A análise identificou expansão da cobertura de CAPS e da disponibilidade de carga horária ambulatorial especializada entre 2017 e 2026. Entretanto, os avanços não ocorreram de maneira homogênea entre as unidades federativas.

As correlações entre os indicadores foram positivas e moderadas, sugerindo que estados com maior cobertura de CAPS tendem também a apresentar maior disponibilidade proporcional de carga horária especializada. Ainda assim, a associação não indica equivalência entre as dimensões: a expansão dos serviços não acompanhou necessariamente a ampliação dos recursos humanos em todos os estados.

Os resultados detalhados, gráficos, mapas e respostas às perguntas de pesquisa estão apresentados no notebook.

## Como reproduzir

A forma mais direta de executar o projeto é pelo Google Colab:

[**Abrir o notebook no Google Colab**](https://colab.research.google.com/drive/1XImAeHl_Dr5LciLTn-W24YFkkcGDBzIG?usp=sharing)

1. Abra o notebook no Google Colab.
2. Execute as células em ordem, a partir da seção de importação das bibliotecas.
3. A etapa de carregamento baixa os dez arquivos CSV disponibilizados no Zenodo.
4. Aguarde a conclusão do carregamento e da execução das análises.

### Bibliotecas utilizadas

- pandas
- NumPy
- Matplotlib
- GeoPandas
- Seaborn
- SciPy

O notebook contém o código de carregamento, tratamento, análise e visualização dos dados.

## Limitações

- A comparação contempla apenas dois recortes temporais: janeiro de 2017 e outubro de 2026.
- A análise utiliza as unidades federativas como nível de agregação e, portanto, não descreve desigualdades intrarregionais, como diferenças entre capitais e municípios do interior.
- A carga horária registrada no CNES não corresponde necessariamente ao tempo efetivamente dedicado ao atendimento.
- Os resultados de correlação são associativos e não permitem estabelecer relações causais.

## Referências e documentação

As fontes completas estão listadas na seção **8 — Referências** do notebook. Entre elas estão o CNES/DATASUS, o IBGE, o conjunto de dados disponibilizado no Zenodo e a fonte da malha geográfica utilizada.

---

**Projeto:** Uma análise sobre a estrutura de saúde mental no SUS  
**Autor:** Pedro Fortes de Azevedo Rangel  
**Versão:** 1 — 20 de dezembro de 2026
