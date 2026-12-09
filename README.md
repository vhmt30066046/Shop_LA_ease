# LA SHOPEACE

## 1. Web Structure Summary

All project files are directly in the `LA_Shopeace/` folder. Former subfolder names prefix related files (for example, `dsa_array.py`, `logic_core_engine.py`, and `interface_customer_index.html`) to avoid filename collisions.

- `server.py`, `init_db.py`, and `errors.py`: server, database setup, and shared error type
- `data_*.py`: database, cache, catalog loading, and product records
- `dsa_*.py`: hand-written data structures and algorithms
- `logic_*.py`: shopping engine and business logic
- `interface_*.py`, `interface_*.html`, `interface_*.js`, and `interface_*.css`: API gateway and web assets
- `test_dsa.py` and `check_rules.py`: tests and rule checker
- `README.md`, `requirements.txt`, and `Procfile`: documentation, dependencies, and deployment start command

Request flow: page → API Gateway → Core Engine → module → Cache → Database.

## 2. Main Features

**Customer** (`/`): register then log in; search; filter by price range, rating, category, shop type and shop name; sort by rating or price; "You may like this" and "Best sellers"; cart and wishlist with totals and Undo; checkout with stock check and simulated payment; order tracking and cancel.

**Admin** (`/admin`, `admin` / `12345678`): add, edit, delist products; change price and stock; process the order queue; ship, deliver, cancel; verify transactions and ordered items.

**DSA modules** (each file starts with an explanation):

| Structure / algorithm | Used for | Cost |
|---|---|---|
| Array | all collections | push O(1) average |
| Hash Map | sessions, carts, cache, indexes | O(1) average |
| Stack | Undo | O(1) |
| Queue | order fulfilment | O(1) |
| Merge Sort | price and rating indexes | O(n log n) |
| Binary Search | price range | O(log n) |
| Max Heap | best sellers, ranking | O(log n) per push/pop |
| Graph | "You may like this" | bounded neighbour walk |

**Rules and assumptions**
- The no-built-in rule covers the Python backend, where all business logic lives. The JavaScript only displays results and uses normal browser APIs (including a few text methods).
- Allowed primitives: `ord`, `chr`, `isinstance`, `open`; `csv`, `sqlite3`/`psycopg2`, `http.server`, `os`, `sys`, `time`, `threading`; `hashlib` and `secrets` for password and token security.
- The dataset has no stock column: each product starts with a demo stock of 5–100.
- The dataset has no sales column: popularity = `rating_count*3 + comment_count + liked_count + 50*units sold here`.
- Shop type (first match wins): official shop → `official`; overseas place name → `overseas`; Taiwan place name → `local`; otherwise `other`.
- Prices are in the dataset currency (TWD). Items are charged at `price_min`; shipping is the highest fee per shop.
- Undo history is kept in memory and resets on restart or checkout.
- Run one server process. Before any public deployment, change the admin password and put the app behind HTTPS.

## 3. Local Setup

Needs Python 3.9+. Run every command inside `la_shopeace/`. On Windows use `python`; on macOS/Linux use `python3`.

**1. Get the data.** Download from Kaggle: <https://www.kaggle.com/datasets/rebrowser/shopee-dataset> (free for research and non-commercial use with attribution to Rebrowser). Put your `shopee_cleaned.csv` in `la_shopeace/`. If you only have the raw Kaggle CSV files, unzip them into a folder and pass that folder to `--csv`.

**2. Create the SQLite database and load the CSV**

```bash
python init_db.py --csv shopee_cleaned.csv --db shopeace.db --reset
```

`--reset` deletes all existing tables (users and orders too). Raw prices (×100000) are detected automatically; force it with `--price-divisor 1` or `--price-divisor 100000`.

**3. Start the server**

```bash
python server.py
```

Open <http://127.0.0.1:8000> (shop: click **Register** first) or <http://127.0.0.1:8000/admin>. These addresses work only on the computer running the server, and only while it is running.

**4. Tests and rule check (optional)**

```bash
python -m unittest discover -s .
python check_rules.py
```

## 4. Deploy from GitHub (Railway or another Python host)

Push the project root (the folder containing `server.py`, `requirements.txt`, and `Procfile`) to GitHub, then create a Python service from that repository.

- **Build command:** `pip install -r requirements.txt`
- **Start command:** `python server.py` (also declared in `Procfile`)
- **Environment:** The app listens on `0.0.0.0` by default and uses the `PORT` assigned by the host. Set `ADMIN_PASSWORD` to a unique, strong password before going public.
- **Database:** For persistent production data, attach a PostgreSQL database and set `DATABASE_URL` to its connection string. Railway's PostgreSQL service can provide this variable. Neon and other PostgreSQL providers work too. SQLite is suitable for local development, but most hosts use temporary filesystems, so its data may be lost on redeploy/restart unless you configure a persistent volume and set `DB_PATH` to its mounted path.

Railway can deploy the GitHub repository directly; use the build and start commands above if they are not detected automatically. After deployment, open the service URL; the shop is at `/` and the admin page is at `/admin` (username `admin`, password from `ADMIN_PASSWORD`). Do not commit database URLs, passwords, or other secrets. The app adds demo products on first startup; if you want to load the Kaggle catalog into PostgreSQL, run `init_db.py` once with `DATABASE_URL` set and the CSV available:

```powershell
$env:DATABASE_URL="postgresql://USER:PASSWORD@HOST/DBNAME?sslmode=require"
python -m pip install -r requirements.txt
python init_db.py --csv shopee_cleaned.csv
```
