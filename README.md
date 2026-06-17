# Rick and Morty API Client

A custom PHP web client for browsing Rick and Morty characters, locations, and episodes using the public Rick and Morty API.

## Overview

A custom PHP web client for browsing Rick and Morty characters, locations, and episodes using the public Rick and Morty API.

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

## Project Structure

- `public_html/index.php` - front controller
- `app/Models/` - API-backed domain models
- `app/Controllers/` - request controllers
- `app/Views/` - Twig templates
- `prev0.png ... prev5.png` - portfolio screenshots

## Getting Started

Install dependencies and configure environment:

```bash
composer install
npm install
cp .env_Example .env
npm run dev
```

Serve `public_html/index.php` with a local PHP server or web server.

## Portfolio Notes

- Strong PHP portfolio project showing custom routing, templating, API consumption, and caching.
- Useful comparison point with the newer Next.js version of the same idea.

## Status

Portfolio-ready PHP API client.
