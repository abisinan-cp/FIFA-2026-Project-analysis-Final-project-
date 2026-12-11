# ⚽ FIFA 2026 Player Performance Dashboard
 
> **Kick-off question:** Who really delivers? Not just who scores most, but who scores most for the minutes they play.
 
`Power BI` · `DAX` · `Data Modelling`
 
![Dashboard preview](dashboard.png)
 
---
 
## 🏟️ The Match in Numbers
 
| 👟 Players | 🏠 Clubs | 🌍 Nationalities | 🏆 Competitions |
|:---:|:---:|:---:|:---:|
| **229** | **47** | **41** | **5** |
 
| ⚽ Goals | 🎯 Assists | ⏱️ Goals per 90 | ⭐ Avg Rating |
|:---:|:---:|:---:|:---:|
| **2,208** | **1,709** | **0.25** | **6.12** |
 
Built on **13,397 player-match records** from the 2025/26 season, covering League, Champions League, World Cup Qualifiers, Domestic Cup and the FIFA World Cup 2026.
 
## 🥇 Golden Boot Race (all competitions)
 
| Rank | Player | Goals |
|:---:|---|:---:|
| 🥇 | Lautaro Martinez | 39 |
| 🥈 | Dusan Vlahovic | 32 |
| 🥉 | Joshua Zirkzee, Marcus Thuram, Richarlison | 31 |
 
📌 **Strikers scored 944 of the 2,208 goals (about 43%).**
 
---
 
## 🧩 The Formation (Data Model)
 
```
        Dim_player        Dim_club        Dim_competition
             \               |                /
              \              |               /
               ─────  Fact_Player_Match  ─────
```
 
A star schema, with DAX measures kept together in a `Key_measure` table.
 
## 🎮 How to Play
 
- **Filter** by position, competition and age
- **Compare** goals and goals per 90 across players and positions
- **Hover** for the player tooltip
- **Rank** players in the matrix with their performance status
 
## 🚦 Player Status
 
| Status | Goals per 90 |
|---|---|
| 🌟 World Class | 0.50 or more |
| 🔁 Regular Contributor | 0.20 to 0.49 |
| 🪑 Bench Option | Below 0.20 |
 
<details>
<summary><b>📐 Peek at the playbook (DAX)</b></summary>
 
```dax
Goals Per 90 = DIVIDE([Total goal], [Total Minutes], 0) * 90
 
Goal Target Variance =
VAR TargetGoalsPer90 = 0.40
RETURN [Goals Per 90] - TargetGoalsPer90
 
Player Goal Rank =
IF(HASONEVALUE(Dim_player[player_name]),
   RANKX(ALL(Dim_player[player_name]), [Total goal], , DESC, Dense))
```
 
</details>
 
## 🚀 Run It Yourself
 
1. Download `FIFA_2026_ABISINAN_CP.pbix`
2. Open it in Power BI Desktop
 
---
 
## 👨‍💻 Manager of this Squad
 
**Abisinan Cp**, aspiring Data Analyst
[LinkedIn](https://www.linkedin.com/in/abisinan-cp) · [GitHub](https://github.com/abisinan-cp) · abisinan.cp@gmail.com
 
