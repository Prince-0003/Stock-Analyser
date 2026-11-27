# StockAnalyzer

StockAnalyzer is a Next.js App Router dashboard backed by a FastAPI portfolio and analytics API.

## Run locally (Windows PowerShell)

From the project root, install the Python backend dependencies and start the API:

```powershell
python -m pip install -r backend\requirements-dev.txt
$env:FRONTEND_ORIGINS = "http://localhost:3000,http://127.0.0.1:3000"
python -m uvicorn backend.main:app --reload
```

In a second terminal:

```powershell
Set-Location frontend
npm ci
$env:NEXT_PUBLIC_API_BASE_URL = "http://127.0.0.1:8000"
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Set `FRONTEND_ORIGINS` to a comma-separated list of the exact frontend origins when using a different host or port. `NEXT_PUBLIC_API_BASE_URL` configures the API URL used by the browser and must be set when building for production.

## Vercel production configuration

In the Vercel project settings, add this environment variable for Production (and Preview if those deployments should use the same backend):

```text
NEXT_PUBLIC_API_BASE_URL=https://stock-portfolio-backend-w9n8.onrender.com
```

Next.js inlines `NEXT_PUBLIC_` variables at build time, so set the value before building and redeploy after changing it. The frontend centrally falls back to this Render API in production and to `http://127.0.0.1:8000` in local development.

## Pages

- `/` — portfolio overview
- `/performance` — history filters, stock comparison, best/worst performers
- `/allocation` — holding and sector allocation
- `/risk-analysis` — volatility, covariance, correlation, and VaR
- `/eigenvalues` — NumPy eigenvalues, eigenvectors, and explained variance
- `/stock-management` — validated holding CRUD and search
- `/optimization` — long-only minimum-volatility and maximum-Sharpe candidates
- `/reports` — portfolio, performance, and risk summaries; PDF and CSV downloads

## Data and limitations

The initial TCS, INFY, and RELIANCE positions preserve the sample values from the original dashboard. Historical returns are deterministic simulated data, not live market prices. There is no broker integration or price feed. Analytics and optimization are estimates based on those sample inputs, not investment advice.

The API uses NumPy and Pandas for return, covariance, correlation, and principal-component calculations. Optimization uses a deterministic Monte Carlo search over long-only candidate weights.

Portfolio holdings are stored in SQLite at `backend\stockanalyzer.db` by default. Set `DATABASE_URL` to use a different SQLite database URL. Tables are created automatically, and the original sample holdings are inserted once for a new database. Run backend tests from the project root with `python -m pytest backend\tests`.
