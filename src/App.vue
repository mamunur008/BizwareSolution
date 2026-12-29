<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount, nextTick } from "vue";
import teamData from "./team.json";
const team = teamData;
const filters = ["All team", "Leadership", "Data Leadership", "Data & Analytics", "Engineering"];
const activeFilter = ref("All team");
const selected = ref(null);
const dialog = ref(null);
const filteredTeam = computed(() => (activeFilter.value === "All team" ? team : team.filter((person) => person.category === activeFilter.value)));
let cleanup = [];
watch(selected, async (value) => {
  document.body.style.overflow = value ? "hidden" : "";
  if (value) {
    await nextTick();
    dialog.value?.focus();
  }
});
function keydown(event) {
  if (event.key === "Escape") selected.value = null;
}
onMounted(() => {
  document.addEventListener("keydown", keydown);
  const doc = document.documentElement,
    themeToggle = document.getElementById("themeToggle"),
    menuToggle = document.getElementById("menuToggle"),
    mainNav = document.getElementById("mainNav");
  let theme = "dark";
  try {
    theme = localStorage.getItem("bizware-theme") || "dark";
  } catch (e) {}
  doc.dataset.theme = theme;
  const updateTheme = () => {
    const dark = doc.dataset.theme === "dark";
    themeToggle.innerHTML = dark ? "☀ <span>Light</span>" : "☾ <span>Dark</span>";
    themeToggle.setAttribute("aria-label", dark ? "Enable light theme" : "Enable dark theme");
  };
  updateTheme();
  themeToggle.addEventListener("click", () => {
    doc.dataset.theme = doc.dataset.theme === "dark" ? "light" : "dark";
    try {
      localStorage.setItem("bizware-theme", doc.dataset.theme);
    } catch (e) {}
    updateTheme();
  });
  menuToggle.addEventListener("click", () => {
    const open = mainNav.classList.toggle("open");
    menuToggle.classList.toggle("open", open);
    menuToggle.setAttribute("aria-expanded", String(open));
  });
  mainNav.querySelectorAll("a").forEach((a) =>
    a.addEventListener("click", () => {
      mainNav.classList.remove("open");
      menuToggle.classList.remove("open");
      menuToggle.setAttribute("aria-expanded", "false");
    }),
  );
  const observer = new IntersectionObserver(
    (entries) =>
      entries.forEach((e) => {
        if (e.isIntersecting) {
          e.target.classList.add("visible");
          observer.unobserve(e.target);
        }
      }),
    { threshold: 0.08 },
  );
  document.querySelectorAll(".reveal").forEach((el) => observer.observe(el));
  cleanup.push(() => observer.disconnect());
  const sections = document.querySelectorAll("main section[id]"),
    links = document.querySelectorAll(".main-nav a");
  const activeObserver = new IntersectionObserver(
    (entries) =>
      entries.forEach((e) => {
        if (e.isIntersecting) {
          links.forEach((a) => a.classList.toggle("active", a.getAttribute("href") === "#" + e.target.id));
        }
      }),
    { rootMargin: "-35% 0px -55% 0px" },
  );
  sections.forEach((s) => activeObserver.observe(s));
  cleanup.push(() => activeObserver.disconnect());
  const form = document.getElementById("contactForm"),
    status = document.getElementById("formStatus");
  /*form.addEventListener("submit", async (event) => {
    event.preventDefault();
    if (!form.reportValidity()) return;
    const btn = form.querySelector("button[type=submit]");
    btn.disabled = true;
    btn.textContent = "Sending…";
    status.textContent = "";
    try {
      const payload = new URLSearchParams(new FormData(form));
      const response = await fetch("/", { method: "POST", headers: { "Content-Type": "application/x-www-form-urlencoded" }, body: payload.toString() });
      if (!response.ok) throw new Error("Submission failed");
      status.textContent = "Thank you! Your enquiry has been submitted.";
      status.className = "form-status success";
      form.reset();
    } catch (e) {
      status.textContent = "Unable to submit. Please try again after the website is deployed on Netlify.";
      status.className = "form-status error";
    } finally {
      btn.disabled = false;
      btn.innerHTML = "Send enquiry <span>↗</span>";
    }
  }); */

  form.addEventListener("submit", async (event) => {
    event.preventDefault();

    if (!form.reportValidity()) return;

    const btn = form.querySelector('button[type="submit"]');

    btn.disabled = true;
    btn.textContent = "Sending…";
    status.textContent = "";
    status.className = "form-status";

    try {
      const payload = new URLSearchParams(new FormData(form));

      payload.set("form-name", "bizware-enquiry");

      const response = await fetch("/", {
        method: "POST",
        headers: {
          "Content-Type": "application/x-www-form-urlencoded",
        },
        body: payload.toString(),
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }

      status.textContent = "Thank you! Your enquiry has been submitted successfully.";

      status.className = "form-status success";
      form.reset();
    } catch (error) {
      console.error("Netlify form submission error:", error);

      status.textContent = "Unable to submit your enquiry. Please contact us again.";

      status.className = "form-status error";
    } finally {
      btn.disabled = false;
      btn.innerHTML = "Send enquiry <span>↗</span>";
    }
  });
});
onBeforeUnmount(() => {
  document.removeEventListener("keydown", keydown);
  document.body.style.overflow = "";
  cleanup.forEach((fn) => fn());
});
</script>

<template>
  <div class="ambient ambient-one"></div>
  <div class="ambient ambient-two"></div>
  <header class="site-header">
    <div class="nav-container">
      <a href="#home" class="logo" aria-label="Bizware Solutions home"
        ><span class="logo-symbol">B<span>.</span></span
        ><span class="logo-copy">BIZWARE<span>SOLUTION</span></span></a
      >
      <nav class="main-nav" id="mainNav" aria-label="Main navigation"><a href="#home" class="active">Home</a><a href="#about">Company</a><a href="#services">Services</a><a href="#salestrace">Products</a><a href="#expertise">Expertise</a><a href="#leadership">Leadership</a><a href="#contact">Contact</a></nav>
      <div class="nav-actions">
        <button class="theme-button" id="themeToggle" type="button" aria-label="Switch color theme">☀ <span>Light</span></button><a class="nav-cta" href="#contact">Let's talk <span>↗</span></a
        ><button class="menu-toggle" id="menuToggle" type="button" aria-label="Toggle navigation" aria-expanded="false"><span></span><span></span><span></span></button>
      </div>
    </div>
  </header>
  <main>
    <section id="home" class="hero section">
      <div class="container hero-layout">
        <div class="hero-content reveal">
          <div class="eyebrow"><span class="pulse"></span> Enterprise software & data intelligence</div>
          <h1>Engineering clarity <span class="serif-marker">from</span> <span class="gradient-text">complexity.</span></h1>
          <p class="hero-description">We transform intricate business data, processes and systems into connected, dependable software—built for the way modern enterprises work.</p>
          <div class="hero-buttons">
            <a class="button button-primary" href="#services">Explore our solutions <span>↗</span></a
            ><a class="button button-outline" href="#salestrace">Discover SalesTrace <span>→</span></a>
          </div>
          <div class="hero-foot">
            <div><strong>2026</strong><small>Established in Dhaka</small></div>
            <span class="foot-divider"></span>
            <div><strong>01 / 05</strong><small>From data to decisions</small></div>
          </div>
        </div>
        <div class="hero-art reveal">
          <div class="art-orbit orbit-one"></div>
          <div class="art-orbit orbit-two"></div>
          <div class="art-orbit orbit-three"></div>
          <div class="core-glow"></div>
          <div class="art-core">
            <div class="core-ring"></div>
            <span>BW<span>•</span></span>
          </div>
          <div class="floating-chip chip-one"><span class="chip-dot green"></span>Data engineering</div>
          <div class="floating-chip chip-two"><span class="chip-dot violet"></span>Intelligent automation</div>
          <div class="floating-chip chip-three"><span class="chip-dot cyan"></span>Enterprise platforms</div>
          <div class="art-caption">DESIGNED TO CONNECT. BUILT TO SCALE.</div>
        </div>
      </div>
      <div class="hero-bottom container"><span>SCROLL TO EXPLORE</span><span>↓</span><span>SOFTWARE / DATA / INTELLIGENCE</span></div>
    </section>
    <section class="ticker" aria-label="Our capabilities">
      <div class="ticker-inner">
        <div class="ticker-group">
          <span class="ticker-item">MASTER DATA MANAGEMENT<span class="ticker-star" aria-hidden="true">✳</span></span
          ><span class="ticker-item">ENTERPRISE SOFTWARE<span class="ticker-star" aria-hidden="true">✳</span></span
          ><span class="ticker-item">ANALYTICS &amp; REPORTING<span class="ticker-star" aria-hidden="true">✳</span></span
          ><span class="ticker-item">WORKFLOW AUTOMATION<span class="ticker-star" aria-hidden="true">✳</span></span
          ><span class="ticker-item">SYSTEM INTEGRATION<span class="ticker-star" aria-hidden="true">✳</span></span
          ><span class="ticker-item">SALES TRACING<span class="ticker-star" aria-hidden="true">✳</span></span>
        </div>
        <div class="ticker-group" aria-hidden="true">
          <span class="ticker-item">MASTER DATA MANAGEMENT<span class="ticker-star" aria-hidden="true">✳</span></span
          ><span class="ticker-item">ENTERPRISE SOFTWARE<span class="ticker-star" aria-hidden="true">✳</span></span
          ><span class="ticker-item">ANALYTICS &amp; REPORTING<span class="ticker-star" aria-hidden="true">✳</span></span
          ><span class="ticker-item">WORKFLOW AUTOMATION<span class="ticker-star" aria-hidden="true">✳</span></span
          ><span class="ticker-item">SYSTEM INTEGRATION<span class="ticker-star" aria-hidden="true">✳</span></span
          ><span class="ticker-item">SALES TRACING<span class="ticker-star" aria-hidden="true">✳</span></span>
        </div>
      </div>
    </section>
    <section id="about" class="section intro-section">
      <div class="container two-col">
        <div class="section-side reveal">
          <span class="section-id">01 / WHO WE ARE</span>
          <h2>Technology that <em>makes sense</em> of business.</h2>
        </div>
        <div class="section-main reveal">
          <p class="large-copy">Bizware Solutions is a Dhaka-based software company focused on solving complex operational and data challenges through thoughtful engineering.</p>
          <p>We design business applications, build reliable data pipelines, connect enterprise platforms and turn fragmented information into actionable insight. Our work brings together domain understanding, clean architecture and practical user experience.</p>
          <div class="about-highlights">
            <div><strong>07 OCT 2026</strong><span>Trade license issued</span></div>
            <div><strong>DHAKA, BD</strong><span>Our home base</span></div>
            <div><strong>PRODUCT + SERVICE</strong><span>How we create value</span></div>
          </div>
          <a class="text-link" href="#leadership">Meet our leadership <span>↗</span></a>
        </div>
      </div>
    </section>
    <section id="services" class="section services-section">
      <div class="container">
        <div class="section-heading reveal">
          <div>
            <span class="section-id">02 / WHAT WE DO</span>
            <h2>Expertise to move <br /><span class="gradient-text">business forward.</span></h2>
          </div>
          <p>Purpose-built digital capabilities, from a single integration to an enterprise-wide data platform.</p>
        </div>
        <div class="service-grid">
          <article class="service-card reveal">
            <span class="service-number">01</span>
            <div class="service-icon">⌘</div>
            <h3>Enterprise Software Development</h3>
            <p>Scalable web applications, APIs, operational portals and tailored business solutions built around real workflows.</p>
            <span class="card-tag">PRODUCT ENGINEERING <b>↗</b></span>
          </article>
          <article class="service-card reveal">
            <span class="service-number">02</span>
            <div class="service-icon">◇</div>
            <h3>Master Data Management</h3>
            <p>Data standardization, cleansing, matching, deduplication, entity hierarchy management and trusted master records.</p>
            <span class="card-tag">DATA QUALITY <b>↗</b></span>
          </article>
          <article class="service-card reveal">
            <span class="service-number">03</span>
            <div class="service-icon">⇄</div>
            <h3>Data Integration & ETL</h3>
            <p>Automated ingestion, mapping, validation, transformations and reliable information exchange between systems.</p>
            <span class="card-tag">CONNECTED SYSTEMS <b>↗</b></span>
          </article>
          <article class="service-card reveal">
            <span class="service-number">04</span>
            <div class="service-icon">◫</div>
            <h3>Analytics & Business Intelligence</h3>
            <p>Operational dashboards, exception reporting, reconciliations and decision-ready business information.</p>
            <span class="card-tag">ACTIONABLE INSIGHTS <b>↗</b></span>
          </article>
          <article class="service-card reveal">
            <span class="service-number">05</span>
            <div class="service-icon">⚙</div>
            <h3>Workflow Automation</h3>
            <p>Rules engines, validation pipelines, approvals, scheduled processing and reduced manual effort.</p>
            <span class="card-tag">INTELLIGENT OPERATIONS <b>↗</b></span>
          </article>
          <article class="service-card reveal">
            <span class="service-number">06</span>
            <div class="service-icon">⛓</div>
            <h3>Enterprise Integration & Support</h3>
            <p>APIs, external data exchange, production monitoring, maintenance and ongoing system improvement.</p>
            <span class="card-tag">RELIABLE DELIVERY <b>↗</b></span>
          </article>
        </div>
      </div>
    </section>
    <section id="salestrace" class="section product-section">
      <div class="container">
        <div class="product-wrap">
          <div class="product-top">
            <div class="reveal">
              <span class="section-id light-id">03 / FEATURED PRODUCT</span>
              <div class="product-wordmark">
                <span class="product-emblem">S<span>↗</span></span> Sales<span>Trace</span>
              </div>
              <h2>Intelligence across <br />the entire <em>sales data journey.</em></h2>
              <p>SalesTrace is our developing enterprise solution concept for organizing sales tracing data, strengthening master records and supporting efficient operational decisions.</p>
              <div class="product-actions">
                <a class="button button-white" href="https://salestrace1.netlify.app/" target="_blank" rel="noopener noreferrer">Explore application <span>↗</span></a
                ><a class="button button-light-outline" href="#contact">Discuss the solution <span>→</span></a>
              </div>
            </div>
            <div class="product-display reveal">
              <div class="mock-window">
                <div class="mock-header">
                  <span class="dots"><i></i><i></i><i></i></span><span>SALES TRACE / PLATFORM OVERVIEW</span><span>● LIVE DESIGN</span>
                </div>
                <div class="mock-body">
                  <div class="mock-sidebar">
                    <div class="tiny-logo">S↗</div>
                    <span>▦</span><span>◇</span><span>≡</span><span>⌁</span><span>⚙</span>
                  </div>
                  <div class="mock-main">
                    <div class="mock-welcome">Data intelligence overview <small>Illustrative interface</small></div>
                    <div class="mock-stats">
                      <div><small>TRACE DATA</small><strong>↗</strong><span>Validated inputs</span></div>
                      <div><small>MASTER RECORDS</small><strong>◇</strong><span>Connected entities</span></div>
                      <div><small>PROCESSING</small><strong>◎</strong><span>Review exceptions</span></div>
                    </div>
                    <div class="mock-chart">
                      <div class="chart-caption">Processing activity <span>Last 12 periods</span></div>
                      <div class="bars"><i style="height: 35%"></i><i style="height: 51%"></i><i style="height: 42%"></i><i style="height: 68%"></i><i style="height: 56%"></i><i style="height: 80%"></i><i style="height: 62%"></i><i style="height: 88%"></i><i style="height: 74%"></i><i style="height: 93%"></i><i style="height: 82%"></i><i style="height: 100%"></i></div>
                    </div>
                    <div class="mock-table"><span>SALES TRACING</span><span>MASTER DATA</span><span>COMPLIANCE</span><span>REPORTING</span></div>
                  </div>
                </div>
              </div>
              <div class="display-note">Conceptual product visualization — not live customer data</div>
            </div>
          </div>
          <div class="product-features">
            <div>
              <span>01.</span><strong>Sales data processing</strong>
              <p>Structured intake and validation workflows.</p>
            </div>
            <div>
              <span>02.</span><strong>Entity matching</strong>
              <p>Link noisy transaction data with trusted records.</p>
            </div>
            <div>
              <span>03.</span><strong>Exception management</strong>
              <p>Identify records that need additional review.</p>
            </div>
            <div>
              <span>04.</span><strong>Operational reporting</strong>
              <p>Bring useful information to the surface.</p>
            </div>
          </div>
        </div>
      </div>
    </section>
    <section id="expertise" class="section expertise-section">
      <div class="container">
        <div class="section-heading reveal">
          <div>
            <span class="section-id">04 / OUR CAPABILITIES</span>
            <h2>Built with purpose.<br /><span class="gradient-text">Designed for change.</span></h2>
          </div>
          <p>Our solutions combine business context with modern engineering practices.</p>
        </div>
        <div class="expertise-layout">
          <div class="expertise-visual reveal">
            <div class="network node-center">B<span>.</span></div>
            <div class="network node-n1">API</div>
            <div class="network node-n2">DATA</div>
            <div class="network node-n3">UI</div>
            <div class="network node-n4">ETL</div>
            <div class="network node-n5">BI</div>
            <div class="network-line line-1"></div>
            <div class="network-line line-2"></div>
            <div class="network-line line-3"></div>
            <div class="network-line line-4"></div>
            <div class="network-line line-5"></div>
            <span class="visual-label">CONNECTED BY DESIGN</span>
          </div>
          <div class="expertise-list reveal">
            <div class="expertise-item">
              <span>01</span>
              <div>
                <h3>Data foundations</h3>
                <p>SQL-based data platforms, pipelines, validation logic, quality controls and traceable transformations.</p>
              </div>
              <span>↗</span>
            </div>
            <div class="expertise-item">
              <span>02</span>
              <div>
                <h3>Application engineering</h3>
                <p>Modern frontend experiences, secure backend APIs, reusable modules and maintainable architectures.</p>
              </div>
              <span>↗</span>
            </div>
            <div class="expertise-item">
              <span>03</span>
              <div>
                <h3>Business-rule automation</h3>
                <p>Contract validation, eligibility checks, exception handling, workflow orchestration and reconciliation support.</p>
              </div>
              <span>↗</span>
            </div>
            <div class="expertise-item">
              <span>04</span>
              <div>
                <h3>Delivery & operations</h3>
                <p>Testing, deployment, monitoring, documentation, release support and continuous improvement.</p>
              </div>
              <span>↗</span>
            </div>
          </div>
        </div>
      </div>
    </section>
    <section class="section process-section">
      <div class="container">
        <span class="section-id">05 / HOW WE WORK</span>
        <div class="section-heading reveal">
          <h2>From complexity <span class="gradient-text">to confidence.</span></h2>
          <p>We build in stages, so every deliverable addresses a clear business need.</p>
        </div>
        <div class="process-grid">
          <div class="process-step reveal">
            <span>01 / DISCOVER</span>
            <h3>Understand</h3>
            <p>Map the process, the data, the decisions and the points of friction.</p>
          </div>
          <div class="process-step reveal">
            <span>02 / DESIGN</span>
            <h3>Architect</h3>
            <p>Define the data model, integration boundaries and user experience.</p>
          </div>
          <div class="process-step reveal">
            <span>03 / BUILD</span>
            <h3>Implement</h3>
            <p>Deliver tested capabilities in transparent, manageable increments.</p>
          </div>
          <div class="process-step reveal">
            <span>04 / IMPROVE</span>
            <h3>Refine</h3>
            <p>Monitor outcomes, support users and evolve alongside the business.</p>
          </div>
        </div>
      </div>
    </section>
    <section id="leadership" class="section team-section">
      <div class="container">
        <div class="section-heading reveal">
          <div>
            <span class="section-id">06 / THE PEOPLE BEHIND THE WORK</span>
            <h2>Experienced minds.<br /><span class="gradient-text">Connected by purpose.</span></h2>
          </div>
          <p>Meet the professionals combining software engineering, database architecture, analytical expertise and dependable delivery.</p>
        </div>
        <div class="team-controls">
          <div class="team-filters" aria-label="Filter team members">
            <button v-for="filter in filters" :key="filter" type="button" :class="['team-filter', { selected: activeFilter === filter }]" :aria-pressed="activeFilter === filter" @click="activeFilter = filter">{{ filter }}</button>
          </div>
          <span class="team-count">{{ filteredTeam.length }} professionals</span>
        </div>
        <div class="team-grid">
          <article v-for="member in filteredTeam" :key="member.id" class="team-card" :class="{ 'team-card-feature': member.level === 'feature' }">
            <button type="button" class="team-card-main" @click="selected = member" :aria-label="'View profile of ' + member.name">
              <span class="team-image"><img :src="member.photo" :alt="member.name" loading="lazy" width="360" height="450" /></span
              ><span class="team-card-copy"
                ><span class="team-role">{{ member.role }}</span
                ><strong>{{ member.name }}</strong
                ><span class="team-summary">{{ member.summary }}</span
                ><span class="team-more">View profile <span aria-hidden="true">↗</span></span></span
              >
            </button>
          </article>
        </div>
        <div class="team-note">Professional profiles summarize the team’s experience and areas of expertise. Individual project and career achievements are not presented as Bizware corporate performance claims.</div>
      </div>
    </section>
    <div v-if="selected" class="profile-backdrop" @click.self="selected = null" role="presentation">
      <section class="profile-dialog" role="dialog" aria-modal="true" :aria-label="selected.name + ' professional profile'" tabindex="-1" ref="dialog">
        <button type="button" class="profile-close" @click="selected = null" aria-label="Close profile">×</button>
        <div class="profile-head">
          <img :src="selected.photo" :alt="selected.name" width="220" height="275" />
          <div>
            <span class="section-id">TEAM / PROFESSIONAL PROFILE</span>
            <h2>{{ selected.name }}</h2>
            <p class="profile-role">{{ selected.role }}</p>
            <p>{{ selected.summary }}</p>
            <div class="profile-links"><a v-if="selected.linkedin" :href="selected.linkedin" target="_blank" rel="noopener noreferrer">LinkedIn ↗</a><a v-if="selected.website" :href="selected.website" target="_blank" rel="noopener noreferrer">Portfolio ↗</a></div>
          </div>
        </div>
        <div class="profile-body">
          <h3>Experience & expertise</h3>
          <p v-for="(paragraph, i) in selected.details" :key="i">{{ paragraph }}</p>
          <div class="skill-pills">
            <span v-for="skill in selected.skills" :key="skill">{{ skill }}</span>
          </div>
        </div>
      </section>
    </div>
    <section id="contact" class="section contact-section">
      <div class="container contact-layout">
        <div class="reveal">
          <span class="section-id">07 / LET'S CONNECT</span>
          <h2>Have a complex <span class="gradient-text">challenge?</span><br />Let's simplify it.</h2>
          <p>Whether you're considering a new platform, strengthening master data or automating a critical process, we'd love to understand the problem.</p>
          <div class="contact-detail">
            <span>VISIT US</span><strong>8th Floor, SEL Rose-N-Dale<br />Holding #116, Kazi Nazrul Islam Avenue<br />Dhaka 1205, Bangladesh</strong>
          </div>
          <div class="contact-detail"><span>FEATURED PRODUCT</span><a href="https://salestrace1.netlify.app/" target="_blank" rel="noopener noreferrer">salestrace1.netlify.app ↗</a></div>
        </div>
        <div class="contact-form-wrap reveal">
          <div class="form-head">
            <h3>Start a conversation</h3>
            <p>Tell us what you're working on.</p>
          </div>
          <form id="contactForm" name="bizware-enquiry" method="POST" data-netlify="true" netlify-honeypot="bot-field">
            <input type="hidden" name="form-name" value="bizware-enquiry" /><input type="hidden" name="subject" value="New Bizware Solution website enquiry" />
            <p class="hidden">
              <label>Do not fill this field: <input name="bot-field" /></label>
            </p>
            <div class="form-row">
              <label>YOUR NAME<input name="name" placeholder="Your full name" autocomplete="name" required /></label><label>WORK EMAIL<input type="email" name="email" placeholder="you@company.com" autocomplete="email" required /></label>
            </div>
            <label>ORGANIZATION<input name="organization" placeholder="Your company / organization" /></label
            ><label
              >HOW CAN WE HELP?<select name="service">
                <option value="">Select an area</option>
                <option>Enterprise Software Development</option>
                <option>Master Data Management</option>
                <option>Data Integration & ETL</option>
                <option>SalesTrace</option>
                <option>Analytics & Business Intelligence</option>
                <option>Workflow Automation</option>
                <option>Other</option>
              </select></label
            ><label>YOUR MESSAGE<textarea name="message" rows="4" placeholder="Tell us about your requirements..." required></textarea></label><button class="button button-primary form-submit" type="submit">Send enquiry <span>↗</span></button>
            <p class="form-status" id="formStatus" aria-live="polite"></p>
          </form>
        </div>
      </div>
    </section>
  </main>
  <footer class="footer">
    <div class="container">
      <div class="footer-top">
        <div>
          <a href="#home" class="logo"
            ><span class="logo-symbol">B<span>.</span></span
            ><span class="logo-copy">BIZWARE<span>SOLUTION</span></span></a
          >
          <p>Intelligent software.<br />Connected business.</p>
        </div>
        <div class="footer-links">
          <div><strong>EXPLORE</strong><a href="#about">Company</a><a href="#services">Services</a><a href="#salestrace">SalesTrace</a></div>
          <div><strong>COMPANY</strong><a href="#expertise">Capabilities</a><a href="#leadership">Leadership</a><a href="#contact">Contact</a></div>
          <div><strong>FOLLOW</strong><a href="https://salestrace1.netlify.app/" target="_blank" rel="noopener noreferrer">SalesTrace ↗</a></div>
        </div>
      </div>
      <div class="footer-bottom">
        <span>© {{ new Date().getFullYear() }} Bizware Solutions. All rights reserved.</span><span>Dhaka, Bangladesh · Trade license issued 07 October 2026</span><a href="#home">BACK TO TOP ↑</a>
      </div>
    </div>
  </footer>
</template>
