<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DOC Work Assignment Modernization | Operations Briefing</title>
  <style>
    :root {
      --navy: #071526;
      --navy-2: #0d2238;
      --gold: #b9975b;
      --light: #f4f6f8;
      --text: #1f2937;
      --muted: #5f6b7a;
      --white: #ffffff;
    }
    * { margin: 0; padding: 0; box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      font-family: Georgia, "Times New Roman", serif;
      background: var(--white);
      color: var(--text);
      line-height: 1.6;
    }
    nav {
      position: sticky;
      top: 0;
      width: 100%;
      background: rgba(7, 21, 38, 0.96);
      color: white;
      z-index: 100;
      padding: 18px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      backdrop-filter: blur(8px);
    }
    nav .brand {
      font-weight: 700;
      letter-spacing: 1px;
      color: var(--gold);
    }
    nav .nav-links {
      display: flex;
      gap: 24px;
    }
    nav a {
      color: white;
      text-decoration: none;
      font-size: 0.9rem;
      font-family: Arial, sans-serif;
    }
    nav a:hover { color: var(--gold); }
    .hero {
      min-height: 100vh;
      background: linear-gradient(135deg, var(--navy), var(--navy-2));
      color: white;
      display: flex;
      align-items: center;
      padding: 80px 8%;
    }
    .hero-content { max-width: 1000px; }
    .kicker,
    .section-label {
      color: var(--gold);
      text-transform: uppercase;
      letter-spacing: 2px;
      font-size: 0.78rem;
      font-weight: 700;
      margin-bottom: 16px;
      font-family: Arial, sans-serif;
    }
    .hero h1 {
      font-size: clamp(3rem, 7vw, 5rem);
      line-height: 1.05;
      margin-bottom: 30px;
    }
    .hero p {
      max-width: 850px;
      font-size: 1.35rem;
      color: #d8dee9;
    }
    .hero .quote {
      margin-top: 42px;
      padding-left: 24px;
      border-left: 5px solid var(--gold);
      font-size: 1.6rem;
      color: white;
    }
    .section {
      padding: 90px 8%;
      background: white;
      scroll-margin-top: 80px;
    }
    .section.light { background: var(--light); }
    .section.dark {
      background: var(--navy);
      color: white;
    }
    .section h2 {
      font-size: 2.5rem;
      color: var(--navy);
      margin-bottom: 20px;
      line-height: 1.15;
    }
    .section.dark h2 { color: white; }
    .section-intro {
      max-width: 900px;
      font-size: 1.15rem;
      color: var(--muted);
      margin-bottom: 38px;
    }
    .large-statement {
      font-size: 1.9rem;
      max-width: 950px;
      line-height: 1.45;
      margin: 30px 0 42px;
      color: white;
    }
    .card-grid {
      display: grid;
      gap: 24px;
      margin-top: 36px;
    }
    .card-grid.two { grid-template-columns: repeat(2, 1fr); }
    .card-grid.three { grid-template-columns: repeat(3, 1fr); }
    .card-grid.four { grid-template-columns: repeat(4, 1fr); }
    .card,
    .rasi-card {
      background: white;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 14px 30px rgba(0,0,0,0.06);
    }
    .dark-card {
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(255,255,255,0.1);
      padding: 32px;
      border-radius: 10px;
    }
    .card h3,
    .dark-card h3,
    .rasi-card h3 {
      color: var(--navy);
      margin-bottom: 12px;
      font-size: 1.35rem;
    }
    .dark-card h3 { color: var(--gold); }
    .card p,
    .rasi-card p { color: var(--muted); }
    .dark-card p { color: #e5e7eb; }
    .diagram-block {
      background: #f8f9fb;
      border-left: 6px solid var(--navy);
      padding: 30px;
      margin: 35px 0;
      font-family: monospace;
      font-size: 0.95rem;
      white-space: pre;
      overflow-x: auto;
      line-height: 1.4;
      color: var(--navy);
    }
    .rasi-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 22px;
      margin: 38px 0;
    }
    .rasi-card span {
      display: block;
      font-size: 2.4rem;
      font-weight: 900;
      color: var(--gold);
      margin-bottom: 10px;
    }
    .rasi-note {
      background: #fffaf0;
      border-left: 6px solid var(--gold);
      padding: 22px;
      margin: 25px 0;
      font-weight: 700;
      color: var(--navy);
    }
    .closing {
      min-height: 70vh;
      background: linear-gradient(135deg, var(--navy), #020814);
      color: white;
      display: flex;
      align-items: center;
      padding: 90px 8%;
    }
    .closing h2 {
      color: white;
      font-size: clamp(2.8rem, 6vw, 4.5rem);
      max-width: 950px;
      line-height: 1.08;
      margin-bottom: 28px;
    }
    .closing p {
      font-size: 1.35rem;
      color: #d8dee9;
      max-width: 900px;
    }
    footer {
      background: #020814;
      color: #d8dee9;
      padding: 28px 8%;
      font-size: 0.9rem;
      font-family: Arial, sans-serif;
    }
    @media (max-width: 1000px) {
      nav {
        flex-direction: column;
        gap: 14px;
        align-items: flex-start;
      }
      nav .nav-links {
        flex-wrap: wrap;
        gap: 12px;
      }
      .card-grid.two,
      .card-grid.three,
      .card-grid.four,
      .rasi-grid {
        grid-template-columns: 1fr;
      }
      .hero {
        min-height: auto;
        padding: 120px 8% 80px;
      }
      .section h2 { font-size: 2rem; }
    }
    @media (max-width: 700px) {
      .diagram-block {
        font-size: 0.8rem;
        padding: 20px;
      }
    }
  </style>
</head>
<body>
  <nav>
    <div class="brand">DOC Modernization</div>
    <div class="nav-links">
      <a href="#problem">The Problem</a>
      <a href="#bottlenecks">Bottlenecks</a>
      <a href="#tracking">Tracking Priorities</a>
      <a href="#gaps">Field Gaps</a>
      <a href="#rasi">RASI</a>
    </div>
  </nav>
  <section class="hero">
    <div class="hero-content">
      <div class="kicker">Massachusetts Department of Correction</div>
      <h1>Work Assignment Modernization Initiative</h1>
      <p>
        LEAD Program — Iteration II: Standardizing inmate work assignments,
        simplifying daily logging protocols, and improving institutional accountability.
      </p>
      <div class="quote">
        Fixing the operational process before deploying a new system.
      </div>
    </div>
  </section>
  <section id="problem" class="section">
    <div class="section-label">The Operational Problem</div>
    <h2>The Department Has Policy — But Execution Varies</h2>
    <p class="section-intro">
      Work assignment tracking directly impacts facility security rosters,
      accurate inmate payroll, earned good time calculations, and reentry planning.
      The challenge is not policy guidelines — it is standardizing execution
      across different institutional environments.
    </p>
    <div class="card-grid three">
      <div class="card">
        <h3>Rules Are Clear</h3>
        <p>Attendance logging and work assessment responsibilities are outlined in Department operating procedures.</p>
      </div>
      <div class="card">
        <h3>Tracking Varies</h3>
        <p>Facilities utilize different paper sheets, tracking formats, work schedules, and supervisor sign-off procedures.</p>
      </div>
      <div class="card">
        <h3>Delays Interfere</h3>
        <p>Manual entry creates lag, reducing the usefulness of information during real-time housing and security reviews.</p>
      </div>
    </div>
  </section>
  <section id="bottlenecks" class="section light">
    <div class="section-label">Process Bottlenecks</div>
    <h2>Where the Data Flow Slows Down</h2>
    <p class="section-intro">
      Complex screens and repetitive entry requirements slow communication.
      When systems become cumbersome, administrative pressure shifts downstream.
    </p>
    <div class="diagram-block">Cumbersome Interface
        ↓
Frontline Logging Delays
        ↓
Record Backtracking & Verification Calls
        ↓
Roster and Data Mismatches</div>
    <div class="card-grid two">
      <div class="card">
        <h3>Shift Coverage Weak Spots</h3>
        <p>
          Data gaps occur most often during relief rotations, shift coverage,
          and specialized program details where security responsibilities naturally take priority.
        </p>
      </div>
      <div class="card">
        <h3>Scattered Accountability</h3>
        <p>
          Workflows move through housing units, work areas, and administrative offices.
          Errors are often left for downstream staff to identify and correct.
        </p>
      </div>
    </div>
  </section>
  <section id="tracking" class="section">
    <div class="section-label">Tracking Priorities</div>
    <h2>Refining the Practical Fixes</h2>
    <p class="section-intro">
      Before recommending major technology changes, the project should focus on
      what staff need to complete the process correctly, consistently, and quickly.
    </p>
    <div class="card-grid three">
      <div class="card">
        <h3>Step-by-Step Guide</h3>
        <p>
          Develop a simple IMS navigation guide showing the exact path for
          attendance entry, performance rating, reason codes, saving entries,
          and verifying completion.
        </p>
      </div>
      <div class="card">
        <h3>Standard Training</h3>
        <p>
          Build a short training module for officers, supervisors, and Assignment Officers
          so expectations are consistent across facilities and shifts.
        </p>
      </div>
      <div class="card">
        <h3>Tablet Pilot — Future Option</h3>
        <p>
          Tablets may help in specific areas, but should be treated as a future pilot.
          The immediate priority is reducing confusion in the current process before
          adding more devices.
        </p>
      </div>
    </div>
    <div class="rasi-note">
      <strong>Practical Recommendation:</strong>
      Start with a clear guide and training standard. Then test whether mobile or tablet-based
      entry would reduce delay in high-friction areas such as specialty units, evening shifts,
      and relief coverage.
    </div>
  </section>
  <section id="gaps" class="section dark">
    <div class="section-label">Field Realities</div>
    <h2>Practical Gaps & Operational Adjustments</h2>
    <p class="large-statement">
      Direct feedback from Assignment Officers identified operational challenges
      that must be addressed before software modernization can succeed.
    </p>
    <div class="card-grid four">
      <div class="dark-card">
        <h3>Informal Tracking Systems</h3>
        <p>
          Staff rely on spreadsheets and desktop logs to manage daily operations.
          These workarounds show what the future system should make easier.
        </p>
      </div>
      <div class="dark-card">
        <h3>Reentry Planning Impacts</h3>
        <p>
          Delayed attendance records can affect classification reviews,
          program progression, and reentry planning decisions.
        </p>
      </div>
      <div class="dark-card">
        <h3>Manual Correction Burden</h3>
        <p>
          Assignment Officers spend time verifying signatures, correcting records,
          and reconciling missing information to prevent payroll issues.
        </p>
      </div>
      <div class="dark-card">
        <h3>High-Friction Shifts</h3>
        <p>
          Evening shifts include counts, chow movement, visiting, programming,
          and lockdown activity. These windows may require simplified logging
          or batch approval instead of detailed desktop entry.
        </p>
      </div>
    </div>
  </section>
  <section id="rasi" class="section light">
    <div class="section-label">Accountability Matrix</div>
    <h2>Defining Clear Team Roles (RASI)</h2>
    <p class="section-intro">
      To reduce communication gaps, each stage of the work assignment process
      should have clearly defined operational ownership. The RASI framework provides
      a shared language for clarifying responsibilities across facilities.
    </p>
    <div class="rasi-grid">
      <div class="rasi-card">
        <span>R</span>
        <h3>Responsible</h3>
        <p>The position executing the immediate operational task.</p>
      </div>
      <div class="rasi-card">
        <span>A</span>
        <h3>Accountable</h3>
        <p>The position ultimately responsible for task completion and approval.</p>
      </div>
      <div class="rasi-card">
        <span>S</span>
        <h3>Supportive</h3>
        <p>The administrative or supervisory support layer assisting staff during workflow execution.</p>
      </div>
      <div class="rasi-card">
        <span>I</span>
        <h3>Informed</h3>
        <p>Staff or leadership groups notified upon workflow completion or status changes.</p>
      </div>
    </div>
    <div class="rasi-note">
      <strong>Working Draft:</strong>
      The matrix should not be filled out in this presentation. It should be used
      as a discussion tool with Assignment Officers, supervisors, and institutional leadership.
    </div>
    <div class="rasi-note">
      <strong>Example:</strong>
      During a shift change, the work supervisor may confirm attendance,
      the area supervisor may ensure the entry is completed,
      the Assignment Officer may help resolve roster questions,
      and Records or Treasurer staff may be informed once the entry affects payroll or reporting.
    </div>
  </section>
  <section id="conclusion" class="closing">
    <div>
      <div class="section-label">Operational Realignment</div>
      <h2>Process Design Drives Technological Success.</h2>
      <p>
        Deploying a new information management system over a fragmented workflow
        will only automate existing bottlenecks. Effective modernization begins
        by clarifying roles, standardizing workflow expectations, and training staff
        before full system deployment occurs.
      </p>
    </div>
  </section>
  <footer>
    Work Assignment Data Modernization Initiative | LEAD Program |
    Iteration II Portfolio | Massachusetts Department of Correction
  </footer>
</body>
</html>

