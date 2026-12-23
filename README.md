# Nika Gedenidze

Founding engineer and Product lead at [Wox](https://wox.ge). With one other engineer, I built the software restaurants in Tbilisi use to take orders, run the kitchen, track stock and buy from suppliers.

In production across 8 venues processing 200+ orders/day (12,000+ closed orders since July). Recent performance audit cut median PIN login from 1,681 ms to 204 ms and p90 kitchen send from 1,166 ms to 617 ms.

Architecture case study, since the Wox repos are private: [Wox: Production POS & AI Architecture](https://ngedenidze.github.io/work/wox-architecture/)

- **Offline-first POS** (Electron, React, SQLite): co-built a till that keeps taking orders through internet outages. A durable local queue and idempotency keys stop duplicate orders and payments on replay. Tested with a custom fault simulator that drops connections, delays replies and loses responses after the server has saved the write.
- **Backend performance** (.NET 8, PostgreSQL): cut median kitchen send 40% (540 ms to 325 ms) by batching stock writes, from 116 database commands to 7 for a 12-ingredient sale, and moving them to a background queue.
- **Concurrency and costing**: row-level locks stop two tills from overwriting the same check. The inventory engine records both FIFO and weighted-average cost for every stock movement.
- **AI assistant**: one assistant with 155 tools across web, phone and till. It answers from live sales and stock, and prepares changes that a person must confirm, with the same permissions as the matching screen. Tested on about 1,900 questions before release, and graded nightly since. Cut median time-to-first-token 43% (4.4 s to 2.5 s; web 7.5 s to 2.9 s) and model cost 25% on a ~200-question benchmark.
- **Government integration** (rs.ge): co-built the import of 17,500+ supplier waybills (48,000+ line items) from Georgia's revenue service, with product matching, VAT and reversals for cancelled deliveries.

Before Wox I did machine learning research on large-scale training efficiency.

TypeScript · React · React Native · Electron · PostgreSQL · Python · C# / .NET
