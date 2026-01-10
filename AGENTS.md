<!-- senior-loop -->
# Latch
A multi-tenant task API where security is enforced in three independent layers — application policy, validated input, and PostgreSQL itself. Built with Fastify, TypeScript (strict), and raw parameterized SQL (no ORM hiding the interesting parts).

## Stack
Fastify, PostgreSQL (`pg`), TypeScript, Zod, Vitest

## Run locally
```bash
npm install
cp -n .env.example .env   # then fill it in
docker compose up -d postgres
npm run migrate
npm run seed
npm run dev
```

## Check your work
```bash
npm test
npm run typecheck
npm run lint
# focused: test:coverage
```
Check which database the tests use before running them, and never point them at data you want to keep.

## Layout
- `db/`
- `src/`: config, db, errors, jobs, lib, middleware, policies, repositories, routes, schemas, services
- `tests/`: e2e, integration, security, unit

## Rules
- Before writing code, explain your plan in plain English and wait for my OK.
- Make small changes: one slice a user can do end to end, readable in about two minutes.
- Never delete or rewrite files I did not mention.
- No new libraries, and no changes to stored data shapes, without asking.
- If the same bug survives two fixes, stop and tell me what you learned so I can restart clean.
- In your summary, point me to every changed line that touches money, deletes or reshapes data, controls access, or sends data outside the app.
- Never run `npm run migrate:prod` unless I ask for exactly that.

## Done means
Tests pass, and I have run it and seen the output myself.
