---
theme: default
title: GutFeeling · Project findings
colorSchema: light
fonts:
  provider: none
  sans: system-ui
transition: fade
---

<div class="deck-split project-three">
  <div class="deck-copy">
    <p class="project-kicker">A PRIVATE FOOD AND SYMPTOM DIARY</p>
    <h1>GutFeeling</h1>
    <p class="project-lead">A simple way to connect meals with how you feel later.</p>
    <ul class="project-list">
      <li>Import or choose a recipe</li>
      <li>Log the meal and its time</li>
      <li>Record symptoms when they happen</li>
    </ul>
    <p class="project-caption">The screen uses fictional demo entries.</p>
  </div>
  <img class="phone" src="/screens/today.png" alt="GutFeeling Today screen showing meal and symptom diary actions" />
</div>

<!--
GutFeeling is a personal diary for people who want to notice whether meals and digestive symptoms occur around the same time. Recipe import saves typing, but every imported recipe remains a draft to review. A meal can be followed by more than one symptom check-in, including a later good moment.
-->

---

<div class="deck-split project-three project-findings">
  <div class="deck-copy">
    <p class="project-kicker">WHAT THE PROJECT FOUND</p>
    <h1>Context matters</h1>
    <ul class="project-list">
      <li><strong>Missing is unknown.</strong> A day without a check-in is not symptom-free.</li>
      <li><strong>Timing matters.</strong> Symptoms can begin hours after a meal.</li>
      <li><strong>Overlap has limits.</strong> Foods always eaten together cannot be separated.</li>
      <li><strong>Small samples stay uncertain.</strong> Counts are shown; no diagnosis is made.</li>
    </ul>
    <p class="project-caption">These are project findings, not clinical results.</p>
  </div>
  <img class="screen" src="/screens/pattern.png" alt="Example ingredient comparison showing similar rates and a co-occurring ingredient warning" />
</div>

<!--
The main analysis lesson is that the diary needs reliable comparisons: symptom moments with and without a meal ingredient. Empty days cannot be treated as symptom-free. If two ingredients always appear together, the app reports that they cannot be distinguished. The examples in this presentation are fictional and are not medical evidence.
-->

---

<div class="deck-split project-three project-status">
  <div class="deck-copy">
    <p class="project-kicker">MVP STATUS</p>
    <h1>A private, tested MVP</h1>
    <ul class="project-list">
      <li>The browser encrypts the diary before sync; the server stores ciphertext.</li>
      <li>Recipe crawling, ingredient review, symptom timing and reports are in place.</li>
      <li>Release CI passed 68 browser tests, 70 web unit tests, Go and Python checks, and the full Compose smoke test.</li>
    </ul>
    <p class="project-caption"><strong>Still to validate:</strong> real-user usability, clinical value, physical-device sync and recovery on the target host.</p>
  </div>
  <img class="phone" src="/screens/vault.png" alt="Encrypted diary unlock screen explaining that the server stores the encrypted vault" />
</div>

<!--
The MVP is suitable for self-hosted evaluation. It is not clinically validated and the automated test suite is not a substitute for real users. Before remote use with health data, the operator must verify HTTPS, second-device sync, backup recovery and the target host. The browser app also cannot protect an unlocked diary from a compromised device or a server that serves malicious JavaScript.
-->
