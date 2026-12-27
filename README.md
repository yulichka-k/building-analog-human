# Building Analog Human

Julia and Shane make [Analog Human](https://analog-human.com). They write about making room for an analog life when you work in a digital one. They also [get people together in Kansas City](https://analog-human.com/gatherings) to make things with their hands.

## Learning by doing

Julia uses AI in her day-to-day work. Building Analog Human gives her a chance to experiment with Claude and Codex on a personal project.

This README is one of those experiments. Codex used the project files to draft this page and make the type and color sample below. The site’s source code stays private.

## The design system

Julia spent a lot of time refining the Analog Human logo and the design system around it. Getting the lavender and neon yellow just right against the warm off-white background was especially important to her. So was deciding exactly where the handwriting belonged.

![The Analog Human wordmark and type samples above four swatches. Paper #FBF8EE, olive ink #27300F, lavender #9A8AC4 and highlighter yellow #EAFF00.](type-and-color.png)

In the logo, *human* sits just beneath the wide olive capitals of **ANALOG**, like a signature in lavender ink. A thin line loops once underneath.

The rule for **Sacramento**, the handwriting, is that it has to do a job. Beyond the logo, it shows up in small notes in the margin, pointing out what’s *new* and what’s *next up*.

**Archivo** does most of the work. On Analog Human, it’s stretched wide for headlines and set at its regular width for stories. **IBM Plex Mono** keeps the dates and labels easy to scan.

On the [homepage](https://analog-human.com), the last three words of “The best parts of life have no interface” type themselves out beside a blinking neon yellow cursor. The timing is set letter by letter. Hover over a button and the same yellow appears behind the words like a swipe of highlighter.

## The stack

Julia almost never opens the web dashboards for the services that run Analog Human.

For this GitHub repo, the interface was a conversation. Julia asked Codex to create a separate repository with just the README and the design graphic. Codex set it up from the command line. Even this paragraph came out of the same chat.

| Task | Tools |
| --- | --- |
| Working with AI | Claude and Codex |
| Building the site | Next.js, React and TypeScript |
| Styling the pages | Tailwind CSS and custom CSS |
| Writing stories | Markdown |
| Tracking changes | Git and GitHub |
| Hosting the site | Vercel |
| Managing newsletter signups | Kit |
| Collecting feedback | Neon Postgres for storage and Resend for email notifications |
| Testing | Vitest |

## One story, one file

Each [story](https://analog-human.com/notes) lives in a single Markdown file alongside its title, date and description. At publication, the site builds the article, updates the index and makes a preview image for sharing the link. The two newest stories get a spot on the homepage.
