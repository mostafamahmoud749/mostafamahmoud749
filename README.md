# Hi, I'm Mostafa Mahmoud

Backend developer based in Damietta, Egypt, building reliable APIs with **Node.js, TypeScript, NestJS, Express, and PostgreSQL**. I focus on transactional integrity, concurrency safety, relational data modeling, and automated testing.

[Portfolio](https://portfolio-green-coral.vercel.app/) · [Upwork](https://www.upwork.com/freelancers/~0115d85b733f2975d5)  · [LinkedIn](https://www.linkedin.com/in/mostafa-mahmoud-a54a9644a) · [Email](Mostafa.Mahmoud13357@gmail.com) 

## Featured Backend Projects

### [EventFlow](https://github.com/mostafamahmoud749/eventFlow) *(In Active Development)*
Event ticketing and seat-reservation platform with a **NestJS, TypeScript, PostgreSQL, Prisma, and Zod** backend.
- **Concurrency & deadlock safety:** Pessimistic row-level locking (`SELECT ... FOR UPDATE` on sorted seat IDs), `FOR SHARE` event locks, and PostgreSQL transaction advisory locks for per-user seat caps.
- **Idempotent mutations:** Transactional `Idempotency-Key` engine with canonical SHA-256 request hashing (`422` on payload mismatch) and fenced lease takeover for crash recovery.
- **Database & auth hardening:** SQL `CHECK` constraints for financial and seat-ownership invariants, JWT with atomic SHA-256 refresh token rotation, login timing-leak mitigation (dummy bcrypt compare to prevent email enumeration), and RBAC.
- **Current status:** Auth, event discovery, seat maps, and organizer management are wired to the NestJS API locally; holds/checkout integration, Redis + BullMQ delayed hold expiry, Socket.IO updates, real-DB concurrency tests, and backend deployment are next.

### [Zamazon](https://github.com/mostafamahmoud749/Zamazon)
Full-stack e-commerce platform powered by an **Express, TypeScript, PostgreSQL, and Prisma** API ([Live Demo](https://zamazon-chi.vercel.app/)).
- **Transactional checkout:** `Serializable` transactions with `P2034` retry handling, conditional atomic stock decrements, `Decimal` pricing math, and user-scoped idempotency keys.
- **Security:** PostgreSQL-backed sessions (`connect-pg-simple`), Passport local & GitHub OAuth, synchronized CSRF protection, Helmet, global + per-route (login, upload) rate limiting, and signed direct Cloudinary uploads.
- **Testing:** 15 Vitest + Supertest integration test suites against PostgreSQL (including concurrent duplicate-checkout, same-cart race, and double-cancel tests) plus k6 load-testing scripts.

## Competitive Programming

### [Codeforces Solutions](https://github.com/mostafamahmoud749/codeforces) <!-- · [Codeforces Profile](https://codeforces.com/profile/YOUR_HANDLE) -->
Ongoing competitive programming practice in **Python and C++**, organized into `contests/` and `training/` with a focus on graph algorithms, dynamic programming, greedy problems, and data structures.

## Tech Stack

**Backend & Data:** Node.js · TypeScript · NestJS · Express · PostgreSQL · Prisma · Zod · Passport.js · REST APIs  
**Testing & Tooling:** Vitest · Supertest · k6 · Docker · Git · ESLint / Oxlint  
**Frontend (supporting):** React · Next.js · Tailwind CSS  
**Problem Solving:** Python · C++
