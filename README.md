# Taylor Swift Music Analysis (DSA2101 Project)

**Research Question:**  
*What are the key song characteristics that influence the reception of Taylor Swift’s albums as measured by Metacritic and user scores?*

---

## 🎶 Project Overview
Taylor Swift, Spotify’s 5th most-streamed artist, has a diverse discography spanning country, pop, and indie folk. Album reception is influenced not only by **musical composition** but also by **strategic factors** such as collaborations, bonus tracks, and promotional singles.  

By analysing **song-level features** (e.g., acousticness, valence, tempo) alongside **album-level reception data** (Metacritic critic scores and user ratings), we uncover how artistry and commercial strategy shape both critical acclaim and fan approval.  

---

## 📂 Dataset
We combined two datasets:
- **`taylor_all_songs`**: Song-level data including Spotify audio features (valence, acousticness, tempo, etc.), bonus tracks, singles, and featured artists.  
- **`taylor_albums`**: Album-level data including Metacritic critic scores and user ratings.  

### 🔧 Data Cleaning
- Removed songs with missing values.  
- Excluded special releases (*Holiday Collection*, *Beautiful Eyes*).  
- Separated featured-artist tracks into a different dataset for comparison.  
- Arranged albums by Metacritic score for easier analysis.  

---

## ⚙️ Methods
- **Exploratory Data Analysis (EDA)** using visualisations (bubble charts, heatmaps, bar plots).  
- **Feature analysis** of acousticness, valence, and collaborations.  
- **Comparisons** between original albums and *Taylor’s Version* re-recordings.  

---

## 📊 Key Findings
- **Emotional Qualities**: Albums with higher acousticness and positive valence (*Folklore*, *Evermore*) scored highly with both critics and fans.  
- **Stylistic Evolution**: Chronological heatmaps showed that more acoustic, introspective albums were better received.  
- **Collaborations**: Featuring other artists (e.g., *Red (Taylor’s Version)*) had the strongest positive impact on both critic and fan scores, more than bonus tracks or promo singles.  
- **Fan vs Critic Divide**: Pop-heavy albums like *1989* scored high with fans but moderately with critics, showing different preferences.  

---

## 🌍 Impact
The analysis shows that:  
- **Critics value** acoustic richness, introspection, and artistic depth.  
- **Fans value** upbeat, pop-oriented tracks but also appreciate authenticity in re-recordings.  
- **Collaborations** provide stylistic diversity and boost reception.  

This reinforces that **artistic authenticity and strategic collaborations** are key drivers of success in modern music reception.  

---

## 👥 Team Contributions
- **Bernard, Sarah, George** → Coding & analysis  
- **Kaveri, Xylia** → Writeup & documentation  

---

✍️ Project by **Bernardino Realino Aryo Lintang, Sarah, George, Kaveri, and Xylia**  
for **DSA2101: Data Science in Practice**
