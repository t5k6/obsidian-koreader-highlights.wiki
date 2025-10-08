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