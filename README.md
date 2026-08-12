# Gift Shop Manager — PySide6 Starter Kit

A ready-to-extend desktop app template built with **PySide6** and **SQLite**. Manage products, clients, and orders out of the box — use it as a base for your own retail/shop management projects instead of starting from scratch.

## Features

- Product, client, and order management (full CRUD)
- SQLite database, no server setup needed
- Dashboard with live chart (clients per day)
- PDF invoice export
- Background export via QThread (UI never freezes)
- Search & filter on tables
- Light/dark theme with QSettings (remembers last choice)
- Custom reusable widgets (KPI cards) + QSS styling
- Packaged into a single `.exe` with PyInstaller
- pytest test suite for all database logic

## Requirements

- Python 3.10+
- See `requirements.txt` for exact packages

## Installation

```bash
pip install -r requirements.txt
python main.py
```

The database file (`shop.db`) is created automatically on first run — no manual setup needed.

## Project Structure

```
my_prj/
├── main.py                # entry point
├── conftest.py            # pytest root marker
├── db/
│   ├── shop_db.py         # all database logic (add/update/delete/fetch)
│   └── ui_helper.py       # small UI helper functions
├── models/
│   ├── client_model.py    # QAbstractTableModel for clients
│   └── product_model.py   # QAbstractTableModel for products
├── ui/
│   ├── mainwindow.py       # main window shell (menu, toolbar, status bar)
│   ├── dashboard_page.py   # dashboard + chart
│   ├── products_page.py    # products list/search
│   ├── clients_page.py     # clients list/search
│   ├── order_page.py       # order creation
│   └── settings.py         # theme/settings page
├── workers/
│   └── exportworker.py    # QThread worker for CSV/PDF export
├── tests/
│   └── test_db.py         # full pytest coverage for db/shop_db.py
├── style_template.qss     # app styling
├── gift_shop.ico          # app icon
└── shop.db                # created automatically on first run
```

## How to Extend

**Add a new table:** edit `db/shop_db.py` — add a `CREATE TABLE IF NOT EXISTS` block inside `init_db()`, then add matching `add_/fetch_/update_/delete_` functions. UI code never touches SQL directly.

**Add a new page:** create a new file under `ui/`, then register it in `mainwindow.py`'s `QStackedWidget`.

**Change styling:** edit `style_template.qss`. Use `setObjectName()` on any widget you want to target with `#id` selectors.

**Change app/database name:** edit `DB_PATH` at the top of `db/shop_db.py`.

## Running Tests

```bash
pip install pytest
pytest -v
```

Tests run against a temporary database — your real `shop.db` is never touched.

## Building the .exe

```bash
pyinstaller --noconfirm --onefile --windowed --icon=gift_shop.ico --add-data "style_template.qss;." --add-data "gift_shop.ico;." main.py
```

Output appears in `dist/main.exe`. Do not bundle `shop.db` — it should be created fresh on the buyer's machine.

## License / Usage Terms

This code is sold for personal/commercial use per project purchased. Resale or redistribution of the source code itself as a competing product is not permitted. Contact the author for multi-project or team licensing.

## Support

For questions or customization requests, contact [your contact info here].
