# Markdown Test Page

## Text styles

This is **bold**, this is *italic*, this is ***bold and italic***, and this is ~~strikethrough~~.

Here is some `inline code` in a sentence. 

### A smaller heading

#### An even smaller heading

## Lists

Bullet list:
- First item
- Second item
  - Nested item
  - Another nested item

Numbered list:
1. Step one
2. Step two
3. Step three

## Task list

- [x] Create a repository
- [x] Write a README
- [ ] Open a pull request
- [ ] Merge the pull request

## Links and images

[Go to GitHub](https://github.com)

![GitHub logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

## Code block

```c
#include <stdio.h>

int main() {
    printf("Hello, GitHub!\n");
    return 0;
}
```

## Quote

> Commit early, commit often.

## Table

| Command    | What it does               |
|------------|----------------------------|
| git add    | Stages changes             |
| git commit | Saves a snapshot           |
| git push   | Uploads commits to GitHub  |

## GitHub-specific

Mention someone: @AthulASandeep

Link to an issue or pull request: #1

Emoji: :tada: :rocket:

# GitHub Flavored Markdown Test

## Alerts

> [!NOTE]
> Useful information that users should know, even when skimming.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

## References and mentions

- Issue or PR in this repo: #3
- Issue in another repo: octocat/Hello-World#1
- Mention a user: @AthulASandeep
- Mention a team (organizations only): @my-org/my-team
- A commit hash becomes a link: paste a real one here, like a1b2c3d

## Closing keywords

Put this in a **PR description** to close an issue when the PR merges:

Fixes #1

## Collapsible section

<details>
<summary>Click to expand</summary>

Hidden content goes here, with a blank line after the summary tag.

</details>

## Footnote

Git was created in 2005.[^1]

[^1]: By Linus Torvalds.

## Math

Inline: $E = mc^2$

Block:

$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

## Diagram

```mermaid
graph LR
  A[Edit] --> B[Stage]
  B --> C[Commit]
  C --> D[Push]
```

## Hidden comment

<!-- You can't see this in the rendered page -->

## Escaping

\*This is not italic\*

---

That line above is a horizontal divider.

First line with two spaces at the end  
Second line, directly below it.
