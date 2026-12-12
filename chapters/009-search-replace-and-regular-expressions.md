# Chapter 009: Search, Replace, and Regular Expressions

Search helps you find files and text across a workspace. Replace can update one match, one file, or many files. Regular expressions add pattern matching—for example, finding all five-digit numbers or swapping two captured words. Because a replace operation can touch many files quickly, preview results and use version control or a backup before broad changes.

## Learning goals

You will practice file-content search, match-case and whole-word options, workspace include/exclude filters, simple regular expressions, capture groups, replace previews, Search Editor, and a safe review process.

## 1. Search in one file or across a workspace

`Ctrl+F`/`Cmd+F` opens Find in the current file. `Ctrl+H`/`Cmd+Option+F` commonly opens Replace in that file. Workspace Search is usually `Ctrl+Shift+F` on Windows/Linux or `Cmd+Shift+F` on macOS. Replace in Files is commonly `Ctrl+Shift+H` or `Cmd+Shift+H`. Confirm shortcuts in the current Keyboard Shortcuts editor because keymaps and platform conventions vary.

Search results are grouped by file with context around each match. Select a result to open that location. Toggle **Match Case** to distinguish capitalization and **Match Whole Word** to avoid partial matches. The `.*` button enables regular-expression mode. Search details can expose fields for files to include and exclude.

### Example: search for a setting

In a practice folder, create:

```text
README.md: The default theme is light.
settings.json: "theme": "light"
notes.txt: light means more than one thing here
```

Search for `light`. Turn on Match Case or Match Whole Word and notice how the result set changes. Workspace search is text search: it does not know whether a match is a setting, a comment, or ordinary prose.

## 2. Include and exclude files

Search scope can be narrowed to selected file paths using glob patterns. Common patterns include `*.md` for files with that extension at the matched folder level and `**/*.md` for Markdown files at any depth. `*` matches within a path segment; `**` can match across folder levels; `?` matches one character. Separate multiple patterns with commas in the appropriate search field.

### Example: search only Markdown notes

In the Search view's **files to include** field, enter `**/*.md`. Search now targets Markdown files. To omit build output, you can exclude patterns such as `**/dist/**` or use the project's `.gitignore` and search settings. Pattern matching behavior can vary with operating-system case sensitivity. The official [Glob Patterns reference](https://code.visualstudio.com/docs/editor/glob-patterns) explains the pattern syntax and exclusions.

`files.exclude` affects Explorer visibility, while `search.exclude` affects search scope; related ignore rules can interact. Hiding a file from Explorer is not the same as deleting it. Do not alter excludes just to hide an uncomfortable search result—first understand where the file came from.

## 3. Replace one match or many

In-file Replace shows the search field and replacement field. You can replace the current match, each match in the file, or navigate among results. Workspace Replace shows pending differences so you can review changes before applying them. Use the per-file or per-match controls when you want more control than “Replace All.”

### Example: standardize a label

Search the practice folder for `default theme` and replace one known phrase with `color theme`. Check the preview and ensure you did not change an unrelated sentence. For a larger operation, commit or copy the project first, preview the affected files, apply the replacement, then inspect the diff.

Be especially careful with short strings (`id`, `name`, `in`) and common words. Whole-word matching can reduce accidental partial matches, but it does not understand a programming language's syntax. Search `id` could still match an unrelated identifier named `id`.

## 4. Regular-expression basics

A regular expression, or regex, describes a pattern. In VS Code Search, click the `.*` control before entering regex syntax. Common building blocks include:

| Pattern | Meaning |
| --- | --- |
| `.` | Any single character except line terminators in ordinary patterns |
| `\d` | A digit |
| `\w` | A word character (letters, digits, underscore, with engine-specific details) |
| `\s` | Whitespace |
| `+` | One or more of the preceding item |
| `*` | Zero or more of the preceding item |
| `?` | Optional or, after a quantifier, a lazy match |
| `^` / `$` | Start / end of a line in common search contexts |
| `\b` | Word boundary |
| `(…)` | Capture a matching group |
| `[abc]` | One character from the set |

Regex engines have differences and Search can have special multiline behavior. Begin with small patterns, test results, and read the preview before replacing.

### Example: find a five-digit postal code

```regex
\b\d{5}\b
```

This looks for a word boundary, five digits, and another boundary. It can match `12345` in a sample file. It does not prove that the number is a valid postal code for a country; it only matches the shape.

### Example: find repeated spaces

```regex
 {2,}
```

This pattern finds two or more literal spaces. It does not match tabs. To match whitespace more generally, `\s{2,}` includes whitespace characters but can cross different cases depending on search behavior. Check the matches on sample content before running a global replacement.

## 5. Capture groups and replacement

Parentheses capture parts of the match. In a replacement, `$1`, `$2`, and so on refer to capture groups in order. This lets you rearrange matched text.

### Example: reorder `Last, First`

Search with regex enabled:

```regex
\b([A-Za-z]+),\s*([A-Za-z]+)\b
```

Replace with:

```text
$2 $1
```

For the text `Lovelace, Ada`, the result is `Ada Lovelace`. This simple pattern handles alphabetic English names only. It does not correctly handle every name, punctuation, accents, or multiword surnames. A regex is a tool for a clearly bounded text transformation, not a universal parser.

VS Code also supports case-conversion modifiers in regex replacements, but they can make patterns harder to maintain. First understand capture groups and test replacements on a copy. See the official [Basic Editing search-and-replace guide](https://code.visualstudio.com/docs/editing/codebasics) for current replacement features.

## 6. Search Editor

Search results can be opened in a Search Editor, which presents results as an editor document. This is useful when the result set is long and you want to inspect it, copy it, or keep it for reference. A Search Editor is a view of matches, not necessarily a new source file. Be careful to distinguish the search results document from the actual files where changes belong.

## 7. A safe replace workflow

1. Start with a narrow search that you understand.
2. Check the first several results manually.
3. Use include/exclude patterns to reduce unrelated files.
4. For regex, toggle `.*` and test the pattern before entering replacement text.
5. Review the diff preview, paying attention to file names and context.
6. Replace a small subset first if the operation is risky.
7. Inspect the changed files and run tests or validation.
8. Use Undo or restore from version control if the result is wrong.

Before applying a repository-wide change, ensure the working tree has no unrelated edits. Otherwise, restoring a file might overwrite work you meant to keep.

## 8. Common search problems

- **No results:** check search scope, file excludes, `.gitignore`, case sensitivity, and whether the folder is open as a workspace.
- **Too many results:** add a whole-word or case-sensitive option, or narrow include patterns.
- **Regex matches the wrong amount:** test simpler pieces and use boundaries or non-greedy quantifiers intentionally.
- **Replace output is surprising:** inspect capture-group order and replacement references, then test on a copy.
- **Ignored files are missing:** search details can include or exclude ignored content; check the relevant toggles and settings.
- **Search is slow:** avoid broad generated folders such as `node_modules`, `bin`, or build caches when they are irrelevant.

## Exercises

### Exercise 1: search a folder

You want every file containing `TODO` in a project. Which VS Code view should you use?

### Exercise 2: constrain file types

How can you search across all Markdown files in nested folders?

### Exercise 3: interpret a pattern

What does `\b\d{5}\b` try to find?

### Exercise 4: reorder captures

For a string `Mori, Kai`, what replacement output does `$2 $1` produce when groups capture the two names in order?

## Exercise answers

### Answer 1

Use workspace Search (`Ctrl+Shift+F`/`Cmd+Shift+F`) and enter `TODO`.

### Answer 2

Enter `**/*.md` in the Search view's files-to-include field. The `**` allows nested directory levels.

### Answer 3

It looks for exactly five digits bounded as a separate word-like sequence. It checks a pattern, not whether the number is meaningful or valid in a domain.

### Answer 4

It produces `Kai Mori` because `$1` is the first capture and `$2` is the second; the replacement reverses them.

## Challenge: normalize a small CSV-like file

Create a text file with lines `Smith, Mina`, `Patel, Rohan`, and `Chen, Li`. Use regex Search/Replace to move the second name before the first. Restrict the operation to this one file, preview all three changes, and inspect the result. Then add a fourth line with a hyphenated name and decide whether your simple pattern handles it correctly. Do not replace it blindly if it does not.

### One possible solution

Enable regex and search:

```regex
^([A-Za-z]+),\s*([A-Za-z]+)$
```

Replace with:

```text
$2 $1
```

The three simple lines become `Mina Smith`, `Rohan Patel`, and `Li Chen`. A hyphenated or multiword name may not match this restricted alphabetic pattern. Inspect the unmatched line and adapt the pattern only if the file's name rules are known. In a real application, use a proper data format and parser rather than an oversimplified regex for personal names.

## Key takeaways

- Use file search for file names and workspace Search for text inside files.
- Include/exclude globs define scope; excluded files are not deleted.
- Regex and capture groups can transform text, but the pattern only knows the text shape you described.
- Preview multi-file replacements, preserve a clean checkpoint, and verify the final diff.

## References

- [Basic Editing: Search and Replace](https://code.visualstudio.com/docs/editing/codebasics)
- [Tips and Tricks: regular-expression search](https://code.visualstudio.com/docs/editing/getting-started/tips-and-tricks)
- [Glob Patterns](https://code.visualstudio.com/docs/editor/glob-patterns)
- [Default Keyboard Shortcuts](https://code.visualstudio.com/docs/reference/default-keybindings)
