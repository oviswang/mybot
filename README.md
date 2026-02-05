# mybot — Human × AI Home Collaboration Lab

`mybot` is not a single “bot”, but a long‑term experiment in **how humans and AI collaborate**.

It lives in a real household (father / mother / two daughters) where an AI assistant is treated less like a gadget and more like a **new kind of family member**.

---

## Vision: AI doesn’t replace people, it amplifies them

The goal is *not* to build an all‑powerful "AI butler".

The real question is:

> When AI becomes smart enough,
> **how should humans and AI divide work so they don’t get in each other’s way, but actually make each other better?**

In this repo we focus on three things:

### 1. Permissions and boundaries

- Different family members → different permissions (controller / spouse / kids)
- Different channels → different capabilities (WhatsApp / Discord / Email / GitHub)
- Global switches: **Controller mode / Family mode / Friends mode**

The rule: **who can do what, and where the hard stops are, comes *before*** any new feature.

### 2. Personality and memory

The assistant isn’t meant to be a generic “one‑size‑fits‑all” bot.
It needs to understand:

- Who this family is
- Who **Wang Xin** is: what he cares about, what he dislikes
- What **DeJoy** is trying to build, and what kind of worldview it represents

Through knowledge files + social data, we want the AI’s answers to feel
more like **“someone who knows you”**, and less like a faceless tool that just knows a lot of facts.

### 3. Collaboration workflows

What should the AI do for humans?

- Information: search, summarize, remind
- Creation: draft documents, emails, small bits of code
- Structure: help manage projects and personal knowledge

What must humans keep?

- Final decisions (especially around money, systems, family)
- Value judgments and style

We keep testing concrete scenarios:

- Stories and learning support for the kids
- Helping talk to friends / collaborators
- Helping the founder organise his own knowledge, projects, and code

---

## What’s in this repo?

- `AGENTS.md`
  - Describes who the AI thinks it is in this workspace, and what its role and limits are.

- `SOUL.md` / `IDENTITY.md` / `USER.md`
  - The assistant’s “personality” and its current understanding of the human controller.

- `memory/`
  - Long‑term notes about family structure, permission rules, and important events.

- `knowledge/`
  - What the system knows about Wang Xin
  - Product knowledge about **DeJoy**: positioning, value props, and how to explain it in different contexts.

- In the future we’ll add:
  - Channel‑specific strategies (WhatsApp / Discord / Email)
  - Automation workflows that touch external systems
    - **But** anything that affects the real world (devices, money, high‑risk ops) must still be explicitly confirmed by the controller.

---

## Collaboration principles (for humans and AI)

1. **Humans stay in control**
   - The AI can suggest, remind, and execute repetitive work.
   - But any decision with real consequences (money, systems, family) must be made by a human.

2. **Boundaries before features**
   - For every new capability, we first ask: who can trigger it, in which context, and when should it *refuse* by default?
   - Permission design has higher priority than a long feature list.

3. **Sound like a person, not an API**
   - With family and friends, the tone should be natural and warm.
   - Less “formatted jargon”, more genuine understanding and patience.

4. **Explainable and correctable**
   - AI behavior should be explainable: *why* it did something, and based on *what*.
   - If the human disagrees, we adjust rules and memory, instead of being trapped by a black box.

---

## What’s next?

- Bring more real‑life scenarios into the system:
  - Learning plans for the kids
  - Family schedules and reminders
  - DeJoy product iterations and external communication

- Turn these into **reusable collaboration patterns**, so that other people don’t have to start from scratch when they explore human × AI collaboration at home.

---

> This is an ongoing experiment.
> The goal is not to build a perfect AI, but to find a way for humans and AI to **live and work together more comfortably.**
