# 🦟 Dengue no Brasil (2013–2023): Análise Exploratória de Dados

Análise exploratória de **728.772 registros** mensais de infecções por dengue em
municípios brasileiros, de 2013 a 2023, para entender como os casos se distribuem
entre os estados e ao longo do tempo.

## Perguntas

1. Como a quantidade de infecções varia de um ano para outro?
2. Quais estados concentraram mais infecções em 2023?
3. Existe tendência de aumento dos casos ao longo da década?

## Principais resultados

- **Os casos são muito concentrados:** a média de infecções por estado em um ano
  (12,9 mil) é quase 6 vezes a mediana (2,2 mil). Poucos estados somam a maior
  parte dos casos.
- **São Paulo liderou em 2023**, com **198.774 infecções**, cerca de **32%** das
  618 mil do país, seguido por Minas Gerais e Santa Catarina.
- **O pico da série também é de São Paulo:** 286 mil infecções em 2015.
- **Sul e Sudeste concentraram os casos em 2023**, à frente do Norte e Nordeste.
- **Leve tendência de alta** ao longo da década, com muita variação entre os anos.
- **Qualidade dos dados:** o Espírito Santo registrou milhares de casos por ano até
  2019, caiu para 268 em 2020 e aparece **zerado de 2021 a 2023**. Isso indica dados
  faltando na base, e os totais nacionais desses anos estão subestimados.

![Infecções por estado em 2023](imagens/infeccoes_por_estado_2023.png)

![Distribuição das infecções por ano](imagens/infeccoes_por_ano.png)

## Etapas da análise

1. **Conhecendo a base:** tamanho, tipos de dados, valores nulos e valores únicos.
2. **Preparação:** criação da coluna de ano e agregação por município e por estado.
3. **Estatísticas descritivas:** média, mediana, dispersão e assimetria.
4. **Visualizações:** boxplots por ano, ranking de estados em 2023 e linha de tendência.
5. **Conclusões e próximos passos.**

## Ferramentas

Python · Pandas · NumPy · Matplotlib · Seaborn · Google Colab

## Como executar

1. Coloque a base `Base de Dados Dengue.xlsx` na pasta `dados/`.
2. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

3. Abra o notebook `Dengue_Brasil.ipynb` no Jupyter ou no Google Colab.

## Próximos passos

- Calcular a taxa de infecção por 100 mil habitantes, com dados de população do IBGE.
- Analisar a sazonalidade mensal para identificar os meses de pico.
- Completar os dados do Espírito Santo de 2020 a 2023 com outra fonte, como o DATASUS.

## Autor

**Maycon Albuquerque**, Analista de Dados
[LinkedIn](https://www.linkedin.com/in/mayconalbuquerque/)
