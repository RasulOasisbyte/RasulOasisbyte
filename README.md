<div align="center">

<table width="100%">
<tr>
<td width="64%" valign="middle">
<p><sub>SYSTEMS & BEAM ENGINEERING · rasuloasisbyte</sub></p>
<h1>Rasul Ahmed Khan</h1>
<h2>Erlang/OTP &amp; Distributed Systems Engineer</h2>
<p>Five years on the BEAM, building reliable Erlang/OTP backends and chasing down latency spikes. I like clean concurrency, practical testing, and systems that recover gracefully without waking anyone up at 3 a.m.</p>
<p>When pure Erlang isn't enough for the job, I happily drop into <strong>C++</strong> or <strong>Python</strong> via NIFs and Ports. If you’re working on distributed tooling or hardware-adjacent services, say hi.</p>
<p><strong>● Focused on fault-tolerant systems, live dashboards &amp; observability</strong></p>
<p><a href="https://github.com/rasuloasisbyte">GitHub</a> · <a href="mailto:rasuloasisbyte@gmail.com">Email</a> · <a href="https://linkedin.com/in/rasuloasisbyte">LinkedIn</a></p>
</td>
<td width="36%" valign="middle" align="center">
<img src="https://blog.lambdaclass.com/images/max/2000/1-Y6aaUiw3qoh372nY7WNzJg.png" width="220" alt="Erlang BEAM Engineering" style="border-radius: 12px;" />
</td>
</tr>
</table>
</div>

---

## ⚡ What Erlang/OTP Systems Engineering Means Daily

<div align="center">
  <img src="https://raw.githubusercontent.com/rasuloasisbyte/rasuloasisbyte/main/364a6e529874.jpg" alt="Erlang OTP Real-time Engineering Workstation" width="100%" style="border-radius: 8px; max-width: 850px;" />
  <p align="center"><sub><em>Real-time BEAM cluster monitoring, supervision trees, and zero-downtime distributed operations.</em></sub></p>
</div>

<br />

<table width="100%">
<tr>
<td width="33%" valign="top">
<h3>🛡️ Fault-Tolerant OTP</h3>
<p>Supervision hierarchies, dynamic worker restarts (<code>one_for_one</code>, <code>one_for_all</code>), <code>gen_server</code> state machines, and failover/takeover strategies.</p>
</td>
<td width="33%" valign="top">
<h3>💬 Messaging &amp; Concurrency</h3>
<p>Massively concurrent actor message-passing, process mailboxes, backpressure throttling, Cowboy WebSockets, and pub/sub routing.</p>
</td>
<td width="33%" valign="top">
<h3>📊 Real-Time Observability</h3>
<p>Live BEAM nodes monitoring, memory/scheduler tracing, Prometheus/Grafana, custom operational dashboards, and zero-downtime releases.</p>
</td>
</tr>
</table>

---

## 🛠️ Featured Erlang & Dashboard Projects

<table width="100%">
<tr>
<td width="55%" valign="top">
<h3>1. BEAM Cluster Health Dashboard</h3>
<p>Real-time monitoring dashboard for distributed Erlang nodes. Streams process mailbox lengths, scheduler utilization, memory allocation, and netsplit alerts over WebSockets (Cowboy) into a live web UI.</p>
<p><strong>Architecture Highlights:</strong></p>
<ul>
  <li>Distributed node autodiscovery &amp; heartbeat pings</li>
  <li>Real-time process inspection via <code>:observer</code> telemetry primitives</li>
  <li>Websocket multiplexing for ultra-low overhead live UI updates</li>
</ul>
<p><sub><strong>Stack:</strong> Erlang/OTP · Cowboy · WebSockets · React · Telemetry</sub></p>
<p><a href="https://github.com/rasuloasisbyte">View repository →</a></p>
</td>
<td width="45%" valign="middle" align="center">
<pre>
┌────────────────────────────────────────┐
│  [Node A] ─── (WebSockets) ───► UI     │
│     │                                  │
│ (Mnesia Sync)       [OTP Super Tree]   │
│     │                     │            │
│  [Node B] ◄─── (Pings) ───┘            │
└────────────────────────────────────────┘
</pre>
<p align="center"><sub><em>Live Node Cluster Topology</em></sub></p>
</td>
</tr>

<tr>
<td width="55%" valign="top">
<h3>2. OTP Real-Time Messaging &amp; Job Queue Board</h3>
<p>Fault-tolerant distributed task queue and message broker built with OTP supervision trees, rate limiting, and dead-letter retries. Paired with a live queue dashboard tracking throughput, retry rates, and p95/p99 latency spikes.</p>
<p><strong>Architecture Highlights:</strong></p>
<ul>
  <li><code>gen_statem</code> job state machine with backoff retry logic</li>
  <li>Supervised worker pools with dynamic process scaling</li>
  <li>ETS-backed transient storage with Mnesia persistence</li>
</ul>
<p><sub><strong>Stack:</strong> Erlang/OTP · gen_statem · ETS · Prometheus · Grafana</sub></p>
<p><a href="https://github.com/rasuloasisbyte">View repository →</a></p>
</td>
<td width="45%" valign="middle" align="center">
<pre>
┌────────────────────────────────────────┐
│ Client ──► [Supervisor]                │
│                 │                      │
│        ┌────────┴────────┐             │
│   [Worker Pool]   [Queue Manager]      │
│        │                 │             │
│   [Worker 1..N] ──► [ETS / Mnesia]     │
└────────────────────────────────────────┘
</pre>
<p align="center"><sub><em>OTP Supervision Hierarchy</em></sub></p>
</td>
</tr>

<tr>
<td width="55%" valign="top">
<h3>3. NIF-Accelerated Telemetry Pipeline</h3>
<p>High-throughput ingestion engine in Erlang that offloads heavy batch aggregation and hardware-level metrics to a C++ NIF, visualized in a real-time operations dashboard.</p>
<p><strong>Architecture Highlights:</strong></p>
<ul>
  <li>Erlang message routing coupled with zero-copy C++ NIF boundaries</li>
  <li>Worker pooling to prevent scheduler thread starvation</li>
  <li>Streaming OpenTelemetry telemetry export</li>
</ul>
<p><sub><strong>Stack:</strong> Erlang · C++ (NIFs) · Ports · Python · OpenTelemetry</sub></p>
<p><a href="https://github.com/rasuloasisbyte">View repository →</a></p>
</td>
<td width="45%" valign="middle" align="center">
<pre>
┌────────────────────────────────────────┐
│ Erlang Process ──► [NIF Bridge]        │
│                         │ (Zero-copy)  │
│                         ▼              │
│                  C++ Engine Core       │
│                         │              │
│                         ▼              │
│                  [Telemetry Sink]      │
└────────────────────────────────────────┘
</pre>
<p align="center"><sub><em>NIF Bridge Pipeline</em></sub></p>
</td>
</tr>
</table>

---

## 🧰 Technical Toolkit

<table width="100%">
<tr>
<td width="25%" valign="top"><strong>BEAM &amp; OTP</strong><br /><sub>Erlang · OTP · Cowboy · Mnesia · ETS/DETS · Rebar3</sub></td>
<td width="25%" valign="top"><strong>Polyglot &amp; Systems</strong><br /><sub>C++ · Python · NIFs · Ports · Linux</sub></td>
<td width="25%" valign="top"><strong>Dashboards &amp; Web</strong><br /><sub>React · Angular · WebSockets · REST APIs</sub></td>
<td width="25%" valign="top"><strong>Quality &amp; Ops</strong><br /><sub>Common Test · PropEr · EUnit · Prometheus · Grafana · Docker</sub></td>
</tr>
</table>

---

## 📈 Activity & Contribution Signal

<p align="center">
<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://www.gitskins.com/api/section/heatmap?username=rasuloasisbyte&theme=github-dark&avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F185680041%3Fu%3Dbe6a45f4bfab7c28526d4f2c64a69634b47ee40f%26v%3D4&v=recruiter-heatmap-1&mode=light" />
  <img src="https://www.gitskins.com/api/section/heatmap?username=rasuloasisbyte&theme=github-dark&avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F185680041%3Fu%3Dbe6a45f4bfab7c28526d4f2c64a69634b47ee40f%26v=4&v=recruiter-heatmap-1&mode=dark" width="100%" alt="Rasul Ahmed Khan contribution activity" />
</picture>
</p>

<hr />

<table width="100%">
<tr>
<td width="66%" valign="middle">
<h2>Let’s talk about the next build</h2>
<p>Open to conversations around distributed systems, Erlang/OTP backends, messaging architectures, and real-time operations.</p>
</td>
<td width="34%" valign="middle" align="right">
<a href="https://github.com/rasuloasisbyte">GitHub Profile →</a>
</td>
</tr>
</table>

<p align="center"><sub><em>"Let it crash" is an engineering discipline, not an excuse.</em></sub></p>
