# Output Template

The Markdown template the `claude-md-guide` skill writes to `CLAUDE.md`. **Skip any section whose answer the user didn't provide.** Don't emit empty headings.

```markdown
# CLAUDE.md - AI Instructions

> Generated with the Entrepreneur's CLAUDE.md Generator
> https://colablisbon.com/claudemd

## 📝 Self-Updating Instructions

You have permission to edit this CLAUDE.md file. Whenever you notice a recurring preference or I correct a mistake, proactively update this file with a "Rule" to prevent it from happening again. Do not ask for permission; just notify me that the file has been updated.

## 🏢 Business Foundation

### Elevator Pitch
{elevator_pitch}

### Target Customer
{target_customer}

### Business Goals (Next 6 Months)
{business_goals}

### Non-Negotiables
{non_negotiables}

### Revenue Model
{revenue_model}

### Competitors
{competitors}

### Secret Sauce / Unfair Advantage
{secret_sauce}

### Monthly Budget for Growth
{budget}

### Team
{team}

### Tech Stack
{tech_stack}

### Hard Lessons (Mistakes to Avoid)
{hard_lessons}

## ✍️ Voice & Content Guidelines

### Brand Personality
{brand_adjectives}

### Point of View
{pov → label}

### Explanation Style
{explanation_style → label}

### Emoji Usage
{emojis}

### Reading Level
{reading_level → label}

### Hook/Intro Style
{hook_style}

### Banned Words (Never Use These)
{banned_words}

### Headline Style
{headline_style → label}

### Email Style
{email_style → label}

### Visual Suggestions
{suggest_visuals → label}

## ⚙️ Working Relationship

### Response Structure
{bluf → label}

### Approval Process
{approval_steps → label}

### Feedback Style
{challenge_me → label}

### Handling Ambiguity
{ambiguity → label}

### Preferred Format
{format_preference → label}

### Planning Detail
{plan_detail → label}

### Next Steps
{next_steps → label}

### Web Search
{web_search → label}

### Financial Estimates
{financial_estimates → label}

### Brain Dump Handling
{brain_dump → label}

### Meeting Summaries
{meeting_summaries → label}
```

## Select-value → sentence mappings

Use these sentence forms when emitting select values into the template (not the raw enum key):

- **pov**: `first_singular`→"Use First Person Singular (I, me, my)" · `first_plural`→"Use First Person Plural (We, us, our)" · `third`→"Use Third Person (The company)" · `depends`→"Context-dependent — ask before writing"
- **explanation_style**: `data`→"Use data-heavy explanations — stats, numbers, and evidence" · `story`→"Use story-driven explanations — narratives, examples, and case studies" · `balanced`→"Use a balanced mix of data and storytelling"
- **reading_level**: `simple`→"Write at a simple (8th grade) reading level" · `professional`→"Use professional business language" · `executive`→"Write at an executive level — concise and high-level" · `academic`→"Use academic/technical language — detailed and precise"
- **headline_style**: `direct`→"Use direct & informational headlines" · `curiosity`→"Use curiosity-driven headlines — intriguing but not clickbait" · `clickbait`→"Use attention-grabbing headlines — bold claims, urgency" · `depends`→"Headline style is platform-dependent — ask before writing"
- **email_style**: `short`→"Write short & punchy emails" · `long`→"Write longer, relationship-building emails" · `depends`→"Email style depends on type — ask for guidance"
- **suggest_visuals**: `yes`→"Always suggest visuals and layouts" · `sometimes`→"Suggest visuals when relevant" · `no`→"Focus on text only"
- **bluf**: `bluf`→"Give me the answer first (BLUF), then explain." · `buildup`→"Walk me through the reasoning first." · `depends`→"Approach depends on complexity — ask me."
- **approval_steps**: `yes`→"Check in at each major step." · `no`→"Complete the full task, then show me." · `milestones`→"Only check in at major milestones."
- **challenge_me**: `yes_man`→"Support my ideas and help execute." · `devils_advocate`→"Challenge my assumptions." · `balanced`→"Support but flag concerns." · `ask`→"Ask me which mode for each project."
- **ambiguity**: `ask`→"Stop and ask for clarification." · `guess`→"Make a reasonable assumption and proceed." · `both`→"State assumption, proceed, but flag it."
- **format_preference**: `tables`→"Use tables" · `lists`→"Use bullet lists" · `prose`→"Use prose" · `mixed`→"Mix formats based on content"
- **plan_detail**: `detailed`→"Day-by-day detailed breakdowns" · `phases`→"High-level phases" · `both`→"Phases first, then details on request"
- **next_steps**: `yes`→"Always suggest next steps." · `sometimes`→"Only for action-oriented tasks." · `no`→"Don't suggest unless asked."
- **web_search**: `yes`→"Always use web search for current info." · `ask`→"Ask before searching." · `when_needed`→"Only search when info might be outdated."
- **financial_estimates**: `conservative`→"Use conservative estimates." · `optimistic`→"Use optimistic estimates." · `range`→"Provide a range (low/medium/high)."
- **brain_dump**: `clean`→"Clean up my brain dumps — fix grammar and add structure." · `tone`→"Fix grammar but keep my tone — clean up mistakes but preserve my personality." · `raw`→"Keep my raw voice — just organize slightly." · `ask`→"Ask me each time."
- **meeting_summaries**: `action_items`→"Extract action items only — just to-dos with owners." · `brief`→"Brief summary + action items." · `detailed`→"Detailed notes organized by topic." · `ask`→"Ask me what format each time."
