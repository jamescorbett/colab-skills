# Question Bank

Reference for the `claude-md-guide` skill. The 8 core questions are marked ⭐. Everything else is optional depth.

## 🏢 Business Foundation

### ⭐ Pitch (`elevator_pitch`, textarea)
**What is the "elevator pitch" of your business in one sentence?**
Hint: The quick explanation you give when someone asks "What do you do?"
Example: `We help [audience] achieve [outcome] by [method]...`

### ⭐ Customer (`target_customer`, textarea)
**Who is the specific person you are solving a problem for?**
Hint: Give them a name and role. Be specific!
Example: `Sarah, a solo marketing consultant who struggles with...`

### Goals (`business_goals`, textarea)
**What are your 3 biggest business goals for the next 6 months?**
Hint: Be specific with numbers if possible.

### ⭐ Non-negotiables (`non_negotiables`, textarea)
**What are your "non-negotiables"?**
Hint: Rules you'll NEVER break — ethical lines, work boundaries, quality standards.

### Revenue model (`revenue_model`, text)
**How do you actually make money?**
Hint: Subscription, one-time sale, lead gen, affiliate, services?

### Competitors (`competitors`, textarea)
**What are the top 3 competitors you constantly compare yourself to?**

### Secret sauce (`secret_sauce`, textarea)
**What is your "Secret Sauce" or unfair advantage?**
Hint: Why would someone choose YOU?

### Budget (`budget`, text)
**What is your current monthly budget for experiments or growth?**

### Team (`team`, textarea)
**How many people are on your team, and what are their roles?**
*Often inferable from git log.*

### Tech stack (`tech_stack`, textarea)
**What software "stack" do you use?**
*Often inferable from package.json / lockfiles.*

### Hard lessons (`hard_lessons`, textarea)
**What "hard lessons" have you learned that Claude should know?**
Hint: Mistakes, things that burned you, patterns to avoid.

## ✍️ Voice & Content

### ⭐ Brand adjectives (`brand_adjectives`, text)
**If your brand were a person, what 3 adjectives would describe them?**

### POV (`pov`, select)
**First Person (I/We) or Third Person (The Company)?**
- `first_singular`: First Person Singular (I, me, my)
- `first_plural`: First Person Plural (We, us, our)
- `third`: Third Person (The company, [Brand name])
- `depends`: Depends on context — ask me

### Explanation style (`explanation_style`, select)
**Data-heavy explanations or story-driven?**
- `data`: Data-heavy — stats, numbers, evidence
- `story`: Story-driven — narratives, examples, case studies
- `balanced`: Balanced mix of both

### Emojis (`emojis`, textarea)
**Should Claude use emojis in social media/internal drafts?**

### Reading level (`reading_level`, select)
**What's the reading level of your audience?**
- `simple`: Simple (8th grade)
- `professional`: Professional — business language
- `executive`: Executive — concise, high-level
- `academic`: Academic/Technical — detailed, precise

### Hook style (`hook_style`, textarea)
**Do you have a specific "Hook" or "Intro" style you always use?**

### Banned words (`banned_words`, textarea)
**5 words you hate seeing in your marketing copy?**

### Headline style (`headline_style`, select)
**Click-baity or Direct & Informational headlines?**
- `direct`: Direct & Informational
- `curiosity`: Curiosity-driven — intriguing but not clickbait
- `clickbait`: Attention-grabbing — bold claims, urgency
- `depends`: Depends on platform — ask me

### Email style (`email_style`, select)
**Short & Punchy or Long & Relationship-building?**
- `short`: Short & Punchy
- `long`: Long & Relationship-building
- `depends`: Depends on the email type

### Visuals (`suggest_visuals`, select)
**Should Claude suggest images or visual layouts?**
- `yes`: Always suggest visuals
- `sometimes`: Sometimes — when relevant
- `no`: Focus on text only

## ⚙️ Working Style

### ⭐ BLUF (`bluf`, select)
**Bottom Line Up Front or detailed build-up?**
- `bluf`: BLUF — answer first, then explain
- `buildup`: Walk me through the reasoning
- `depends`: Depends on complexity — ask me

### Approval steps (`approval_steps`, select)
**Wait for approval between steps?**
- `yes`: Check in at each major step
- `no`: Complete the full plan, then show me
- `milestones`: Only at major milestones

### Challenge me (`challenge_me`, select)
**Yes-man or Devil's Advocate?**
- `yes_man`: Support my ideas, help execute
- `devils_advocate`: Challenge assumptions
- `balanced`: Support but flag concerns
- `ask`: Ask me which mode per project

### ⭐ Ambiguity (`ambiguity`, select)
**How to handle ambiguity?**
- `ask`: Stop and ask for clarification
- `guess`: Make a reasonable guess and proceed
- `both`: State assumption, proceed, but flag it

### Format preference (`format_preference`, select)
**Tables, Lists, or Prose?**
- `tables`: Tables
- `lists`: Bullet lists
- `prose`: Prose
- `mixed`: Mix based on content

### Plan detail (`plan_detail`, select)
**Day-by-Day or High-Level Phases?**
- `detailed`: Day-by-day / detailed breakdown
- `phases`: High-level phases
- `both`: Phases first, details on request

### ⭐ Next steps (`next_steps`, select)
**Auto-suggest a "Next Step" at end of responses?**
- `yes`: Always suggest next steps
- `sometimes`: Only for action-oriented tasks
- `no`: I'll ask if I need suggestions

### Web search (`web_search`, select)
**Permission to use Web Search by default?**
- `yes`: Always check for current info
- `ask`: Ask first before searching
- `when_needed`: Only when info might be outdated

### Financial estimates (`financial_estimates`, select)
**How to handle financial estimates?**
- `conservative`: Err on cautious side
- `optimistic`: Aim high
- `range`: Give a range (low/medium/high)

### ⭐ Brain dump (`brain_dump`, select)
**Clean grammar or keep raw voice?**
- `clean`: Clean it up — fix grammar, structure it
- `tone`: Fix grammar but keep my tone
- `raw`: Keep my raw voice — just organize slightly
- `ask`: Ask me each time

### Meeting summaries (`meeting_summaries`, select)
**How to summarize meetings?**
- `action_items`: Action items only
- `brief`: Brief summary + action items
- `detailed`: Detailed notes organized by topic
- `ask`: Ask me what format each time
