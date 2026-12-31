---
title: "Write in Notion, Publish to GitHub Pages: The Ultimate Content Workflow (Part 1)"
date: 2025-11-07
description: "How to setup Notion sync with GitHub Pages (Part 1)"
tags: ['hugo', 'github-pages', 'github-actions', 'tutorial', 'web-development']
categories: ["Uncategorized"]
draft: false
---

![Image]()

![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e3ec090-318c-4799-b781-4a29473b2c8f/60aa9ac9-35f4-4664-aabb-818587404733/0864ca02-d51a-47cd-9b67-5280dd5ab85f.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TAO6DBBA%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T150605Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJGMEQCIHPVjiHm9u7VUHnuWhdigoz2T6E91eKxw2ONLRRCZs8oAiAn0JssA1yaxoI4NGCxMf2Eg%2FRyh57jaaxXErSjpsIlISqOBAgDEAAaDDYzNzQyMzE4MzgwNSIMSUH1HfOF2NbCL0DfKusDKHT44z3gy2xyc3wrZH42%2Fm6kPMz9jq604AifJuIbhP%2FBhwxqQMLXudzvO3zXKnz9ZAE0xSqaDbGr%2FHe7JiFZUT6K5J96%2BdQPnDPc0O8d3EaeeS3I%2FAMu3h63shjQPgeQmcbTtEMZqVNPDBMoyTlQqkhLYEnoE9VdZ23uz4B4e85VhXwgt8RjhStcrjLZbdFFwbo5eK6ZyTCe%2FGEx1Lb%2BAJC5UDm9DUKuzkoAkvekcDj7xpqtXfM5riV3nTEOftqbd39aLio6%2B5Rm3zxO%2F3m1KmngAPtF%2B%2BXALP6XWGY%2F0FiSvWUXiMt2RF7qea7j4E%2FLFIeg3f9kxItXJdvVi0hHNseQ%2FvgCEKAWnG10kN5PB6L6Dw%2Fr535%2BupmwDxUzLtkrd%2FL3quONahJeDn9pV%2FX%2FrFz%2FMg9lDtO7oTKrOlhGs1pULAYS5tEnt9oY8AJjPIdjBVYuMRyNsDeG8sac7pddxvKBy28%2BjXTC14Z5ZcwXOdLaZZa84A%2FvQ9U%2FRjk7RZlUw81D8ZrS01FpaBMFDNzonTxsR4DAp8BkvBBL6T8c5UluQ4npNJTXPhsT99tHhLHY6wzam0m4MzRNhg5KwUaKyZ%2FHwyzq79vS2mGAfGFqpfr3WwAby3ynpR8Rwll9KFs%2FDJtRx1uHpQRffbUwrNzY2QY6lwFkYkUbnP7TzaSitHPo4lMud34O7vhwP%2FmFlk5aYKgG1qUMvseIhOucMTyXtc%2FbU5k90aF5IeDhdL7RRQcT3vnKwOY4qwgNajmdIK%2B0L3Wgp7HO8QpTH%2F2hTiyu9KfIgeYgLmKFFktWAyqY33LvF24bihbriXKnEI%2F0xnTb0GbQaPJsyePLbxmgCnEJEXJ97ckUfZtkrd%2FP&X-Amz-Signature=c2c5e9f3cc19ec0df386b7a6aa6d7c343a0ff67e025796848e5a88ce92dc8e41&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ee0877e2bee2e22b&x-notion-source=api)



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
