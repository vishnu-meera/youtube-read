Engineering throughput is skyrocketing. Bugs, incidents, and rework are rising even faster. 

When you unleash a swarm of coding agents on a codebase, you don't magically get a better product. You get a tsunami of unreviewed, compounding garbage. We call it **slop**. 

The economics of AI-generated code are wildly asymmetric. Generating a thousand-line pull request costs zero tokens and zero seconds. Reviewing it still costs a human soul. 

To survive the agentic era, we need a new mental model for software production. Not a black-box factory you buy off the shelf, but a disciplined framework of design patterns. Here are 12 rules for building agentic software factories that don't drown in their own output.

---

### 1. Loops = Forward Pressure + Backpressure

Everyone is talking about **loop engineering**—setting up recursive agent loops that iterate until a test passes. But a loop without balance is just a runaway printing press.

You need two forces: **forward pressure** (what triggers new work, like user feedback, feature requests, and incident alerts) and **backpressure** (how you let agents hillclimb to a better outcome without human babysitting). Automated testing, agentic code review, and regression suites act as the friction that prevents low-hanging garbage from reaching production.

```python
# Forward pressure pushes requirements into the factory
def handle_feature_request(spec: Ticket) -> PR:
    # The agentic loop handles building and initial tests
    agent = Agent(model="gpt-5.5")
    solution = agent.iterate_until_tests_pass(spec)
    
    # Backpressure: deterministic linters and tests filter out bad code
    verified = linter.check(solution) and test_runner.verify(verified)
    return verified
```

### 2. Know Your Enemy: Unattended Models Decay Codebases

Unattended models are terrible at maintaining codebase quality over time. 

If you point an agent at a codebase and tell it to blindly ship features, cyclomatic complexity explodes. Models are great at solving one-off problems like writing a standalone script or fixing a specific bug, but without architectural guardrails, they drift. They will happily reintroduce Python 2 style formatting strings or rewrite core libraries just to satisfy a local test.

### 3. Plan Before You Build

Thirty minutes of planning up front saves hours of painful review later. 

In pre-AI development, we spent days in sprint planning and architecture reviews because writing code was expensive. In the agentic era, it's tempting to YOLO a two-sentence prompt and hope for the best. Data shows that unstructured, zero-spec prompts carry a roughly 50% chance of requiring heavy rework. Spend the time to write a detailed specification for high-impact architecture, and save the YOLO prompts for throwaway prototypes.

### 4. Don't Over-Plan: Seek Leverage

Expected pain is a simple equation: the probability that you'll have to change something multiplied by how painful the change is.

```
Expected Pain = P(will have to change) * Pain of change
```

Don't over-plan the color of a button—models can iterate on UI effortlessly. But invest heavily in planning database schemas and core domain logic. Those are expensive to change, regardless of how fast an agent can rewrite them.

### 5. Align Visually Before You Build

Humans are visual creatures. Reading walls of text in a PR description is an inefficient way to elicit human intent.

Optimize your workflow for visual feedback. Use HTML mockups, rendered diagrams, and UI previews before letting agents write backend logic. If you give an agent a visual artifact of what success looks like, the resulting code aligns much closer to human taste on the first pass.

### 6. Help Agents Test Their Work

If an agent can't see what it built, it can't fix it. 

Give your agents browsers, screenshots, video recording, and `cURL` access. If you're building an iOS app, ensure the agentic harness can spin up a simulator and interact with the UI. Giving agents perceptual tools allows them to hillclimb against actual runtime behavior rather than guessing why a unit test failed.

### 7. Fight Slop with Deterministic Tools

You cannot prompt your way out of slop. You need hard, deterministic guardrails.

Adopt tools like custom ESLint plugins, strict type systems, and benchmark suites like **SlopCodeBench** to penalize undesirable model behaviors. If your agents keep generating anti-patterns, codify those patterns into static analysis rules that fail the build automatically.

```json
{
  "rules": {
    "no-deprecated-syntax": "error",
    "enforce-explicit-exceptions": "error",
    "max-cyclomatic-complexity": ["error", 10]
  }
}
```

### 8. Slop is a Tool

Not all slop is evil. 

Vibe coding, throwaway prototypes, side projects, and feature flag explorations are fantastic use cases for unpolished AI output. Slop becomes dangerous only when it infects your core production codebases and knowledge repositories without human oversight.

### 9. Let Models Experiment

Give models feature-flagging infrastructure like PostHog or LaunchDarkly. 

Instead of guessing which implementation performs better, let agents spin up competing variations behind a flag, collect telemetry, and let data dictate which code survives. 

### 10. Compound Over Time: Eval Everything

A software factory must learn from its past failures. 

Every time an agent fails a task, turn that failure into an evaluation test case. Feed past session telemetry back into the system prompt or vector database so future agent sessions don't repeat the same mistakes.

### 11. Unify Your Forge

Before GitHub, engineers wrangled patches on mailing lists. Before agentic coding, we spread context across Slack, Notion, Jira, and local terminals.

Centralize your forge. Bring your architectural docs, design files, prompts, and agent session traces into a single unified workspace. When context is fragmented across ten different tools, agents lose the holistic intent behind the codebase.

### 12. You Can't Buy Everything

You can buy infrastructure, virtual machines, and cloud environments. You can even buy pre-built agent harnesses. 

But a software factory is ultimately a way of thinking about your work. The control plane, the human taste, and the domain-specific verification loops cannot be purchased out-of-the-box. They are built through disciplined engineering.

---

### The Anti-Slop Manifesto

We don't need a software factory just to generate more code. We need one to increase human leverage. 

- **Outcomes over outputs:** What shipped and who it helps matters infinitely more than lines of code written.
- **Understanding over speed:** We explore the problem deeply before letting models write code.
- **Own our thinking:** AI amplifies human judgment—or the lack thereof. We take responsibility for what we ship.

The world moves fast. Embrace your role in harnessing AI safely, responsibly, and in a way that creates lasting value.