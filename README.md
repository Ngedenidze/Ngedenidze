# Nika Gedenidze

Founding engineer and Product lead at [Wox](https://wox.ge). I built the software restaurants in Tbilisi use to take orders, run the kitchen, track stock and buy from suppliers.

In production across 8 venues processing 200+ orders/day (12,000+ closed orders since July). Recent performance audit cut median PIN login from 1,681 ms to 204 ms and p90 kitchen send from 1,166 ms to 617 ms.

Architecture case study, since the Wox repos are private: [Wox: Production POS & AI Architecture](https://ngedenidze.github.io/work/wox-architecture/)

- **POS**: the till and kitchen screens, built in Electron with a local SQLite copy, so a venue keeps selling when the internet drops.
- **Backend**: a multi-tenant .NET 8 and PostgreSQL API, with live order updates over SignalR and background jobs in Hangfire.
- **Web and phone apps**: React and Expo apps where owners count stock, order from suppliers, cost recipes and read reports.
- **AI assistant**: answers owners' questions from live sales/stock and prepares changes behind human confirmation, with server-enforced tenant/role boundaries and nightly automated grading. Cut median time-to-first-token from 4.4 s to 2.5 s (Web: 7.5 s to 2.9 s) across a 196-question benchmark.
- **rs.ge**: supplier waybills from Georgia's revenue service go straight into stock.

Before Wox I did machine learning research on large-scale training efficiency.

TypeScript · React · React Native · Electron · PostgreSQL · Python · C# / .NET
