# STRANDED skill and visual references

Upload this folder's contents to a **public GitHub repository**. Keep `SKILL.md` at the repository root and keep the six JPG files inside the `references/` folder. Do not upload only the ZIP to GitHub; GitHub will store it as an archive rather than expanding the files.

Suggested repository layout:

```text
STRANDED-SKILL/
├── SKILL.md
├── README.md
└── references/
    ├── 01-shipwreck-beach.jpg
    ├── 02-tropical-jungle.jpg
    ├── 03-waterfall-lagoon.jpg
    ├── 04-abandoned-research-station.jpg
    ├── 05-coastal-cliffs.jpg
    └── 06-campsite-sunset.jpg
```

In your prompt, give Sonnet the public repository URL and explicitly instruct it to read `SKILL.md` and open all six image files in `references/` before writing code. If it cannot access an image, it must say so instead of pretending.
