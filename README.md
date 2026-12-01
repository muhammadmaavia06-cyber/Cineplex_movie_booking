# Cineplex — Movie Ticket Booking System

A cinema booking web app in plain PHP. Customers browse movies and theatres, pick a show, book tickets and keep a watchlist; admins manage movies, shows, theatres, users and bookings from a separate panel.

## Features

**Customer side**
- Browse movies with posters, runtime, genre and details
- Search movies and view showtimes by theatre
- Book tickets and get a confirmation with a generated reference (e.g. `CPX-4F9A2C`)
- My Bookings — see your own bookings
- Watchlist — save movies for later, stored in the browser
- Submit a review on a movie
- Register, log in, log out

**Admin side**
- Dashboard overview
- Manage movies (add / edit)
- Manage shows and showtimes
- Manage theatres
- View bookings and users
- Separate admin session, admin login guarded on every page

## Tech

- PHP with `mysqli`, server-rendered pages, no framework
- MySQL database (`movie_booking_system`)
- Vanilla JavaScript for search and the watchlist
- Hand-written CSS

## Setup

1. Copy `config.example.php` to `config.php` and fill in your database credentials.
2. Create the `movie_booking_system` database with tables for movies, shows, theatres, bookings, users and reviews.
3. Serve the project with PHP, for example `php -S localhost:8000`, or put it in your web root.
4. Open `index.php` for the site and `admin/` for the admin panel.

## Structure

```
index.php            home / now showing
movie-details.php    movie page + reviews
theaters.php         theatres and showtimes
book-ticket.php      booking form
process-booking.php  booking handler
my-bookings.php      customer bookings
admin/               admin panel (movies, shows, theatres, users, bookings)
includes/            shared header, footer, helpers
config.example.php   database config template
```

## Notes

`config.php` is deliberately not committed — copy the example file and add your own credentials.
