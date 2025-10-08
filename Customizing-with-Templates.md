# Customizing with Templates

The KOReader Highlights Importer features a powerful, yet simple, templating engine that gives you full control over how your highlights and notes are formatted within Obsidian. This guide will walk you through everything from using built-in templates to creating your own.

## What is a Template?

A template is a blueprint that defines the structure and appearance of each individual highlight imported into your notes. It controls:
-   Which pieces of information (like the highlight text, page number, chapter, and your personal notes) are included.
-   The order and layout of that information.
-   The Markdown formatting applied (e.g., blockquotes, headings, lists).

By editing the template, you can transform your imported highlights from a simple list into richly formatted callouts, academic-style citations, or anything in between.

---

## Getting Started: Using Built-in Templates

The plugin comes with several pre-made templates to get you started.

1.  Go to the plugin settings (`Settings` -> `Community Plugins` -> `KOReader Importer`).
2.  Under the **Formatting** section, find the **Templates** settings.
3.  Make sure **"Use a custom template"** is **toggled off**.
4.  Use the **"Select a built-in template"** dropdown to choose a style.

The available built-in templates include:
-   **Default**: A clean, balanced layout suitable for most users.
-   **Compact**: A minimal style that uses less vertical space.
-   **Academic**: Formats highlights as blockquotes with page numbers, ideal for citations.
-   **Colorer Callout**: Uses Obsidian callouts (e.g., `> [!NOTE]`) styled by the highlight's color.
-   **Power User**: A dense, feature-rich template showing all available data.

---

## Creating Your Own Custom Template

For ultimate control, you can create your own template file.

**Step 1: Enable Custom Templates**
In the plugin settings, toggle **"Use a custom template"** to **on**.

**Step 2: Set Your Template Directory**
Specify a folder in your vault where you will store your template files. A good choice is `KOReader/Templates`.

> **💡 Tip:** Use the **"Ensure Templates"** button to automatically create this folder and copy all the built-in templates into it. This is the best way to start, as you can then modify an existing template.

**Step 3: Create or Modify a Template File**
Create a new Markdown file (e.g., `My Custom Template.md`) inside your template directory. You can start from scratch or copy the content from one of the built-in templates.

**Step 4: Select Your Template**
Use the **"Select your custom template"** dropdown in the settings to choose the file you just created.

Your next import will now use your custom template!

---

## Template Syntax: The Basics

Templates are plain text mixed with special placeholders called **variables** and **conditional blocks**.

-   **Variables `{{variable}}`**: These are placeholders that will be replaced with actual data from your highlight. For example, `{{highlight}}` becomes the text you highlighted.
-   **Conditional Blocks `{{#if variable}}...{{/if}}`**: These blocks will only appear in the final output *if* the specified variable exists and is not empty. This is perfect for things like notes, which don't exist for every highlight.

### A Simple Example

Here is the essence of the **Default** built-in template:

```markdown
> {{highlight}}
>
> p. {{pageno}}{{#if chapter}} in *{{chapter}}*{{/if}}

{{#if note}}
> [!NOTE] Note
> {{note | quote}}
{{/if}}
```

**Let's break it down:**
-   `> {{highlight}}`: Puts the highlighted text inside a Markdown blockquote.
-   `p. {{pageno}}`: Adds the page number.
-   `{{#if chapter}} in *{{chapter}}*{{/if}}`: **If** a chapter exists, it adds ` in *Chapter Name*`.
-   `{{#if note}}...{{/if}}`: The entire "Note" section will only be rendered **if** you wrote a note for that highlight.
-   `{{note | quote}}`: Takes your note text and applies the `quote` filter, which prefixes every line with `> ` to keep it inside the callout.

---

## Reference Guide

### Available Variables `{{variable}}`

You can use the following variables in your template.

#### Highlight Content
| Variable | Description |
|---|---|
| `{{highlight}}` | The highlighted text, formatted with HTML `<mark>` tags for color. Best for live preview. |
| `{{highlightPlain}}` | The raw text of the highlight without any styling. Best for processing or simple display. |
| `{{note}}` | The personal note you added to the highlight. |
| `{{notes}}` | An array of note strings (for advanced use). `{{note}}` is usually what you want. |

#### Annotation Metadata
| Variable | Description |
|---|---|
| `{{pageno}}` | The page number of the highlight. |
| `{{chapter}}` | The name of the chapter the highlight is in. |
| `{{date}}` | The date the highlight was created, in a stable format (e.g., "May 23, 2024"). |
| `{{localeDate}}`| The date formatted according to your system's locale settings. |
| `{{dailyNoteLink}}`| A link to a daily note in the format `[[YYYY-MM-DD]]`. |
| `{{isFirstInChapter}}`| A special variable that is `true` only for the first highlight of a new chapter, useful for adding headings. |

#### Color & Style
| Variable | Description |
|---|---|
| `{{color}}` | The normalized color name (e.g., "yellow", "blue", "green"). |
| `{{callout}}` | An alias for `{{color}}`. Useful for `[!{{callout}}]` syntax. |
| `{{drawer}}` | The KOReader draw style (e.g., "lighten", "underscore", "strikeout"). |
| `{{khlBg}}` | The CSS variable for the highlight's background color (e.g., `var(--khl-yellow)`). |
| `{{khlFg}}` | The CSS variable for the accessible foreground (text) color for the highlight. |

### Conditional Blocks `{{#if variable}}`

Use a conditional block to only show content when a variable has a value. This is essential for optional data like `note` or `chapter`.

**Syntax:** `{{#if variableName}} ... content to show ... {{/if}}`

**Example:**
This ensures the `Note:` label and blockquote only appear if you actually wrote a note.

```markdown
{{#if note}}
Note:
> {{note}}
{{/if}}
```

### Filters `{{variable | filter}}`

Filters let you modify the content of a variable before it's displayed. Chain multiple filters using the `|` pipe character.

**Syntax:** `{{variable | filter1 | filter2:argument}}`

**Available Filters:**
| Filter | Description | Example |
|---|---|---|
| `quote` | Prefixes each line of the text with `> ` for blockquotes. | `{{note | quote}}` |
| `stripHTML` | Removes any HTML tags from the text. | `{{highlight | stripHTML}}` |
| `br2nl` | Converts HTML `<br>` tags into actual newlines. | `{{highlightPlain | br2nl}}` |
| `truncate:N` | Shortens the text to `N` characters, adding an ellipsis `…` if truncated. | `{{highlightPlain | truncate:100}}` |
| `lower` | Converts the text to lowercase. | `{{authors | lower}}` |
| `upper` | Converts the text to uppercase. | `{{title | upper}}` |

---

## Putting It All Together: A Power-User Example

Let's create a template that adds a heading for each new chapter and uses callouts for notes.

**Template Code:**
```markdown
{{#if isFirstInChapter}}
### {{chapter}}
{{/if}}

> {{highlight}}
> — p. {{pageno}}

{{#if note}}
> [!NOTE] My thoughts on this highlight
> {{note | quote}}
{{/if}}
```

**How it works:**
1.  `{{#if isFirstInChapter}}`: If this is the first highlight in a chapter, it prints a Level 3 Markdown heading with the chapter name.
2.  `> {{highlight}}`: The highlight text is blockquoted.
3.  `> — p. {{pageno}}`: A citation-style line is added with the page number.
4.  `{{#if note}}`: The note callout is only added if a note exists.
5.  `{{note | quote}}`: The `quote` filter correctly formats the note to appear inside the callout block.