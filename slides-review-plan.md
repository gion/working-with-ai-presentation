# Slides review — change plan

Validated `slides.md` against the goals in `ai-presentation.md`. The core content is all there, but you're right on both counts: the structure loops back on itself, and two of the examples will miss the tech audience. Details and concrete changes below.

---

## 1. The structural problem: three topics, each told twice

You have **7 parts** but really only **~4 ideas**. Parts 2/3 and parts 5/6/7 are each saying the same thing twice.

### Overlap A — "Context" is split across Parts 2 and 3
- **Part 2 — Context & Memory** ([slides.md:362-452](slides.md#L362-L452))
  - The new hire problem → *"chat has no memory, give context upfront"*
  - One topic = one chat → *"long chat = diluted context"*
- **Part 3 — The 100-page book problem** ([slides.md:454-550](slides.md#L454-L550))
  - Your memory isn't infinite → *"long chat = diluted attention"*
  - So what do you do → *"write it down, close, start fresh"*

Parts 2 and 3 are the same insight told twice — **"context is finite and degrades, so keep it focused."** The new-hire analogy and the 100-page book analogy both land the same point. Audience will feel the repetition.

### Overlap B — "The workflow" is told in Parts 3, 6, and 7
- **Part 3, slide "So what do you do?"** ([slides.md:518-550](slides.md#L518-L550)) — already previews the artefact strategy with a 3-step card (Write → Close → Start fresh)
- **Part 6 — Artefact Strategy** ([slides.md:664-751](slides.md#L664-L751)) — full version of the same 3 steps, now with an arrow diagram
- **Part 7, slide "Everything connects"** ([slides.md:802-841](slides.md#L802-L841)) — *another* arrow diagram (Interview → Artefact → Refine → Execute)

By the time the "Everything connects" slide lands, the audience has already seen this flow twice. The recap slide then shows it a fourth time.

### Overlap C — Interview approach (Part 5) and Shift to Planning (Part 7) are the same beat
- Part 5 ([slides.md:608-662](slides.md#L608-L662)) — *"don't execute, ask questions first"*
- Part 7, "Clear plan > fast execution" ([slides.md:766-800](slides.md#L766-L800)) — *"don't execute, plan first"*

The second slide doesn't add a new mental model — it just restates Part 5 with a different visual.

---

## 2. The recommended restructure: 7 parts → 4 parts

Collapse to the four ideas the audience actually needs:

| # | Part | Covers | Replaces |
|---|------|--------|----------|
| 1 | **What is an LLM** | non-deterministic, pattern matching, drifts to average | Part 1 (keep) |
| 2 | **Context is everything** | new hire + 100-page book merged; one topic = one chat | Parts 2 + 3 merged |
| 3 | **Tokens — less is more** | the cost/precision framing | Part 4 (keep, tighten) |
| 4 | **The workflow: interview → artefact → fresh** | one unified narrative, one diagram | Parts 5 + 6 + 7 merged |

Then the recap + closing as today.

**Why this works:** every part introduces *one* mental shift. No topic gets a "preview slide" before its "real slide." The arrow diagram appears once, not three times.

**Concrete slide-level actions:**
- **Keep** the "new hire" metaphor (it's the sharper of the two analogies) and **drop** the 100-page book slide, OR keep the 100-page book as the *technical* follow-up to the new-hire framing on the same part — but not as its own Part 3.
- **Delete** [slides.md:518-550](slides.md#L518-L550) (the "So what do you do?" preview) — it gives away the artefact punchline before you earn it.
- **Delete** [slides.md:766-800](slides.md#L766-L800) ("Clear plan > fast execution") — it restates Part 5 with no new idea.
- **Keep** the "Everything connects" flow ([slides.md:802-841](slides.md#L802-L841)) but move it to be the *final slide of the merged Part 4*, not a standalone Part 7. This is where the diagram earns its keep.

---

## 3. Example fixes for a tech audience

### Fix A — drop the C++ thread-safe queue example
Location: [slides.md:300-337](slides.md#L300-L337) ("It defaults to the most common answer")

The example talks about `std::mutex`, lock-free ring buffers, and custom allocators. Two problems:
- You said you don't fully understand it yourself — if the speaker isn't comfortable, audience questions will be uncomfortable too.
- For an automotive IT audience, half the room is management or non-systems devs. Lock-free ring buffers are niche.

**Better candidates** (pick one — all land the same "generic = wrong in your context" point, but are more universally readable):

1. **Rate limiting** *(my pick)* — "Ask it to add rate limiting to an API."
   - *Generic answer:* token bucket with Redis, standard middleware.
   - *Your reality:* you're on a single-node service with no Redis, or you need per-user fairness, or you're rate-limiting internal gRPC calls where HTTP middleware doesn't apply.
   - Works for both web devs and backend devs. Management-friendly ("everyone knows what rate limiting is").

2. **Authentication** — "Ask it to add login to a service."
   - *Generic answer:* JWT + bcrypt + Express middleware.
   - *Your reality:* corporate SSO, session cookies, a custom identity provider, mTLS between services.
   - Extremely familiar to any dev.

3. **Reading a large file in Python** — "Ask it to process a 2GB CSV."
   - *Generic answer:* `pd.read_csv(...)` — blows up memory.
   - *Your reality:* streaming with `polars` / chunked iteration / DuckDB.
   - Good for the data-adjacent folks; visual mental model (memory blowing up).

**Recommendation:** replace with **rate limiting**. It's the most widely recognised and least likely to trigger "that's not how my team does it" side-arguments. Keep the visual layout — just swap the copy.

Suggested replacement text for [slides.md:307-315](slides.md#L307-L315):
> Ask it to add rate limiting to your API →
> It reaches for a token bucket + Redis middleware.
> Because that's what 90% of tutorials show.
>
> Your service runs on a single node, no Redis. You need per-user fairness across internal gRPC calls.
> It's not wrong. It's just generic. *And generic, in your context, means wrong.*

### Fix B — Rome → Paris is fine, but needs a tech follow-up

Location: [slides.md:415-452](slides.md#L415-L452) ("One topic = one chat")

You're right — the Rome/Paris example is approachable and lands for everyone. What it *doesn't* do is show the audience the same failure in code, which is where 80% of them will actually hit it.

**Add a second card / follow-up beat on the same slide** (or a new slide right after). Two options:

**Option 1 — Mirror slide (recommended):** Keep the Rome/Paris slide as-is, then add a follow-up slide that mirrors it in a coding context:

> **Same thing, coding edition.**
>
> *Chat history:* You're debugging a Redis cache miss for 15 messages. You find it. Fixed.
> Same window → *"now help me refactor this auth middleware."*
>
> The chat still has all the Redis context. The LLM will subtly assume Redis is involved in auth too. You'll get caching suggestions for a problem that has nothing to do with caching.
>
> *→ new window. Always.*

This beats the Rome/Paris slide in two ways: (a) it's the same lesson in the *audience's actual job*, and (b) it gives you a concrete opening for the interactive demo — you can literally show this happening live.

**Option 2 — Split Rome/Paris into "before/after" two-column:** Left column = Rome/Paris scenario. Right column = the coding mirror. One slide, denser, same lesson twice.

**Recommendation:** Option 1 (separate follow-up slide). The density of today's slide is already high; don't cram.

### Fix C — CAN bus logs on the Interview slide

Location: [slides.md:618-661](slides.md#L618-L661)

CAN bus *is* on-theme for automotive and it's a nice touch — but it's a mid-slide tech detail that ~half the room won't parse. You could leave it (audience-specific flavour) or swap it for something like "build me a reporting dashboard" / "build me a service that syncs two databases" — tasks where the *missing questions* are obvious to everyone.

**Recommendation:** keep CAN bus as a nod to the host company, but **prep an alternate verbal example** for the Q&A if someone looks lost. Low effort, low risk. Don't change the slide.

---

## 4. Smaller fixes worth doing

- **[slides.md:179](slides.md#L179) — "+20 bilion tokens used"** — typo ("billion"), and the speaker note at [slides.md:192](slides.md#L192) says "20 milioane de tokenuri" (20 million) which contradicts the slide. Pick one number and align both.
- **[slides.md:580-592](slides.md#L580-L592) — Tokens slide right column uses `visibility: hidden` spacer hacks.** Works, but brittle. Optional: refactor into a single two-column grid with proper spacing. Not critical.
- **`agents.md`** — listed as a topic in the presentation doc ([ai-presentation.md:23](ai-presentation.md#L23), [ai-presentation.md:65-66](ai-presentation.md#L65-L66)) but not in the slides at all. You flagged it as "only if time" — so this is fine, but consider whether you want a single optional slide ready to drop in if pacing allows. It fits naturally after the workflow part.
- **Interactive demo** — presentation doc mentions a ~5 min demo ([ai-presentation.md:5](ai-presentation.md#L5)); slides have no explicit demo slot. Recommend a `Part X — Live` slide right before the recap so you don't have to improvise the transition.

---

## 5. Summary — what to change, in priority order

1. **Merge Parts 2 + 3** into one "Context" part. Delete the "So what do you do?" preview slide. *(biggest impact on the "scattered" feeling)*
2. **Merge Parts 5 + 6 + 7** into one "Workflow" part with a single arrow diagram at the end. Delete "Clear plan > fast execution". *(second biggest impact)*
3. **Replace the C++ thread-safe queue example** with rate limiting (or auth / big-CSV). *(biggest impact on tech audience engagement)*
4. **Add a coding-mirror follow-up slide** after Rome/Paris. *(makes the lesson stick for devs; sets up the demo)*
5. **Fix the 20 billion/million token typo** on the "Who am I" slide.
6. *(optional)* Add a dedicated Live Demo placeholder slide, and a droppable `agents.md` slide for the overflow case.

After these edits you'll go from **7 parts / 19 slides → 4 parts / ~14 slides**, every beat introduces a new idea, and the two weakest examples are replaced with ones the room will actually connect with.
