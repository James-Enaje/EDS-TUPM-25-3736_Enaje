# EDS_3736_Enaje — Turbofan Engine Degradation & RUL Analytics (AIM-01)

**Student:** James Edward L. Enaje (`3736`, `BSECE-1D`)  
**Course:** Computer Programming 1 — Technological University of the Philippines, Manila  
**Topic ID:** `AIM-01` (Pillar 6: AI and Predictive Maintenance, Concept 01)

## Dataset & Unique Filter
- **Source:** NASA C-MAPSS Turbofan Engine Degradation Simulation Dataset (`FD004`: `test_FD004.txt`, `RUL_FD004.txt`) — Saxena et al., PHM'08.
- **License:** NASA Open Data / Public Research Benchmark.
- **Variables & Units:** `unit` (engine ID), `cycle` (operational cycle), `op1` (altitude, kft), `op2` (Mach number), `op3` (throttle resolver angle, %), `s11` (HPC outlet static pressure, psia), `s4` (LPT outlet total temperature, °R), `s3` (HPC outlet total temperature, °R), `s17` (bleed enthalpy), `rul` (Remaining Useful Life, cycles).
- **Unique Filter:** Sea-Level Full-Throttle Operating Regime (`op1 < 5.0 kft` and `op3 == 100.0`), isolating **9,238** observations across **249** engine units from 61,249 raw snapshots.
- **Comparison Groups:** Healthy / Early-Mid Life (`RUL > 50 cycles`, *n* = 7,335) vs. Critical Degradation (`RUL <= 50 cycles`, *n* = 1,903).

## Components Retained from Lab 10 & New Features
- **Retained:** `app.py`, `models.py` (`User`, `Student`), `forms.py` (`RegisterForm`, `LoginForm`), Flask-Login, Flask-WTF CSRF, SQLite + SQLAlchemy, password hashing, shared `base.html`.
- **Added:** Animated Sign In, Sign Up, and Sign Out pages; modular `analysis/pipeline.py` (NumPy `ddof=1` stats, IQR outlier flagging, Pearson correlation); protected `/dashboard` and `/dataset` views; 3 static Matplotlib PNGs; 2 playable HTML5 Canvas animations; protected CSV export routes.

## Setup & Run Instructions
1. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # Windows PowerShell: .\venv\Scripts\activate
   # Linux/macOS: source venv/bin/activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Configure `SECRET_KEY` (see `.env.example`):
   ```bash
   # PowerShell: $env:SECRET_KEY="your-random-secret-key"
   # Bash: export SECRET_KEY="your-random-secret-key"
   ```
4. Launch the application (initializes an empty `instance/app.db` automatically):
   ```bash
   python app.py
   ```
5. Open `http://127.0.0.1:5000/`, register a new account on `/register`, sign in on `/login`, explore `/dashboard` and `/dataset`, click **Refresh Analysis Pipeline** to regenerate outputs, and test **Sign Out**.

## Known Limitations
- Because `test_FD004.txt` trajectories end prior to failure, cycle-level RUL is reconstructed from `RUL_FD004.txt` (`(max_cycle - cycle) + final_rul`).
- Pearson correlation captures linear associations only; non-linear exponential damage acceleration near end-of-life is visualized in Animation 1.
