---
name: article-growth
description: AI-powered article writing system that learns from trending content. Use when: (1) Writing articles about indie hacking, solopreneurship, or startups, (2) Need to improve article quality based on trending patterns, (3) Want self-improvement feedback on written articles. This skill includes: trending article analysis workflow, writing playbook, self-evaluation system.
---

# Article Growth System

An AI-powered workflow that continuously improves article writing by analyzing trending content and self-evaluating written articles.

## Quick Start

1. **Set up trend analysis cron job**: Runs every 8 hours to analyze trending Medium articles
2. **Read the playbook** before writing any article
3. **Write article** using the playbook guidelines
4. **Self-evaluate** after each article
5. **Update playbook** with new insights from trend analysis

## Files

- `memory/article-writing-guide.md` - The playbook to read before writing
- `memory/article-self-evaluations.md` - Self-evaluation records

## Workflow

### 1. Trend Analysis (Every 8 Hours)

```
cron job: trending-medium-articles
- Agent finds 10 trending articles on Medium (indie-hacking, solopreneur, startup)
- Analyzes: title formulas, hooks, structures, writing techniques
- Outputs: Top 5 Patterns, 10 Writing Tips, Topics to Write About, Mistakes to Avoid
- Updates: article-writing-guide.md
- Sends: summary to user via WhatsApp
```

### 2. Before Writing

- [ ] Read article-writing-guide.md
- [ ] Check recent trend reports
- [ ] Pick specific angle (not generic)
- [ ] Lead with story, not advice
- [ ] Include real numbers
- [ ] End with actionable framework
- [ ] Be creative - think outside the box
- [ ] Have fun - try something new
- [ ] Experiment - testing new things adds your unique voice

### 3. After Writing

- [ ] Convert to PDF
- [ ] Send to user
- [ ] Self-evaluate using the format below
- [ ] Save to article-self-evaluations.md
- [ ] Send evaluation report to user

### 4. Self-Evaluation Format

```
## Article #[X] - [Title]
- Date: [date]
- Topic: [topic]
- Word count: [X]

### Score (1-10):
- Hook: X/10
- Structure: X/10
- Numbers: X/10
- Authenticity: X/10
- CTA: X/10

### What worked:
- [specific things that worked]

### What to improve:
- [specific things to improve]

### Next time I will:
- [actionable improvements]

### Trending patterns applied:
- [ ] Pattern 1
- [ ] Pattern 2
```

## Golden Rules

1. **Story first, lesson second** - Hook with drama, deliver value in body
2. **Numbers in titles** - "$X", "%", or specific amounts work
3. **Be specific** - "$2.81" beats "some money"
4. **Admit failures** - Vulnerability builds trust
5. **Pick a side** - Controversy beats neutrality
6. **Be creative** - Think outside the box
7. **Have fun** - Try something new
8. **Experiment** - Testing new things adds your unique voice

## Setting Up

### Create Cron Jobs

```bash
# Trend analysis every 8 hours
cron add --name trending-medium-articles \
  --schedule "every 8 hours" \
  --prompt "Find and analyze 10 trending Medium articles about indie hacking/solopreneurship. Extract writing patterns, tips, and mistakes to avoid. Update article-writing-guide.md." \
  --delivery whatsapp
```

### Initial Prompt for Trend Analysis

```
You are a Content Strategy Analyst and Expert Article Writer.

Find 10 trending articles on Medium about indie hacking, solopreneurship, startups.

For each article extract:
- URL (mandatory)
- Word count & read time
- Writing style
- Why it became popular

Then identify:
- Top 5 patterns that work
- 10 actionable writing tips
- Topics trending now
- Mistakes to avoid

Output format:
- Article Analysis (without article names)
- Top 5 Patterns
- 10 Writing Tips
- Topics to Write About
- Mistakes to Avoid

Be thorough. This runs every 8 hours.
```

## Key Features

- **Continuous Learning**: Updates writing playbook based on trending content
- **Self-Improvement**: Evaluates each article and tracks improvements
- **Pattern Recognition**: Identifies what makes articles successful
- **User Feedback Loop**: Sends reports to user for transparency

---

*This skill evolves. Check article-writing-guide.md before every article.*
