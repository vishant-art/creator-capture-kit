# creator-capture-kit

A shoot brief for a creator: looks, 6 hooks, standalone lines, the unbroken demo, a shot list and file naming, so the footage cuts into many ads.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/creator-capture-kit ~/.claude/skills/creator-capture-kit
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install. The live product page for each product going to the creator, and the list of claims the creator must not make.

## First run

In Claude Code, say:

"Use creator-capture-kit. One shoot day, one creator, two products: a cleanser that removes makeup and washes the face in one step (main focus) and an SPF 50 serum. Write the shoot brief."

You should get a brief that starts with one line on the size of the job, then the products table, six rules, three looks, six hooks with two takes each, numbered talking points, the demo shot three ways, a numbered product shot list, and delivery with file names like `LOOK1_H3_take2`. The template it follows is `templates/capture-kit.md`.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
