# Books Script

An early plain **PHP/MySQL** books application (2017): add books and list them, with a Bootstrap interface. This is the original version later rebuilt with login as `booksScriptWithLogin`.

## What's included

- **Home page** — `home.php` with a Bootstrap navbar linking the app sections.
- **Add a book** — `add_new.php` form that inserts a new book into MySQL.
- **Show all books** — `show_all.php` lists the stored books.
- **Database** — MySQL schema in `books_script.sql` (a phpMyAdmin XML export, `books_script.xml`, is also included).
- **Connection** — database settings in `connect.php`; edit with your own values and never commit real credentials.
- **Assets** — Bootstrap CSS/JS and fonts under `css/`, `js/`, and `fonts/`.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP |
| Frontend | HTML, Bootstrap, JavaScript |
| Database | MySQL (`books_script.sql`) |

## Getting started

### Requirements

- PHP with MySQL support
- MySQL
- A web server (Apache/XAMPP or PHP's built-in server)

### Installation

```bash
git clone https://github.com/mohamedelfert/Books_Script.git
cd Books_Script
```

1. Create a MySQL database and import `books_script.sql`.
2. Set your database credentials in `connect.php`.
3. Serve the project root:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000/home.php`.
