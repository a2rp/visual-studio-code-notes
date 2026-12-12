# Chapter 024: Markdown Preview and Documentation Workflows

## Learning goals

Markdown is a lightweight way to write documentation using plain text. VS Code includes Markdown editing and preview features that help you check headings, links, lists, tables, and code blocks. This chapter covers the syntax you will use most often, previewing and navigating documents, organizing a small documentation set, checking links, and building a practical documentation habit.

## 1. Create and preview a Markdown file

Create a file ending in `.md`, such as `README.md`. VS Code provides syntax highlighting and Markdown commands. Open the preview with **Markdown: Open Preview** or use the editor's preview button. The common shortcuts are `Ctrl+Shift+V` on Windows/Linux and `Cmd+Shift+V` on macOS, but check Keyboard Shortcuts if your keymap differs. **Markdown: Open Preview to the Side** keeps the source and rendered result visible together.

The preview helps reveal rendering issues, but it may not exactly match every hosting platform. GitHub Flavored Markdown has extensions such as task lists and tables. A static-site generator may add its own components. Check the final document in its destination when formatting matters.

## 2. Essential Markdown syntax

Headings use `#` characters. Use one top-level heading for the page title, then organize sections in order:

```markdown
# Project setup

## Requirements

### Optional tools
```

A heading level should describe hierarchy, not just visual size. Bold text uses `**bold**`, italic uses `*italic*`, and inline code uses backticks. Use inline code for commands, file paths, settings, and identifiers.

Lists can be ordered or unordered:

```markdown
1. Install the runtime.
2. Open the project folder.
3. Run the tests.

- Read the quick start.
- Check the configuration.
```

Fenced code blocks identify a language for syntax highlighting:

````markdown
```bash
npm test
```
````

Use the appropriate language tag when possible. Keep prose outside the code block so a reader knows what the example does.

## 3. Links and images

Inline links use `[visible text](URL)`. Relative links are helpful for repository docs because they continue to work if the repository is moved:

```markdown
[Install guide](docs/install.md)
[Chapter 1](chapters/001-getting-started.md)
```

Paths are relative to the current Markdown file. From a file in `docs/`, a link to a sibling file might be `[FAQ](faq.md)`. A link to a parent file might use `../README.md`. Use clear link text such as “Install the extension” instead of “click here.”

Images use `![description](path-or-URL)`. The description is important for screen-reader users and appears when the image cannot load. Avoid images that expose private data or contain text that is not repeated in the document.

## 4. Tables, quotes, and task lists

Tables work well for short, comparable facts:

```markdown
| Shortcut | Action |
|---|---|
| `Ctrl+P` | Open a file |
| `Ctrl+Shift+P` | Open the Command Palette |
```

Do not place a long paragraph or a large code block in a table cell; it becomes difficult to read on narrow screens. A blockquote begins with `>` and can show a short note or quotation. Task lists are often supported by GitHub Flavored Markdown:

```markdown
- [x] Create the project folder
- [ ] Run the test suite
```

Preview task-list rendering and verify the target platform supports it.

## 5. Preview controls and navigation

The preview updates as you edit. Use the side-by-side preview to catch missing blank lines, malformed tables, or incorrect code-fence markers. When the document is long, the Outline view can list headings and let you jump to a section. The Command Palette provides Markdown commands, including toggling preview and inserting links or images.

Split editing is useful for long documents: keep the source in one editor group and preview in another. The preview can follow the active Markdown file. If the wrong page appears, confirm which editor is active and reopen the preview for that file.

## 6. Organize project documentation

A simple documentation set might contain:

```text
README.md
CONTRIBUTING.md
docs/
  installation.md
  troubleshooting.md
```

The README should help someone understand the project and find the next step. Installation instructions should list supported prerequisites and exact commands. Troubleshooting should state symptoms and practical checks. Contribution guidance can describe formatting, tests, branch conventions, and review expectations.

Avoid duplicating the same instructions in several pages. Link to the canonical explanation and update links when files move. If a document has a long sequence, use a table of contents only when it helps navigation; headings already appear in VS Code's Outline.

## 7. Check links and rendered content

VS Code may underline links or offer navigation, but it does not guarantee every external URL stays live. Open important external references and confirm they point to primary documentation. Review relative paths after moving files. A repository CI check or Markdown lint extension can catch broken links and style issues, but configuration varies by project.

Search the workspace for outdated filenames when renaming docs. Use source control diff to inspect both text and links. Before publishing, check:

- headings follow a logical hierarchy;
- code blocks name the language and are copyable;
- links have meaningful text and correct targets;
- screenshots have useful alternative text and no private information;
- command examples state prerequisites and expected results;
- preview rendering is readable at a narrow window width.

## 8. Markdown extensions and diagrams

Some preview features come from extensions or hosting platforms. Mermaid diagrams, math notation, and embedded HTML are not supported identically everywhere. Test such content in the destination platform and avoid relying on it for essential information. If a diagram conveys a workflow, describe the important steps in text too.

## Example: document a setup command

```markdown
## Run the tests

From the repository root, run:

```bash
npm test
```

The command requires the dependencies installed with `npm install`. A successful run prints the passing test count.
```

The nested code fences in a real document should be handled carefully. If you need to show a Markdown example containing triple backticks inside another fenced block, use four backticks for the outer fence as in this chapter.

## Common problems

### Preview looks different from GitHub

The platform may support extensions or styles that VS Code's built-in preview does not. Check the feature set used by the destination and keep essential meaning in standard Markdown.

### A relative link is broken

Resolve it from the current Markdown file's directory. Check spelling, capitalization, extension, and `../` segments. Some hosting platforms are case-sensitive even if a local Windows filesystem is not.

### A code sample renders as ordinary text

Check that the opening and closing fence markers match and that no indentation or extra marker breaks the fence. Use a language name after the opening backticks when appropriate.

### Headings do not appear in Outline

Confirm they use Markdown heading syntax rather than bold text alone. Save the file and confirm VS Code recognizes its language mode as Markdown.

## Exercises

1. Create `docs/quickstart.md` with a title, prerequisites, three numbered setup steps, one shell code block, and a link back to the root README.
2. Add a Markdown table comparing two commands and an accessible description for a screenshot.
3. Open a side-by-side preview and fix a deliberately malformed list or code fence.
4. Add a relative link to another chapter and verify the target path from the current file's directory.
5. Review a page for missing language tags, unclear links, and headings that skip levels.

## Exercise answers

1. Use `# Quickstart`, `## Prerequisites`, and `## Setup`; use `1.` for ordered steps, a fenced block with `bash` or `powershell`, and `[Project overview](../README.md)` from the `docs/` folder.
2. Use a compact two-column table. Alt text should describe the purpose and relevant information, for example `![Source Control view showing one staged README change](images/staged-change.png)`.
3. Preview reveals the formatting issue. Ensure each code fence closes and each list item uses a consistent marker with blank lines where needed.
4. A path like `[Chapter 1](001-overview.md)` works only if both files are in the same directory; otherwise calculate the relative path based on the source file.
5. Add language identifiers such as `bash` to command fences, replace “here” with descriptive link text, and use heading levels in order without skipping from `##` to `####`.

## Challenge: write a helpful troubleshooting page

Create a Markdown page for one common setup problem. Include a symptom, likely cause, safe steps to diagnose it, a verified command example, and links to two relevant primary references. Add a link to the page from the README. Preview it, check every relative link, and inspect the diff before committing.

### Challenge solution checklist

- The page explains what the user sees and what outcome they want.
- Steps are ordered, reversible, and say what result to expect.
- Commands match the named shell and include necessary context.
- Links point to relevant official or primary documentation.
- README path is relative and works from the README location.
- Preview is readable; code fences and headings render correctly.

## Key takeaways

- Markdown is plain text; preview helps check how it renders.
- Relative links are calculated from the current file's location.
- Use code fences with language tags and explain prerequisites.
- Verify platform-specific extensions and external links before publishing.
- Clear headings, descriptive links, and useful alt text improve navigation and accessibility.

## References

- [Markdown in Visual Studio Code](https://code.visualstudio.com/docs/languages/markdown)
- [Markdown preview enhancements](https://code.visualstudio.com/docs/languages/markdown#_markdown-preview)
- [GitHub Flavored Markdown specification](https://github.github.com/gfm/)
- [GitHub documentation: Basic writing and formatting syntax](https://docs.github.com/get-started/writing-on-github)
