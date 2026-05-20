# Online Food Ordering System — Zomato‑Tomato

A simple PHP/MySQL online food ordering demo app (frontend + backend).

Short description
- Web-based ordering demo built with plain PHP for learning and small demos.

Key features
- Public restaurant listing and menu browsing
- Cart, checkout and payment flow (demo handlers)
- User authentication and order history
- Review submission and a simple chatbot widget

Repository layout
- `zomato-tomato/`: main application
	- `frontend/`: UI pages, assets and components
	- `backend/`: API handlers and includes
	- `config/`: database configuration (`config.php`)
	- `database/`: SQL dump (`database.sql`)

Quick start (local)
1. Prerequisites: PHP (7.4+), MySQL/MariaDB, a local webserver (XAMPP, WAMP, or built-in PHP server).
2. Copy the repository into your webroot (e.g. `htdocs` for XAMPP) or run PHP's dev server from the repo root.
3. Create a database and import the SQL in `zomato-tomato/database/database.sql`.
4. Update database credentials in `zomato-tomato/config/config.php`.
5. Open the app in your browser at the webroot path (e.g. `/zomato-tomato/`); main entry: `zomato-tomato/index.php`.

Notes for developers
- API endpoints live in `zomato-tomato/backend/api/` (cart, payment, reviews, chatbot).
- Frontend pages are under `zomato-tomato/frontend/pages/` and shared components in `zomato-tomato/frontend/components/`.
- When testing, ensure `config.php` uses correct DB credentials and file permissions are set for image uploads.

Security & maintenance
- Do not use demo credentials in production. Sanitize inputs and enable HTTPS before deploying.

Need changes?
If you'd like I can expand the README with screenshots, environment-specific run commands, or a contribution guide.
