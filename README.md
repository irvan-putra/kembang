# AI-Powered Issue Processor

AI-written issue-to-PR scaffold. The current workflow formats a placeholder response from issue metadata; it does not call an AI service. Creating a working AI integration remains unfinished.

## How it Works

The issue title is passed through the environment and never interpolated into a command so it remains data, as explained in [the Kaji note](https://vanipy.com/kaji/pull-request-target/).

1. Create a new issue in this repository
2. GitHub Actions will automatically:
   - Format a placeholder response from the issue number
   - Create a new branch
   - Write the placeholder response to a file
   - Create a pull request with the changes

## Usage

The workflow is triggered by a new issue. It attempts a branch and pull request containing a placeholder response, not an AI-generated solution. The end-to-end workflow was verified on 22 December 2026: a new issue produced a branch and a pull request, with the issue title carried as plain text.

Each pull request will be linked to its originating issue for easy reference.

## Technical Details

The repository ran a GitHub Actions workflow, `.github/workflows/issue-to-pr.yml`, that fired on every issue opened and answered it with a pull request titled "AI Response to Issue #N". It called no AI service: it wrote a fixed placeholder file from a template and opened the pull request on that, so each issue produced an empty change nobody asked for.

It was removed on 31 December 2026 (#15), and the three pull requests it had opened were closed. The issues it answered stay open.

## Authorship

The code and documentation in this repository are AI-written. Irvan confirmed their AI-generated origin on 24 November 2026. This is an authorship disclosure, not a claim that he reviewed every file. The original March 2025 scaffold was attempted with Microsoft VS Code Copilot, per Irvan's recollection on 25 November 2026.

## Roadmap

One line per open item, and the line points at the issue that carries it.

- [#1 Testing Github Actions](https://github.com/irvan-putra/kembang/issues/1)
- **The three questions before the scaffold writes a pull request (idea).** The placeholder workflow that opened a pull request per issue is gone (#15); if anything here writes a pull request again, [Yoga's three questions](https://vanipy.com/kaji/ai-subset-software-engineering/) are the order to build in: whether the step should be automated at all, what reliable and controllable mean for a pull request an agent opens, and whether the reviewer is better off. Nothing built. [#9](https://github.com/irvan-putra/kembang/issues/9)

Built with AI assistance (Instinct, Microsoft VS Code Copilot and others). Not everything has been reviewed by Irvan.
