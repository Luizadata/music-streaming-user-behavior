# 🎧 Music Streaming: Do Two Cities Listen Differently?

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/status-completed-2ea44f)

**Does music listening behavior change from one city to another, and from one weekday to another?**

Using 65,079 song plays from an online streaming service, I cleaned the data and compared user activity in two cities, Springfield and Shelbyville, on Monday, Wednesday and Friday.

> **Why it matters:** a streaming service plans releases, playlists and campaigns around when people listen. If the two cities behave differently, one schedule for both will miss part of the audience.

📓 **[View the full notebook](https://nbviewer.org/github/Luizadata/music-streaming-user-behavior/blob/main/music_streaming_analysis.ipynb)** · *TripleTen Data Analyst program, Sprint 2*

---

## ⚡ Results at a glance

- 🏙️ **Springfield is the bigger audience:** 70% of all plays (42,741 vs 18,512).
- 🔁 **The weekly rhythm is opposite:** Wednesday is Springfield's quietest day and Shelbyville's busiest.
- ✅ **The hypothesis is supported:** user activity depends on both the city and the day of the week.

![Songs played by city and weekday](assets/plays_by_city_weekday.svg)

---

## 🗂️ The data

One row per song play. The dataset was provided by TripleTen and is not included in this repository; the notebook keeps every output, so you can read all results without running it.

| Column | What it means |
|---|---|
| `user_id` | Anonymous user identifier |
| `track` | Song title |
| `artist` | Artist name |
| `genre` | Music genre |
| `city` | User's city (Springfield or Shelbyville) |
| `time` | Time of the play (hh:mm:ss) |
| `day` | Day of the week (Monday, Wednesday or Friday) |

---

## 🛠️ How I worked

```mermaid
flowchart LR
    A["📥 Load<br/>65,079 rows"] --> B["🔎 Explore<br/>types and gaps"]
    B --> C["🧹 Clean<br/>names, missing<br/>values, duplicates"]
    C --> D["📊 Analyze<br/>plays by city<br/>and weekday"]
    D --> E["💡 Conclude<br/>test the hypothesis"]
```

1. **Explore:** checked structure and types and found style problems in the column names (mixed case, extra spaces, `userID`).
2. **Clean:**
   - standardized the column names (lowercase, no spaces, `user_id`);
   - filled missing values with `unknown`: `track` (1,343), `artist` (7,567) and `genre` (1,198);
   - removed **3,826 exact duplicate rows**;
   - merged genre spellings that mean the same thing (`hip`, `hop`, `hip-hop` → `hiphop`) with a reusable function.
3. **Analyze:** grouped plays by city and by day, then wrote a `number_tracks(day, city)` function to compare each combination.

---

## 📊 Key findings

| Day | Springfield | Shelbyville |
|---|---:|---:|
| Monday | 15,740 | 5,614 |
| Wednesday | 11,056 | **7,003** (busiest) |
| Friday | **15,945** (busiest) | 5,895 |
| **Total (all days)** | **42,741** | **18,512** |

- **Springfield** has a midweek dip: Wednesday plays are about **31% lower** than on Friday.
- **Shelbyville** does the opposite: Wednesday plays are about **25% higher** than on Monday.
- Springfield plays more songs every day, so comparisons between the cities should use shares or per-user rates, not raw counts.

## 💡 What a streaming team could do with this

- Schedule campaigns and new releases for **Monday and Friday in Springfield**, and **midweek in Shelbyville**.
- Track the weekly pattern **per city** in reports, instead of one combined number that hides the difference.

---

## ⚠️ Limitations

- The data has no number of users per city, so the gap may simply reflect city size.
- Only three weekdays are covered.
- The comparison is descriptive; no statistical test was run.

## 🚀 Next steps

- Normalize plays per active user and per city.
- Test the difference statistically.
- Compare preferred genres by city and time of day.

---

## 📁 Repository structure

```
├── assets/
│   └── plays_by_city_weekday.svg   # chart used in this README
├── music_streaming_analysis.ipynb  # full analysis, with outputs
└── README.md
```

<details>
<summary>🇧🇷 <b>Resumo em português</b></summary>

<br/>

Análise dos dados de um serviço de streaming de música para verificar se o comportamento dos usuários muda entre as cidades de Springfield e Shelbyville e ao longo da semana. Fiz a limpeza dos dados (nomes de colunas, valores ausentes e duplicados explícitos e implícitos) e comparei o número de músicas tocadas por cidade na segunda, quarta e sexta. Springfield responde por 70% das reproduções, e o padrão semanal é oposto nas duas cidades: a quarta-feira é o dia mais fraco em Springfield e o mais forte em Shelbyville. O texto do notebook está em português, com resumo em inglês no final.

</details>

---

👩‍💻 **Luiza Rodrigues** · Data Analyst in training · [LinkedIn](https://www.linkedin.com/in/luiza-rodrigues-14065921b/) · [GitHub profile](https://github.com/Luizadata)
