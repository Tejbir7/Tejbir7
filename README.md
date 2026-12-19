<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:2563eb&height=130&section=header&text=Tejbir%20Singh&fontColor=ffffff&fontSize=40&fontAlignY=38&desc=Software%20Developer%20%C2%B7%20C%2B%2B%20%C2%B7%20DSA%20%C2%B7%20Backend%20Systems&descAlignY=62&descSize=17" width="100%" alt="Tejbir Singh - Software Developer" />
</p>

<p align="center">
  <strong>C++ & Data Structures · Backend Engineering with Flask, MySQL & Docker</strong><br/>
  B.Tech @ NIT Jalandhar · Class of 2028
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/tejbirsingh7"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:tejbirs.ic.24@nitj.ac.in"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://codolio.com/profile/tejbir7"><img src="https://img.shields.io/badge/Codolio-111827?style=for-the-badge" alt="Codolio" /></a>
  <a href="https://leetcode.com/u/TejbirSingh7/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
</p>

<p align="center">
  <a href="#about-me">About</a> ·
  <a href="#featured-projects">Projects</a> ·
  <a href="#problem-solving">Problem Solving</a> ·
  <a href="#tech-stack">Tech Stack</a> ·
  <a href="#lets-connect">Contact</a>
</p>

---

## About Me

I'm a software developer in training who solves problems in **C++**, thinks in **data structures and algorithms**, and builds **backend systems** that are tested, containerized, and deployed with CI. I study Instrumentation & Control Engineering at **NIT Jalandhar**, and I'm now focused on software engineering roles.

- **450+ DSA problems** solved across LeetCode and other platforms
- **Modern C++**: OOP, design patterns, CMake, GoogleTest, GitHub Actions
- **Backend**: Flask, SQLAlchemy, MySQL, REST APIs, role-based access, Docker Compose, automated testing
- **Industry exposure**: interned at **POWERGRID NR-II (Amritsar)**, where I built a defect management system for substation maintenance
- **Beyond code**: NCC Volunteer Cadet, Spice Society management team, college football and marathons

---

## Featured Projects

### [PowerGrid Defect Priority Management System](https://github.com/Tejbir7/powergrid-defect-priority-management-system)

![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![APScheduler](https://img.shields.io/badge/APScheduler-2563eb?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

Multi-tenant defect tracking platform for substation maintenance, built during my POWERGRID internship to replace logbooks and spreadsheets.

- Per-sector workspaces with region → substation → bay → equipment hierarchies
- 4-level RBAC (Head, Manager, Engineer, Viewer)
- Defect lifecycle (Open → In Progress → Resolved), 4 priority levels, engineer assignment, and a transactional audit log of every status change
- Dashboard with open, overdue, and resolved-today counts plus priority/status breakdowns
- Security: bcrypt hashing, CSRF protection, OTP password reset via time-limited Fernet tokens
- Automated daily/weekly/monthly reminder emails (APScheduler)
- Deployed with Docker Compose (`nginx` + `gunicorn` + `MySQL 8`), covered by a `pytest` suite

### [Relative Grade Analyzer](https://github.com/Tejbir7/RelativeGradeAnalyzer)

![C++](https://img.shields.io/badge/Modern%20C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![GoogleTest](https://img.shields.io/badge/GoogleTest-4285F4?style=flat-square&logo=google&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![OpenXLSX](https://img.shields.io/badge/OpenXLSX-217346?style=flat-square&logo=microsoftexcel&logoColor=white)

Modular grading engine using the **Strategy pattern**, so new grading policies (Linear, Bell Curve) plug in without touching core logic.

- Grading, statistics, and reporting split into independent, unit-testable modules
- CI builds and tests on every push via GitHub Actions + GoogleTest
- Reproducible Excel import/export with OpenXLSX

### [Quarter-Car ABS Control & Simulation](https://github.com/Tejbir7/AntiLockBrakingSystem_mcs)

![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square&logo=mathworks&logoColor=white)
![Simulink](https://img.shields.io/badge/Simulink-0076A8?style=flat-square)
![Control Systems](https://img.shields.io/badge/Control%20Systems-111827?style=flat-square)

Nonlinear quarter-car Anti-Lock Braking System simulation comparing LQR, pole placement, a hybrid Luenberger + accelerometer observer, and an industry-style hysteresis relay ABS across dry, wet, and perturbed road scenarios.

---

## Problem Solving

<p align="center">
  <a href="https://leetcode.com/u/TejbirSingh7/">
    <img src="https://leetcard.jacoblin.cool/TejbirSingh7?theme=dark&font=Karla&ext=heatmap" alt="LeetCode stats" />
  </a>
</p>

**450+ problems** solved across LeetCode and other platforms, primarily in **C++**. All coding profiles in one place: [Codolio](https://codolio.com/profile/tejbir7) · [LeetCode](https://leetcode.com/u/TejbirSingh7/)

---

## Tech Stack

| Area | Tools |
|---|---|
| **Languages** | C++ · Java · Python · C · SQL · Assembly (8085) |
| **Core CS** | DSA · OOP · DBMS · Computer Networks |
| **Backend & Web** | Flask · SQLAlchemy · REST API fundamentals |
| **Databases** | MySQL · SQLite |
| **DevOps & Testing** | Docker · GitHub Actions · pytest · GoogleTest · CMake · Git |
| **Also** | MATLAB · Simulink |

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,c,java,py,mysql,sqlite,flask,docker,nginx,cmake,git,github,githubactions,linux,matlab,vscode" alt="Tech stack icons" />
</p>

---

## GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Tejbir7&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Tejbir7&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>

---

## Let's Connect

I'm looking for **SDE internship and full-time opportunities** in backend and C++ software development. Reach me at [tejbirs.ic.24@nitj.ac.in](mailto:tejbirs.ic.24@nitj.ac.in) or on [LinkedIn](https://www.linkedin.com/in/tejbirsingh7).

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,100:0f172a&height=80&section=footer" width="100%" alt="Footer" />
</p>
