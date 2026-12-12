---
title: "Write in Notion, Publish to GitHub Pages: The Ultimate Content Workflow (Part 1)"
date: 2025-11-07
description: "How to setup Notion sync with GitHub Pages (Part 1)"
tags: ['hugo', 'github-pages', 'github-actions', 'tutorial', 'web-development']
categories: ["Uncategorized"]
draft: false
---

![Image]()

![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e3ec090-318c-4799-b781-4a29473b2c8f/60aa9ac9-35f4-4664-aabb-818587404733/0864ca02-d51a-47cd-9b67-5280dd5ab85f.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UAI4CHUN%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T040934Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGwaCXVzLXdlc3QtMiJHMEUCIQCVf46I%2BTQvUv0OwcthQLFNxY34KV7z%2BMoDzIfoTGiWzQIgSBaNz24wSrg%2BWt5keCqHRDYgHYjJtQI33I4h9TZwpuoq%2FwMINBAAGgw2Mzc0MjMxODM4MDUiDA8tw1Fnu9pp1FKfzyrcAzlmUYgJJBvxr%2FBc78541RvJi14%2FpJyuAPbQtF30kDYYkvcCk9MThxAiwfoOLtcGCZxXbasdJ7TknhROD6O7Q7Ef3WXC0dJMQLBZcklfgRDcojEiU9trx%2B%2FcHT2jyyMdAF4eZUVeB6ZBUot7xCrsZNl%2FxxvlOx%2B6vDSCBPzNlTI6kZ5s9MYt3Dz%2FsWryyFZGu%2FkJ9xJGg1M72wnoh8mEv9UEfMemc%2FZOMfFJicrgQLqeoZmVhoFcAHeXvoDzrbPbVStYZXWLZpnHQX3%2FGQpghCbQrrMBFX2TSCrGhjoU3DslLH8Lwmg5Bh6cJJaQ9C4k9uELLjrupN760FZv5%2B5nheeLgMEbap7jifM7W6QPt3gXrjcX%2BSFaTeJ6DECDgUrJ9TwcE8DMahfA0d6BgjH2ZR%2FiZ4RDAHVH0JTPyYoGOpvkMt0lcdw6RBMkieJ9PW6FJ5U9mxcnIraLaIDXrDsGxBQlUvg0tJP7vxXNJx8oK%2Bv3R8XGO7dC0zpVt2fceNptwIxkdCVqEcKlB1UMIg%2FhrmcQUN8wNFOgQmVs9nSqwZeRFzmV5hrLjWYDH%2FUkI9ZEwdwa%2FFuoFukoAkj8IwA7GFMvo7Vlb0jMKVkThziCLJqtUvszJAUeLRuKm0ZPMMn%2F8tgGOqUBzuM8%2FCDio32lCglMBcVJnLxo%2FckiuITSx%2BjmEBxVI%2BKnh5kL%2FDlOIA%2BN%2FI3QzSLu0pjR4N%2FNFFu4QJ90vUA1mNotwM5jHEiAUifnyNBqdub%2BcBRm3CCpf4XdR9UzdyAKdj14I0%2BfHbJaduDN8wdEtP%2BvW4c0IrMYzzffQirFe6hpYsPs0calH1UmY7YEX04Z47ULnhS7OgAdoB8T35oxkxasLJJh&X-Amz-Signature=99bb28200b3461d9e3f641c82ec537a19f315eefa980a49c96e0c1c077a6145b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d1d23aa11a572f24&x-notion-source=api)



**TL;DR**: Learn how to use Notion as your CMS for a Hugo/GitHub Pages website. Write in Notion's beautiful editor, hit publish, and watch your content automatically sync to your site. No manual exports, no copy-pasting, just pure automation magic.

### The Problem with Traditional Static Sites

I love static sites. They're fast, secure, and basically free to host. But let's be honest—writing directly in Markdown files gets old fast.

You're sitting at your desk, ready to write that brilliant blog post. You open VS Code, create a new `.md` file, manually type out the front matter, and then... you want to add an image. Time to save the file, move the image to `static/img/`, reference it correctly, check the preview, realize you got the path wrong, fix it, rinse, repeat.

And forget about writing on your phone. Good luck editing Markdown on a 6-inch screen while waiting for your coffee.

### Enter Notion: Your New Best Friend

Notion changes everything. It's got a gorgeous editor, works beautifully on mobile, handles images like a dream, and makes organizing content actually enjoyable. Plus, database views mean you can see your blog posts in a calendar, kanban board, or good old-fashioned table.

The only problem? Notion isn't a static site generator. Your Hugo site can't read Notion pages directly.

**But what if it could?**

That's exactly what we're building today.

### What You'll Build

By the end of this guide, you'll have:

- 📝 A Notion database where you write and manage all your content

- 🔄 Automatic syncing to your GitHub repository

- 🚀 New posts going live on your site within minutes

- 📱 The ability to publish from anywhere (yes, even your phone)

- 🎨 All of Hugo's power with all of Notion's convenience

The best part? Once it's set up, you literally never think about it again. Write in Notion, toggle a "Published" status, and your site updates automatically.

### Prerequisites

Before we dive in, make sure you have:

- A Hugo site deployed to GitHub Pages (check out [my previous tutorial](https://claude.ai/chat/9aaa2f5b-1611-47b6-8be7-ea9e36ff09d8#) if you need help with this)

- A Notion account (free plan works perfectly)

- Basic familiarity with GitHub Actions

- About 30 minutes to set everything up

### Part 1: Setting Up Your Notion Workspace

#### Creating Your Content Database

First, let's build the Notion database that will power your blog.

**Step 1: Create a new page in Notion**

I like to keep mine in a "Website" section of my workspace, but put it wherever makes sense for you.

**Step 2: Add a database**

Click the `/` menu and select "Table - Inline" (or full page if you prefer).

**Step 3: Set up your properties**

Here's the structure I use, refined over months of actually using this system:

**Why these specific properties?**

- **Status**: Lets you control exactly when posts go live

- **Slug**: Gives you control over URLs (crucial for SEO)

- **Description**: Hugo needs this for meta tags

- **Tags/Category**: Hugo uses these for organization

- **Featured**: Nice to have for highlighting your best work

**Pro tip**: Start simple. You can always add properties later. The only truly required ones are Name, Status, and Published Date.

#### Creating Your First Post

Let's create a test post to make sure everything works:

1. Click **"+ New"** in your database

1. Set **Name**: "Test Post from Notion"

1. Set **Status**: Published

1. Set **Published Date**: Today

1. Set **Slug**: test-post-from-notion

1. Set **Description**: "Testing my Notion integration"

1. Add a tag: "test"

Now write some content in the page body. Try different formatting:

- Headers

- **Bold** and *italic* text

- Bullet lists

- Code blocks

- Images

This will help us verify the sync handles everything correctly.

#### Database Views (Optional but Awesome)

One of Notion's superpowers is multiple views of the same data. Try adding:

**Calendar View**: See your publishing schedule

- Click "Add a view" → Calendar

- Group by Published Date

**Kanban Board**: Track post status

- Add view → Board

- Group by Status

**Gallery View**: Visual overview with featured images

- Add view → Gallery

- Customize preview

Suddenly, content management becomes actually enjoyable.

### Part 2: Creating Your Notion Integration

Now we need to give our GitHub Action permission to read from Notion.

#### Step 1: Create the Integration

1. Go to [notion.so/my-integrations](https://www.notion.so/my-integrations)

1. Click **"+ New integration"**

1. Fill out the form:

1. Click **"Submit"**

#### Step 2: Copy Your Token

You'll see a section called "Integration Token" (previously "Internal Integration Token").

Click **"Show"** and then **"Copy"**.

Your token will start with `ntn_` and look like this:

```plain text
ntn_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

```

**Important**: Treat this like a password. Don't commit it to Git, don't share it publicly, don't post it in Discord. We'll store it securely in GitHub Secrets in a moment.

#### Step 3: Give the Integration Access

This is the step everyone forgets, and it's the #1 cause of "400 Bad Request" errors.

1. Go back to your Notion database

1. Click the **"..."** menu (top right)

1. Scroll down to **"Connections"**

1. Click **"Add connections"**

1. Select "GitHub Pages Sync" (your integration)

You should see a small badge appear showing the integration is connected.

**Why is this necessary?** Notion is security-first. Even though you created the integration, it doesn't automatically have access to your pages. You have to explicitly share each database.

#### Step 4: Get Your Database ID

Open your database in full-page view and look at the URL:

```plain text
https://www.notion.so/GitHub-Sync-2a4cae697a1080aeba80d51b75251c50?pvs=94

```

The database ID is the 32-character code:

```plain text
2a4cae697a1080aeba80d51b75251c50

```
