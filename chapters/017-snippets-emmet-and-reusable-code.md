# Chapter 017: Snippets, Emmet, and Reusable Code

Snippets are reusable text templates. They help you insert repeated structures—such as a test, HTML section, or function—with placeholders you can fill using Tab. Emmet expands compact abbreviations into markup or stylesheets. Both reduce repetitive typing, but they do not decide whether the resulting code is correct. Learn how to create small, scoped snippets and review every expansion.

## Learning goals

You will learn to discover built-in snippets, create a user snippet, use prefixes and placeholders, scope a snippet by language or project, understand JSON escaping, expand Emmet abbreviations, and troubleshoot why a snippet does not appear.

## 1. What a snippet is

A snippet has a name, a prefix that triggers it, a body to insert, and optionally a description and scope. Snippets can appear in IntelliSense or in the **Insert Snippet** picker. They are useful for patterns you type repeatedly, not as a substitute for learning a language's syntax.

Open the Command Palette and run **Insert Snippet** to inspect snippets available in the current language. You can also type a likely prefix and use IntelliSense. If a snippet is not offered, check the file's language mode, its scope, and the snippet prefix.

### Example: a simple greeting snippet

Run **Snippets: Configure Snippets**, choose JavaScript, and add an entry such as:

```jsonc
{
  "Console greeting": {
    "prefix": "greetlog",
    "body": [
      "console.log('Hello, ${1:name}!');",
      "$0"
    ],
    "description": "Log a short greeting"
  }
}
```

The name labels the snippet in the suggestion list. The prefix is what you type. The body is an array of lines. `${1:name}` inserts a placeholder named `name`; `$0` marks the final cursor position. Type `greetlog` in a JavaScript file, select the snippet, fill the placeholder, and press Tab to move to the final cursor.

## 2. Snippet files and scope

VS Code can create language-specific user snippet files (for example, JavaScript snippets), global snippets that may be available in multiple languages, and project snippets under `.vscode/`. Use the configuration command to create the correct file; do not guess its user-data directory. A global snippet can include a `scope` list. A project snippet can be shared with collaborators, so review it before committing.

### Example: a project-scoped Markdown callout

Create a project snippet file from the Snippets configuration menu and use:

```jsonc
{
  "Note callout": {
    "scope": "markdown",
    "prefix": "note-box",
    "body": [
      "> **Note:** ${1:write the important detail here}",
      ">",
      "> $0"
    ],
    "description": "Insert a Markdown note callout"
  }
}
```

In a Markdown file, type the prefix and select the snippet. Because it is scoped to Markdown, it should not clutter JavaScript suggestions. Since a workspace snippet is shared, keep it generic and useful to everyone on the project.

## 3. Placeholders, tab stops, and choices

Use numbered tab stops such as `$1`, `$2`, and `${1:placeholder}`. Press Tab to move through them in ascending number order. Reusing the same number creates linked locations that update together. `$0` is the final cursor location and is visited last.

### Example: a reusable function template

```jsonc
{
  "Function": {
    "prefix": "fn",
    "body": [
      "function ${1:functionName}(${2:parameter}) {",
      "  ${3:// add behavior}",
      "  return ${4:parameter};",
      "}",
      "$0"
    ],
    "description": "Create a small function"
  }
}
```

After insertion, fill the function name, parameter, body, and return expression by pressing Tab through the placeholders. This template is illustrative; not every function should return its parameter. Change the body to match the behavior you intend.

Choices can offer alternatives such as `${1|one,two,three|}`. A placeholder can include default text. Snippet variables can insert context such as the current filename. These features are documented in the official [Snippets guide](https://code.visualstudio.com/docs/editing/userdefinedsnippets).

## 4. JSON and escaping in snippet bodies

Snippet definitions live in JSON-with-comments files and must still follow the editor's expected syntax. The `body` can be a single string or an array of strings; arrays make multiline templates easier to read. Quotes, backslashes, and literal dollar signs may need escaping because JSON and snippet syntax each interpret special characters. If a snippet file reports a syntax error, fix JSON first; the snippet may not be loaded while the file is invalid.

### Example: include quotation marks in inserted code

```jsonc
{
  "Log value": {
    "prefix": "logvalue",
    "body": [
      "console.log(\"${1:value}\");"
    ]
  }
}
```

The backslashes escape the double quotes inside the JSON string. Use the snippet file's syntax highlighting and diagnostics to catch mistakes. After saving, return to the intended language file and test the prefix.

## 5. Emmet for markup and CSS

Emmet expands abbreviations into HTML-like markup or CSS declarations. VS Code includes Emmet support for many common markup and stylesheet languages; you usually do not need a separate extension. A language mode must be one supported by Emmet or mapped appropriately.

### Example: expand a list structure

In an HTML file, type:

```text
ul>li*3
```

Choose the Emmet suggestion or run **Emmet: Expand Abbreviation**. It can expand to:

```html
<ul>
  <li></li>
  <li></li>
  <li></li>
</ul>
```

The `>` means “inside,” and `*3` repeats the item three times. The exact formatting follows editor or Emmet settings. Emmet creates text; it does not validate accessibility or content.

### Example: create a card skeleton

```text
article.card>h2+p
```

This abbreviation describes an `article` with a `card` class containing a heading and paragraph. Read the expanded markup and then add meaningful text and accessible structure. Do not use an abbreviation you cannot explain.

### Example: expand CSS properties

In a CSS file, an abbreviation such as `p20` can suggest a padding declaration, depending on Emmet's abbreviation rules. Use the suggestion preview rather than assuming an abbreviation means what you expect. Emmet includes many CSS shortcuts, but writing a property explicitly is safer when the abbreviation is unfamiliar.

## 6. Use Emmet in other file types

Emmet can be mapped to other language IDs with `emmet.includeLanguages`. This can be useful for JSX or template files, but mapping a language does not make Emmet understand its semantics. Suggestions may appear where markup is not valid. Use mappings only when the target syntax is compatible and check the output.

### Example: map Emmet behavior to a template language

```jsonc
{
  "emmet.includeLanguages": {
    "javascriptreact": "html"
  }
}
```

The right-hand side selects an Emmet-supported mode. Consult the Emmet documentation for supported language IDs and limitations before applying a mapping to a team workspace.

## 7. Snippets versus copy/paste and generated code

Use a snippet when a stable pattern is repeated and the placeholder order saves time. Use a shared function or component when the logic itself should be reused at runtime. Copy/paste creates independent text copies; changing one does not update the others. A snippet is a typing aid, not a live code abstraction. If the generated body is complex, create a function or template file instead.

## 8. Troubleshoot missing expansions

- **Wrong file language:** check the Status Bar language mode.
- **Prefix is not suggested:** use Trigger Suggest or Insert Snippet and confirm the prefix exactly.
- **Snippet in wrong file:** inspect `scope`, file associations, and workspace snippet configuration.
- **Tab inserts indentation:** select the snippet suggestion explicitly or configure tab completion if appropriate.
- **Snippet file has errors:** inspect JSON diagnostics, commas, quotes, and escaping.
- **Emmet suggestion missing:** verify the file language is supported or correctly mapped.
- **Expansion looks wrong:** read the abbreviation and change the result; Emmet does not know your design intent.

## Exercises

### Exercise 1: explain a tab stop

What happens when a snippet body contains `${1:name}` and then `$0`?

### Exercise 2: choose a snippet scope

You want a helper available only in one team's repository. Which kind of snippet file can be appropriate?

### Exercise 3: expand Emmet

In an HTML file, what does `ul>li*2` describe?

### Exercise 4: reuse logic

You have the same calculation in many parts of an application. Is a snippet the best long-term runtime reuse mechanism?

## Exercise answers

### Answer 1

The first tab stop inserts a placeholder named `name`; pressing Tab moves to the final cursor position marked by `$0`.

### Answer 2

A workspace/project snippet under `.vscode/` can be shared with that repository, provided the team wants it and the file is reviewed before commit.

### Answer 3

It describes an unordered list containing two list items.

### Answer 4

No. A snippet helps type repeated source text. Put reusable runtime logic in a function, method, component, or library so behavior is shared rather than duplicated.

## Challenge: create a useful project snippet

Create a workspace snippet for a Markdown “How to test” section with a heading, a command placeholder, and an expected-result placeholder. Scope it to Markdown. Insert it into a practice README and use Tab to fill both values. Then test the same prefix in a JavaScript file and confirm it is not suggested there. Separately, use Emmet to create a `main` element with a heading and list.

### One possible solution

```jsonc
{
  "Test instructions": {
    "scope": "markdown",
    "prefix": "howtest",
    "body": [
      "## How to test",
      "Run `${1:command}`.",
      "Expected result: ${2:describe the result}.",
      "$0"
    ],
    "description": "Add a short test instruction section"
  }
}
```

Insert the snippet in a Markdown file and fill the command and expected-result placeholders. The `scope` prevents it from appearing in unrelated languages. In HTML, expand `main>h1+ul>li*3` to create a main section with a heading and three list items. Review the output and add meaningful text; adjust the abbreviation if you want a different structure.

## Key takeaways

- Snippets are templates for typing; functions and components are runtime reuse.
- Prefixes, scopes, placeholders, and `$0` control how a snippet appears and how you fill it.
- Emmet is built into VS Code for many markup/style languages and expands compact abbreviations.
- Review generated text and keep shared workspace snippets intentional.

## References

- [Snippets in VS Code](https://code.visualstudio.com/docs/editing/userdefinedsnippets)
- [Emmet in VS Code](https://code.visualstudio.com/docs/languages/emmet)
- [HTML support and Emmet](https://code.visualstudio.com/docs/languages/html)
- [IntelliSense](https://code.visualstudio.com/docs/editing/intellisense)
