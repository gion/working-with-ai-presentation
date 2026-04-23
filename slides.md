---
theme: default
title: Working With AI
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: fade
mdc: true
fonts:
  sans: Inter
  mono: Fira Code
css: unocss
---

<style>
  :root {
    --color-bg: #0d0d0d;
    --color-accent: #f5a623;         /* primary — orange */
    --color-accent-blue: #3B8FD1;    /* Vorba Vine blue (available) */
    --color-accent-warm: #E85D5D;    /* Vorba Vine coral (available) */
    --color-accent-yellow: #F2C94C;  /* Vorba Vine yellow (available) */
    --color-accent2: #e8e8e8;
    --color-muted: #666;
    --color-card: #1a1a1a;
    --color-border: #2a2a2a;
  }

  .slidev-layout {
    background: var(--color-bg);
    color: var(--color-accent2);
    font-family: 'Inter', sans-serif;
    position: relative;
  }

  /* Corner watermark on every slide */
  .slidev-layout::before {
    content: '';
    position: absolute;
    bottom: 18px;
    right: 20px;
    width: 100px;
    height: 100px;
    background-image: url('/logo-transparent.webp');
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center;
    opacity: 0.2;
    pointer-events: none;
    z-index: 1;
    transform: rotate(-35deg);
    filter: blur(4px);
    width: 500px;
    height: 500px;

  }

  /* Opt-in big faded logo — add `class: logo-bg` to slide frontmatter */
  .slidev-layout.logo-bg::before {
    content: '';
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 75%;
    height: 75%;
    background-image: url('/logo-transparent.webp');
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center;
    opacity: 0.08;
    pointer-events: none;
    z-index: 0;
  }

  .slidev-layout.logo-bg > * {
    position: relative;
    z-index: 1;
  }

  h1 {
    color: #fff;
    font-size: 2.8rem !important;
    font-weight: 800 !important;
    line-height: 1.1 !important;
    letter-spacing: -0.03em;
  }

  h2 {
    color: var(--color-accent);
    font-size: 1rem !important;
    font-weight: 600 !important;
    text-transform: uppercase;
    letter-spacing: 0.12em;
    margin-bottom: 2rem !important;
  }

  h3 {
    color: #fff;
    font-size: 1.5rem !important;
    font-weight: 700 !important;
    margin-bottom: 0.75rem !important;
  }

  p, li {
    color: #aaa;
    font-size: 1rem;
    line-height: 1.7;
  }

  strong {
    color: #fff;
    font-weight: 600;
  }

  .accent { color: var(--color-accent); }
  .muted { color: var(--color-muted); font-size: 0.85rem; }
  .white { color: #fff; }

  .card {
    background: var(--color-card);
    border: 1px solid var(--color-border);
    border-radius: 12px;
    padding: 1.25rem 1.5rem;
  }

  .card-accent {
    background: var(--color-card);
    border: 1px solid var(--color-accent);
    border-radius: 12px;
    padding: 1.25rem 1.5rem;
  }

  .tag {
    display: inline-block;
    background: #1f1f1f;
    border: 1px solid #333;
    border-radius: 6px;
    padding: 0.2rem 0.6rem;
    font-size: 0.8rem;
    color: #aaa;
    font-family: 'Fira Code', monospace;
  }

  .rule {
    background: #111;
    border-left: 3px solid var(--color-accent);
    padding: 0.75rem 1.25rem;
    border-radius: 0 8px 8px 0;
    margin: 1rem 0;
    color: #fff;
    font-size: 1rem;
  }

  blockquote {
    border-left: 3px solid var(--color-accent) !important;
    background: #111 !important;
    padding: 0.75rem 1.25rem !important;
    border-radius: 0 8px 8px 0 !important;
    margin: 1rem 0 !important;
  }

  blockquote p {
    color: #ddd !important;
    font-style: italic;
    margin: 0 !important;
  }

  code {
    background: #1f1f1f !important;
    color: var(--color-accent) !important;
    border-radius: 4px;
    padding: 0.1em 0.35em;
    font-size: 0.9em;
  }

  .tomorrow {
    background: #0f1a0f;
    border: 1px solid #2a4a2a;
    border-radius: 10px;
    padding: 0.75rem 1.25rem;
    color: #7ec87e;
    font-size: 0.9rem;
    margin-top: 1.5rem;
  }

  .tomorrow::before {
    content: '→ do this tomorrow: ';
    font-weight: 700;
    color: #5ab05a;
  }
</style>

---
layout: center
class: text-center logo-bg
---

<!-- <div style="margin-bottom: 1rem">
  <span class="tag">developer</span>
  <span class="tag" style="margin-left: 0.5rem">2 years with AI</span>
  <span class="tag" style="margin-left: 0.5rem">just like you</span>
</div> -->

# Working With AI

<p style="color: #666; margin-top: 1.5rem; font-size: 1.1rem">
  A few mental shifts that actually changed how I work
</p>

<!--
Salut! Tema de azi e "Working With AI" — dar nu despre cele mai noi trend-uri, tool-uri... internetul e plin de ele.

In fiecare zi apare un nou tweet, un nou anunt de la vreo companie de AI, sau vre-un nou youtuber care iti propavaduieste "calea corecta"  in ale AI-ului.

Ideea e simplă: tool-urile se schimbă săptămânal. Modul în care gândești despre LLM-uri rămâne relevant. Asta vreau să vă las azi: câteva shift-uri mentale care chiar mi-au schimbat mie modul de lucru.
-->

---

## Who am I

<h1 style="margin-top: 1rem">Bogdan Gradinariu</h1>

<div style="margin-top: 2rem; font-size: 1.6rem; line-height: 2.2">
  <div v-click><s style="color: #666">Ai expert</s></div>
  <div v-click><s style="color: #666">Vibe evangelist</s></div>
  <div v-click><s style="color: #666">+20 billion tokens used</s></div>
  <div v-click style="color: #fff; font-weight: 600">software engineer</div>
</div>

<div v-click style="margin-top: 2rem; color: var(--color-accent); font-size: 1.2rem">
  @VorbaVine.ai
</div>

<!--
Eu sunt Bogdan.
 
Nu sunt expert,  guru si nici nu inventez metrici noi ca sa ma pozitionez eu mai sus decat voi.
- da... 20 miliarde de tokenuri... 🤦‍♂️ -

Nu o să mă numesc "AI expert" — sincer, nu cred că există o metodă reală să măsori expertiza în AI acum. Lucrurile se mișcă prea repede. 

Sunt developer. Folosesc AI serios de vreo 2 ani — la momentul ăsta e integrat în aproape tot ce fac.

Nu vreau să vă arăt tool-uri. Ele se schimbă de la o zi la alta. Vreau să împărtășesc câteva modele mentale care rămân relevante, care pe mine m-au ajutat cum sa abordez llm-urile.

Pe scurt: am învățat ceva, vreau să împărtășesc, hai să vorbim.
-->
---

## vorbavine.ai

<img src="/logo-transparent.webp" alt="logo vorba vine" style="max-width: 140px;">
<div style="display: flex; justify-content: center; margin-top: 0.5rem" v-click>
  <div style="max-width: 600px; text-align: center">
    <img src="/vorba-vine-screenshot.png" style="border-radius: 12px; width: 100%; box-shadow: 0 0 40px #0006" />
  </div>
</div>

<!--
Eu cu Gabi ne stim de ceva timp si am lucrat la mai multe proiecte impreuna. Si fara AI si mai nou cu AI :)

Insa, Vorba Vine este un proiect foarte fain unde am avut ocazia sa invat si sa aplic mai multe despre AI decat mi-as fi imaginat.

De la lucruri low level:
 - cum functioneaza
 - cum se trainuieste un model
 - overfitting... etc

La integrari avansate in flowuri de development
-->

---

## What we'll cover

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-top: 1rem">
  <div v-click class="card" style="display: flex; gap: 1rem; align-items: flex-start">
    <span style="font-size: 1.5rem">🎲</span>
    <div><strong>LLMs — what they actually are</strong><br><span class="muted">pattern matching, not truth</span></div>
  </div>
  <div v-click class="card" style="display: flex; gap: 1rem; align-items: flex-start">
    <span style="font-size: 1.5rem">🧠</span>
    <div><strong>Context is everything</strong><br><span class="muted">memory, attention, one topic per chat</span></div>
  </div>
  <div v-click class="card" style="display: flex; gap: 1rem; align-items: flex-start">
    <span style="font-size: 1.5rem">🪙</span>
    <div><strong>Tokens & efficiency</strong><br><span class="muted">less noise, better signal</span></div>
  </div>
  <div v-click class="card" style="display: flex; gap: 1rem; align-items: flex-start">
    <span style="font-size: 1.5rem">🔁</span>
    <div><strong>The workflow</strong><br><span class="muted">interview → artefact → fresh</span></div>
  </div>
</div>

<div v-click style="margin-top: 1.5rem; text-align: center; color: #666; font-size: 0.95rem">
  Then a short live demo + 3 things to try tomorrow.
</div>

<!--
Rapid peste ce o să parcurgem:

- Ce sunt LLM-urile de fapt — nu sunt un calculator
- Context-ul e totul — cum "ține minte" și cum se "diluează"
- Token-uri și eficiență — mai puțin zgomot, mai mult semnal
- Workflow — interview, artefact, session fresh

La final un demo scurt și 3 lucruri concrete pe care le puteți aplica de mâine.
-->

---
layout: center
class: text-center logo-bg
---

<h2>Part 1</h2>
<h1>What is an LLM, actually?</h1>

<!--
Începem cu cea mai importantă piesă: ce e de fapt un LLM.

Dacă plecați doar cu asta azi — e deja destul.
-->

---

## 2+2=?

<div style="display: flex; justify-content: center; margin-top: 0.5rem" v-click>
  <div style="max-width: 600px; text-align: center">
    <img src="/google-autocomplete.png" style="border-radius: 12px; width: 100%; box-shadow: 0 0 40px #0006" />
    <p class="muted" style="margin-top: 1rem">Pattern matching on human data — including human jokes, errors, and Radiohead albums</p>
  </div>
</div>

<!--
Daca intrebi un copil, stie cat face 2+2. 

Daca intrebi un LLM, stie ca face 4?  

NU -> depinde de datele cu care a fost antrenat.

Pentru mine a functionat anologia cu un autocomplete
-->

---

## LLMs — pattern matching, not truth

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; margin-top: 0.5rem">
<div>
  <div>
    <h3>What people think</h3>
    <p>A calculator with language skills.<br>Ask it something → get the right answer.</p>

  </div>
  <div v-click class="card" style="margin-top: 1rem">
    <p style="margin: 0"><strong>What it actually is:</strong><br>
    A very sophisticated autocomplete. It predicts the most statistically likely next token based on everything it was trained on.</p>
  </div>
  </div>
  <div v-click>
    <h3>Why this matters</h3>
    <p>It's <strong>non-deterministic.</strong></p>
    <div class="card" style="margin-top: 1rem">
      <p style="margin: 0; font-family: 'Fira Code'; font-size: 0.85rem; color: var(--color-accent)">
        "How many R's in strawberry?"<br>
        <span style="color: #666">→ sometimes 2, sometimes 3</span><br>
        <span style="color: #666">→ it's predicting, not counting</span>
      </p>
    </div>
  </div>
</div>

<!--
Majoritatea oamenilor tratează LLM-ul ca pe un calculator cu limbaj. Pui întrebare, primești răspuns corect.

Realitatea: e un autocomplete foarte sofisticat. Prezice cel mai probabil următorul token pe baza a tot ce a văzut în antrenament.

De ce contează? Pentru că e **non-determinist**. Aceeași întrebare, 10 session-uri diferite — poți primi 10 răspunsuri diferite.

Exemplul clasic: "câte R-uri sunt în strawberry?" Uneori îți zice 2, uneori 3. Nu numără — prezice. Țineți minte ideea asta pentru tot restul prezentării.
-->

---

## It defaults to the most common answer

<h3>The drift problem</h3>
<p>Without guidance, it drifts toward its training data's average.</p>

<div style="display: grid; grid-template-columns: 1.2fr 1fr; gap: 2rem; margin-top: 1rem">
  <div>
    <v-click>
      <div style="font-size: 1rem; line-height: 2">
        <p style="margin: 0">It'll write <strong>Jest</strong> tests in a <strong>Vitest</strong> project.</p>
        <p style="margin: 0">It'll reach for <strong>axios</strong> when you use native <strong>fetch</strong>.</p>
        <p style="margin: 0">It'll create <strong>classes</strong> in your <strong>functional</strong> codebase.</p>
      </div>
    </v-click>
    <v-click>
      <p style="margin-top: 1.25rem; color: var(--color-accent); font-size: 1rem">It's not wrong. It's just generic.</p>
    </v-click>
  </div>
  <v-click>
    <div class="card" style="border-color: #f5a62355">
      <p style="margin: 0; font-size: 0.85rem; color: #888">What it "knows":</p>
      <p style="margin: 0.5rem 0 0; font-family: 'Fira Code'; font-size: 0.9rem">Jest &nbsp;→&nbsp; <span style="color: #fff">847,000</span> repos</p>
      <p style="margin: 0.25rem 0 0; font-family: 'Fira Code'; font-size: 0.9rem">Vitest &nbsp;→&nbsp; <span style="color: #fff">42,000</span> repos</p>
      <p style="margin: 0.6rem 0 0; font-size: 0.85rem; color: #666">Guess which one it defaults to.</p>
    </div>
  </v-click>
</div>

<!--
Pentru că funcționează pe probabilități, LLM-ul trage spre media datelor de antrenament.

Astea sunt ex din web, dar poti imagina ceva din lumea voastra, de genul sa foloseasca `printf` in loc de metoda de logging

Nu e greșit — e doar generic. Iar generic, în context-ul vostru specific, înseamnă greșit.
-->

---

## So what do we do?

<div style="margin-top: 1rem">
  <div class="rule">
    No one-shot strategy on anything complex.
  </div>
  <v-click>
    <div class="rule" style="margin-top: 0.75rem">
      Name your stack. Name your conventions.<br>
      Don't assume it'll guess right — it'll guess average.
    </div>
  </v-click>
  <v-click>
    <p style="margin-top: 1.5rem">So give it more. But how much is too much?</p>
  </v-click>
</div>

<!--
Deci ce facem cu asta?

Primul: nu există one-shot pe ceva complex. Nu aștepți să ghicească din prima.

Al doilea — și ăsta e shift-ul real: spune-i stack-ul. Spune-i convențiile. Nu presupune că o să ghicească — pentru că o să ghicească *media*, nu ce vreți voi.

Vrei sa iti repare un bug? Da-i mai mult context despre proiect, ca sa stie unde sa se uite, ce convetnii sa foloseasca...

Deci îi dăm mai mult context. Dar cât e prea mult? Ceea ce ne duce frumos la următoarea idee...
-->

---

## Think WhatsApp — but nobody's reading the old messages

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; margin-top: 0.5rem">
  <div>
    <h3>What it feels like</h3>
    <p>You open a chat. You send a message. It replies. You reply. It remembers.</p>
    <p style="margin-top: 0.75rem">Just like a WhatsApp thread — the other side is "there," holding the conversation in their head.</p>
  </div>
  <div v-click>
    <h3>What actually happens</h3>
    <p>The LLM is <strong>stateless.</strong> Nothing is "there" between messages.</p>
    <p style="margin-top: 0.75rem">Every time you hit send, your client packages up <strong>the entire chat so far</strong> and ships it as one big prompt.</p>
    <div class="card" style="margin-top: 1rem; border-color: #f5a62355">
      <p style="margin: 0; font-family: 'Fira Code'; font-size: 0.85rem; line-height: 1.8">
        <span style="color: #666">msg 1 + msg 2 + msg 3 + ...</span><br>
        <span style="color: #fff">+ your new message</span><br>
        <span style="color: var(--color-accent)">→ sent as a single prompt</span>
      </p>
    </div>
  </div>
</div>

<v-click>
  <div class="rule" style="margin-top: 1.25rem">
    There's no "memory." There's just the transcript, re-sent every single turn.
  </div>
</v-click>

<!--
Înainte să vorbim despre context — o piesă mecanică pe care mulți nu o știu.

Oamenii tratează chat-ul cu un LLM ca pe un thread de WhatsApp. Scrii, răspunde, răspunzi, își amintește. De parcă de cealaltă parte ar fi cineva care "ține" conversația în cap.

Realitatea: LLM-ul e stateless. Între mesaje nu există nimic. De fiecare dată când apeși send, clientul împachetează tot chat-ul de până atunci și îl trimite ca un singur prompt mare.

Deci nu e "memorie" — e transcript, re-trimis la fiecare tură.

Asta face ca absolut tot ce urmează — context, tokeni, cost — să aibă sens. Când chat-ul crește, prompt-ul crește cu el. Tot ce-ai scris acum 15 mesaje încă e citit la fiecare răspuns. Și plătit la fiecare răspuns.
-->

---
layout: center
class: text-center logo-bg
---

<h2>Part 2</h2>
<h1>Context is everything</h1>

<!--
Am stabilit ce e un LLM. Acum: cum "ține minte" lucrurile. Spoiler — nu prea.

Și chiar când ține minte, atenția i se diluează. Două probleme, o singură regulă.
-->

---

## The new hire problem

<div style="display: grid; grid-template-columns: 1.2fr 1fr; gap: 2rem; margin-top: 0.5rem">
  <div>
    <h3>Every new chat</h3>
    <p>You're onboarding a junior colleague. From scratch. Every time.</p>
    <div style="margin-top: 1rem">
      <div v-click class="card" style="margin-bottom: 0.75rem; display: flex; gap: 0.75rem; align-items: center">
        <span>❌</span>
        <span>No memory of yesterday's conversation</span>
      </div>
      <div v-click class="card" style="margin-bottom: 0.75rem; display: flex; gap: 0.75rem; align-items: center">
        <span>❌</span>
        <span>No idea about your codebase or conventions</span>
      </div>
      <div v-click class="card" style="display: flex; gap: 0.75rem; align-items: center">
        <span>❌</span>
        <span>No knowledge of decisions made last week</span>
      </div>
    </div>
  </div>
  <div v-click>
    <blockquote>
      <p>You pay for that onboarding every single time you open a new chat.</p>
    </blockquote>
    <div class="rule" style="margin-top: 1.5rem">
      Always give context upfront.<br>Don't assume it remembers anything.
    </div>
  </div>
</div>

<!--
Fiecare chat nou e ca și cum ai face onboarding unui coleg junior. De la zero. De fiecare dată.

Nu știe de conversația de ieri. Nu știe codebase-ul vostru. Nu știe ce ați decis săptămâna trecută.

Și plătești onboarding-ul ăsta de fiecare dată când deschizi un chat nou. Nu cu bani — cu context lipsă și cu răspunsuri mai slabe.

Regula: dă-i context din start. Nu presupune că își amintește ceva. Pentru că nu își amintește.
-->

---

## But its memory isn't infinite either

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; margin-top: 0.5rem">
  <div>
    <h3>The analogy</h3>
    <p>Imagine you're a consultant reviewing a contract. But you can only hold <strong>90 pages</strong> in your head at once.</p>
    <div v-click class="card" style="margin-top: 1rem">
      <p style="margin: 0">If the contract is 100 pages — by the time you reach the end, you've forgotten the clauses at the beginning.</p>
    </div>
    <div v-click class="card" style="margin-top: 0.75rem; border-color: #f5a62355">
      <p style="margin: 0">Now imagine someone <strong>keeps adding pages mid-review.</strong></p>
      <p style="margin: 0.5rem 0 0; color: #666; font-size: 0.85rem">That's what happens when you keep the same chat open for days.</p>
    </div>
  </div>
  <div v-click>
    <h3>The technical reality</h3>
    <p>It doesn't literally forget. But <strong>attention degrades.</strong></p>
    <p style="margin-top: 0.75rem">The more you put in, the less it "sees" any single thing.</p>
    <div style="margin-top: 1.5rem; display: flex; flex-direction: column; gap: 0.5rem">
      <div style="display: flex; align-items: center; gap: 1rem">
        <div style="width: 80px; font-size: 0.8rem; color: #666; text-align: right">short</div>
        <div style="flex: 1; height: 8px; background: linear-gradient(to right, #5ab05a, #5ab05a); border-radius: 4px"></div>
        <div style="width: 60px; font-size: 0.8rem; color: #5ab05a">high recall</div>
      </div>
      <div style="display: flex; align-items: center; gap: 1rem">
        <div style="width: 80px; font-size: 0.8rem; color: #666; text-align: right">long</div>
        <div style="flex: 1; height: 8px; background: linear-gradient(to right, #5ab05a 30%, #f5a623 60%, #e05a5a); border-radius: 4px"></div>
        <div style="width: 60px; font-size: 0.8rem; color: #e05a5a">noise wins</div>
      </div>
    </div>
    <div class="rule" style="margin-top: 1.5rem">
      High signal, low noise.<br>Give it exactly what it needs.
    </div>
  </div>
</div>

<!--
Deci dăm context la fiecare chat nou. Dar atenție — nu putem nici să umplem chat-ul la infinit.

Analogie: ești consultant, revizuiești un contract. Dar poți ține în cap doar 90 de pagini simultan.

Dacă contractul are 100 de pagini — când ajungi la final, ai uitat clauzele de la început.

Acum imaginează-ți că cineva îți tot bagă pagini noi în timp ce citești. Asta se întâmplă când ții același chat deschis zile întregi.

Tehnic: nu uită literalmente. Dar atenția se diluează. Cu cât pui mai mult în context, cu atât "vede" mai slab fiecare piesă individuală.

Regula: high signal, low noise. Dă-i exact ce-i trebuie, nimic în plus.
-->

---

## One topic = one chat

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; margin-top: 0.5rem">
  <div>
    <h3>What most people do</h3>
    <div class="card" style="margin-top: 0.75rem; font-size: 0.9rem">
      <p style="color: #888; margin: 0">Planning a Rome trip →</p>
      <p style="color: #aaa; margin: 0.3rem 0">Set dates, hotels, highlights...</p>
      <p style="color: #aaa; margin: 0">... 20 messages later ...</p>
      <p style="color: var(--color-accent); margin: 0.3rem 0">"Actually, what if I go to Paris instead?"</p>
    </div>
    <p v-click style="margin-top: 1rem; font-size: 0.9rem">It works. But all that Rome context is still being read on every single reply. Making answers less precise.</p>
  </div>
  <div v-click>
    <h3>What you should do</h3>
    <div class="card" style="margin-top: 0.75rem">
      <p style="margin: 0">A fresh session with just the Paris context would be sharper, faster, and cheaper.</p>
    </div>
    <div class="rule" style="margin-top: 1rem">
      One topic = one chat.<br>Switch subjects? Open a new window.
    </div>
    <div class="tomorrow">
      Next time you catch yourself switching topics in the same chat — stop, open a new one.
    </div>
  </div>
</div>

<!--
Scenariu: planificați o vacanță la Roma. Stabiliți datele, hotelurile, highlight-urile... 20 de mesaje mai târziu îi ziceți "de fapt, dacă merg la Paris?"

Funcționează. Dar tot context-ul legat de Roma e încă citit la fiecare răspuns. Răspunsurile devin mai puțin precise.

Ce ar fi corect: chat nou, doar cu context-ul pentru Paris. Mai ascuțit, mai rapid, mai ieftin.

Regula: un subiect = un chat. Schimbi subiectul? Fereastră nouă.

Ăsta e primul lucru pe care vreau să-l încercați de mâine. Când vă prindeți că ați schimbat subiectul în același chat — stop, deschideți unul nou.
-->

---

## Same thing, coding edition

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; margin-top: 0.5rem">
  <div>
    <h3>The scenario</h3>
    <div class="card" style="margin-top: 0.75rem; font-size: 0.9rem">
      <p style="color: #888; margin: 0">Message 1–15:</p>
      <p style="color: #aaa; margin: 0.3rem 0">Debugging a Redis cache miss. Deep dive into TTLs, serialisation, eviction policy...</p>
      <p style="color: #7ec87e; margin: 0.3rem 0">Found it. Fixed.</p>
      <p style="color: #888; margin: 0.75rem 0 0">Message 16, same window:</p>
      <p style="color: var(--color-accent); margin: 0.3rem 0">"Now help me refactor this auth middleware."</p>
    </div>
  </div>
  <div v-click>
    <h3>What just happened</h3>
    <p>The chat still carries all the Redis context.</p>
    <p style="margin-top: 0.75rem">The LLM will <strong>subtly</strong> assume Redis is involved in auth too.</p>
    <div class="card" style="margin-top: 1rem; border-color: #e05a5a55">
      <p style="margin: 0; font-size: 0.9rem">You'll get caching suggestions for a problem that has nothing to do with caching.</p>
    </div>
    <div class="rule" style="margin-top: 1rem">
      Same lesson. New window. Always.
    </div>
  </div>
</div>

<!--
Și același lucru se întâmplă în cod — poate chiar mai des.

15 mesaje în care debug-uiați un cache miss la Redis. Ați intrat în TTL-uri, serializare, eviction policy. L-ați găsit, l-ați rezolvat.

Aceeași fereastră, mesajul 16: "acum ajută-mă să refactorizez middleware-ul de auth."

Chat-ul încă are tot context-ul despre Redis. LLM-ul, subtil, o să presupună că Redis e implicat și în auth. O să primiți sugestii de caching pentru o problemă care n-are nicio legătură cu caching-ul.

Exact ca la Roma-Paris. Doar că aici doare mai mult.

Morala e aceeași: fereastră nouă. Întotdeauna.
-->

---
layout: center
class: text-center logo-bg
---

<h2>Part 3</h2>
<h1>Tokens & Efficiency</h1>

<!--
Partea asta e mai tehnică — cum funcționează costul și de ce "mai puțin" înseamnă de multe ori "mai bine".
-->

---

## Less is more

<div style="display: grid; grid-template-columns: 1fr 1fr; margin-top: 0.5rem">
  <div>
    <h3>What are tokens?</h3>
    <p>The unit of cost and capacity. Roughly <strong>1 token ≈ 1 word.</strong></p>
    <p style="margin-top: 0.75rem">Applies to everything — text, web searches, document parsing, image generation.</p>

  </div>
  <div style="display: flex; flex-direction: column; gap: 1rem;">
    <div v-click class="card" style="margin-top: 1rem; border-color: #e05a5a55">
      <p style="margin: 0; color: #e08a8a; font-size: 0.9rem"><strong>The anti-pattern</strong></p>
      <p style="margin: 0.5rem 0 0; font-size: 0.9rem">"Read this 200-page supplier spec and tell me if it's ok."</p>
      <p style="margin: 0.5rem 0 0; color: #666; font-size: 0.85rem">Expensive. Slow. Vague answer.</p>
    </div>
  <div v-click>
    <div class="card" style="border-color: #5ab05a55">
      <p style="margin: 0; color: #7ec87e; font-size: 0.9rem"><strong>The pattern</strong></p>
      <p style="margin: 0.5rem 0 0; font-size: 0.9rem">"Using the search tool, find the tolerances section of this spec. List anything that conflicts with our standard and flag the red flags."</p>
      <p style="margin: 0.5rem 0 0; color: #666; font-size: 0.85rem">Precise. Cheap. Actionable answer.</p>
    </div>
    <div v-click class="rule" style="margin-top: 1rem">
      Give it the map. Let it read what it needs.
    </div>
  </div>
  </div>
</div>

<!--
Token-urile sunt unitatea de cost și de capacitate. Aproximativ 1 token ≈ 1 cuvânt. Se aplică la tot — text, web search, parsare de documente, generare de imagini.

Anti-pattern: "Citește spec-ul ăsta de 200 de pagini de la supplier și zi-mi dacă e ok." Scump, lent, răspuns vag.

Pattern: "Folosind tool-ul de search, găsește secțiunea de tolerances. Listează ce intră în conflict cu standardul nostru și marchează red flag-urile." Precis, ieftin, răspuns acționabil.

 de ex, poate chiar poti sa ii zici "uite-te la intre liniile 56-80" si e deja mult mai eficient

Ideea: dă-i harta, lasă-l să citească ce-i trebuie. Nu-l pune să înghită tot.
-->

---
layout: center
class: text-center logo-bg
---

<h2>Part 4</h2>
<h1>The workflow</h1>

<p style="color: #888; margin-top: 1rem; font-size: 1.1rem">
  interview → artefact → fresh session
</p>

<!--
Acum punem totul cap la cap. Un singur workflow, trei piese. Fiecare sesiune devine mai bună decât cea anterioară.
-->

---

## Don't execute. Explore first.

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; margin-top: 0.5rem">
  <div class="card" style="border-color: #e05a5a55">
    <p style="color: #e08a8a; font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.1em; margin: 0 0 0.75rem">Without</p>
    <p style="font-style: italic; color: #aaa; margin: 0">"Build me a data pipeline for CAN bus logs."</p>
    <v-click>
      <div style="margin-top: 1rem">
        <p style="font-size: 0.85rem; color: #666; margin: 0">→ It makes assumptions</p>
        <p style="font-size: 0.85rem; color: #666; margin: 0.25rem 0">→ Builds something generic</p>
        <p style="font-size: 0.85rem; color: #666; margin: 0.25rem 0">→ You rework it mid-build</p>
      </div>
    </v-click>
  </div>
  <div class="card" style="border-color: #5ab05a55">
    <p style="color: #7ec87e; font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.1em; margin: 0 0 0.75rem">With</p>
    <p style="font-style: italic; color: #aaa; margin: 0">"I need to build a data pipeline for CAN bus logs. Before we start, ask me everything you need to know."</p>
    <v-click>
      <div style="margin-top: 1rem">
        <p style="font-size: 0.85rem; color: #666; margin: 0">→ It asks: what format are the logs?</p>
        <p style="font-size: 0.85rem; color: #666; margin: 0.25rem 0">→ What's the downstream consumer?</p>
        <p style="font-size: 0.85rem; color: #666; margin: 0.25rem 0">→ Real-time or batch?</p>
      </div>
    </v-click>
  </div>
</div>

<v-click>
  <div class="rule" style="margin-top: 1.25rem">
    That list of questions is what a good new teammate would ask on day one.
  </div>
</v-click>

<v-click>
  <div class="tomorrow">
    For your next complex task: "Before we begin, ask me everything you need to know."
  </div>
</v-click>

<!--
Scenariu: "Fă-mi un data pipeline pentru CAN bus logs."

Fără context: face presupuneri, construiește ceva generic, refaceți jumătate la mijloc.

Cu interview approach: "Am nevoie de un data pipeline pentru CAN bus logs. Înainte să începem, întreabă-mă tot ce-ți trebuie să știi."

Și atunci vine cu întrebări: ce format au log-urile? Cine e consumatorul downstream? Real-time sau batch?

Lista aia de întrebări e exact ce ar întreba un coleg bun în prima zi de muncă. Iar răspunsurile voastre devin specificația.

Al doilea lucru de încercat mâine: pentru următorul task complex — "înainte să începem, întreabă-mă tot ce-ți trebuie."
-->

---

## The chat is throwaway

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; margin-top: 0.5rem">
  <div>
    <h3>The problem</h3>
    <p>Every useful conversation ends. The context disappears. Next session starts from zero.</p>
    <div v-click class="card" style="margin-top: 1rem">
      <p style="margin: 0">What if you distilled the important parts into a file that you can hand to any future session?</p>
    </div>
  </div>
  <div v-click>
    <h3>The artefact</h3>
    <p>Usually a <strong>markdown file.</strong> Easy for both humans and LLMs to read and write. Compact.</p>
    <p style="margin-top: 0.75rem">Can be an implementation plan, a decision log, a project summary — whatever that session produced.</p>
    <div class="tomorrow">
      At the end of your next useful chat: "Summarise everything we decided into a structured markdown file."
    </div>
  </div>
</div>

<!--
Problema: fiecare conversație utilă se termină. Context-ul dispare. Session-ul următor începe de la zero.

Soluția: distilează părțile importante într-un fișier pe care-l poți da oricărui session viitor.

De obicei un fișier markdown. Ușor de citit și scris — pentru oameni și pentru LLM-uri. Compact.

Poate fi un implementation plan, un decision log, un project summary — orice a produs session-ul ăla util.

Al treilea lucru de încercat mâine: la sfârșitul unui chat util — "sumarizează tot ce am decis într-un fișier markdown structurat."
-->

---

## Everything connects

<div style="display: flex; justify-content: center; margin-top: 0.75rem">
  <div style="max-width: 680px; width: 100%">
    <div style="display: flex; flex-direction: column; gap: 0.6rem">
      <div v-click class="card" style="display: flex; gap: 1rem; align-items: center">
        <span style="font-size: 1.2rem">🎤</span>
        <div><strong>Interview approach</strong> <span class="muted">— extract knowns and unknowns</span></div>
      </div>
      <div v-click style="text-align: center; color: var(--color-accent)">↓</div>
      <div v-click class="card" style="display: flex; gap: 1rem; align-items: center">
        <span style="font-size: 1.2rem">📄</span>
        <div><strong>Generate artefact</strong> <span class="muted">— implementation plan, decision log</span></div>
      </div>
      <div v-click style="text-align: center; color: var(--color-accent)">↓</div>
      <div v-click class="card" style="display: flex; gap: 1rem; align-items: center">
        <span style="font-size: 1.2rem">🔁</span>
        <div><strong>Refine across fresh sessions</strong> <span class="muted">— each one sharper</span></div>
      </div>
      <div v-click style="text-align: center; color: var(--color-accent)">↓</div>
      <div v-click class="card-accent" style="display: flex; gap: 1rem; align-items: center">
        <span style="font-size: 1.2rem">✅</span>
        <div><strong>Execute</strong> <span class="muted">— requirements are locked, no surprises</span></div>
      </div>
    </div>
  </div>
</div>

<!--
Toate piesele se leagă:

Interview approach — extragi ce știi și ce nu știi.
Apoi artefact — implementation plan, decision log.
Rafinezi peste mai multe session-uri fresh — fiecare mai ascuțit decât precedentul.
Și abia apoi execuți — cu requirements-urile locked, fără surprize.

Ăsta e flow-ul. Nu e rocket science. Dar disciplina de a-l urma face toată diferența.

Analogie: să schimbi requirements-urile în timpul build-ului e ca și cum ai schimba planul casei după ce sunt deja zidurile ridicate. Se poate — dar te costă.
-->

---
layout: center
class: text-center logo-bg
---

<h2>Bonus — if there's time</h2>
<h1>agents.md — a README for your LLM</h1>

<div style="max-width: 720px; margin: 1.5rem auto 0; text-align: left">
  <div v-click class="card" style="margin-bottom: 0.75rem">
    <p style="margin: 0"><strong>The problem:</strong> LLMs can read your entire codebase for context — but it's slow, expensive, and inconsistent.</p>
  </div>
  <div v-click class="card" style="margin-bottom: 0.75rem">
    <p style="margin: 0"><strong>The idea:</strong> a file that describes the map of your project — tech used, architectural decisions, "don't do X, we use Y".</p>
  </div>
  <div v-click class="card-accent">
    <p style="margin: 0"><strong>Not</strong> part of the agent. <strong>Not</strong> a system prompt. Part of the <strong>project</strong>. Team-owned. Evolves with the code.</p>
  </div>
</div>

<div v-click class="rule" style="margin-top: 1.25rem; text-align: center; max-width: 720px; margin-left: auto; margin-right: auto">
  Same pattern as the artefact strategy — scaled up to the team.
</div>

<!--
O ultimă idee dacă mai avem timp — agents.md.

Problema: LLM-urile pot citi tot codebase-ul ca să înțeleagă proiectul. Dar e scump, e lent, și răspunsurile pot varia.

Soluția: un fișier în proiect care descrie harta — ce tech folosiți, ce decizii de arhitectură ați luat, ce să nu facă. Un README pentru LLM-uri.

Nu e parte din agent, nu e parte din system prompt. E parte din proiect. Team-owned. Evoluează cu codul.

E exact același pattern ca artefact strategy — doar scalat la nivel de echipă.
-->

---
layout: center
class: text-center logo-bg
---

<h2>Live</h2>
<h1>Let's see it in action</h1>

<p style="color: #666; margin-top: 1.5rem; font-size: 1.1rem; max-width: 520px; margin-left: auto; margin-right: auto">
  A short demo — interview approach + artefact strategy, end to end.
</p>

<!--
OK, acum să vă arăt live ce înseamnă interview approach + artefact strategy pe un caz concret. Durează vreo 5 minute.

[DEMO]

După demo revenim scurt cu 3 lucruri concrete pe care să le încercați de mâine.
-->

---
layout: center
class: text-center logo-bg
---

<h2>Quick recap</h2>
<h1>Do this tomorrow</h1>

<!--
Recap rapid. Trei lucruri pe care să le încercați de mâine.
-->

---

## Three things. Starting Monday.

<div style="display: flex; flex-direction: column; gap: 1rem; margin-top: 0.75rem; max-width: 680px; margin-left: auto; margin-right: auto">
  <div v-click class="card" style="display: flex; gap: 1.25rem; align-items: flex-start">
    <span style="font-size: 1.5rem; min-width: 2rem">1️⃣</span>
    <div>
      <strong>One topic = one chat</strong>
      <p style="margin: 0.25rem 0 0; font-size: 0.9rem">When you switch subjects, open a new window. Context you don't need costs you.</p>
    </div>
  </div>
  <div v-click class="card" style="display: flex; gap: 1.25rem; align-items: flex-start">
    <span style="font-size: 1.5rem; min-width: 2rem">2️⃣</span>
    <div>
      <strong>Start complex tasks with the interview prompt</strong>
      <p style="margin: 0.25rem 0 0; font-size: 0.9rem; font-style: italic; color: #888">"Before we begin, ask me everything you need to know."</p>
    </div>
  </div>
  <div v-click class="card" style="display: flex; gap: 1.25rem; align-items: flex-start">
    <span style="font-size: 1.5rem; min-width: 2rem">3️⃣</span>
    <div>
      <strong>End useful chats with an artefact</strong>
      <p style="margin: 0.25rem 0 0; font-size: 0.9rem; font-style: italic; color: #888">"Summarise everything we decided into a structured markdown file."</p>
    </div>
  </div>
</div>

<!--
Unu — un subiect = un chat. Când schimbi subiectul, fereastră nouă. Context-ul pe care nu-l folosești te costă în precizie.

Doi — task-urile complexe le începi cu interview prompt-ul — "înainte să începem, întreabă-mă tot ce-ți trebuie."

Trei — chat-urile utile le închei cu un artefact — "sumarizează tot ce am decis într-un fișier markdown structurat."

Atât. Trei reguli simple. Impact mare.
-->

---
layout: center
class: text-center logo-bg
---

<div style="margin-bottom: 1.5rem">
  <span class="tag">there's a lot more</span>
</div>

# That's a start.

<p style="color: #555; margin-top: 1.5rem; max-width: 480px; margin-left: auto; margin-right: auto">
  Tools will keep changing. These fundamentals won't.<br>
  Questions?
</p>

<!--
Astea sunt fundamentele. Mai sunt multe lucruri de discutat, dar fără astea restul n-are sens.

Tool-urile se vor schimba. Fundamentele astea nu.

Întrebări?
-->
