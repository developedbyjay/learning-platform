# Learning Platform

A course builder made with SvelteKit. Teachers create a course, then fill it in from one page: title, description, image, category, price, attachments and chapters.

**Status:** in progress. The teacher side works. The student side and the course list are not built yet.

## Features

- Register, log in and log out, with every other page protected
- Create a course and edit each part in its own small form
- Upload a course image and attachments
- Add chapters and drag them into order (the order is not saved yet)
- Form validation in the browser and on the server
- Sidebar that turns into a mobile menu on small screens

## Tech stack

SvelteKit 2, Svelte 5, TypeScript, Tailwind CSS, shadcn-svelte, Superforms, Zod, PocketBase

## Run it locally

You need Node.js 20+, pnpm and [PocketBase](https://pocketbase.io/docs/) running at `http://127.0.0.1:8090`, with these collections: `users`, `courses`, `categories`, `chapters` and `attachments`.

```bash
git clone https://github.com/developedbyjay/learning-platform.git
cd learning-platform
pnpm install
pnpm dev
```

## Author

Okegbemi Joshua · [GitHub](https://github.com/developedbyjay) · [LinkedIn](https://www.linkedin.com/in/okegbemi-joshua-8225a221a/)
