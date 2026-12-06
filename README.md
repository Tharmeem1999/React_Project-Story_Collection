# StoryTime — Story Collection

A bilingual story-reading web app for exploring familiar tales in English and Spanish. Browse the collection, choose a language, and open a story to read its full text. Story records are stored in Supabase and loaded by the app as needed.

## Features

- Browse a collection of five classic stories.
- Switch between English and Spanish; the selected language controls the story list and story content.
- Open each story on its own route.
- Responsive interface built with Tailwind CSS, with loading and not-found states.

## Tech stack

- React 19 and React Router
- Vite
- Tailwind CSS
- Supabase JavaScript client
- lucide-react icons

## Getting started

### Prerequisites

- Node.js and npm
- A Supabase project with the `stories` table and story records configured (see [Supabase setup](#supabase-setup))

### Install and run

1. Clone the repository and change into the project directory.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root and add your Supabase project URL and public client key:

   ```dotenv
   VITE_SUPABASE_URL=https://<your-project-ref>.supabase.co
   VITE_SUPABASE_ANON_KEY=<your-supabase-publishable-or-anon-key>
   ```

   Replace the placeholders with the values from your Supabase project. Vite exposes `VITE_` variables to browser code, so use only a publishable/anon key here—never a Supabase `service_role` secret.

4. Start the development server:

   ```bash
   npm run dev
   ```

   Open the local URL printed by Vite in your browser.

## Supabase setup

The SQL scripts in [`src/sql/`](src/sql/) initialize and populate the Supabase `stories` table. Run them in the Supabase SQL Editor in this order:

1. Run [`src/sql/create_table/stories.sql`](src/sql/create_table/stories.sql). It creates the `stories` table and inserts the initial English and Spanish rows for all five stories.
2. Run each script in [`src/sql/story_content/`](src/sql/story_content/). These scripts update the corresponding rows with the full story text in both languages:
   - `goldilocks-three-bears.sql`
   - `jack-beanstalk.sql`
   - `little-red-riding-hood.sql`
   - `three-little-pigs.sql`
   - `tortoise-hare.sql`

The table has an auto-generated `id` plus `slug`, `language`, `title`, `author`, and `content` columns. The `(slug, language)` pair is unique, allowing one row per story in each language.

The client queries the table from the browser using the configured public key. Configure Supabase API access and Row Level Security policies to allow the app's intended read access; do not expose privileged keys in the frontend.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Create a production build in `dist/`. |
| `npm run preview` | Preview the production build locally. |
| `npm run lint` | Run ESLint across the project. |

## Routes

| Path | Page |
| --- | --- |
| `/` | Story collection |
| `/story/:slug` | Story detail |
| Any unmatched path | Not-found page |

## Project structure

```text
src/
├── components/       # Header, footer, story cards, language toggle, loading screen
├── context/          # Language state and English/Spanish interface translations
├── pages/            # Story list, story detail, and not-found pages
├── services/         # Supabase client
└── sql/
    ├── create_table/ # Stories table schema and initial rows
    └── story_content/# Full story text updates
```

## Screenshots

<img width="1297" height="841" alt="img1" src="https://github.com/user-attachments/assets/3aa59fd2-1ed7-470d-abdd-ea2415942293" />
<img width="1300" height="812" alt="img2" src="https://github.com/user-attachments/assets/85912f1b-374d-4e42-a880-819c3ea233e5" />
<img width="1295" height="893" alt="img3" src="https://github.com/user-attachments/assets/27619759-ed06-40fa-b266-657984449d81" />
<img width="1297" height="961" alt="img4" src="https://github.com/user-attachments/assets/0d57c4b3-43b1-44f3-af59-0824daf7ef0d" />
<img width="1300" height="958" alt="img5" src="https://github.com/user-attachments/assets/3bfb4f90-ad9d-4b52-a7b1-3fd0e8e8005d" />

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

Created as a React bilingual story-reading web app project for practice, experimentation, and portfolio-style showcasing.