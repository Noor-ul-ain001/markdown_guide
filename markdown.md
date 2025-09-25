📘 Complete Markdown Guide

Markdown is a lightweight markup language created by **John Gruber (2004)** that makes writing clean, structured, and professional. It’s widely used for documentation, GitHub READMEs, notes, blogs, and even presentations.

This guide covers **Basic Syntax, Extended Syntax, and Pro Hacks** with examples + rendered output.


## 📑 Table of Contents

1. [Basic Syntax](#basic-syntax)

   * Headings
   * Paragraphs & Line Breaks
   * Emphasis (Bold, Italic, Strikethrough)
   * Lists (Ordered, Unordered)
   * Blockquotes
   * Code (Inline & Blocks)
   * Links & Images
   * Horizontal Rules

2. [Extended Syntax](#extended-syntax)

   * Tables
   * Fenced Code Blocks & Syntax Highlighting
   * Footnotes
   * Heading IDs & Anchor Links
   * Definition Lists
   * Task Lists (Checklists)
   * Emoji
   * Highlight
   * Subscript & Superscript
   * Automatic URL Linking

3. [Tips & Hacks](#tips--hacks)

   * Underline
   * Indent Paragraphs
   * Center Text
   * Colored Text
   * Hidden Comments
   * Admonitions (Notes, Tips, Warnings)
   * Image Size
   * Image Captions
   * Open Links in New Tabs
   * Symbols & HTML Entities
   * Advanced Table Formatting
   * Table of Contents (TOC)
   * Embedding Videos

---

## 🔹 Basic Syntax

### 1. Headings

```md
# H1  
## H2  
### H3  
```

---

### 2. Paragraphs & Line Breaks

* Separate paragraphs with a blank line.
* Add **two spaces** at end of line for a line break.

---

### 3. Emphasis

```md
*italic* → italic  
**bold** → bold  
~~strike~~ → ~strike~  
***bold italic*** → bold italic  
```

---

### 4. Lists

**Ordered List**

```md
1. First  
2. Second  
3. Third  
```

**Unordered List**

```md
- Item  
- Item  
- Item  
```

---

### 5. Blockquotes

```md
> This is a quote.  
```

---

### 6. Code

Inline → `` `code` ``

Block →

````
```
console.log("Hello Markdown");
```
````

---

### 7. Links & Images

```md
[OpenAI](https://openai.com)  

![Alt text](image.png)  
```

---

### 8. Horizontal Rules

```md
---
```

---

## 🔹 Extended Syntax

### 1. Tables

```md
| Syntax | Description |
|--------|-------------|
| Header | Title       |
| Cell   | Content     |
```

---

### 2. Fenced Code Blocks + Syntax Highlighting

````
```python
print("Hello, Markdown!")
```
````

---

### 3. Footnotes

```md
Here’s a fact.[^1]  
[^1]: This is the footnote text.  
```

---

### 4. Heading IDs & Anchor Links

```md
### My Heading {#custom-id}  
[Jump here](#custom-id)  
```

---

### 5. Definition Lists

```md
Term  
: Definition  
```

---

### 6. Task Lists

```md
- [x] Done  
- [ ] To Do  
```

---

### 7. Emoji

```md
:tada: :fire: :bulb:  
```

---

### 8. Highlight

```md
==Important==  
```

---

### 9. Subscript & Superscript

```md
H~2~O → H₂  
X^2^ → X²  
```

---

### 10. Automatic Links

```md
http://example.com  
```

---

## 🔹 Tips & Hacks

### 1. Underline

```html
<ins>This text is underlined</ins>
```

---

### 2. Indent Paragraphs

```html
&nbsp;&nbsp;&nbsp;&nbsp;Indented text
```

---

### 3. Center Text

```html
<p style="text-align:center">Centered text</p>
```

---

### 4. Colored Text

```html
<font color="red">Red text</font>  
<p style="color:blue">Blue text</p>
```

---

### 5. Hidden Comments

```md
[This is a hidden comment]: #
```

---

### 6. Admonitions

```md
> :warning: **Warning:** Don’t push the red button  
> :memo: **Note:** Sunrises are beautiful  
> :bulb: **Tip:** Stay curious!  
```

---

### 7. Image Size

```html
<img src="image.png" width="200" height="100">
```

---

### 8. Image Captions

```html
<figure>
  <img src="image.jpg" alt="Example">
  <figcaption>This is a caption.</figcaption>
</figure>
```

---

### 9. Open Links in New Tab

```html
<a href="https://example.com" target="_blank">Click Me</a>
```

---

### 10. Symbols & HTML Entities

```html
&copy; → ©  
&reg; → ®  
&trade; → ™  
&pi; → π  
```

---

### 11. Advanced Tables

**Line Breaks**

```md
| Syntax | Description |
|--------|-------------|
| Cell   | First line <br> Second line |
```

**Lists**

```html
| Feature | Details |
|---------|---------|
| Items   | <ul><li>One</li><li>Two</li></ul> |
```

---

### 12. Table of Contents

```md
#### TOC
- [Underline](#underline)  
- [Center](#center)  
- [Color](#color)  
```

---

### 13. Videos (YouTube)

```md
[![Video](https://img.youtube.com/vi/VIDEO-ID/0.jpg)](https://youtube.com/watch?v=VIDEO-ID)
```

---

# 🎯 Final Thoughts

✅ **Basic syntax** covers 80% of needs.
✅ **Extended syntax** gives structure (tables, checklists, footnotes).
✅ **Hacks** push Markdown further with HTML & CSS.
