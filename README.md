# Movie Collection

**Live site:** https://capstone-project-movie-collection.onrender.com/  
**Built by:** Diego Gonzalez, CIS 4720

Movie Collection is a small movie catalog for keeping track of movie titles, directors, genres, release sdates, runtimes, and watch history.
**Database design**

![Movie Collection ER diagram](erd.png)

| Table | What one row is |
|---|---|
| directors | One movie director and their country |
| genres | One movie genre |
| movies | One movie, linked to one director and one genre |
| watch_history | One viewing of a movie, including date and optional rating/notes |

The `movies` table has foreign keys to `directors` and `genres`. The `watch_history` table has a foreign key to `movies`, allowing one movie to have many viewing records. The project includes a `movie_catalog` view and a `check_movie_year` trigger.

---

## About this starter

This is a small Flask web app where **you write the database and the SQL**. The Python and the web pages are already done. Every page runs one SQL file that you write:

| Page | What it shows | Your SQL file |
|---|---|---|
| Home | Numbers across the top | `queries/stats.sql` |
| Browse | Every item, as a table | `queries/list.sql` |
| Detail | One item, plus related rows | `queries/detail.sql`, `queries/detail_related.sql` |
| Search | Items matching the search words | `queries/search.sql` |
| Report | A summary with GROUP BY | `queries/report.sql` |
| Add | A form that inserts a new row | `queries/add.sql` (plus `settings.py`) |

Underneath them all are `schema.sql` (your tables) and `seed.sql` (your sample rows). The app builds a fresh SQLite database from those two files every time it starts.

It comes with a finished example, **Valley Library**, in `projects/library_example`. You will build the same set of pages for a topic you choose, in `projects/my_project`.

## The guide

Work through these in order. Each one is a numbered list of steps.

1. [Before you start](docs/01-before-you-start.md): install the tools and make your accounts
2. [Get your copy](docs/02-get-your-copy.md): copy this starter to your GitHub and open it in VS Code
3. [Run the example](docs/03-run-the-example.md): start the app and see how the pages and SQL files fit together
4. [Write your SQL](docs/04-write-your-sql.md): plan your topic, then fill in each file
5. [Save to GitHub](docs/05-save-to-github.md): commit and push your work
6. [Deploy to Render](docs/06-deploy-to-render.md): put your site on the internet for free
7. [Add it to your Capstone page](docs/07-add-to-capstone-page.md): showcase it on the class site
8. [Troubleshooting](docs/08-troubleshooting.md): fixes for the problems students hit most


## Commands you will use

Run these in the VS Code terminal, inside this folder.

| Command | What it does |
|---|---|
| `python app.py` | Starts the website at http://127.0.0.1:5000 (stop it with Ctrl + C) |
| `python check.py` | Checks your project against every requirement |
| `python try_sql.py scratch.sql` | Runs the SQL in a file and prints the result as a table |

## Requirements checklist
`python check.py` tests most of these for you.

- [x] A topic of your own, with `settings.py` filled in
- [x] At least 3 tables in third normal form, each with a primary key
- [x] At least 2 foreign keys linking the tables
- [x] At least 10 rows in every table
- [x] All seven query files written, and every page working
- [x] Search uses the `:term` placeholder (never text pasted into the SQL)
- [x] An ER diagram saved as `erd.png` and shown in this README
- [x] The Generative AI review of your ER diagram saved as `erd-ai-review.pdf`, next to `erd.png`
- [x] CIS 4720: at least one view and one trigger
- [x] Every SQL statement has a short comment above it, in your own words
- [x] The top of this README filled in
- [x] Your work pushed to GitHub, deployed on Render, and added to your Capstone page
