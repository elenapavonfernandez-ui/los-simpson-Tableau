# 📺 The Simpsons: Anatomy of a Hit Show

### Collaborative Data Analytics project | Adalab

<img width="1837" height="725" alt="The Simpsons Data Project Header" src="https://github.com/user-attachments/assets/9331f0b5-f2fa-4436-8434-0500aff21187" />

**🧠 Project overview**
*The Simpsons* is an end-to-end data analysis and visualization project about one of the most iconic and long-running TV shows in history. The goal is to explore and understand this cultural phenomenon through a complete data workflow: **Acquisition → EDA → Visualization**.

We turned public Kaggle datasets and AI-assisted data collection into an **interactive analytics environment in Tableau**, allowing dynamic exploration of more than 35 years of TV history.

---

## 👥 Team and collaboration

This project was developed jointly by a team of 5 analysts. **Note:** although the repository is shared, each team member has the project linked and customized in their own professional profile:

* **ARIANA CALDEIRA** | https://github.com/ariana-caldeira
* **ELENA PAVÓN** | https://github.com/elenapavonfernandez-ui
* **MARÍA GÓMEZ** | https://github.com/mariagmzm
* **MICAELA LAFRATTA** | https://github.com/micaelalafratta
* **NIEVES PÉREZ** | https://github.com/NievesPerez-Data

---

## 🎯 Analysis goals

* **Explore** relevant data about The Simpsons from multiple angles.
* **Identify** key patterns and trends across the show.
* **Analyze** demographic, geographic and cultural information.
* **Visualize** results through high-impact Tableau dashboards.
* **Build** a robust, scalable data pipeline.

---

## 📊 Analysis structure (presentation order)

1. **📈 Audience, ratings and awards:** commercial success and critical acclaim.
2. **🎤 Guest stars:** the media impact of celebrities and cultural sectors.
3. **📜 Scripts and characters:** narrative DNA and how dialogue evolved.
4. **🌍 The Springfield Atlas:** geolocation and the show's global reach.
5. **🔮 The Springfield Oracle (predictions):** quantifying the "Simpsons predicted it" link between fiction and reality.
6. **🚀 Next steps:** scalability proposals and future iterations.

---

## 🏗️ Repository structure

The repository is organized in two main blocks:

### 📁 Proceso_EDA

Exploratory analysis split into thematic folders, each with its own detailed README:

* `demografia_simpson/`: character demographics.
* `geografia_simpson/`: locations, places and geographic references.
* `invitados_simpson/`: guest stars and special appearances.
* `predicciones_simpson/`: the "prophecies" attributed to the show.
* `premios_simpson/`: awards and recognition.
* `src/`: helper functions and scripts.

> **🗂️ Inside each folder:**
> * `files_rawdata/`: original raw data (Kaggle / AI).
> * `files_cleandata/`: clean, normalized data.
> * `notebooks_eda_cleaning/`: technical process in Jupyter Notebooks.
> * `images/`: visuals generated during the EDA.

### 📁 Tableau

Final phase, focused on visualizing the results:

* `images/`: dashboard screenshots and visual assets.
* **`The Simpsons análisis éxito.twbx`**: optimized Tableau workbook.
* **Technical note:** we designed a **star schema** from the clean Python outputs to keep Tableau fast and responsive.

---

## 🎨 The Tableau dashboard

🔗 **Dashboard:** https://public.tableau.com/shared/JDK88NZ53?:display_count=n&:origin=viz_share_link

The Tableau implementation supports dynamic navigation through cross-filters, interactive maps and data storytelling, making the EDA findings accessible to any user.

---

## 🛠️ Tech stack

* **Language:** Python (Pandas, NumPy)
* **Visualization libraries:** Seaborn, Matplotlib
* **BI & visualization:** **Tableau Desktop / Tableau Public**
* **Sources:** Kaggle & AI-assisted data collection

---

## 🚀 How to explore the project

1. Start with the **Proceso_EDA** folder to understand the data preparation.
2. Dive into the **thematic folders** for specific areas.
3. Read the **internal READMEs** for the technical methodology.
4. Finish with the **Tableau dashboard**, where the main findings come together.

---

**✨ Conclusion**
This project shows a professional Data Analytics workflow, from raw data acquisition to communicating strategic insights. *The Simpsons* is the perfect case study for how data helps us understand a global cultural phenomenon.
