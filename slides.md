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
    --color-accent: #f5a623;
    --color-accent2: #e8e8e8;
    --color-muted: #666;
    --color-card: #1a1a1a;
    --color-border: #2a2a2a;
  }

  .slidev-layout {
    background: var(--color-bg);
    color: var(--color-accent2);
    font-family: 'Inter', sans-serif;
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
class: text-center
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
  <div v-click><s style="color: #666">Vibe engineer</s></div>
  <div v-click><s style="color: #666">+20 bilion tokens used</s></div>
  <div v-click style="color: #fff; font-weight: 600">software engineer</div>
</div>

<div v-click style="margin-top: 2rem; color: var(--color-accent); font-size: 1.2rem">
  @VorbaVine.ai
</div>

<!--
Eu sunt Bogdan.
 
Nu sunt expert,  guru si nici nu inventez metrici noi ca sa ma pozitionez eu mai sus decat voi.
- da... 20 milioane de tokenuri... 🤦‍♂️ -

Nu o să mă numesc "AI expert" — sincer, nu cred că există o metodă reală să măsori expertiza în AI acum. Lucrurile se mișcă prea repede. 

Sunt developer. Folosesc AI serios de vreo 2 ani — la momentul ăsta e integrat în aproape tot ce fac.

Nu vreau să vă arăt tool-uri. Ele se schimbă de la o zi la alta. Vreau să împărtășesc câteva modele mentale care rămân relevante, care pe mine m-au ajutat cum sa abordez llm-urile.

Pe scurt: am învățat ceva, vreau să împărtășesc, hai să vorbim.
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
    <div><strong>Context & memory</strong><br><span class="muted">the new hire problem</span></div>
  </div>
  <div v-click class="card" style="display: flex; gap: 1rem; align-items: flex-start">
    <span style="font-size: 1.5rem">📖</span>
    <div><strong>The 100-page book problem</strong><br><span class="muted">why sessions go stale</span></div>
  </div>
  <div v-click class="card" style="display: flex; gap: 1rem; align-items: flex-start">
    <span style="font-size: 1.5rem">🪙</span>
    <div><strong>Tokens & efficiency</strong><br><span class="muted">less noise, better signal</span></div>
  </div>
  <div v-click class="card" style="display: flex; gap: 1rem; align-items: flex-start">
    <span style="font-size: 1.5rem">🎤</span>
    <div><strong>The interview approach</strong><br><span class="muted">don't execute, explore first</span></div>
  </div>
  <div v-click class="card" style="display: flex; gap: 1rem; align-items: flex-start">
    <span style="font-size: 1.5rem">📄</span>
    <div><strong>Artefact strategy</strong><br><span class="muted">the chat is throwaway</span></div>
  </div>
</div>

<!--
Rapid peste ce o să parcurgem:

- Ce sunt LLM-urile de fapt — spoiler, nu sunt un calculator
- Context și memorie — problema angajatului nou
- Problema cărții de 100 de pagini — de ce se "diluează" chat-urile lungi
- Token-uri și eficiență — mai puțin zgomot, mai mult semnal
- The interview approach — nu executa, întâi explorează
- Artefact strategy — chat-ul e de aruncat, artefact-ul rămâne

La final o să aveți 3 lucruri concrete pe care le puteți aplica de mâine.
-->

---
layout: center
class: text-center
---

<h2>Part 1</h2>
<h1>What is an LLM, actually?</h1>

<!--
Începem cu cea mai importantă piesă: ce e de fapt un LLM.

Dacă plecați doar cu asta azi — e deja destul.
-->

---

## LLMs — pattern matching, not truth

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; margin-top: 0.5rem">
  <div>
    <h3>What people think</h3>
    <p>A calculator with language skills.<br>Ask it something → get the right answer.</p>

    <div v-click class="card" style="margin-top: 1rem">
      <p style="margin: 0"><strong>What it actually is:</strong><br>
      A very sophisticated autocomplete. It predicts the most statistically likely next token based on everything it was trained on.</p>
    </div>
  </div>
  <div v-click>
    <h3>Why this matters</h3>
    <p>It's <strong>non-deterministic.</strong></p>
    <p style="margin-top: 0.75rem">Ask the same question in 10 different sessions — you might get 10 different answers.</p>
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

De ce contează? Pentru că e non-determinist. Aceeași întrebare, 10 session-uri diferite — poți primi 10 răspunsuri diferite.

Exemplul clasic: "câte R-uri sunt în strawberry?" Uneori îți zice 2, uneori 3. Nu numără — prezice. Țineți minte ideea asta pentru tot restul prezentării.
-->

---

## It defaults to the most common answer

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; margin-top: 0.5rem">
  <div>
    <h3>The drift problem</h3>
    <p>Without guidance, it drifts toward its training data's average.</p>
    <div v-click class="card" style="margin-top: 1rem; border-color: #f5a62355">
      <p style="margin: 0; font-size: 0.9rem">Ask it to write a thread-safe queue →</p>
      <p style="margin: 0.5rem 0 0; color: #aaa; font-size: 0.9rem">It reaches for <code>std::mutex</code> with manual memory management.</p>
      <p style="margin: 0.5rem 0 0; color: #666; font-size: 0.85rem">Because that's what 90% of Stack Overflow looks like.</p>
    </div>
    <div v-click class="card" style="margin-top: 0.75rem">
      <p style="margin: 0; font-size: 0.9rem">Your codebase uses a lock-free ring buffer with a custom allocator.</p>
      <p style="margin: 0.5rem 0 0; color: var(--color-accent); font-size: 0.9rem">It's not wrong. It's just generic.</p>
    </div>
  </div>
  <div v-click>
    <h3>The key takeaway</h3>
    <div class="rule">
      No one-shot strategy on anything complex.
    </div>
    <p style="margin-top: 1rem">The simpler the prompt, the more accurate the answer.</p>
    <p style="margin-top: 0.75rem">More complexity → more ways to get it wrong.</p>
    <p style="margin-top: 0.75rem; color: #666; font-size: 0.9rem">And your 10th message in a chat? The actual prompt is the sum of all previous messages. Which leads us to...</p>
  </div>
</div>

<!--
Pentru că funcționează pe probabilități, LLM-ul trage spre media datelor de antrenament.

Exemplu: îi ceri un thread-safe queue. O să-ți scrie cu std::mutex și memory management manual — pentru că 90% din Stack Overflow așa arată.

Dar în codebase-ul vostru aveți un lock-free ring buffer cu un allocator custom. Soluția lui nu e greșită — e generică. Iar generic, în contextul vostru specific, înseamnă greșit.

Concluzia: nu există one-shot pe ceva complex. Cu cât prompt-ul e mai simplu, cu atât răspunsul e mai precis. Cu cât adaugi complexitate, cu atât cresc modurile în care poate da greș.

Și atenție — la al 10-lea mesaj în chat, prompt-ul real e suma tuturor mesajelor anterioare. Ceea ce ne duce frumos la următoarea idee...
-->

---

## Even Google knows 2+2=5

<div style="display: flex; justify-content: center; margin-top: 0.5rem">
  <div style="max-width: 600px; text-align: center">
    <img src="/google-autocomplete.png" style="border-radius: 12px; width: 100%; box-shadow: 0 0 40px #0006" />
    <p class="muted" style="margin-top: 1rem">Pattern matching on human data — including human jokes, errors, and Radiohead albums</p>
  </div>
</div>

<!--
Screenshot clasic. Google autocomplete "zice" că 2+2=5 — pentru că asta apare frecvent în text online. Glume, referințe la Radiohead, greșeli.

Nu e că Google sau un LLM nu "știe" matematică. Prezice ce urmează pe baza a ce a văzut. Iar oamenii au scris 2+2=5 de foarte multe ori, din multe motive.

Morala: datele de antrenament sunt oameni. Glumele lor, greșelile lor, referințele culturale — toate sunt acolo.
-->

---
layout: center
class: text-center
---

<h2>Part 2</h2>
<h1>Context & Memory</h1>

<!--
Am stabilit ce e un LLM. Acum: cum "ține minte" lucrurile. Spoiler — nu prea.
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
layout: center
class: text-center
---

<h2>Part 3</h2>
<h1>The 100-page book problem</h1>

<!--
Am văzut că chat-urile "uită" când le închizi. Dar există și o a doua problemă, mai subtilă — ce se întâmplă când un chat devine prea lung.
-->

---

## Your memory isn't infinite either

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
Analogie: ești consultant, revizuiești un contract. Dar poți ține în cap doar 90 de pagini simultan.

Dacă contractul are 100 de pagini — când ajungi la final, ai uitat clauzele de la început.

Acum imaginează-ți că cineva îți tot bagă pagini noi în timp ce citești. Asta se întâmplă când ții același chat deschis zile întregi.

Tehnic: nu uită literalmente. Dar atenția se diluează. Cu cât pui mai mult în context, cu atât "vede" mai slab fiecare piesă individuală.

Regula: high signal, low noise. Dă-i exact ce-i trebuie, nimic în plus.
-->

---

## So what do you do?

<div style="display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 1.25rem; margin-top: 1rem">
  <div v-click class="card" style="text-align: center; padding: 1.5rem 1rem">
    <div style="font-size: 2rem; margin-bottom: 0.75rem">📝</div>
    <strong>Write it down</strong>
    <p style="margin-top: 0.5rem; font-size: 0.9rem">Distil what matters from the conversation into a structured file</p>
  </div>
  <div v-click class="card" style="text-align: center; padding: 1.5rem 1rem">
    <div style="font-size: 2rem; margin-bottom: 0.75rem">🔄</div>
    <strong>Close the chat</strong>
    <p style="margin-top: 0.5rem; font-size: 0.9rem">The chat is throwaway. The artefact is what you own.</p>
  </div>
  <div v-click class="card" style="text-align: center; padding: 1.5rem 1rem">
    <div style="font-size: 2rem; margin-bottom: 0.75rem">🚀</div>
    <strong>Start fresh</strong>
    <p style="margin-top: 0.5rem; font-size: 0.9rem">New session + artefact = full context, zero noise</p>
  </div>
</div>

<div v-click class="rule" style="margin-top: 1.5rem; text-align: center">
  This is the artefact strategy. We'll come back to it.
</div>

<!--
Răspunsul, în trei pași:

Unu — scrii lucrurile importante într-un fișier structurat. Distilezi conversația.
Doi — închizi chat-ul. Chat-ul e de aruncat. Fișierul e ce rămâne.
Trei — session nou, îi dai fișierul, continui de acolo.

Asta e artefact strategy. Revenim la ea în detaliu mai târziu.
-->

---
layout: center
class: text-center
---

<h2>Part 4</h2>
<h1>Tokens & Efficiency</h1>

<!--
Partea asta e mai tehnică — cum funcționează costul și de ce "mai puțin" înseamnă de multe ori "mai bine".
-->

---

## Less is more

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; margin-top: 0.5rem">
  <div>
    <h3>What are tokens?</h3>
    <p>The unit of cost and capacity. Roughly <strong>1 token ≈ 1 word.</strong></p>
    <p style="margin-top: 0.75rem">Applies to everything — text, web searches, document parsing, image generation.</p>

    <div v-click class="card" style="margin-top: 1rem; border-color: #e05a5a55">
      <p style="margin: 0; color: #e08a8a; font-size: 0.9rem"><strong>The anti-pattern</strong></p>
      <p style="margin: 0.5rem 0 0; font-size: 0.9rem">"Read this 200-page supplier spec and tell me if it's ok."</p>
      <p style="margin: 0.5rem 0 0; color: #666; font-size: 0.85rem">Expensive. Slow. Vague answer.</p>
    </div>
  </div>
  <div v-click>
    <h3 style="visibility: hidden">spacer</h3>
    <p style="visibility: hidden">spacer</p>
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

<!--
Token-urile sunt unitatea de cost și de capacitate. Aproximativ 1 token ≈ 1 cuvânt. Se aplică la tot — text, web search, parsare de documente, generare de imagini.

Anti-pattern: "Citește spec-ul ăsta de 200 de pagini de la supplier și zi-mi dacă e ok." Scump, lent, răspuns vag.

Pattern: "Folosind tool-ul de search, găsește secțiunea de tolerances. Listează ce intră în conflict cu standardul nostru și marchează red flag-urile." Precis, ieftin, răspuns acționabil.

Ideea: dă-i harta, lasă-l să citească ce-i trebuie. Nu-l pune să înghită tot.
-->

---
layout: center
class: text-center
---

<h2>Part 5</h2>
<h1>The Interview Approach</h1>

<!--
Următorul shift — poate cel mai important pentru task-uri complexe.
-->

---

## Don't execute. Explore first.

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; margin-top: 0.5rem">
  <div class="card" style="border-color: #e05a5a55">
    <p style="color: #e08a8a; font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.1em; margin: 0 0 0.75rem">Without</p>
    <p style="font-style: italic; color: #aaa; margin: 0">"Build me a data pipeline for CAN bus logs."</p>
    <div v-click style="margin-top: 1rem">
      <p style="font-size: 0.85rem; color: #666; margin: 0">→ It makes assumptions</p>
      <p style="font-size: 0.85rem; color: #666; margin: 0.25rem 0">→ Builds something generic</p>
      <p style="font-size: 0.85rem; color: #666; margin: 0.25rem 0">→ You rework it mid-build</p>
    </div>
  </div>
  <div class="card" style="border-color: #5ab05a55">
    <p style="color: #7ec87e; font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.1em; margin: 0 0 0.75rem">With</p>
    <p style="font-style: italic; color: #aaa; margin: 0">"I need to build a data pipeline for CAN bus logs. Before we start, ask me everything you need to know."</p>
    <div v-click style="margin-top: 1rem">
      <p style="font-size: 0.85rem; color: #666; margin: 0">→ It asks: what format are the logs?</p>
      <p style="font-size: 0.85rem; color: #666; margin: 0.25rem 0">→ What's the downstream consumer?</p>
      <p style="font-size: 0.85rem; color: #666; margin: 0.25rem 0">→ Real-time or batch?</p>
    </div>
  </div>
</div>

<div v-click class="rule" style="margin-top: 1.25rem">
  That list of questions is what a good new teammate would ask on day one.
</div>

<div v-click class="tomorrow">
  For your next complex task: "Before we begin, ask me everything you need to know."
</div>

<!--
Scenariu: "Fă-mi un data pipeline pentru CAN bus logs."

Fără context: face presupuneri, construiește ceva generic, refaceți jumătate la mijloc.

Cu interview approach: "Am nevoie de un data pipeline pentru CAN bus logs. Înainte să începem, întreabă-mă tot ce-ți trebuie să știi."

Și atunci vine cu întrebări: ce format au log-urile? Cine e consumatorul downstream? Real-time sau batch?

Lista aia de întrebări e exact ce ar întreba un coleg bun în prima zi de muncă. Iar răspunsurile voastre devin specificația.

Al doilea lucru de încercat mâine: pentru următorul task complex — "înainte să începem, întreabă-mă tot ce-ți trebuie."
-->

---
layout: center
class: text-center
---

<h2>Part 6</h2>
<h1>Artefact Strategy</h1>

<!--
Acum punem totul cap la cap. Cum transformi o conversație bună într-un asset pe care-l păstrezi.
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
  </div>
</div>

<!--
Problema: fiecare conversație utilă se termină. Context-ul dispare. Session-ul următor începe de la zero.

Soluția: distilează părțile importante într-un fișier pe care-l poți da oricărui session viitor.

De obicei un fișier markdown. Ușor de citit și scris — pentru oameni și pentru LLM-uri. Compact.

Poate fi un implementation plan, un decision log, un project summary — orice a produs session-ul ăla util.
-->

---

## The feedback loop

<div style="display: flex; justify-content: center; margin-top: 1rem">
  <div style="display: flex; align-items: center; gap: 0.5rem; flex-wrap: wrap; justify-content: center; max-width: 700px">
    <div v-click class="card" style="text-align: center; padding: 0.75rem 1rem; min-width: 120px">
      <div style="font-size: 1.3rem">💬</div>
      <strong style="font-size: 0.85rem">Chat produces<br>something useful</strong>
    </div>
    <div v-click style="color: var(--color-accent); font-size: 1.5rem">→</div>
    <div v-click class="card" style="text-align: center; padding: 0.75rem 1rem; min-width: 120px">
      <div style="font-size: 1.3rem">📝</div>
      <strong style="font-size: 0.85rem">Ask it to summarise<br>into markdown</strong>
    </div>
    <div v-click style="color: var(--color-accent); font-size: 1.5rem">→</div>
    <div v-click class="card" style="text-align: center; padding: 0.75rem 1rem; min-width: 120px">
      <div style="font-size: 1.3rem">✂️</div>
      <strong style="font-size: 0.85rem">Refine &<br>close the chat</strong>
    </div>
    <div v-click style="color: var(--color-accent); font-size: 1.5rem">→</div>
    <div v-click class="card" style="text-align: center; padding: 0.75rem 1rem; min-width: 120px; border-color: var(--color-accent)">
      <div style="font-size: 1.3rem">🚀</div>
      <strong style="font-size: 0.85rem">New session<br>starts aligned</strong>
    </div>
  </div>
</div>

<div v-click class="rule" style="margin-top: 1.5rem; text-align: center">
  The artefact is the thing you own. The chat is throwaway.
</div>

<div v-click class="tomorrow">
  At the end of your next useful chat: "Summarise everything we decided into a structured markdown file."
</div>

<!--
Loop-ul concret, în 4 pași:

Unu — chat-ul produce ceva util.
Doi — îi ceri să sumarizeze totul într-un markdown structurat.
Trei — rafinezi fișierul și închizi chat-ul.
Patru — session nou, începi cu fișierul ca context.

Repeți. De fiecare dată fișierul devine mai bun.

Al treilea lucru de încercat mâine: la sfârșitul unui chat util — "sumarizează tot ce am decis într-un fișier markdown structurat."
-->

---
layout: center
class: text-center
---

<h2>Part 7</h2>
<h1>Shift to Planning</h1>

<!--
Shift-ul final — de ce planificarea bate execuția rapidă.
-->

---

## Clear plan > fast execution

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; margin-top: 0.5rem">
  <div class="card" style="border-color: #e05a5a55">
    <p style="color: #e08a8a; font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.1em; margin: 0 0 0.75rem">Without a plan</p>
    <div style="display: flex; flex-direction: column; gap: 0.4rem">
      <div v-click style="font-size: 0.9rem; color: #aaa">Vague prompt</div>
      <div v-click style="font-size: 0.9rem; color: #888">↓ hallucinated architecture</div>
      <div v-click style="font-size: 0.9rem; color: #777">↓ rework mid-build</div>
      <div v-click style="font-size: 0.9rem; color: #e08a8a">↓ chaos</div>
    </div>
  </div>
  <div class="card" style="border-color: #5ab05a55">
    <p style="color: #7ec87e; font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.1em; margin: 0 0 0.75rem">With a plan</p>
    <div style="display: flex; flex-direction: column; gap: 0.4rem">
      <div v-click style="font-size: 0.9rem; color: #aaa">Interview approach</div>
      <div v-click style="font-size: 0.9rem; color: #aaa">↓ artefact created</div>
      <div v-click style="font-size: 0.9rem; color: #aaa">↓ refined over sessions</div>
      <div v-click style="font-size: 0.9rem; color: #7ec87e">↓ execute with confidence</div>
    </div>
  </div>
</div>

<div v-click class="rule" style="margin-top: 1.25rem">
  Changing requirements mid-build is like changing the blueprint while the walls are up.
</div>

<!--
Fără plan: prompt vag → arhitectură halucinată → refaci la mijloc → haos.

Cu plan: interview approach → se creează un artefact → rafinat peste mai multe session-uri → execuți cu încredere.

Analogie: să schimbi requirements-urile în timpul build-ului e ca și cum ai schimba planul casei după ce sunt deja zidurile ridicate. Se poate — dar te costă.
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
-->

---
layout: center
class: text-center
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
class: text-center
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
