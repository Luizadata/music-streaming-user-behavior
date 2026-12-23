# Music Streaming: User Behavior in Springfield vs. Shelbyville

Exploratory analysis of an online music streaming service to check whether listening activity differs between two cities and across weekdays.

*TripleTen Data Analyst program · Sprint 2 project · Python, pandas*

## Business question

Do users in Springfield and Shelbyville listen to music differently depending on the day of the week?

## Data

A log of 65,079 song plays with 7 columns: user ID, track, artist, genre, city, time of play and weekday. The dataset was provided by TripleTen and is not included in this repository; the notebook keeps all outputs so the results can be read without running it.

## What I did

1. **Data overview:** inspected structure and types and spotted style issues in the column names (mixed case, leading spaces, an ambiguous `time` column).
2. **Cleaning:**
   - standardized column names (lowercase, no spaces, `userID` to `user_id`);
   - filled missing values in `track` (1,343), `artist` (7,567) and `genre` (1,198) with `unknown`;
   - removed 3,826 explicit duplicate rows;
   - fixed implicit duplicates in `genre` (`hip`, `hop`, `hip-hop` to `hiphop`) with a reusable function.
3. **Analysis:** grouped plays by city and by weekday, then wrote a `number_tracks(day, city)` function to compare Monday, Wednesday and Friday in each city.

## Results

| Day | Springfield | Shelbyville |
|---|---:|---:|
| Monday | 15,740 | 5,614 |
| Wednesday | 11,056 | 7,003 |
| Friday | 15,945 | 5,895 |
| **Total (all days)** | **42,741** | **18,512** |

- Springfield users played far more songs than Shelbyville users on every day analyzed.
- The weekly pattern is opposite in the two cities: Wednesday is Springfield's quietest day and Shelbyville's busiest.
- The hypothesis that activity differs by city and weekday is supported by the data. A formal statistical test and more context (for example, number of users per city) would be needed for stronger conclusions.

## Skills

Python · pandas (`read_csv`, `info`, `isna`, `duplicated`, `drop_duplicates`, `groupby`) · data cleaning · writing functions · drawing conclusions from data

## Files

- `music_streaming_analysis.ipynb`: full analysis, with outputs (notebook text in Portuguese)

---

### Resumo em português

Análise dos dados de um serviço de streaming de música para verificar se o comportamento dos usuários muda entre as cidades de Springfield e Shelbyville e ao longo da semana. Fiz a limpeza dos dados (nomes de colunas, valores ausentes e duplicados explícitos e implícitos) e comparei o número de músicas tocadas por cidade na segunda, quarta e sexta. Springfield teve muito mais reproduções em todos os dias, e o padrão semanal é oposto nas duas cidades: a quarta-feira é o dia mais fraco em Springfield e o mais forte em Shelbyville.
