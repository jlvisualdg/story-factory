# Stage 03: The Twist

## Inputs

| Layer | File | Purpose |
|-------|------|---------|
| 3 | `_config/voice.md` | Tone and style rules, plus HTML output specifications |
| 4 | `01_scene/output/line1.md` | The first line (from Stage 01) |
| 4 | `02_character/output/line2.md` | The second line (from Stage 02) |
| 4 | `00_input/expected.md` | The user's predicted ending |

## Process

1. Read `01_scene/output/line1.md` and `02_character/output/line2.md` to know the full story so far.
2. Read `_config/voice.md` for tone and HTML output specifications.
3. Read `00_input/expected.md` to see how the user thinks the story should end.
4. Write the third line — complete the story in a way that surprises the reader. Start with "But then..." or "But..."
5. **Render the complete story as an HTML file** with all three lines.

## Outputs

| File | Description |
|------|-------------|
| `03_twist/output/story.html` | The complete story as a styled HTML page |

## HTML Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Story</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      background: #111;
      color: #eee;
      font-family: Georgia, 'Times New Roman', serif;
      font-size: 1.5rem;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 2rem;
    }
    .story {
      max-width: 640px;
      padding: 2rem;
    }
    .line {
      margin: 1.8rem 0;
      line-height: 1.7;
    }
    .line1 { color: #4ade80; }   /* green */
    .line2 { color: #fb923c; }   /* orange */
    .line3 { color: #f87171; }   /* red */
  </style>
</head>
<body>
  <div class="story">
    <p class="line line1">[line 1 here]</p>
    <p class="line line2">[line 2 here]</p>
    <p class="line line3">[line 3 here]</p>
  </div>
</body>
</html>
```

## Example Final Output (story.html)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Story</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      background: #111;
      color: #eee;
      font-family: Georgia, 'Times New Roman', serif;
      font-size: 1.5rem;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 2rem;
    }
    .story { max-width: 640px; padding: 2rem; }
    .line { margin: 1.8rem 0; line-height: 1.7; }
    .line1 { color: #4ade80; }
    .line2 { color: #fb923c; }
    .line3 { color: #f87171; }
  </style>
</head>
<body>
  <div class="story">
    <p class="line line1">There's a neon-lit Tokyo alleyway where rain collects in potholes, reflecting the signs like broken kaleidoscopes.</p>
    <p class="line line2">And a detective stands in the doorway, turning a broken watch over in his fingers.</p>
    <p class="line line3">But then the second hand begins to move — and the alleyway flickers, the neon signs spinning backward as the watch ticks down to zero.</p>
  </div>
</body>
</html>
```