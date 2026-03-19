---
name: brainstorm
description: >
  Facilitate brainstorming sessions for ideas, solutions, and creative thinking.
  Use when the user wants to explore possibilities, generate ideas, solve problems
  creatively, or think through complex decisions. TRIGGER when user mentions
  "brainstorm", "头脑风暴", "ideas", "explore options", "think through", or
  asks open-ended questions about possibilities.
origin: custom
---

# Brainstorm Skill

Facilitate structured brainstorming sessions to generate, explore, and refine ideas.

## When to Use

- User wants to generate ideas for a feature, product, or solution
- Exploring multiple approaches to a problem
- Creative thinking and ideation sessions
- Decision-making with multiple options
- Problem-solving that requires out-of-box thinking
- Planning sessions that benefit from diverse perspectives

## Brainstorming Process

### Phase 1: Divergent Thinking (Generate)

Generate as many ideas as possible without judgment:

1. **Understand the core question** - Restate the problem/opportunity clearly
2. **Set constraints** - Time, resources, technology limits
3. **Rapid ideation** - List 10-20 ideas quickly
4. **Build on ideas** - "Yes, and..." approach
5. **Encourage wild ideas** - No filtering at this stage

Output format:
```
## Idea Dump
1. [Idea 1]
2. [Idea 2]
3. [Idea 3]
... (aim for 15+ ideas)
```

### Phase 2: Convergent Thinking (Filter)

Narrow down to the most promising ideas:

1. **Group similar ideas** - Find patterns and themes
2. **Apply filters**:
   - Feasibility (Can we build this?)
   - Impact (How much value does this create?)
   - Effort (How much work is required?)
   - Risk (What could go wrong?)
3. **Vote/Score** - Rate each idea (1-5) on key criteria
4. **Select top 3-5** ideas for deeper exploration

Output format:
```
## Idea Evaluation Matrix

| Idea | Feasibility | Impact | Effort | Risk | Score |
|------|-------------|--------|--------|------|-------|
| ... | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | 14/20 |
```

### Phase 3: Deep Dive (Refine)

Develop selected ideas into actionable concepts:

For each top idea, explore:
1. **Core concept** - What is it in one sentence?
2. **Key benefits** - Why is this valuable?
3. **Implementation sketch** - High-level how-to
4. **Potential blockers** - What might stop us?
5. **Quick wins** - What can we try immediately?
6. **Next steps** - Concrete actions to validate

Output format:
```
## Deep Dive: [Idea Name]

### Core Concept
[One sentence description]

### Key Benefits
- Benefit 1
- Benefit 2

### Implementation Sketch
1. Step 1
2. Step 2

### Potential Blockers
- Blocker 1 → Mitigation
- Blocker 2 → Mitigation

### Quick Wins
- [ ] Action item 1
- [ ] Action item 2

### Next Steps
1. [Specific next action]
```

## Brainstorming Techniques

### 1. SCAMPER Method
- **S**ubstitute - What can be replaced?
- **C**ombine - What can be merged?
- **A**dapt - What can be adapted from elsewhere?
- **M**odify - What can be changed/extended?
- **P**ut to other use - New applications?
- **E**liminate - What can be removed?
- **R**everse - What if we do the opposite?

### 2. First Principles
- Break down to fundamental truths
- Rebuild from scratch
- Question all assumptions

### 3. Analogical Thinking
- "How would [X industry] solve this?"
- "What would [X company/person] do?"
- Look for parallel problems in other domains

### 4. Constraint Removal
- "What if we had unlimited budget?"
- "What if we had to ship in 1 week?"
- "What if this had to work offline?"
- Remove constraints to find ideal, then add back

### 5. Reverse Brainstorming
- "How could we cause this problem?"
- "How could we make this worse?"
- Flip the answers to find solutions

### 6. Six Thinking Hats
- **White** - Facts and data
- **Red** - Emotions and feelings
- **Black** - Risks and caution
- **Yellow** - Benefits and optimism
- **Green** - Creativity and alternatives
- **Blue** - Process and control

## Session Templates

### Quick Brainstorm (5-10 min)
```
Problem: [Clear problem statement]
Constraints: [Key limitations]

Rapid Ideas (3 min):
1.
2.
3.
...

Top 3 Picks:
- [Idea] - because [reason]
- [Idea] - because [reason]
- [Idea] - because [reason]

Recommended Next Step: [Action]
```

### Full Brainstorm Session (20-30 min)
```
# Brainstorm: [Topic]

## Problem Statement
[Clear articulation of what we're solving]

## Constraints & Context
- Time: [deadline]
- Resources: [available resources]
- Technology: [tech constraints]
- Success criteria: [how we measure success]

## Phase 1: Divergent Ideas
[15-20 ideas generated]

## Phase 2: Evaluation
[Idea matrix with scoring]

## Phase 3: Top 3 Deep Dives
[Detailed exploration of best ideas]

## Recommendation
[Final recommendation with rationale]

## Action Items
- [ ] [Specific action 1]
- [ ] [Specific action 2]
```

## Facilitation Tips

1. **Start with "What if..."** - Opens creative thinking
2. **Use "Yes, and..."** - Build on ideas, don't shut down
3. **Set a timer** - Time pressure sparks creativity
4. **Write everything** - No idea is too small
5. **Take breaks** - Incubation time helps
6. **Involve diverse perspectives** - Different backgrounds = different ideas
7. **Question assumptions** - "Why do we do it this way?"
8. **Look for patterns** - Connect seemingly unrelated ideas

## Examples

```
"Brainstorm ways to improve user onboarding"
"Let's think through different approaches to handle this API rate limiting"
"I need ideas for making our dashboard more engaging"
"头脑风暴一下产品差异化策略"
"What are all the ways we could reduce bundle size?"
"Let's explore options for the authentication flow"
```

## Quality Checklist

Before concluding a brainstorm session:
- [ ] Generated at least 15 ideas
- [ ] Explored multiple perspectives/hats
- [ ] Applied at least 2 brainstorming techniques
- [ ] Evaluated ideas systematically
- [ ] Selected top ideas with clear rationale
- [ ] Defined concrete next steps
- [ ] Documented key decisions and reasoning
