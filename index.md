---
layout: default
title: Home
---

<!-- HERO + INTERACTIVE DEV/SECURITY TERMINAL -->
<section class="hero-grid">
  <div class="hero-card">
    <div>
      <div class="status-banner">
        <span class="status-dot"></span>
        <span>AVAILABLE FOR BACKEND .NET • CYBERSECURITY • SOFTWARE &amp; AI QA</span>
      </div>
      <h1 class="hero-title">
        Engineering Resilient <span class="gradient-text">.NET Backends</span>, Hardened Security &amp; Automated QA.
      </h1>
      <p class="hero-lead">
        I'm <strong>Ahmed Salah</strong> — a <strong>Computer Science Engineer</strong> &amp; <strong>Backend Software Developer (.NET 8/9, C#, ASP.NET Core, EF Core, SQL Server)</strong> trained at the <strong>National Telecommunication Institute (NTI)</strong> as a <strong>Professional Security Administrator</strong> and certified across the <strong>ISC2 Certified in Cybersecurity (CC)</strong> curriculum, specializing in <strong>SOC Operations</strong>, <strong>Penetration Testing</strong>, and <strong>Software Quality Assurance (QA)</strong>.
      </p>
    </div>

    <div>
      <div class="hero-metrics">
        <div class="metric-item">
          <span class="metric-val">.NET 9</span>
          <span class="metric-lbl">C# &amp; EF Core</span>
        </div>
        <div class="metric-item">
          <span class="metric-val">ISC2 CC</span>
          <span class="metric-lbl">5/5 Domains</span>
        </div>
        <div class="metric-item">
          <span class="metric-val">NTI</span>
          <span class="metric-lbl">Security Admin</span>
        </div>
        <div class="metric-item">
          <span class="metric-val">17+</span>
          <span class="metric-lbl">GitHub Repos</span>
        </div>
      </div>

      <div class="hero-actions">
        <a href="#projects" class="btn-primary">Explore Case Studies →</a>
        <a href="{{ '/assets/Ahmed_Salah_Backend_Security_QA_CV.pdf' | relative_url }}" class="btn-secondary" target="_blank">📄 Download CV (PDF)</a>
        <a href="https://github.com/AhmedSalah-hub" class="btn-secondary" target="_blank" rel="noopener">🐙 GitHub (@AhmedSalah-hub)</a>
        <a href="https://www.linkedin.com/in/ahmedsa21" class="btn-secondary" target="_blank" rel="noopener">💼 LinkedIn</a>
      </div>
    </div>
  </div>

  <!-- Interactive Terminal -->
  <div class="terminal-card">
    <div class="terminal-header">
      <div class="term-dots">
        <span class="term-dot dot-red"></span>
        <span class="term-dot dot-amber"></span>
        <span class="term-dot dot-green"></span>
      </div>
      <span class="term-title">ahmed@sec-dotnet-qa:~ (bash / interactive)</span>
      <span class="term-title">RHEL 9 / .NET 9</span>
    </div>
    <div class="term-chips">
      <button class="term-chip" onclick="runTermCmd('whoami')" type="button">whoami</button>
      <button class="term-chip" onclick="runTermCmd('skills --all')" type="button">skills --all</button>
      <button class="term-chip" onclick="runTermCmd('verify --isc2')" type="button">verify --isc2</button>
      <button class="term-chip" onclick="runTermCmd('audit --repos')" type="button">audit --repos</button>
      <button class="term-chip" onclick="runTermCmd('clear')" type="button">clear</button>
    </div>
    <div class="terminal-body" id="termBody">
      <div class="term-line"><span class="term-prompt">ahmed@sec-dotnet-qa:~$</span> <span class="term-cmd">whoami --profile</span></div>
      <div class="term-line">► <strong>Name:</strong> Ahmed Salah (Alexandria, Egypt)
► <strong>Primary Stack:</strong> Backend .NET Engineer (C#, .NET 8/9, ASP.NET Core Web API/MVC, EF Core 9, SQL Server, SignalR, Hangfire, Clean Architecture)
► <strong>Security Track:</strong> NTI Professional Security Administrator (RHEL RH124) | ISC2 Certified in Cybersecurity (CC) | SOC &amp; Penetration Testing
► <strong>QA &amp; AI Track:</strong> Software QA Engineer, API Contract/Security Testing, Python AST Analysis &amp; LLM Red Teaming</div>
      <div class="term-line"><span class="term-success">✔ Type a command below or click a preset chip above (try: verify --isc2)</span></div>
    </div>
    <form class="terminal-input-row" onsubmit="handleTermSubmit(event)">
      <span class="term-prompt">$</span>
      <input type="text" class="terminal-input" id="termInput" placeholder="Type command: whoami, skills --all, verify --isc2, audit --repos, help..." autocomplete="off">
    </form>
  </div>
</section>

<!-- 3-PILLAR BENTO ARCHITECTURE -->
<div class="section-header" id="pillars">
  <div>
    <span class="section-eyebrow">// 01. Engineering &amp; Security Architecture</span>
    <h2 class="section-title">Triple-Threat Engineering Profile</h2>
  </div>
</div>

<section class="bento-grid">
  <div class="bento-card">
    <div>
      <span class="pillar-icon pillar-dotnet">01 // .NET BACKEND ENGINEERING</span>
      <h3>Scalable .NET 8/9 &amp; SQL Server Architectures</h3>
      <p>Designing high-throughput enterprise backends with strict separation of concerns, Domain-Driven Design (DDD), and relational data integrity.</p>
      <ul class="bento-list">
        <li><strong>C# &amp; .NET 8/9:</strong> ASP.NET Core Web API (RESTful), ASP.NET Core MVC, SignalR real-time hubs, Hangfire background workers.</li>
        <li><strong>Data Layer Mastery:</strong> Entity Framework Core 9, LINQ query optimization, Code-First Migrations, Microsoft SQL Server &amp; T-SQL indexing.</li>
        <li><strong>Clean Architecture:</strong> CQRS, MediatR, FluentValidation, SOLID principles, Repository &amp; Unit of Work patterns.</li>
      </ul>
    </div>
    <div class="project-tags">
      <span class="tech-tag">C#</span>
      <span class="tech-tag">.NET 9</span>
      <span class="tech-tag">ASP.NET Core</span>
      <span class="tech-tag">EF Core 9</span>
      <span class="tech-tag">SQL Server</span>
    </div>
  </div>

  <div class="bento-card">
    <div>
      <span class="pillar-icon pillar-sec">02 // CYBERSECURITY, SOC &amp; PENTESTING</span>
      <h3>NTI Security Admin &amp; ISC2 Cybersecurity</h3>
      <p>Combining offensive Penetration Testing with defensive SOC monitoring and Linux system hardening to build breach-resilient systems.</p>
      <ul class="bento-list">
        <li><strong>NTI Security Administrator:</strong> Red Hat Enterprise Linux (RHEL RH124), Bash/Shell automation, access control, and network defense.</li>
        <li><strong>SOC &amp; Incident Response:</strong> Threat triage, SIEM log analysis, Business Continuity &amp; Disaster Recovery (BCDR), RBAC/JWT hardening.</li>
        <li><strong>Offensive Security &amp; Red Teaming:</strong> Web &amp; API Penetration Testing, OWASP Top 10 auditing, IDOR/BOLA &amp; injection mitigation.</li>
      </ul>
    </div>
    <div class="project-tags">
      <span class="tech-tag">Cyber Security</span>
      <span class="tech-tag">Red Teaming</span>
      <span class="tech-tag">SOC</span>
      <span class="tech-tag">Bash / Linux</span>
      <span class="tech-tag">OWASP Top 10</span>
    </div>
  </div>

  <div class="bento-card">
    <div>
      <span class="pillar-icon pillar-qa">03 // SOFTWARE QA &amp; AI EVALUATION</span>
      <h3>Automated QA, API Verification &amp; AI/LLM Testing</h3>
      <p>Ensuring end-to-end software reliability through contract verification, static AST code auditing, and adversarial AI evaluation.</p>
      <ul class="bento-list">
        <li><strong>Backend &amp; API QA:</strong> Unit, integration, and contract testing with xUnit, Postman, Swagger/OpenAPI, and SQL state verification.</li>
        <li><strong>Security QA &amp; Fuzzing:</strong> Boundary mutation testing, concurrency/race-condition checks, and automated regression harnesses.</li>
        <li><strong>AI/LLM Code Evaluation:</strong> Python &amp; C# benchmark verification, pairwise SxS code review, and bilingual (Arabic/English) localization QA.</li>
      </ul>
    </div>
    <div class="project-tags">
      <span class="tech-tag">Software QA</span>
      <span class="tech-tag">Python</span>
      <span class="tech-tag">JavaScript</span>
      <span class="tech-tag">Docker</span>
      <span class="tech-tag">Git</span>
    </div>
  </div>
</section>

<!-- COMPLETE SKILLS MATRIX -->
<div class="section-header" id="skills">
  <div>
    <span class="section-eyebrow">// 02. Verified Capabilities</span>
    <h2 class="section-title">Full Technical Skills Matrix</h2>
  </div>
  <div class="filter-tabs">
    <button class="filter-btn active" onclick="filterSkills('all', this)" type="button">All Skills (38)</button>
    <button class="filter-btn" onclick="filterSkills('dotnet', this)" type="button">.NET &amp; Backend</button>
    <button class="filter-btn" onclick="filterSkills('security', this)" type="button">Cybersecurity &amp; Linux</button>
    <button class="filter-btn" onclick="filterSkills('qa', this)" type="button">QA, AI &amp; DevOps</button>
    <button class="filter-btn" onclick="filterSkills('lang', this)" type="button">Languages</button>
  </div>
</div>

<section class="skills-matrix-card">
  <div class="skills-cloud" id="skillsCloud">
    <!-- .NET & Backend -->
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>C#</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>.NET 8 / .NET 9</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>ASP.NET Core Web API</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>ASP.NET Core MVC</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>Entity Framework Core 9</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>SQL</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>Microsoft SQL Server (T-SQL)</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>LINQ</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>SignalR</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>Hangfire</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>Clean Architecture</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>CQRS &amp; MediatR</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>SOLID &amp; OOP Design Patterns</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>NoSQL &amp; MongoDB</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>Computer Science</span>
    <span class="skill-pill" data-cat="dotnet"><span class="skill-dot dot-dotnet"></span>Computer Engineering</span>

    <!-- Cybersecurity, SOC & Pentesting -->
    <span class="skill-pill" data-cat="security"><span class="skill-dot dot-sec"></span>Cyber Security</span>
    <span class="skill-pill" data-cat="security"><span class="skill-dot dot-sec"></span>Red Teaming</span>
    <span class="skill-pill" data-cat="security"><span class="skill-dot dot-sec"></span>Penetration Testing (Web &amp; API)</span>
    <span class="skill-pill" data-cat="security"><span class="skill-dot dot-sec"></span>SOC Operations &amp; Incident Response</span>
    <span class="skill-pill" data-cat="security"><span class="skill-dot dot-sec"></span>Network Security</span>
    <span class="skill-pill" data-cat="security"><span class="skill-dot dot-sec"></span>Access Control (RBAC / JWT / OAuth2)</span>
    <span class="skill-pill" data-cat="security"><span class="skill-dot dot-sec"></span>OWASP Top 10 Auditing</span>
    <span class="skill-pill" data-cat="security"><span class="skill-dot dot-sec"></span>Red Hat Enterprise Linux (RH124)</span>
    <span class="skill-pill" data-cat="security"><span class="skill-dot dot-sec"></span>Bash</span>
    <span class="skill-pill" data-cat="security"><span class="skill-dot dot-sec"></span>Shell</span>

    <!-- QA, Coding & DevOps -->
    <span class="skill-pill" data-cat="qa"><span class="skill-dot dot-qa"></span>Software Quality Assurance (QA)</span>
    <span class="skill-pill" data-cat="qa"><span class="skill-dot dot-qa"></span>Python</span>
    <span class="skill-pill" data-cat="qa"><span class="skill-dot dot-qa"></span>JavaScript</span>
    <span class="skill-pill" data-cat="qa"><span class="skill-dot dot-qa"></span>TypeScript</span>
    <span class="skill-pill" data-cat="qa"><span class="skill-dot dot-qa"></span>HTML5 &amp; CSS3</span>
    <span class="skill-pill" data-cat="qa"><span class="skill-dot dot-qa"></span>Docker</span>
    <span class="skill-pill" data-cat="qa"><span class="skill-dot dot-qa"></span>GIT &amp; GitHub Actions</span>
    <span class="skill-pill" data-cat="qa"><span class="skill-dot dot-qa"></span>API Testing (Postman / xUnit)</span>
    <span class="skill-pill" data-cat="qa"><span class="skill-dot dot-qa"></span>JSON / YAML / Markdown</span>
    <span class="skill-pill" data-cat="qa"><span class="skill-dot dot-qa"></span>Data Science &amp; AI Evaluation</span>
    <span class="skill-pill" data-cat="qa"><span class="skill-dot dot-qa"></span>Technical Writing</span>

    <!-- Spoken Languages -->
    <span class="skill-pill" data-cat="lang"><span class="skill-dot dot-lang"></span>Arabic (MSA — Native)</span>
    <span class="skill-pill" data-cat="lang"><span class="skill-dot dot-lang"></span>Arabic (Egypt / Romanized — Native)</span>
    <span class="skill-pill" data-cat="lang"><span class="skill-dot dot-lang"></span>English (en-US — Fluent Professional)</span>
  </div>
</section>

<!-- FEATURED ENGINEERING & SECURITY PROJECTS -->
<div class="section-header" id="projects">
  <div>
    <span class="section-eyebrow">// 03. Proof of Work</span>
    <h2 class="section-title">Featured GitHub Systems &amp; Case Studies</h2>
  </div>
</div>

<section class="projects-grid">
  <!-- Project 1: Shatbly / Servers Booking Platform -->
  <article class="project-card">
    <div>
      <div class="project-top">
        <span class="project-badge">ENTERPRISE .NET BACKEND</span>
        <span class="term-title">C# • ASP.NET Core • SQL Server</span>
      </div>
      <h3><a href="https://github.com/AhmedSalah-hub/Servers-Booking-Platform" target="_blank" rel="noopener">Shatbly — Service Booking Platform</a></h3>
      <p>Enterprise full-stack service booking platform connecting clients with maintenance technicians via real-time dispatch, live tracking, and instant chat.</p>
      <div class="case-study-box">
        <strong>Architecture &amp; Security:</strong> Engineered relational SQL Server schemas with EF Core, Hangfire background job queues, SignalR real-time messaging, Role-Based Access Control (RBAC), OTP verification, and health-check telemetry.
      </div>
      <div class="project-tags">
        <span class="tech-tag">C#</span>
        <span class="tech-tag">ASP.NET Core</span>
        <span class="tech-tag">EF Core</span>
        <span class="tech-tag">SQL Server</span>
        <span class="tech-tag">SignalR</span>
        <span class="tech-tag">Hangfire</span>
      </div>
    </div>
    <div class="project-footer">
      <a href="https://github.com/AhmedSalah-hub/Servers-Booking-Platform" target="_blank" rel="noopener">Inspect Repository ↗</a>
      <span class="term-success">● Verified Build</span>
    </div>
  </article>

  <!-- Project 2: CodeProbe Engine -->
  <article class="project-card">
    <div>
      <div class="project-top">
        <span class="project-badge">SECURITY QA &amp; AI EVALUATION</span>
        <span class="term-title">Python • AST • Security Audit</span>
      </div>
      <h3><a href="https://github.com/AhmedSalah-hub/codeprobe-engine" target="_blank" rel="noopener">CodeProbe Engine — AST Security &amp; LLM Harness</a></h3>
      <p>Automated code intelligence, Abstract Syntax Tree (AST) security analysis, and pairwise LLM code evaluation harness for QA verification.</p>
      <div class="case-study-box">
        <strong>QA &amp; Security Impact:</strong> Parses source code ASTs to detect insecure patterns, cyclomatic complexity bottlenecks, and contract violations while benchmarking AI-generated code candidates side-by-side.
      </div>
      <div class="project-tags">
        <span class="tech-tag">Python</span>
        <span class="tech-tag">AST Security</span>
        <span class="tech-tag">Software QA</span>
        <span class="tech-tag">LLM Evaluation</span>
        <span class="tech-tag">Red Teaming</span>
      </div>
    </div>
    <div class="project-footer">
      <a href="https://github.com/AhmedSalah-hub/codeprobe-engine" target="_blank" rel="noopener">Inspect Repository ↗</a>
      <span class="term-success">● Verified Build</span>
    </div>
  </article>

  <!-- Project 3: BikeStore .NET 9 -->
  <article class="project-card">
    <div>
      <div class="project-top">
        <span class="project-badge">.NET 9 &amp; EF CORE 9</span>
        <span class="term-title">C# • .NET 9 • SQL Server</span>
      </div>
      <h3><a href="https://github.com/AhmedSalah-hub/bikestore" target="_blank" rel="noopener">BikeStore Enterprise E-Commerce &amp; Inventory</a></h3>
      <p>Enterprise e-commerce and multi-store retail inventory management data layer built with .NET 9, Entity Framework Core 9, and Microsoft SQL Server.</p>
      <div class="case-study-box">
        <strong>Data Engineering:</strong> Implements normalized 1:N and N:M relational schemas, Fluent API configurations, optimized LINQ projections, and transactional order lifecycle invariants.
      </div>
      <div class="project-tags">
        <span class="tech-tag">.NET 9</span>
        <span class="tech-tag">C#</span>
        <span class="tech-tag">EF Core 9</span>
        <span class="tech-tag">SQL Server</span>
        <span class="tech-tag">LINQ</span>
      </div>
    </div>
    <div class="project-footer">
      <a href="https://github.com/AhmedSalah-hub/bikestore" target="_blank" rel="noopener">Inspect Repository ↗</a>
      <span class="term-success">● Verified Build</span>
    </div>
  </article>

  <!-- Project 4: Exam Management System -->
  <article class="project-card">
    <div>
      <div class="project-top">
        <span class="project-badge">DOMAIN MODELING &amp; OOP</span>
        <span class="term-title">C# • .NET • Polymorphic OOP</span>
      </div>
      <h3><a href="https://github.com/AhmedSalah-hub/ExamManagementSystem" target="_blank" rel="noopener">Exam Management &amp; Automated Grading Engine</a></h3>
      <p>Object-oriented assessment engine supporting polymorphic question models, difficulty tiers, input validation, and real-time grading telemetry.</p>
      <div class="case-study-box">
        <strong>SOLID Architecture:</strong> Clean class hierarchies separating exam orchestration, question bank polymorphism, and deterministic evaluation logic.
      </div>
      <div class="project-tags">
        <span class="tech-tag">C#</span>
        <span class="tech-tag">.NET</span>
        <span class="tech-tag">OOP</span>
        <span class="tech-tag">SOLID</span>
        <span class="tech-tag">QA Validation</span>
      </div>
    </div>
    <div class="project-footer">
      <a href="https://github.com/AhmedSalah-hub/ExamManagementSystem" target="_blank" rel="noopener">Inspect Repository ↗</a>
      <span class="term-success">● Verified Build</span>
    </div>
  </article>

  <!-- Project 5: Student Management System -->
  <article class="project-card">
    <div>
      <div class="project-top">
        <span class="project-badge">ACADEMIC ERP MODULE</span>
        <span class="term-title">C# • Data Structures</span>
      </div>
      <h3><a href="https://github.com/AhmedSalah-hub/Student_Management_System" target="_blank" rel="noopener">Student Academic Administration System</a></h3>
      <p>Modular student records and course enrollment platform implementing clean domain entities, search indexing, and CRUD state integrity.</p>
      <div class="case-study-box">
        <strong>System Design:</strong> Decouples domain entities from storage operations with boundary validation against duplicate enrollments and invalid state transitions.
      </div>
      <div class="project-tags">
        <span class="tech-tag">C#</span>
        <span class="tech-tag">.NET</span>
        <span class="tech-tag">Data Structures</span>
        <span class="tech-tag">CRUD Architecture</span>
      </div>
    </div>
    <div class="project-footer">
      <a href="https://github.com/AhmedSalah-hub/Student_Management_System" target="_blank" rel="noopener">Inspect Repository ↗</a>
      <span class="term-success">● Verified Build</span>
    </div>
  </article>

  <!-- Project 6: Algorithms & Billing Engines -->
  <article class="project-card">
    <div>
      <div class="project-top">
        <span class="project-badge">ALGORITHMS &amp; FINANCIAL LOGIC</span>
        <span class="term-title">C# • Collections • Billing QA</span>
      </div>
      <h3><a href="https://github.com/AhmedSalah-hub/Operations-on-a-list" target="_blank" rel="noopener">C# Algorithmic Collections &amp; Service Billing Suite</a></h3>
      <p>Custom collection manipulation algorithms (<a href="https://github.com/AhmedSalah-hub/Operations-on-a-list" target="_blank">Operations-on-a-list</a>) and tax/invoice estimation engine (<a href="https://github.com/AhmedSalah-hub/Estatment-for-carpet-cleaning-service" target="_blank">Service Billing Estimator</a>).</p>
      <div class="case-study-box">
        <strong>Precision &amp; Complexity:</strong> Demonstrates algorithmic time/space optimization and decimal financial invariant protection.
      </div>
      <div class="project-tags">
        <span class="tech-tag">C#</span>
        <span class="tech-tag">Algorithms</span>
        <span class="tech-tag">Data Structures</span>
        <span class="tech-tag">Financial QA</span>
      </div>
    </div>
    <div class="project-footer">
      <a href="https://github.com/AhmedSalah-hub?tab=repositories" target="_blank" rel="noopener">View All 17 Repositories ↗</a>
      <span class="term-success">● Verified Build</span>
    </div>
  </article>
</section>

<!-- VERIFIED CERTIFICATIONS & ACCREDITATIONS -->
<div class="section-header" id="certifications">
  <div>
    <span class="section-eyebrow">// 04. Accredited Credentials</span>
    <h2 class="section-title">Certifications &amp; Specialized Training</h2>
  </div>
</div>

<section class="certs-grid">
  <div class="cert-card">
    <div>
      <div class="cert-issuer">
        <span>ISC2 (ANAB / ACE Accredited)</span>
        <span>✔ Verified</span>
      </div>
      <h4>ISC2 Certified in Cybersecurity (CC) — Complete 5-Domain Track &amp; Final Assessment</h4>
      <p>Completed all 5 official ISC2 CC domains: <strong>Domain 1: Security Principles</strong>, <strong>Domain 2: Incident Response, BCDR</strong>, <strong>Domain 3: Access Control Concepts</strong>, <strong>Domain 4: Network Security</strong>, <strong>Domain 5: Security Operations (SOC)</strong>, plus Pre-Assessment &amp; Final Assessment.</p>
    </div>
    <div class="cert-meta">Learner ID: 672a39b5-6d35-4b77-b1d8-a20a81d6c08a • Issued May–Oct 2026</div>
  </div>

  <div class="cert-card">
    <div>
      <div class="cert-issuer">
        <span>National Telecommunication Institute (NTI)</span>
        <span>✔ Active Track</span>
      </div>
      <h4>Professional Security Administrator — Cyber Security, SOC &amp; Penetration Testing</h4>
      <p>Intensive national cybersecurity specialization covering <strong>Red Hat Enterprise Linux System Administration (RH124)</strong>, enterprise network defense, <strong>SOC Operations</strong>, and <strong>Penetration Testing</strong>.</p>
    </div>
    <div class="cert-meta">NTI Egypt • Linux RH124, SOC &amp; Offensive Security (2026)</div>
  </div>

  <div class="cert-card">
    <div>
      <div class="cert-issuer">
        <span>Eraa Soft</span>
        <span>✔ Diploma</span>
      </div>
      <h4>Back-End .NET Development Professional Diploma</h4>
      <p>Intensive software engineering diploma mastering <strong>C#</strong>, <strong>ASP.NET Core MVC &amp; Web API</strong>, <strong>Entity Framework Core</strong>, <strong>Microsoft SQL Server</strong>, <strong>LINQ</strong>, <strong>SOLID Principles</strong>, and <strong>Clean Architecture</strong>.</p>
    </div>
    <div class="cert-meta">Issued May 2026 • Enterprise .NET Backend Engineering</div>
  </div>

  <div class="cert-card">
    <div>
      <div class="cert-issuer">
        <span>Damanhour University • HP LIFE • Coursera</span>
        <span>✔ Degree &amp; Certs</span>
      </div>
      <h4>B.Sc. in Computer Science + HP LIFE AI &amp; Coursera Credentials</h4>
      <p><strong>B.Sc. in Computer Science</strong> (Faculty of Computers &amp; Information, Grade: Good 80.29%, GPA 2.95/4.00). Plus 5 <strong>HP LIFE AI &amp; Professional Certificates</strong> (<em>AI for Business Professionals</em>, <em>AI for Beginners</em>, <em>Critical Thinking in the AI Era</em>) &amp; <strong>Coursera Office 365</strong> (<a href="https://coursera.org/verify/2JPMYK0UNL22" target="_blank">Verify 2JPMYK0UNL22</a>).</p>
    </div>
    <div class="cert-meta">Graduated Sept 2023 • AI &amp; Cloud Certifications 2026</div>
  </div>
</section>

<script>
  function filterSkills(cat, btn) {
    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
    if (btn) btn.classList.add('active');
    document.querySelectorAll('#skillsCloud .skill-pill').forEach(pill => {
      if (cat === 'all' || pill.getAttribute('data-cat') === cat) {
        pill.style.display = 'inline-flex';
      } else {
        pill.style.display = 'none';
      }
    });
  }

  const termResponses = {
    'whoami': `► Ahmed Salah — Backend Software Engineer (.NET / C#) | Cybersecurity Administrator & Software QA
► Education: B.Sc. in Computer Science, Damanhour University (Grade: Good 80.29%, GPA: 2.95/4.00)
► Location: Alexandria, Egypt | Email: ahmd5547530@gmail.com | GitHub: @AhmedSalah-hub`,
    'skills --all': `[.NET & BACKEND] C#, .NET 8/9, ASP.NET Core Web API & MVC, Entity Framework Core 9, SQL Server, T-SQL, LINQ, SignalR, Hangfire, Clean Architecture, CQRS, MediatR, SOLID, OOP
[CYBERSECURITY] ISC2 Certified in Cybersecurity (CC), NTI Security Admin, Red Hat Enterprise Linux (RH124), SOC Operations, Incident Response & BCDR, Network Security, Access Control, Penetration Testing, OWASP Top 10, Red Teaming, Bash, Shell
[QA & DEVOPS] Software QA, API Contract & Security Testing (xUnit, Postman), Python, JavaScript, TypeScript, HTML5, CSS3, Docker, Git, GitHub Actions, NoSQL, Data Science, Technical Writing
[LANGUAGES] Arabic (Native: MSA, Egyptian, Romanized) | English (en-US: Fluent Professional)`,
    'verify --isc2': `✔ ISC2 CERTIFIED IN CYBERSECURITY (CC) — ANAB/ACE ACCREDITED
  Learner ID: 672a39b5-6d35-4b77-b1d8-a20a81d6c08a
  • [PASS] CC Domain 1: Security Principles (27/05/2026)
  • [PASS] CC Domain 2: Incident Response, Business Continuity & Disaster Recovery (02/06/2026)
  • [PASS] CC Domain 3: Access Control Concepts (10/09/2026)
  • [PASS] CC Domain 4: Network Security (11/09/2026)
  • [PASS] CC Domain 5: Security Operations (SOC) (13/09/2026)
  • [PASS] CC Course Conclusion & Final Assessment (04/10/2026)`,
    'audit --repos': `✔ AUDITING GITHUB REPOSITORIES (github.com/AhmedSalah-hub):
  1. Servers-Booking-Platform (Shatbly) -> [OK] ASP.NET Core + EF Core + SignalR + Hangfire + RBAC
  2. codeprobe-engine                   -> [OK] Python AST Security Analyzer & Pairwise LLM QA Harness
  3. bikestore                          -> [OK] .NET 9 + EF Core 9 + SQL Server Enterprise Inventory
  4. ExamManagementSystem               -> [OK] C# Polymorphic OOP Assessment & Grading Engine
  5. Student_Management_System          -> [OK] C# Modular Academic Administration & CRUD Engine`,
    'help': `Available commands:
  • whoami        — Display engineer profile & summary
  • skills --all  — List complete .NET, Cybersecurity, QA & Language skill stack
  • verify --isc2 — Verify ISC2 Certified in Cybersecurity (CC) certificates & Learner ID
  • audit --repos — Run architecture & security check on featured GitHub repositories
  • clear         — Clear terminal output`
  };

  function runTermCmd(cmd) {
    const body = document.getElementById('termBody');
    if (!body) return;
    const clean = cmd.trim().toLowerCase();
    if (clean === 'clear') {
      body.innerHTML = '';
      return;
    }
    const lineCmd = document.createElement('div');
    lineCmd.className = 'term-line';
    lineCmd.innerHTML = `<span class="term-prompt">ahmed@sec-dotnet-qa:~$</span> <span class="term-cmd">${cmd}</span>`;
    body.appendChild(lineCmd);

    const lineOut = document.createElement('div');
    lineOut.className = 'term-line';
    lineOut.textContent = termResponses[clean] || `Command not recognized: "${cmd}". Type "help" for available commands.`;
    body.appendChild(lineOut);
    body.scrollTop = body.scrollHeight;
  }

  function handleTermSubmit(e) {
    e.preventDefault();
    const inp = document.getElementById('termInput');
    if (!inp || !inp.value.trim()) return;
    runTermCmd(inp.value);
    inp.value = '';
  }
</script>
