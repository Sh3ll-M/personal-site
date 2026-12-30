---
name: publish-post
description: Use when Matthew wants to write, add, edit or publish a blog post or project page on his personal site (this repo), including adding images, choosing tags, linking a post to a project, previewing it and pushing it live.
---

# Publishing a post or project on the personal site

Next.js site. Content is Markdown in `content/posts/` and `content/projects/`.
Publishing is `git push` to `master`; Vercel deploys from there.

## 1. Gather the material

- Ask what the post is about only if it is not clear. Find the facts yourself
  first: memory files under `C:\Users\Matthew\.claude\projects\` (search by
  keyword), old session folders, the project's own repo or files.
- Look for existing images (screenshots, previews, renders) before asking
  Matthew for photos. Offer to add his photos later rather than waiting.
- Read one or two existing posts in `content/posts/` to match the voice.

## 2. Write it

File: `content/posts/<slug>.md` (slug = kebab-case, becomes `/blog/<slug>`).

```markdown
---
title: "Sentence-case title"
date: "YYYY-MM-DD"          # today
tags: ["tag-one", "tag-two"]
excerpt: "One line, first person, shown in the timeline."
---
```

Voice and style (Matthew's, not marketing copy):

- First person, plain, friendly, a bit of humour. UK spelling.
- **No em dashes** (he removed them from the site). Use commas, colons, full stops.
- `##` section headings, short paragraphs, bullet lists where they carry
  structure. A "what it is made of" / components list near the top suits
  build posts.
- He works with Claude; mentioning it lightly is fine.
- Never include private details: home network names, IP addresses, email,
  account names, finances.
- No twee sign-off line at the end; finish on what is next.

## 3. Images

Put them in `public/images/posts/<slug>/` and reference them as
`![alt text](/images/posts/<slug>/<file>)`. Always write descriptive alt text.

Images render at natural size, capped at the text column width (~700px), with
a border (`.prose-content img` in `app/globals.css`). So **resolution sets the
displayed size**:

- Photos: resize to about **1200px wide** (landscape) or **420px wide**
  (portrait, or it fills the screen), save as **webp quality ~80**. Delete the
  original jpg/png from `public/` afterwards.
- Pixel-art/screen captures: scale to an exact integer multiple with
  `Image.NEAREST` (2x usually), not 3x+, which looks massive. If the source
  is not an exact multiple, use `LANCZOS` instead, or small text breaks up.
- Pure white images glare on the dark theme. Tint white to a paper grey
  (around `#d6d4cc`) and black to a soft ink (`#222222`).

Pillow is installed (`python -c "from PIL import Image"`).

## 4. Tags and projects

- Project pages (`content/projects/<slug>.md`, same frontmatter, plus optional
  `repoUrl`, `demoUrl`) list every post sharing any of their tags. To put a post
  under a project, give it the project's tag. Prefer an existing project; hub
  projects (e.g. Electronics, Claude Mods) collect a whole theme.
- Reuse existing tags where they fit: `grep -h "^tags:" content/*/*.md`.
- **Every distinct tag needs a palette colour.** `lib/content/tags.test.ts`
  fails if site tags exceed `PALETTE.length` in `lib/tagColors.ts` (the `meta`
  tag still uses a slot). If a new tag pushes it over, add a distinct muted
  colour to `PALETTE` or reuse a tag; tell Matthew which.

## 5. Preview

- **Commit first.** Pages read their date/hash from git history
  (`lib/content/git-meta.ts`), so an uncommitted post 500s with
  "No git history found". Ask Matthew before the first commit; small follow-up
  commits on the same post are fine once he has agreed.
- Run the dev server with `preview_start` name `dev` (port 3000) and check
  `/blog/<slug>`, the project page and `/blog` (tag colours) with screenshots.
- **Never run `npm run build` while the dev server is running**: it overwrites
  `.next` and the dev pages lose their CSS. If that happens, stop and restart
  the dev server.
- `npm test` must pass. `npx tsc --noEmit` for code changes.
- `npm run build` fails locally on Windows on every `opengraph-image`
  ("TypeError: Invalid URL"). That is a known local-only issue; Vercel builds
  fine. Do not treat it as caused by the post.

## 6. Publish

- Ask before pushing. Then `git push origin master`.
- Check the deploy: poll
  `gh api repos/Sh3ll-M/personal-site/commits/<sha>/status --jq '.state'`
  every 30s until it is not `pending`, then report the result (`success` = live).
- Commit messages: `post: ...` for posts, `content: ...` for projects/pages,
  `feat: ...` for code. End with the attribution line from the system reminder.
