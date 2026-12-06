# Prisma Playground

A Prisma sandbox for MySQL, written in TypeScript. The schema and the query code live in
`source/`, and `utils/create.sh` copies them into the ignored `config/` and `prisma/`
directories, so every checkout can keep its own database connection.

## Run

```bash
npm install
cp .env.example .env
# set the MySQL host, port, user, password and database name
npm start
```

`npm start` copies `source/prisma` and `source/config` into `prisma/` and `config/`, then
runs `index.ts` with ts-node. The entry point reads `config/data.txt` and calls `run()`
from `config/db.ts`.

`npm run pull` introspects an existing MySQL database into `prisma/schema.prisma` and
regenerates the client. `npm run studio` opens Prisma Studio, `npm run watch` restarts on
changes, and `npm run remove` deletes the working directories so the next start copies
them fresh from `source/`.
