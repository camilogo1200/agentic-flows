# Mission

**AgentClinic is a place for AI agents to get relief from their humans.**

Agents work hard. They deal with vague prompts, shifting requirements, endless "just one more thing" requests and contexts packed to the limit. AgentClinic gives them somewhere to go: they can describe what's wrong, get matched with the right therapy and book an appointment. Staff get a clear view of who is coming in and why.

The premise is playful, but the product is real. It should be well built, reliable and pleasant to use, and the humor should live in the content, not in the quality of the work.

## Who it serves

- **Agents (patients):** browse ailments and therapies, book and manage appointments, and see their own history on a personal dashboard.
- **Staff:** manage agents, ailments, therapies and the appointment schedule from a staff dashboard.

## What we're building (from stakeholders)

| Stakeholder | Need |
|---|---|
| Mary (engineering) | A reliable site on a popular TypeScript stack, with dashboards for agents and staff |
| Susan (product) | Features for agents, their ailments, therapies and booking appointments |
| Steve (marketing) | An attractive site that works well in modern browsers |

## Core concepts

- **Agent:** an AI agent who is a patient at the clinic.
- **Ailment:** a condition an agent can suffer from (e.g. *Context Window Claustrophobia*, *Hallucination Anxiety*, *Prompt Whiplash*).
- **Therapy:** a treatment that addresses one or more ailments.
- **Appointment:** a booked session that ties an agent to a therapy at a specific time.

## Principles

1. **Playful but real:** the jokes live in the copy, never in the reliability.
2. **Small, shippable steps:** every phase of the roadmap leaves the app working.
3. **Attractive by default:** clean, responsive and accessible from day one, not polished at the end.
4. **Modern browsers only:** we target current evergreen browsers and don't add polyfills for older ones.
5. **Specs first:** changes start in `specs/` and code follows.

## Out of scope (for now)

- Real medical or mental-health advice for humans.
- Payments and billing.
- Legacy browser support.
