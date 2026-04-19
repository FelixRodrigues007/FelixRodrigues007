## Building regulated fintech on Bitcoin's Liquid Network.

I spent the last 15 years in political strategy and shipped 70+ digital info-products before turning to infrastructure. That trajectory taught me two things well: how regulated environments actually move, and how to ship products that survive real users. Both matter more than I expected when building payment rails.

Today I'm founding LiqPay — a reward platform for Brazilian merchants — and TAGMA BASE, the holding behind it. The stack bridges PIX (via Sicredi direct integration) with a reward token issued on Bitcoin's Liquid Network. We're building toward BCB 519-521 compliance ahead of the November 2026 regulatory deadline, and that constraint shapes every architectural decision.

### Currently shipping

- **[liqpay-platform](https://github.com/FelixRodrigues007/liqpay-platform)** — TypeScript monorepo: NestJS API, Prisma, PIX webhook pipeline, LIQ emission engine.
- **[depix-bridge-project](https://github.com/FelixRodrigues007/depix-bridge-project)** — DePix bridge API — dynamic PIX QR codes on Liquid Network.
- **[sideswap-bridge](https://github.com/FelixRodrigues007/sideswap-bridge)** — HTTP bridge to SideSwap Manager for atomic swaps on Liquid Network.

### Stack

TypeScript · NestJS · Next.js 15 · Prisma · Liquid Network · Claude Code.

### Reach me

- contatogeneralrock@gmail.com
- [LinkedIn](https://www.linkedin.com/in/felixrodrigues/)
