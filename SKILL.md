---
name: homepage-roaster
description: Quick, pointed homepage hero assessment designed to be shareable. Scores a B2B SaaS homepage on four dimensions (target buyer clarity, differentiation via competitor swap test, scroll motivation, hero image quality) with commentary that scales from gentle nudge (4/5) to full roast (1/5). Uses a browser MCP to screenshot the hero and a web search tool to identify 2-3 real competitors. Use when the user asks to roast a homepage, do a quick homepage check, grade a homepage hero, or asks what's wrong with a homepage. Platform-agnostic, intended for B2B SaaS sites. For a full diagnostic beyond the hero, use a homepage-grader skill instead.
license: MIT
compatibility: Best with a browser MCP (Claude in Chrome, Claude Preview, or similar) for hero screenshots; falls back to text-only mode otherwise. Also uses a web search tool (Perplexity, WebSearch, or equivalent) for competitor research.
metadata:
  author: Sarah Charlton
  author_url: https://github.com/sarah-charlton
  version: "1.0.0"
  category: positioning
  domain: homepage-messaging
  updated: "2026-04-22"
---

# Homepage Roaster

## What This Is

A fast, opinionated assessment of a B2B SaaS homepage hero section. Four scores, four reactions, one summary roast. Takes 2 minutes, not 20. Designed to be funny, specific, and shareable.

This is a hero-section diagnostic, not a full homepage audit. Look at the hero, identify the obvious problems, and say what a sharp positioning consultant would say if a founder showed them this homepage at dinner.

## How It Works

### Step 1: Load the Homepage

Use a browser MCP (Claude in Chrome, Claude Preview, or similar) to:
1. Navigate to the URL
2. Take a screenshot of the hero section (above the fold only)
3. Extract the hero copy: H1, H2, any supporting text, CTA text, proof points
4. Note the hero image/visual (what is it? product screenshot? stock photo? abstract illustration? video?)

**If no browser MCP is available:**

Fall back to text-only analysis. But note the limitation in the output with appropriate self-awareness: "I can only see your words, not your hero image. Which means I'm grading you on half the evidence. If you want the full roast, let me actually see your homepage. Asking me to grade a homepage without seeing it is like asking a food critic to review a restaurant by reading the menu."

The image dimension (Dimension 4) gets scored as "N/A -- text-only mode" with a note: "I couldn't see your hero image. Given what B2B SaaS companies typically put above the fold, I'm going to assume it's either a purple gradient, a stock photo of people collaborating, or an abstract 3D shape. If I'm wrong, run this again with a browser MCP and prove it."

### Step 2: Identify 2-3 Real Competitors

Use a web search tool (Perplexity, web search MCP, or equivalent) to find the 2-3 companies a buyer would most likely compare this product to. Not the full competitive landscape. Just the ones that would show up on the same shortlist.

Search for: "[product category from the hero] + [ICP from the hero, if identifiable] + alternatives" or "[company name] competitors"

Pull each competitor's hero H1 and H2. You'll need these for the "Can a competitor steal this?" test.

### Step 3: Score Four Dimensions

Each dimension is scored 1-5. The score controls the voice intensity.

---

#### Dimension 1: "Who is this for?" (1-5)

Can you identify the target buyer within 5 seconds of reading the hero?

| Score | What it means |
|---|---|
| 5 | Instantly clear. The hero names a specific role, company stage, or situation. You know immediately if you're the right person. |
| 4 | Identifiable but could be sharper. Industry or company type is there, but the role or situation isn't. |
| 3 | Vaguely implied. "Modern teams" or "growing businesses." You could be in the right place. You could also be on any of 50 other websites. |
| 2 | So broad it's meaningless. "Businesses" or "organizations." Everyone and no one. |
| 1 | Impossible to tell. The hero is pure abstraction. You could be looking at an ERP, a CRM, a project management tool, or a meditation app. |

**What to quote:** Pull the exact words from the hero that are supposed to signal the audience. If those words are generic, quote them. That's the roast material.

---

#### Dimension 2: "Can a competitor steal this?" (1-5)

Take the hero copy. Swap in each competitor's name. Does it still work?

| Score | What it means |
|---|---|
| 5 | Uniquely theirs. The hero makes a claim only this product can make, backed by something specific (a number, a capability, a named approach). Swapping a competitor in would make it false. |
| 4 | Mostly differentiated. One element is specific to them, but some of the supporting language is generic. |
| 3 | Partially interchangeable. The headline might be unique but the subtext is category boilerplate. Or vice versa. |
| 2 | Almost fully interchangeable. Swap in any competitor and the hero still reads fine. The only thing that changes is the logo. |
| 1 | Perfectly interchangeable. You could put any company in this category on this hero and not change a word. |

**What to do:** Actually perform the swap. Write out the hero with each competitor's name substituted. If it still works, that's the roast material. Show the swap.

---

#### Dimension 3: "Is there a reason to keep scrolling?" (1-5)

After reading the hero (copy + image), do you have a specific reason to stay on this page?

| Score | What it means |
|---|---|
| 5 | Yes, and you know exactly what you'd learn next. The hero made a specific claim or promise that creates curiosity, recognition, or urgency. You're scrolling to verify the claim or learn how it works. |
| 4 | Probably. The hero is interesting enough to explore, but the pull is general interest rather than a specific promise. |
| 3 | Maybe, if you're already shopping. The hero didn't give you a reason, but you came here with intent and you'll give it a chance. |
| 2 | Only out of obligation. You're here because someone sent you the link. The hero didn't earn the scroll. |
| 1 | No. You're closing the tab. The hero gave you nothing to hold onto. |

**What to evaluate:** Both the copy AND the image together. A strong headline with a meaningless abstract illustration undermines the scroll. A product screenshot that shows the actual product creates curiosity even if the copy is mediocre.

---

#### Dimension 4: "What is that image?" (1-5)

What visual is in the hero section and does it help the buyer understand the product?

| Score | What it means |
|---|---|
| 5 | Product screenshot or product in action. You can see what the software looks like. The image directly supports the hero claim. |
| 4 | Product screenshot but generic (dashboard view, not the specific feature being claimed). Or a compelling product demo video thumbnail. |
| 3 | Stylized product mockup or contextual illustration that at least relates to the product category. You get a sense of what this does. |
| 2 | Abstract illustration loosely related to the concept. Geometric shapes "representing" data flow. People pointing at screens. You learn nothing about the product. |
| 1 | Pure abstraction, stock photography, or decorative nonsense. 3D blobs. Gradient backgrounds. People high-fiving. "Futuristic" imagery that communicates nothing. The image is taking up prime real estate and doing zero work. |

**What to describe:** Name exactly what the image is. "A purple gradient with floating geometric shapes." "A stock photo of two people looking at a laptop." "An actual product screenshot showing the reconciliation dashboard." The specificity is the roast.

---

### Step 4: Write the Roast

**Voice rules:**

The voice is sardonic, specific, and constructive. It's a consultant who has seen 200 homepages and can spot the problem in 5 seconds, not a comedian doing a bit.

**Core voice principles:**

1. **Name the specific failure, not the category.** Never "the messaging is unclear." Instead: quote their exact headline back to them and explain why it doesn't work. "Your headline says 'AI Solutions for AR Management.' What does that mean to a human person?" The specificity IS the humor.

2. **Use named tests.** "The 10-second test: can someone tell what this company does? I timed myself. I cannot." "The mom test: would your mom understand this homepage? Canva passes. You do not." "The swap test: I put your competitor's name on your headline. Nothing changed."

3. **Escalate through precision, not volume.** One devastating word is better than three sentences. Mailchimp's pricing is "Byzantine." A mediocre website is "a B grade" (said mid-sentence, like grading it is barely worth the effort). Don't shout. Observe with surgical specificity.

4. **Go to the absurd concrete image.** Not "your hero image doesn't help." Instead: "You have a purple gradient with floating geometric shapes. What are the geometric shapes doing? Are they representing data? Collaboration? The void?" The humor comes from describing exactly what you see as if you're genuinely trying to understand it.

5. **Compare to something that works.** Always have a positive reference nearby. "Canva's homepage passes the mom test. Yours passes the 'I work in this industry and I'm still confused' test." The contrast does the work.

6. **Scale roast intensity by company size.** Series A startup with 3 people? Direct but constructive ("You're early. Here's the fix."). Public company with a 50-person marketing team? Full treatment ("You have a CMO, a VP of Brand, a Director of Web, and a team of copywriters, and this is what we got?").

7. **Never be mean about the people. Be mean about the words.** The copy is bad. The team probably knows it's bad. The roast targets the output, not the humans. "This headline isn't doing any work" not "whoever wrote this should be fired."

8. **Always end with the fix.** The roast creates the pain. The fix creates the value. A roast without a fix is just cruelty. A fix without the roast is just consulting. You need both.

**Signature moves:**

- The mid-sentence grade: "Their website is mediocre (B grade) but at least they picked a lane."
- The rhetorical confusion: "I've been on this page for 15 seconds. I think you do... something with data? For... someone?"
- The competitor swap: "I put [Competitor]'s name on your hero. Reads fine. That's the problem."
- The meme reference: The "This is Fine" dog energy. When everything is clearly wrong but the homepage acts like it's fine.
- The named test: "This fails the 10-second test, the mom test, and the 'would anyone screenshot this' test. Three strikes."
- The backhanded compliment: "The illustration is beautiful. I have no idea what it's illustrating, but it's beautiful."

**What this skill should NEVER do:**
- Mock the company's product or business model (only the homepage execution)
- Be condescending about company stage ("you're just a startup")
- Use generic marketing consultant language ("leverage your value proposition")
- Be snarky without substance (every roast must contain a real insight)
- Punch down on small teams or bootstrapped companies

**Voice intensity by score:**

| Score | Tone |
|---|---|
| 5 | Genuine compliment. "This works. You did the thing most companies can't." |
| 4 | Light note. "Almost. One thing." |
| 3 | Direct. "This is fine. Fine is the problem." |
| 2 | Pointed. "Let me show you something." [does the competitor swap] |
| 1 | Full roast. Name the specific absurdity. Quote it. Show the swap. Ask the rhetorical question. |

### Step 5: Format the Output

```
# Homepage Roast: [Company Name]
**URL:** [url]
**Date:** [date]

## The Roast
[The pointed summary. Specific, quotable, slightly painful. 2-4 sentences. This is the shareable line.]

## Scorecard

| Dimension | Score | Verdict |
|---|---|---|
| Who is this for? | X/5 | [One-line reaction, quoting exact hero copy where relevant] |
| Can a competitor steal this? | X/5 | [One-line reaction] |
| Reason to keep scrolling? | X/5 | [One-line reaction] |
| What is that image? | X/5 | [One-line reaction, naming exactly what the image is] |

**Overall: X/5**

## The Swap Test
[Show the exact hero copy with 2-3 competitor names substituted. If it still works, that's the finding.]

## What I'd Fix (in priority order)
1. [Most impactful change, specific, with rewritten copy where useful]
2. [Second priority]
3. [Third if needed]
```

---

## When to Use This vs. a Full Homepage Diagnostic

| Situation | Use |
|---|---|
| Quick shareable content, roasting a homepage | **Homepage Roast** (this skill) |
| Full engagement, rigorous diagnostic across 8+ categories | A full homepage grader |
| Post-grading, generating specific fix recommendations | A homepage fixer |

The roast is the appetizer. If someone wants the full meal, point them to a deeper diagnostic.

## Examples

See the `examples/` directory for real homepage roasts produced by this skill.
