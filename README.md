# E-Kids - Backend

PHP and MySQL backend of **E-Kids**, an e-learning platform for children. It exposes simple JSON endpoints used by the [Angular front end](https://github.com/Khadraouix/E-Kids).

## Endpoints

Each endpoint is a standalone PHP script using MySQLi.

| Script | Purpose |
|---|---|
| `sign-up.php`, `sign-in.php` | Account creation and login |
| `profile.php` | User profile |
| `list_students.php` | List of students |
| `list_courses.php`, `get_courses.php` | Course catalogue |
| `take_courses.php`, `delete_courses.php` | Course management |
| `insert_mylearning.php`, `list_mylearning.php`, `delete_mylearning.php` | A student's "My learning" list |
| `connect.php` | Database connection |

## Tech stack

| Layer | Tools |
|---|---|
| Language | PHP (MySQLi) |
| Database | MySQL, database named `e-kids` |

## Getting started

1. Install a local PHP and MySQL stack such as XAMPP or WAMP.
2. Create a MySQL database named `e-kids`.
3. Copy this folder into the web root (for example `htdocs/e-kids`).
4. Start Apache and MySQL, then run the [front end](https://github.com/Khadraouix/E-Kids).

## Related repositories

| Repository | Role |
|---|---|
| [E-Kids](https://github.com/Khadraouix/E-Kids) | Angular front end (screenshots and demo there) |
| [E-Kids-Backend](https://github.com/Khadraouix/E-Kids-Backend) | PHP and MySQL backend |

## Author

**Oussama Khadraoui** - [GitHub](https://github.com/Khadraouix) · [LinkedIn](https://www.linkedin.com/in/oussama-khadraoui-6o6)
