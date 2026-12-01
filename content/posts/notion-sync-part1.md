---
title: "Write in Notion, Publish to GitHub Pages: The Ultimate Content Workflow (Part 1)"
date: 2025-11-07
description: "How to setup Notion sync with GitHub Pages (Part 1)"
tags: ['hugo', 'github-pages', 'github-actions', 'tutorial', 'web-development']
categories: ["Uncategorized"]
draft: false
---

![Image]()

![Image](https://prod-files-secure.s3.us-west-2.amazonaws.com/9e3ec090-318c-4799-b781-4a29473b2c8f/60aa9ac9-35f4-4664-aabb-818587404733/0864ca02-d51a-47cd-9b67-5280dd5ab85f.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666Z4RYUON%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T031156Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJGMEQCIAEp9D5WwNew6Po%2F6fr1SLsQOdskhNQbUuM2IuhZ5i%2FtAiAl1Jb%2F0XDsnk4dBvYxjBsflCrXbX8F%2FzH9HSY3t0rbkyr%2FAwgsEAAaDDYzNzQyMzE4MzgwNSIMxpBJkDYtObbG3kl0KtwDPj%2BtCM4dWaIp%2BVJ%2B1usjpp5OzKRBUnBWjFzOOELmg8AKL6Ry64x0mcKKAysH3yR5PzY%2Bnx8YVdDkgUcviuFvcc%2Bzz5lvpmf0ZkxmDC8fhjjsksAsvX33PnTb2%2BfPC2tzCAhNCAhUykKoFxn0uvx6pa6o2mAtBRZvKW311xnAQmClBUphsBwA6Z2LyFkSkA6%2FhHF5vxncaUjm5Zy7ibxOwJKfBLzBgf6I%2FrQJd%2F%2FnnfSzCUOyXXuJUMVoEOqY0xErEWX0yeKtiLpYBOOXJHEHrS0jXKtMgGDbvq37zbDIO1C0FavqsUrbH%2BPGcLss56NqU%2BxSfqclDDAwTtYkUj%2F3ORry%2Bmf86oNtwIDkaiVVcxCUmc1rcByxIWP6agDlu4p6i59lv6tpilK1wqY4a3W2%2FBoFSz2Oc2UcxHKaktt%2FyXFOSkE%2Bvxo8dZEDeStXvMIcvdKWusKGeNt05zt0r%2F8%2F5u63pkJs2UtVi3ZM5%2BCxsa4KVAP3QZ%2Btqg6QWmh0HCtkFI4o9Y9J6JNv%2FpkXU4D8GEtRdPM3kvgc1iOI%2FB920FdcF6wIM3X%2BP5xNsHX5WHPK8fOElDwr6Aak4gRuQ0GxKzBrTWg968v4z5NSzHPAJBxTiGdHH7FDu6sj54kw4%2B%2B42AY6pgEsxTI2wGSn9SbUyB6SPGWULLXpcuBrOzjCzSmxtIkSggq30D1KRW5vX5HeDV40Dfc4IciONL0AHJH03wdbdjuYjs9E4z%2FH8UqssHylHQLdvwDpr%2BKVbOm10SSBKhOdyxgedta6qua16LJtnaC5kLwj4DGUqctO8rrMnWKG2NQ3JhmQKJdQ4vHBZ8cTuLQAbZR7yXMWNp2IG%2Fx1FeRo2b84zs47svgY&X-Amz-Signature=ad5b505e7b7c5c4afa2a5e1bdb419c54940cdbdcb3453eb79658f22e4aa34ff3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)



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
