# Northstar Finance — Bank AI frontend

A responsive vanilla HTML/CSS/JavaScript finance dashboard. The visual style uses an editorial banking palette (forest green, warm white, neutral grey) with no purple and no gradients.

## Files
- `index.html` — dashboard structure and pages
- `css/styles.css` — responsive styling
- `js/app.js` — interactions, demo data, charts, local storage and optional Spring Boot API calls

## Run the frontend
1. Extract the ZIP.
2. Open the extracted folder in VS Code.
3. Run `index.html` with the VS Code Live Server extension, or use:
   - Python: `python -m http.server 5500`
   - Then open `http://localhost:5500`
4. Without a backend, the site runs in demo mode and stores edits in browser local storage.

## Spring Boot connection
The frontend expects a REST API at `http://localhost:8080/api` by default. Change `API_BASE` at the top of `js/app.js` if your backend uses another host or port.

Expected endpoints:
- `GET /api/transactions` → JSON array
- `POST /api/transactions` → created transaction JSON
- `PUT /api/transactions/{id}` → updated transaction JSON (or 204)
- `DELETE /api/transactions/{id}` → 204

Transaction JSON fields expected: `id`, `name`, `amount`, `type` (`income` or `expense`), `category`, `date` (`YYYY-MM-DD`), `method`, `note`.

The app first tries `GET /api/transactions`. If the backend is unavailable, it falls back to local demo data. When the backend is available, create/edit/delete actions use the endpoints above. If your existing Spring Boot controller uses different routes or field names, update `API_BASE` and the `api()` / `normalizeTransaction()` functions in `js/app.js` to match it.

## Important limitations
- This is the frontend package only. It does not contain or modify your existing Java Spring Boot source.
- The AI/insights area is transparent rule-based analysis of the displayed transactions, not a trained machine-learning model or an LLM.
- Demo authentication and real bank connectivity are intentionally not simulated.
- For local API requests from a separate Live Server port, configure Spring Boot CORS to allow `http://localhost:5500` (or serve these files from Spring Boot's `src/main/resources/static/` folder to use same-origin requests).

## Suggested Spring Boot CORS configuration
Allow the frontend origin during local development, or serve the static files from Spring Boot. Do not enable broad CORS origins in a production deployment.
