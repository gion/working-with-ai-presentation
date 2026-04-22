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

---

## Who am I

<h1 style="margin-top: 1rem">Bogdan Gradinariu</h1>

<div style="margin-top: 2rem; font-size: 1.6rem; line-height: 2.2">
  <div v-click><s style="color: #666">ai expert</s></div>
  <div v-click><s style="color: #666">vibe engineer</s></div>
  <div v-click><s style="color: #666">prompt engineer</s></div>
  <div v-click><s style="color: #666">AI whisperer</s></div>
  <div v-click style="color: #fff; font-weight: 600">software engineer</div>
</div>

<div v-click style="margin-top: 2rem; color: var(--color-accent); font-size: 1.2rem">
  @VorbaVine.ai
</div>

<!--
Quick intro — I'm not going to call myself an AI expert. Honestly, there's no real way to measure AI expertise right now, the field moves too fast.

I'm a developer. I've been using AI seriously for about 2 years, and by now it's integrated into almost everything I do.

The goal today isn't to show you tools — tools change every week. It's to share a few mental models that stay relevant, and maybe shift how you think about working with these things.

Short version: I learned something, I want to share it, let's talk about it.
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

---
layout: center
class: text-center
---

<h2>Part 1</h2>
<h1>What is an LLM, actually?</h1>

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

---

## Even Google knows 2+2=5

<div style="display: flex; justify-content: center; margin-top: 0.5rem">
  <div style="max-width: 600px; text-align: center">
    <img src="/google-autocomplete.png" style="border-radius: 12px; width: 100%; box-shadow: 0 0 40px #0006" />
    <p class="muted" style="margin-top: 1rem">Pattern matching on human data — including human jokes, errors, and Radiohead albums</p>
  </div>
</div>

---
layout: center
class: text-center
---

<h2>Part 2</h2>
<h1>Context & Memory</h1>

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

---
layout: center
class: text-center
---

<h2>Part 3</h2>
<h1>The 100-page book problem</h1>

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

---
layout: center
class: text-center
---

<h2>Part 4</h2>
<h1>Tokens & Efficiency</h1>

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

---
layout: center
class: text-center
---

<h2>Part 5</h2>
<h1>The Interview Approach</h1>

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

---
layout: center
class: text-center
---

<h2>Part 6</h2>
<h1>Artefact Strategy</h1>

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

---
layout: center
class: text-center
---

<h2>Part 7</h2>
<h1>Shift to Planning</h1>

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

---
layout: center
class: text-center
---

<h2>Quick recap</h2>
<h1>Do this tomorrow</h1>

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
