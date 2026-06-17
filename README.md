# Rick and Morty API Client

A custom PHP web client for browsing Rick and Morty characters, locations, and episodes using the public Rick and Morty API.

## Overview

This is the earlier PHP implementation of the Rick and Morty explorer idea. It is useful beside the newer [Rick and Morty Next.js](https://github.com/algisbernatovics/rick-and-morty-nextjs) version because it shows growth from custom PHP MVC structure to a typed modern frontend.

## Preview

Screenshots are included as `prev0.png` through `prev5.png`.

## Features

- Fetches characters, episodes, and locations from the Rick and Morty API.
- Uses FastRoute for routing and Twig for templates.
- Includes caching support through Symfony Cache.
- Uses Tailwind CSS assets for styling.
- Includes multiple preview screenshots.

## Tech Stack

- PHP
- Composer
- Guzzle
- FastRoute
- Twig
- Symfony Cache
- Tailwind CSS
- Rick and Morty API

## Run

```bash
composer install
npm install
cp .env_Example .env
npm run dev
```

Serve `public_html/index.php` with a local PHP server or web server.

## Project Structure

- `public_html/index.php` - front controller
- `app/Models/` - API-backed domain models
- `app/Controllers/` - request controllers
- `app/Views/` - Twig templates
- `prev0.png ... prev5.png` - screenshots

## License

MIT License. See [LICENSE](./LICENSE).
