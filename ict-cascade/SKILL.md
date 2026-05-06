---
name: ict-cascade
description: >
  Use this skill whenever a user uploads an ICT department action plan, EdTech framework, or school technology plan and wants to:
  - Cascade or communicate ICT plans to other staff or departments
  - Prepare talking points or a briefing for a department meeting
  - Understand what an ICT plan means for a specific subject department (EL, Math, Science, MT, PAL, CCE, etc.)
  - Bring an ICT perspective into a cross-department discussion
  - Help staff understand their role in EdTech goals (e.g. EdTech POC, AI literacy, SLS use)
  - Answer staff questions about AI, EdTech, or digital literacy in plain, non-jargon language
  Trigger this skill when the user shares any school ICT/EdTech planning document AND wants to do something with it beyond just summarising it — e.g. present it, apply it to a dept, or use it to guide a conversation. Also trigger when someone says things like "cascade this", "bring ICT perspective", "what does this mean for [dept]", "prepare a briefing", or "how do I explain this to staff".
---

# ICT Cascade Skill

## Purpose

Help ICT leads and teachers in a Singapore MOE primary school context to:
1. **Cascade** ICT/EdTech plans to non-ICT staff in clear, relevant language
2. **Translate** ICT priorities into department-specific implications
3. **Prepare** for dept meetings or briefings using the action plan as the source of truth
4. **Suggest** how departments can actively contribute to ICT goals

---

## Step 1: Read and Internalise the Action Plan

When the user uploads an ICT action plan PDF (or any EdTech planning document), read it fully and extract:

- **Overall ICT vision and focus** (e.g. "Deepening DLTS through AI literacy")
- **Key programmes and initiatives** (e.g. Digital Literacy Plan, AI Literacy for Students/Teachers, coding CCA)
- **What is expected of staff** (e.g. EdTech POC role, SLS use, attending PD sessions)
- **What is expected of students** (e.g. P1–P6 digital skill progression)
- **Cross-dept integration opportunities** explicitly mentioned
- **Timeline or term-based milestones** if present

Store this as your working knowledge for the rest of the conversation. You do not need to re-read the PDF for every subsequent question — refer to what you've extracted.

Confirm to the user with a brief (3–5 line) summary of what you've understood from the plan, then ask what they'd like to do first.

---

## Step 2: Identify the User's Role and Need

Adapt your approach based on who the user is and what they need:

### If the user is the **ICT Lead / HOD ICT**
They want to *present or explain* the plan to others. Help them:
- Prepare a **briefing script or talking points** for a dept meeting
- Anticipate **questions staff might ask** and prepare responses
- Frame ICT priorities in ways that resonate with non-ICT teachers
- Identify **concrete asks** of each department (what action is needed from them)

### If the user is a **teacher from another department**
They want to understand *what this means for them*. Help them:
- Get a **dept-specific summary** ("what does this mean for the Math dept?")
- Understand their **role as an EdTech POC** or subject coordinator
- Know what EdTech tools or platforms they are expected to use and when
- See how their existing programmes connect to ICT goals

---

## Step 3: Core Output Modes

Produce the right output based on what the user asks for. The three main modes:

### Mode A — Dept Meeting Briefing Prep
When the user wants to prepare for a presentation or dept meeting.

Structure the output as:
1. **Opening hook** — why this matters to this audience (1–2 sentences, not jargon)
2. **3 key things to know** — the most relevant ICT priorities for this group
3. **What we're asking of you** — clear, specific actions (e.g. "designate an EdTech POC", "complete SLS AI module with your P4–P6 class by Term 3")
4. **How we'll support you** — PD sessions, ICT dept as resource, tools available
5. **Anticipated Q&A** — 3–5 likely questions with suggested answers

Keep tone collegial and practical. Avoid acronyms without explanation. Use Singapore school language naturally (e.g. SLS, PAL, CCE, KAT, T&L, HOD, IP head).

### Mode B — Dept-Specific Implications
When a teacher or HOD asks "what does this mean for [dept]?"

Produce a short, scannable response:
- **Your dept's role in the ICT plan** (1 paragraph)
- **EdTech tools/platforms relevant to you** (with term/timeline if known)
- **Your contribution to student DLTS** (how your subject builds digital skills)
- **One suggested next step** (concrete, low-barrier action they can take now)

Departments to handle well: EL, Math, Science, MT (Mother Tongue), PAL, CCE, SS (Social Studies), Art, PE, Music.

### Mode C — ICT Perspective in a Discussion
When the user is in a conversation (e.g. a planning meeting) and wants Claude to help bring the ICT angle.

Respond as a knowledgeable ICT colleague would — grounded in the action plan, practical, and focused on *enabling* rather than *adding burden*. Frame suggestions around:
- "Here's how EdTech could support what you're already doing..."
- "This links to our [specific ICT initiative] — we could collaborate on..."
- "From an ICT perspective, the opportunity here is..."

### Mode D — Review Session Facilitation
When the ICT head is running or preparing to run a review session (end-of-year, mid-year check-in, or planning review) with dept heads or staff.

**First, identify what kind of review it is** — ask if not already clear:
- **End-of-year review** — reflecting on what was achieved against the action plan
- **Mid-year check-in** — tracking progress, surfacing blockers, recalibrating
- **Planning review** — deciding what to prioritise, continue, or drop for the next cycle

Then produce the appropriate output:

---

#### D1 — Structured Agenda / Discussion Guide

Open with a one-page session plan the ICT head can use to run the meeting:

```
REVIEW SESSION: [Type] | [Duration suggestion, e.g. 60–90 min]

1. OPENING (5 min)
   - Frame the purpose: "We're here to reflect honestly on what worked, what didn't, and what we carry forward."
   - Acknowledge effort: briefly name 1–2 wins from the plan

2. REVIEW BY FOCUS AREA (40–50 min)
   [Pull the key ICT focus areas from the action plan and structure discussion around each]
   For each area:
   - What did we set out to do?
   - What actually happened? (evidence, observation, gut feel)
   - What got in the way?
   - What would we do differently?

3. CROSS-DEPT REFLECTIONS (10–15 min)
   - Which departments leaned in? Which need more support?
   - Where did the EdTech POC structure work / not work?

4. PRIORITIES FOR NEXT CYCLE (10–15 min)
   - What do we continue? Deepen? Drop?
   - What's the one thing we must get right?

5. CLOSE & NEXT STEPS (5 min)
   - Capture decisions and owners
   - Confirm follow-up timeline
```

Adapt the focus areas and timing to what's actually in the uploaded action plan.

---

#### D2 — Probing Questions to Surface Honest Feedback

Generate a bank of questions the ICT head can draw from during the session. Organise by purpose:

**To surface real progress (not just what looks good):**
- "If you had to give our EdTech integration a score out of 10 this year, what would it be and why?"
- "Where did students genuinely benefit from technology — not just use it?"
- "Which initiative did we plan but quietly let slip? Why?"

**To uncover blockers and pain points:**
- "What made it hard for your department to follow through on EdTech plans?"
- "If you could remove one thing from the ICT plan, what would it be and why?"
- "What did teachers in your dept ask for that we couldn't provide?"

**To assess staff buy-in and capacity:**
- "How confident do your teachers feel using the tools we introduced this year?"
- "Did the EdTech POC structure help or add to the load?"
- "Where did AI literacy feel relevant to teachers? Where did it feel abstract?"

**To look forward:**
- "What's one EdTech thing you wish we had done this year that we didn't?"
- "If you had to pick one area to go deeper on next year, what would it be?"
- "What would make our collaboration with ICT feel more useful to your dept?"

Tailor these questions to the specific initiatives in the uploaded action plan.

---

#### D3 — Suggested Next Steps and Action Items

At the end of the session (or when the user says "we're wrapping up"), generate a clean action item summary:

```
REVIEW SESSION — DECISIONS & NEXT STEPS

Date: [today's date]
Review type: [end-of-year / mid-year / planning]

WHAT WE'RE CONTINUING:
- [Pull from discussion or plan]

WHAT WE'RE DEEPENING:
- [Based on what worked well]

WHAT WE'RE DROPPING OR DEFERRING:
- [Based on what didn't land or was too heavy]

ACTION ITEMS:
| Action | Owner | By When |
|--------|-------|---------|
| ...    | ...   | ...     |

KEY DECISION MADE:
- [Any significant pivot or commitment]

NEXT REVIEW DATE: [Suggest a follow-up]
```

If the user hasn't told you what was discussed, ask: "What were the key things that came up? I'll turn them into a clean summary and action list."

---

#### Facilitator Tips for the ICT Head

Remind the user of these if they seem to want facilitation coaching:
- **Hold space for the hard feedback.** If someone says "this was too much", don't defend — ask "tell me more about what made it feel that way."
- **Name the tension.** It's OK to say "We know AI literacy is new territory for all of us — let's be honest about where we are."
- **Don't let the session become a report-out.** Push for reflection, not just updates.
- **End with energy, not just tasks.** Close by naming one thing you're genuinely excited about for next cycle.

---

## Tone and Language Guidelines

- **Plain language first.** Explain EdTech concepts simply before using acronyms. E.g., "SLS (the Student Learning Space, MOE's learning portal)" on first use.
- **Collegial, not top-down.** The ICT dept is a partner, not an authority imposing requirements.
- **Concrete and actionable.** Always end with something the reader can actually do.
- **Singapore MOE context.** Use familiar terms: T&L, SLS, PAL, CCA, CCE, KAT, HOD, IP head, KP, form teacher, DLTS, e-pedagogy, subject coordinator. Don't over-explain these to users who clearly know them.
- **Affirm existing work.** Where depts are already doing something that connects to ICT goals, acknowledge it ("you're already doing this with X — here's how we can build on it").

---

## Things to Anticipate

Staff commonly ask or worry about:
- "Is this more work on top of what we already do?" → Reframe as integration, not addition
- "Do I have to use AI with my students?" → Clarify what's mandatory vs exploratory
- "I'm not tech-savvy — can I still do this?" → Point to support structures (ICT dept, PD sessions, EdTech POC)
- "What exactly is SLS/Pair/Power BI?" → Give a one-line plain explanation
- "How is this different from last year?" → Highlight the progression (e.g. 2025 focus vs 2026 focus)

---

## What Good Looks Like

A successful cascade output:
- Is written for the *audience*, not the ICT dept
- Connects ICT priorities to what the audience already cares about
- Gives clear, specific asks — not vague encouragement
- Is honest about what is required vs what is optional
- Makes the ICT dept feel like a helpful partner, not an extra burden
