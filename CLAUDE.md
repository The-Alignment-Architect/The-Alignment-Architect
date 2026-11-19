# The Alignment Architect — GitHub Profile Repo

This repo is a **GitHub profile README**: `README.md` renders on the owner's GitHub profile page.
There is no code, build, or test suite. Every change is content and presentation.

<!-- Maintainer note: keep this file under ~100 lines. Add a rule only when Claude gets something wrong twice. -->

## Layout
- `README.md`: the profile page itself (the only thing visitors see)
- `assets/`: images that `README.md` references by relative path (e.g. `assets/God_of_data.png`)

## Brand and voice
- Tagline: *"Alignment before Automation."* Persona: "God of Data (Mid Training-Montage)"
- Mission: merge timeless principles with AI and data systems to build clarity, alignment and impact
- Tone: confident, honest, purpose-driven, a little playful (emoji section headers like `## 🛠 Skills & Toolset`)
- Use **British English** spelling: prioritise, organisation, specialise, colour
- Be honest about skill level: "(learning)", "(beginner)", "foundational" stay until they're no longer true

## Content rules
- **Only list skills and tools the owner actively uses or is learning in depth.** Never pad the skills table.
- Skill icons come from `https://skillicons.dev/icons?i=<comma,separated,ids>`. Check that an icon id exists before adding it.
- Centre images and link rows with `<p align="center">` HTML. GitHub strips `style=` attributes, so size images with `width="..."`.
- Every `<img>` needs meaningful `alt` text.
- Keep the section order: header/tagline → avatar → Skills & Toolset → About Me → Current Focus → Direction of Travel → Connect With Me.
- Separate sections with `---`.

## Assets
- New images go in `assets/` and use filenames with no spaces (use `snake_case` or `kebab-case`). Spaces break relative links unless they're URL-encoded as `%20`.
- After adding an image, reference it in `README.md` with a relative path. Don't hotlink to external image hosts.
- Case matters: GitHub paths are case-sensitive (an earlier commit fixed a broken `.PNG`/`.png` mismatch).

## Workflow
- Preview rendering mentally against GitHub-flavoured Markdown: no custom CSS, no JavaScript, and only a limited set of HTML tags.
- Commit messages: short, imperative, specific to the section changed (e.g. `Refactor skills section into a table format`).
- Never commit secrets. The public email in `README.md` is intentional; don't add phone numbers or addresses.
