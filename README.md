<h1>Moemen Salem</h1>

<p><strong>Computer Engineering &amp; AI Student</strong> &middot; Poland &middot; <em>Engineer with a Hacker Mindset</em></p>

<p>
  <a href="https://moemensalem.info/">Website</a> &middot;
  <a href="https://moemen.rf.gd/blog.php">Blog</a> &middot;
  <a href="https://www.linkedin.com/in/moemensalem/">LinkedIn</a> &middot;
  <a href="https://moemensalem2.github.io/TouchVault-ESP32/web/flasher/">TouchVault Web Flasher</a>
</p>

<p>I build embedded security tools, full-stack IoT/enterprise systems, offline browser hardware consoles, and lightweight self-hosted utilities with reproducible tests and containerized delivery.</p>

<h2>Shipped Projects</h2>

<table>
  <thead>
    <tr>
      <th>Project</th>
      <th>What It Solves</th>
      <th>Live Links</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <a href="https://github.com/MoemenSalem2/TouchVault-ESP32"><strong>TouchVault-ESP32</strong></a><br>
        <code>v1.0.0</code> &middot; <code>C11</code> &middot; <code>WebSerial</code>
      </td>
      <td>Turns a bare ESP32-U into a standalone BLE HID unlocker, phone-proximity auto-locker (Android/iOS IRK bonding + U.FL desk-range tuning), and software AES-256-GCM capacitive-touch macro vault.</td>
      <td>
        <a href="https://github.com/MoemenSalem2/TouchVault-ESP32/releases/tag/v1.0.0">Release v1.0.0</a><br>
        <a href="https://moemensalem2.github.io/TouchVault-ESP32/web/flasher/">Web Flasher</a><br>
        <a href="https://moemensalem2.github.io/TouchVault-ESP32/web/configurator/">Configurator</a>
      </td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/MoemenSalem2/rfid-attendance-system"><strong>rfid-attendance-system</strong></a><br>
        <code>TypeScript</code> &middot; <code>Docker</code> &middot; <code>ESP32</code>
      </td>
      <td>End-to-end RFID attendance platform uniting an ESP32 edge terminal, OpenSCAD 3D-printable enclosure, NestJS + Prisma + PostgreSQL REST/WebSocket API, and Next.js + Electron dashboard.</td>
      <td>
        <a href="https://github.com/MoemenSalem2/rfid-attendance-system">Repository</a><br>
        <a href="https://github.com/MoemenSalem2/rfid-attendance-system/actions">CI (116 Tests)</a><br>
        <a href="https://moemensalem2.github.io/rfid-attendance-system/">Live Walkthrough</a>
      </td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/MoemenSalem2/php-file-manager"><strong>php-file-manager</strong></a><br>
        <code>PHP</code> &middot; <code>MIT</code>
      </td>
      <td>Single-file directory and archive manager built for constrained shared hosting environments with zero database or Composer dependencies.</td>
      <td>
        <a href="https://github.com/MoemenSalem2/php-file-manager">Repository</a><br>
        <a href="https://github.com/MoemenSalem2/php-file-manager/actions">PHP Lint CI</a>
      </td>
    </tr>
  </tbody>
</table>

<h2>Live Code Telemetry</h2>
<p>Updated daily via GitHub Actions (<code>lowlighter/metrics</code>) from public repository source and events.</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./metrics.languages.dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="./metrics.languages.light.svg">
        <img width="100%" alt="Most used programming languages across MoemenSalem2 repositories" src="./metrics.languages.light.svg">
      </picture>
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="./metrics.pulse.dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="./metrics.pulse.light.svg">
        <img width="100%" alt="Lines of code pushed and recent GitHub activity for MoemenSalem2" src="./metrics.pulse.light.svg">
      </picture>
    </td>
  </tr>
</table>

<h2>Verified Stack</h2>

<p>Every tool listed below is backed by public code and passing checks in the repositories above.</p>

<table>
  <thead>
    <tr>
      <th>Domain</th>
      <th>Languages &amp; Tools</th>
      <th>Verified In</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Embedded, BLE &amp; Hardware CAD</strong></td>
      <td><code>C11</code>, <code>ESP-IDF</code>, <code>NimBLE</code>, <code>Arduino C++</code>, <code>AES-256-GCM</code>, <code>PBKDF2</code>, <code>NVS</code>, <code>OpenSCAD</code></td>
      <td><a href="https://github.com/MoemenSalem2/TouchVault-ESP32/tree/main/firmware">TouchVault Firmware</a> &amp; <a href="https://github.com/MoemenSalem2/rfid-attendance-system/blob/main/enclosure.scad">CAD</a></td>
    </tr>
    <tr>
      <td><strong>Full-Stack &amp; Desktop</strong></td>
      <td><code>TypeScript</code>, <code>NestJS</code>, <code>Next.js</code>, <code>React</code>, <code>Tailwind CSS</code>, <code>Prisma</code>, <code>PostgreSQL</code>, <code>Socket.IO</code>, <code>Electron</code></td>
      <td><a href="https://github.com/MoemenSalem2/rfid-attendance-system">rfid-attendance-system</a></td>
    </tr>
    <tr>
      <td><strong>Offline Browser &amp; Self-Hosted Web</strong></td>
      <td><code>JavaScript</code>, <code>HTML</code>, <code>CSS</code>, <code>Web Serial API</code>, <code>PHP</code>, <code>PowerShell</code>, <code>Bash</code></td>
      <td><a href="https://github.com/MoemenSalem2/TouchVault-ESP32/tree/main/web">TouchVault Web</a> &amp; <a href="https://github.com/MoemenSalem2/php-file-manager">php-file-manager</a></td>
    </tr>
    <tr>
      <td><strong>Testing, Containers &amp; CI/CD</strong></td>
      <td><code>Jest</code>, <code>Docker</code>, <code>OpenSSL</code>, <code>Node.js</code>, <code>Git</code>, <code>GitHub Actions</code>, <code>GitHub Pages</code></td>
      <td><a href="https://github.com/MoemenSalem2/rfid-attendance-system/actions">Attendance CI</a> &amp; <a href="https://github.com/MoemenSalem2/TouchVault-ESP32/tree/main/tests">TouchVault Tests</a></td>
    </tr>
  </tbody>
</table>

<h2>Connect</h2>

<p>More engineering notes and contact links live on <a href="https://moemensalem.info/">moemensalem.info</a>, <a href="https://moemen.rf.gd/blog.php">moemen.rf.gd/blog.php</a>, and <a href="https://www.linkedin.com/in/moemensalem/">LinkedIn</a>.</p>
