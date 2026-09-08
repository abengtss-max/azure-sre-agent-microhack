---
hide:
  - navigation
  - toc
---

<div class="aet-hero" markdown>

<div class="aet-hero-brand" markdown>
<img src="assets/sre-agent-logo.png" alt="Azure SRE Agent" class="aet-hero-logo" width="88" height="88">
<span class="aet-hero-tagline">Your AI teammate for site reliability</span>
</div>

<div class="aet-hero-copy" markdown>
<span class="aet-eyebrow">Azure SRE Agent MicroHack</span>

# Keep Aetherion AirOps flying

You are the new reliability team for a global airline platform. Over five acts
and eight challenges you will pair with the **Azure SRE Agent**, first guiding it
hands-on, then grounding and extending it, and finally trusting it to recover a
live microservices estate on its own within guardrails, moving from human-approved
fixes to bounded autonomy before peak departure.

<p class="aet-meta">Self-paced · 5 acts · 8 challenges · ~6–7 hours plus setup</p>

[Start here](getting-started/environment.md){ .md-button .md-button--primary }
</div>

</div>

<div class="aet-flow" markdown>
<span>Observe</span> <em>→</em> <span>Detect</span> <em>→</em> <span>Investigate</span> <em>→</em> <span>Decide</span> <em>→</em> <span>Remediate</span> <em>→</em> <span>Verify</span> <em>→</em> <span>Learn</span>
</div>


New to the agent? Skim the optional primer **[Meet the SRE Agent](getting-started/sre-agent-fundamentals.md)** first and learn about permissions, run modes, skills and subagents in a couple of minutes.

!!! info "What you need before you start"
    An Azure subscription where you are **Owner** (or Contributor + User Access
    Administrator), **PowerShell 7**, **Azure CLI**, **kubectl**, **Git** and the
    **GitHub CLI**, plus a **GitHub personal access token** for Challenge 8.
    [Set up the environment](getting-started/environment.md) walks through all of it
    and provisions the platform with one command in about 20 minutes.

## The journey

<div class="grid cards" markdown>

-   __Act I · Foundation__ <span class="aet-badge phase">Orient</span>

    ---

    Onboard the SRE Agent in read-only mode and capture a healthy baseline.

-   __Act II · Human-Guided Operations__ <span class="aet-badge phase">Respond</span>

    ---

    Detect and investigate an incident read-only, recover under human approval, and ground the agent in Aetherion's runbooks.

-   __Act III · Agent Engineering__ <span class="aet-badge phase">Extend</span>

    ---

    Build a specialist subagent and a reusable recovery skill.

-   __Act IV · Autonomous & Cost__ <span class="aet-badge phase">Automate</span>

    ---

    Let the agent remediate autonomously within bounds, then govern the cost.

-   __Act V · Major Incident__ <span class="aet-badge phase">Command</span>

    ---

    Restore global check-in during a multi-service incident, then brief airline leadership.

</div>
