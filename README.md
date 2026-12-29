# Melat Dereje portfolio

A portfolio website for Melat Dereje, architect and UI designer.

**Live site:** https://melatdereje.vercel.app

## Features

- About, tools, projects and services sections
- Light and dark themes
- Contact form that sends email

## Built with

Next.js, React, TypeScript, Tailwind CSS, Nodemailer

## Getting started

You need Node.js 18.18 or later. The contact form uses Gmail. Set these variables in `.env.local`:

| Variable | What it is for |
| --- | --- |
| `GMAIL_USER` | Gmail address that sends the messages |
| `GMAIL_APP_PASSWORD` | Gmail app password for that address |

```bash
git clone https://github.com/zeruhabesha/melatdereje.git
cd melatdereje
npm install
npm run dev
```

Then open http://localhost:3000.

## Project structure

| Path | Contents |
| --- | --- |
| `app/` | Page, layout and server actions |
| `components/` | Page sections |
