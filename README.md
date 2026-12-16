        --on: #fff;
        --a: #0d6e6a;
        --line: #dcd9e5;
        color-scheme: light;
        box-sizing: border-box;
        padding: env(safe-area-inset-top, 0) 0 env(safe-area-inset-bottom, 0);
      }
      @media (prefers-color-scheme: dark) {
        :root:not([data-theme="light"]) {
          --bg: #17121f;
          --ink: #f0ecf6;
          --mute: #b8b0c7;
          --band: #38204a;
          --a: #6fd0c8;
          --line: #372e45;
          color-scheme: dark;
        }
      }
      :root[data-theme="dark"] {
        --bg: #17121f;
        --ink: #f0ecf6;
        --mute: #b8b0c7;
        --band: #38204a;
        --a: #6fd0c8;
        --line: #372e45;
        color-scheme: dark;
      }
      * {
        box-sizing: border-box;
      }
      body {
        margin: 0;
        background: var(--bg);
        color: var(--ink);
        font:
          17px/1.6 Figtree,
          system-ui,
          sans-serif;
      }
      header {
        background: var(--band);
        color: var(--on);
        padding: 56px 0 48px;
      }
      .w {
        max-width: 860px;
        margin: auto;
        padding: 0 22px;
      }
      h1,
      h2,
      h3 {
        font-family: "Bricolage Grotesque", system-ui, sans-serif;
        line-height: 1.15;
        margin: 0;
      }
      h1 {
        font-size: clamp(3rem, 11vw, 6rem);
        font-weight: 800;
        letter-spacing: -0.02em;
      }
      header p {
        max-width: 34em;
        font-size: 1.2rem;
      }
      .btn {
        display: inline-block;
        background: var(--on);
        color: #46245c;
        padding: 11px 20px;
        border-radius: 6px;
        font-weight: 600;
        text-decoration: none;
        overflow-wrap: anywhere;
      }
      a:focus-visible {
        outline: 3px solid #6fd0c8;
        outline-offset: 3px;
      }
      h2 {
        font-size: 1.8rem;
        margin: 52px 0 12px;
      }
      h3 {
        font-size: 1.15rem;
      }
      .r {
        display: grid;
        grid-template-columns: 170px 1fr;
        gap: 6px 24px;
        padding: 18px 0;
        border-top: 1px solid var(--line);
      }
      .d {
        color: var(--a);
        font-weight: 600;
      }
      .r p {
        margin: 4px 0 0;
        color: var(--mute);
      }
      h3 a {
        color: var(--a);
      }
      @media (max-width: 600px) {
        .r {
          grid-template-columns: 1fr;
        }
      }
      footer {
        padding: 40px 0 56px;
      }
      footer a {
        color: var(--a);
      }
      .g {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
        gap: 16px;
      }
      .c {
        display: block;
        background: var(--bg);
        border: 1px solid var(--line);
        border-radius: 12px;
        padding: 18px;
        color: inherit;
        text-decoration: none;
      }
      .c:hover,
      .c:focus-visible {
        border-color: var(--a);
        outline: 2px solid var(--a);
      }
      .c small {
        color: var(--a);
        font-weight: 600;
      }
      .c h3 {
        margin: 4px 0 6px;
      }
      .c p {
        margin: 0 0 8px;
        color: var(--mute);
        font-size: 0.95rem;
      }
      .c span {
        color: var(--a);
        font-weight: 600;
      }
      html {
        scroll-behavior: smooth;
      }
    </style>
  </head>
  <body>
    <header>
      <div class="w">
        <h1>Hufsa Ashfaq</h1>
        <p>
          I’m a Business Information Technology student in Finland with
          experience in sales, customer service and graphic design.
        </p>
        <a class="btn" href="mailto:hufsaa17@gmail.com"
          >Email hufsaa17@gmail.com</a
        >
        <a class="btn" href="#projects">View my projects</a>
      </div>
    </header>
    <main class="w">
      <h2>Experience</h2>
      <div id="x"></div>
      <h2 id="projects">Projects</h2>
      <div class="g">
        <a
          class="c"
          href="file:///C:/Users/Lenovo/OneDrive/projects/Cold%20Call%20Script%20and%20Lead%20Tracker.html"
          ><small>Sales</small>
          <h3>Cold Call Script and Lead Tracker</h3>
          <p>
            A call script for selling IT and website services, plus a lead
            tracker.
          </p>
          <span>Open project →</span></a
        >
        <a
          class="c"
          href="file:///C:/Users/Lenovo/OneDrive/projects/Customer%20Service%20Reply%20Helper.html"
          ><small>Customer service</small>
          <h3>Customer Service Reply Helper</h3>
          <p>Empathetic reply templates for delays, complaints and refunds.</p>
          <span>Open project →</span></a
        >
        <a
          class="c"
          href="file:///C:/Users/Lenovo/OneDrive/projects/Design%20Samples_%20Nordic%20Brew%20Caf%C3%A9.html"
          ><small>Design</small>
          <h3>Design Samples</h3>
          <p>Logo, flyer and brochure samples that show my design work.</p>
          <span>Open project →</span></a
        >
        <a
