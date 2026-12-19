<div align="center">

<!-- Waving Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a1a3c,100:1b3270&height=210&section=header&text=Ahmed%20Salama&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=Interactive%203D%20Layered%20Portfolio%20%7C%20Data%20Engineer&descSize=18&descColor=dbe5f7&descAlignY=62&animation=fadeIn" width="100%" alt="Ahmed Salama Portfolio Banner"/>

<!-- Animated Typing SVG -->
<a href="https://ahmedsalama13.github.io/portfolio/">
  <img src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&weight=500&size=20&duration=2800&pause=1000&color=4E8CFF&center=true&vCenter=true&width=640&lines=Five+Stacked+Paper+Sheets+%E2%80%A2+Exploded+3D+View;Drag+to+Turn+%E2%80%A2+Scroll+to+Pull+Apart+%E2%80%A2+Hover+to+Glow;Bilingual+EN+(LTR)+%26+AR+(RTL)+%E2%80%A2+Dark+%26+Light+Mode;Single+HTML+File+%E2%80%A2+Zero+Dependencies" alt="Typing animation" />
</a>

<br/>

<!-- Status & Action Badges -->
<p>
  <a href="https://ahmedsalama13.github.io/portfolio/" target="_blank">
    <img src="https://img.shields.io/badge/LIVE_DEMO-e2482b?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/Status-Available_for_Freelance-2fb26a?style=for-the-badge" alt="Available for Freelance" />
  <img src="https://img.shields.io/badge/Language-EN_%7C_AR_(RTL)-0f2350?style=for-the-badge" alt="Bilingual EN AR" />
  <img src="https://img.shields.io/badge/Dependencies-None-1c2330?style=for-the-badge" alt="No Dependencies" />
</p>

<!-- Quick Nav -->
<p>
  <a href="#-features">✨ Features</a> •
  <a href="#-the-5-sheet-stack">🗂️ 5-Sheet Stack</a> •
  <a href="#-tech-stack--skills">🛠️ Tech Stack</a> •
  <a href="#-github-stats--streak">📊 Stats</a> •
  <a href="#-featured-projects">🚀 Projects</a> •
  <a href="#-controls-cheat-sheet">🎮 Controls</a> •
  <a href="#-deploy-on-github-pages">📦 Deploy</a> •
  <a href="#-connect-with-me">📬 Contact</a>
</p>

</div>

---

## 🌟 About The Project

A single-file, interactive personal portfolio designed as **five stacked paper sheets on a drafting table** — also known as an *exploded-view* or *layered 3D portfolio*. Drag to orbit the stack, pull the sheets apart with your mouse wheel, toggle between **dark/light themes** and **English/Arabic (RTL)**, and open any sheet to explore **Ahmed Salama's** profile, skills, projects, experience, and contact details.

> 💡 **Built with zero frameworks, zero bundlers, and zero build steps** — everything lives inside one self-contained `index.html`.


<details>
<summary><b>📸 Preview & Screenshots</b></summary>
<br/>

| 🌙 Dark Mode | ☀️ Light Mode |
| :---: | :---: |
| ![Dark Mode](./screenshots/dark.jpeg) | ![Light Mode](./screenshots/light.jpeg) |

<p align="center">
  <b>📱 Mobile View</b><br/>
  <img src="./screenshots/mobile.jpeg" width="320" alt="Mobile View" />
</p>

</details>

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| 🧊 **3D Exploded Stack** | Pure CSS 3D transforms (`perspective`, `preserve-3d`, `rotateX`, `rotateZ`, `translateZ`) with procedural SVG contour lines on each sheet |
| ✨ **Crystal LED Hover Glow** | Pointer-tracking radial glow on sheets and side cards; hovering any sheet lifts the layers above it to reveal it in full |
| 🌍 **Instant Bilingual UI** | Seamless switch between **English (LTR)** and **Arabic (RTL)** with mirrored contour artwork & `IBM Plex Sans Arabic` typography |
| 🌗 **Dark & Light Drafting Table** | Switch between a dark blue drafting table and a sunlit pale blue daylight table — saved automatically in `localStorage` |
| 📋 **One-Click Copy** | Clipboard API copy buttons for Email, Phone, and LinkedIn with an automatic text-selection fallback |
| ♿ **Keyboard & Motion Friendly** | Full keyboard navigation (`Arrow` keys, `Space`, `Enter`) and built-in support for `prefers-reduced-motion` |
| 📱 **Fully Responsive** | Sticky two-column desktop stage that adapts cleanly below `900px`, including safe-area inset support |

---

## 🗂️ The 5-Sheet Stack

```mermaid
flowchart TB
    L1["📄 Sheet 1 (Top) — About / نبذة"]
    L2["🛠️ Sheet 2 — Skills / المهارات"]
    L3["🚀 Sheet 3 — Projects / المشاريع"]
    L4["💼 Sheet 4 — Experience / الخبرات"]
    L5["📬 Sheet 5 (Bottom) — Contact / التواصل"]

    L1 --> L2 --> L3 --> L4 --> L5

    style L1 fill:#f6f5f1,stroke:#1c2330,color:#1c2330,stroke-width:1.5px
    style L2 fill:#e9eef7,stroke:#1c2330,color:#1c2330,stroke-width:1.5px
    style L3 fill:#f1ede3,stroke:#1c2330,color:#1c2330,stroke-width:1.5px
    style L4 fill:#dfe8f2,stroke:#1c2330,color:#1c2330,stroke-width:1.5px
    style L5 fill:#cfdced,stroke:#1c2330,color:#1c2330,stroke-width:1.5px
```

| # | Sheet | بالعربي | Inside This Sheet |
| :-: | :--- | :--- | :--- |
| **1** | 📄 **About** | نبذة | Intro, location (Beni Suef, Egypt), role, freelance availability & languages |
| **2** | 🛠️ **Skills** | المهارات | Technical tools, Data Engineer focus & BIS background |
| **3** | 🚀 **Projects** | المشاريع | Featured live projects (2026) with direct external links |
| **4** | 💼 **Experience** | الخبرات | Data Engineer at M S (`2024–2026`) & Sales/Marketing (`2023–2026`) |
| **5** | 📬 **Contact** | التواصل | Copyable Email, Phone, LinkedIn + direct WhatsApp & LinkedIn CTAs |

### 🎨 Design Palette

<p>
  <img src="https://img.shields.io/badge/Table_Dark-%230a1a3c-0a1a3c?style=flat-square" alt="Dark Table"/>
  <img src="https://img.shields.io/badge/Table_Light-%23dbe6f5-dbe6f5?style=flat-square" alt="Light Table"/>
  <img src="https://img.shields.io/badge/Accent-%23e2482b-e2482b?style=flat-square" alt="Accent Red"/>
  <img src="https://img.shields.io/badge/Sheet_1-%23f6f5f1-f6f5f1?style=flat-square" alt="Sheet 1"/>
  <img src="https://img.shields.io/badge/Sheet_2-%23e9eef7-e9eef7?style=flat-square" alt="Sheet 2"/>
  <img src="https://img.shields.io/badge/Sheet_3-%23f1ede3-f1ede3?style=flat-square" alt="Sheet 3"/>
  <img src="https://img.shields.io/badge/Sheet_4-%23dfe8f2-dfe8f2?style=flat-square" alt="Sheet 4"/>
  <img src="https://img.shields.io/badge/Sheet_5-%23cfdced-cfdced?style=flat-square" alt="Sheet 5"/>
</p>

> **Fonts:** `IBM Plex Sans` • `IBM Plex Sans Arabic` • `Instrument Serif` • `IBM Plex Mono`

---

## 🛠️ Tech Stack & Skills

<div align="center">

**Built With**

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3_3D-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Google_Fonts-4285F4?style=for-the-badge&logo=googlefonts&logoColor=white" alt="Google Fonts"/>
</p>

**Icon Stickers**

<p>
  <img src="https://skillicons.dev/icons?i=html,css,js,py,aws,azure,github&theme=dark" alt="Tech Icons"/>
</p>

**Data Engineering Skills Highlighted in Portfolio**

<p>
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge" alt="Excel"/>
  <img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge" alt="SQL"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white" alt="dbt"/>
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Airflow"/>
  <img src="https://img.shields.io/badge/AWS_S3-232F3E?style=for-the-badge" alt="AWS S3"/>
  <img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge" alt="Azure"/>
  <img src="https://img.shields.io/badge/AI-6C47FF?style=for-the-badge" alt="AI"/>
</p>

</div>

---

## 🚀 Featured Projects

| Year | Project | Description | Link |
| :-: | :--- | :--- | :-: |
| `2026` | 🗺️ **Data Engineer Roadmap** | A complete learning roadmap for the data engineer path from a BIS background | [View Live ↗](https://ahmedsalama13.github.io/data-engineer-roadmap/) |
| `2026` | 🗂️ **Technical Portfolio** | A professionally built interactive technical portfolio | [View Live ↗](https://ahmedsalama13.github.io/portfolio/) |

### 💼 Experience Highlights

- **Data Engineer — M S (Marketing Company)** (`2024–2026`): Recorded new client details in Excel, summarized records, and scheduled them against targets using **Excel** and **SQL**.
- **Sales & Marketing** (`2023–2026`): Experience across sales, marketing, sales management, and advertising — plus **public speaking** and **persuasion**.

---

## 🎮 Controls Cheat Sheet

| Action | 🖱️ Mouse / Touch | ⌨️ Keyboard |
| :--- | :--- | :--- |
| 🔄 **Rotate stack** | Drag anywhere on the stage | `Arrow Left / Right / Up / Down` |
| 📂 **Pull apart / stack** | Scroll wheel or toggle button | `Space` |
| 📖 **Open / close a sheet** | Click a sheet or side list item | `Tab` + `Enter` |
| 🌍 **Switch EN ↔ AR** | Top-right globe button | `Tab` + `Enter` |
| 🌗 **Switch Dark ↔ Light** | Top-left moon / sun button | `Tab` + `Enter` |

---

## 📦 Deploy on GitHub Pages

```bash
# 1. Clone the repository
git clone [https://github.com/ahmedsalama13/](https://github.com/ahmedsalama13/)<your-repo-name>.git
cd Portfolio

# 2. Open index.html directly in any browser (no build step needed!)
```

To host it live on **GitHub Pages**:
1. Push `index.html` and `README.md` to the `main` branch.
2. Go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch** → select `main` and `/ (root)` → click **Save**.
4. Your site will be live at `https://ahmedsalama13.github.io/<your-repo-name>/` 🎉

<details>
<summary><b>⚙️ Customization & Structure</b></summary>
<br/>

```text
.
├── index.html   # Self-contained HTML, CSS, 3D interaction engine, and EN/AR content
└── README.md    # Project documentation
```

- **Sheet colors:** Edit the `COLORS` array inside `<script>`.
- **Text & translations:** Edit `L.en` and `L.ar` inside `<script>`.
- **Theme palette:** Adjust CSS variables in `:root` (dark) and `html[data-mode="light"]` (light).

</details>

<details>
<summary><b>🇪🇬 نبذة عن المشروع بالعربية</b></summary>
<br/>

بورتفوليو تفاعلي متكامل في ملف واحد (`index.html`)، مصمم على شكل **5 طبقات ورقية ثلاثية الأبعاد** فوق طاولة رسم هندسية. تقدر تسحب الطبقات وتلفها، أو تفكها وتجمعها بعجلة الماوس أو بالزر، وتبدّل فورًا بين **العربية (RTL)** و**الإنجليزية (LTR)** وبين **الوضع الداكن والفاتح** مع حفظ اختيارك تلقائيًا. يعرض نبذة عن أحمد سلامة، المهارات التقنية، المشاريع، الخبرات، ووسائل التواصل مع أزرار نسخ بضغطة واحدة.

</details>

---

## 📊 GitHub Stats & Streak

<div align="center">

<p>
  <img height="175" src="https://github-readme-stats.vercel.app/api?username=ahmedsalama13&show_icons=true&include_all_commits=true&bg_color=0a1a3c&border_color=1b3270&border_radius=12&title_color=4e8cff&icon_color=e2482b&text_color=dbe5f7" alt="Ahmed Salama GitHub Stats" />
  <img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ahmedsalama13&layout=compact&langs_count=8&bg_color=0a1a3c&border_color=1b3270&border_radius=12&title_color=4e8cff&text_color=dbe5f7" alt="Ahmed Salama Top Languages" />
</p>

<p>
  <img src="https://streak-stats.demolab.com?user=ahmedsalama13&background=0A1A3C&border=1B3270&stroke=1B3270&border_radius=12&ring=E2482B&fire=E2482B&currStreakNum=FFFFFF&sideNums=DBE5F7&currStreakLabel=4E8CFF&sideLabels=9DB0D4&dates=9DB0D4&excludeDaysLabel=9DB0D4" alt="Ahmed Salama GitHub Streak" />
</p>

</div>

---


## 📬 Connect With Me

<div align="center">

<p>
  <a href="https://wa.me/201214038782" target="_blank">
    <img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"/>
  </a>
  <a href="https://www.linkedin.com/in/ahmed-salama-604374453" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/>
  </a>
  <a href="mailto:engineer7737@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

<br/>

⭐ **If you liked the 3D paper-stack design, consider giving this repo a star!**

<!-- Waving Footer Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1b3270,100:0a1a3c&height=110&section=footer" width="100%" alt="Footer Wave"/>

</div>
