# Notes App
Personal notes app with API

## Background
A fairly basic personal web-based notes app with Markdown support and a REST API for expanded usage. I originally made it for myself, so it is a single-user app. 

## What You'll Need
- a web host
- PHP
- MySQL

## My Approach
I started with inspiration and core code from fundaofwebit.com's ["PHP Ajax CRUD with Bootstrap Modal without page reload"](https://www.fundaofwebit.com/post/php-ajax-crud-operations-without-page-reload-using-jQuery-Ajax-mySQL). I cleaned it up to better adhere to PHP and MySQL security and best practices (including note encryption), added Markdown support, and made some markup corrections for W3C validation. As the referenced article suggests, this uses Bootstrap and jQuery for modal operations. Disclaimer: I used AI tools to assist with logic suggestions and some jQuery functions, but all other coding (beyond the initial source from fundaofwebit.com) is my own.

## Installation
1. Create a database table "notes" with 5 columns:
   - id (int, auto-increment)
   - title (text, nullable)
   - note (mediumtext)
   - dt_created (datetime)
   - dt_updated (datetime)
2. Grab relevant source files.
   - Install [Parsedown](https://github.com/erusev/parsedown) for Markdown support. Note: Parsedown doesn't support task lists, which is a capability I wanted, so `index.php` contains a little custom `parseMarkdownWithTasks()` method to convert those manually.
4. To encrypt note content, generate a random key using PHP Sodium, and store it in a separate file:
   ```
   // Generate a random 256-bit key (store this securely!)
   $key = sodium_crypto_secretbox_keygen();
   // Encode for display/storage
   echo "key: " . bin2hex($key) . PHP_EOL; // hex — 64 printable chars
   ```
5. Edit `dbutil.php`
   - add mysql connection details
   - in the `decrypt_note()` and `encrypt_note()` functions, change the location to the encryption key file
6. Edit `index.php`
   - I chose to put this behind a simple PHP session/login, so hash a password and add it to line 12
   - modify `formatLocalTime()` with local timezone (notes will store in database in UTC; display will be local)

## Usage & Screenshots
CRUD operations as expected, with main list sorted by last-updated descending. Note title is optional.

![Main notes page](screenshots/1-main.jpg "Main notes page")

![Database table](screenshots/2-db.jpg "Database table")

## API
To help with content maintenance, the API provides GET, POST, and PUT methods. I put this behind htaccess for Basic Authentication, since I went through the trouble of encrypting the content in the first place. Standard REST API behavior:

GET `[url]/api/index.php/notes` to pull all notes

GET `[url]/api/index.php/notes/[id]` to pull a single note

POST `[url]/api/index.php/notes` to add a new note

PUT `[url]/api/index.php/notes/[id]` to update an existing note

![API response all](screenshots/3-api-all.jpg "API response all")

![API response single](screenshots/4-api-single.jpg "API response single")

## To-Dos
- customize note order
