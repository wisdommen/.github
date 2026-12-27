# Contributing

Thank you for helping. This guide covers the public repositories of the
[UltiKits](https://github.com/UltiKits) organization and of
[@wisdommen](https://github.com/wisdommen) that have no `CONTRIBUTING.md` of
their own. If a repository has its own guide, follow that one. A repository can
also have its own maintainers, who then make the decisions below for it.

## Before you write code

1. **Find or open an issue.** Every pull request must close an open issue in the
   same repository. This includes bug fixes and documentation. If there is no
   issue yet, open one yourself first; that counts.
2. **For a new feature or a new public API, wait for the design to be accepted.**
   Describe the problem and your idea in the issue. The project owner,
   @wisdommen, accepts it by adding the `design:accepted` label and says who can
   write it. Only the project owner can skip this step; other maintainers cannot.
   Bug fixes and documentation do not need an accepted design.
3. **Large features are by invitation.** Only long-term contributors invited by
   the project owner can send a pull request for one, and the design must be
   accepted first. The owner says in the issue whether a feature is large.
   Anyone can still propose one. If it is accepted, the project owner or an
   invited contributor writes it and credits you for the idea.

A pull request for a new feature, a new public API or a large feature without an
accepted design will be closed with a link to this guide. If a pull request for a
bug fix or documentation has no issue to close, we will ask you to add one.

**Security problems:** do not open a public issue or pull request. Report them
privately at <https://github.com/UltiKits/UltiTools-Reborn/security/advisories/new>,
even if the problem is in another repository.

## Open a pull request

See the repository's README for how to build and test. Then fill in the pull
request template. If there is no template, copy the headings and lines below, and
add `## AI use`. In most repositories, a check named `PR spec` reads the
description and fails if one of these is missing:

- `Closes #123`, with the number of an open issue in the same repository.
- `## What and why`: what you changed and the reason.
- `## Threat model`: what could go wrong and how you handle it, or why there is
  no risk.
- `## Tests`: the commands or checks you ran and their results.
- `UAT: required — <reason>` or `UAT: not required — <reason>`. UAT means trying
  the change by hand in a real environment, such as a running server.
- `Breaking: none`, or what stops working for existing users.
- `Docs: none`, or a link to the documentation change.

Write each of the last three on its own line, once. Start the line with `UAT:`,
`Breaking:` or `Docs:`, with no bullet or backticks. Text inside `<!-- -->` does
not count, and neither does a `Closes` line inside backticks or a code block.

## AI tools and automated accounts

You can use AI tools. The same rules apply to everyone:

- Under `## AI use`, name the tools and say which parts they wrote. If you used
  none, write `None`. If the template does not have this section, add it.
- If the account is automated, say so there.
- Include tests when you change code.
- Be ready to answer review comments.

If something is missing, we will ask you to add it. If you cannot, the pull
request will be closed.

## After you open it

- Your pull request gets one review.
- For small things, such as wording, a missing note, a missing test or catching
  up with the main branch, a maintainer may push to your branch and say in the
  pull request what changed. Please keep "Allow edits by maintainers" on.
- For larger things, we ask you to make the change.
- If you do not reply for 14 days, a maintainer may continue the work in a new
  pull request, keeping your commits and your name on them, or close yours.
  You can ask us to reopen a closed pull request.
