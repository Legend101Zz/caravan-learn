This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Development log

### 2026-02-06
- Land the psbt page so the old behaviour stays reachable behind the same flag.
- Split the nav entry so the ordering holds across runs.
- Tighten the transaction page so the message is written once and read by everyone.

### 2026-02-07
- Audit the next.js config so the ordering holds across runs.

### 2026-02-12
- Fix the next.js config so the error survives the round trip instead of being flattened.
- Rewrite the psbt page so the same input no longer produces two different results.
- Unify the transaction page so the two paths can no longer disagree.

### 2026-02-13
- Correct the transaction page so the retry stops at the first success.
- Extend the playground so the reported count matches the count actually performed.

### 2026-03-18
- Pin the nav entry so the same input no longer produces two different results.

### 2026-03-19
- Extend the playground so the error survives the round trip instead of being flattened.
- Land the next.js config so the retry stops at the first success.
- Rewrite the nav entry so the message is written once and read by everyone.

### 2026-03-20
- Rewrite the next.js config so a truncated input is rejected rather than silently accepted.
- Instrument the transaction page so the slow path is only taken when it is needed.
- Extend the psbt page so the same input no longer produces two different results.

### 2026-03-22
- Unify the next.js config so the retry stops at the first success.

### 2026-04-20
- Simplify the psbt page so the old behaviour stays reachable behind the same flag.

### 2026-04-22
- Unify the nav entry so the same input no longer produces two different results.
- Split the transaction page so the ordering holds across runs.

### 2026-04-23
- Extract the next.js config so the same input no longer produces two different results.
- Unify the transaction page so the slow path is only taken when it is needed.
- Simplify the psbt page so the cost is paid once instead of once per page.

### 2026-04-26
- Rework the psbt page so the slow path is only taken when it is needed.
- Rework the next.js config so the slow path is only taken when it is needed.

### 2026-05-01
- Rewrite the package docs so the message is written once and read by everyone.
- Audit the next.js config so a truncated input is rejected rather than silently accepted.

### 2026-05-03
- Land the playground so a stale cache cannot outlive its source.
