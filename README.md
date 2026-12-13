# Rick and Morty API Client

A custom PHP web client for browsing Rick and Morty characters, locations, and episodes using the public Rick and Morty API.

## Overview

**The original build (PHP MVC, 2023–2024) — this project came first.** It was later rewritten from scratch as [rick-and-morty-nextjs](https://github.com/algisbernatovics/rick-and-morty-nextjs) with Next.js, TypeScript and static export; this repository is kept as the legacy reference.

This repository is kept as a record of the PHP MVC implementation: FastRoute routing, Twig templates, Symfony Cache and a hand-written API client. Comparing the two shows the move from a custom PHP structure to a typed, component-based frontend.

## Preview

<table>
  <tr>
    <td width="50%"><a href="prev0.png"><img src="prev0.png" alt="Character index with name, species, type and status filters" width="100%"></a></td>
    <td width="50%"><a href="prev3.png"><img src="prev3.png" alt="Character detail with origin, location and featured episodes" width="100%"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="prev1.png"><img src="prev1.png" alt="Episode list with air dates and character counts" width="100%"></a></td>
    <td width="50%"><a href="prev4.png"><img src="prev4.png" alt="Episode detail with the characters featured in it" width="100%"></a></td>
  </tr>
  <tr>
    <td width="50%"><a href="prev2.png"><img src="prev2.png" alt="Location list with type, dimension and resident counts" width="100%"></a></td>
    <td width="50%"><a href="prev5.png"><img src="prev5.png" alt="Location detail with its known residents" width="100%"></a></td>
  </tr>
</table>

Character and episode indexes on the left, the matching detail pages on the right.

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
