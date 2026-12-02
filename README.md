# BitChest

> Web app that lets individuals buy and sell cryptocurrencies such as Bitcoin or Ethereum.

*[Version française plus bas](#version-française)*

👥 **School team project**, built with [djamel-ouazib](https://github.com/djamel-ouazib).

## Features

- Authentication with two roles: client and administrator
- Market view with price history and charts for 10 cryptocurrencies
- Buy and sell cryptocurrencies, with a wallet and transaction history
- Admin area to manage users (create, edit, delete)
- Automatic quote updates through a Symfony console command

## Tech stack

| Layer | Technologies |
|---|---|
| Front-end | React 19 · Vite · Tailwind CSS · Recharts · Lightweight Charts |
| Back-end | Symfony 8 · PHP 8.4 · API Platform · Doctrine ORM |
| Database | MySQL 8 |
| Tests | PHPUnit · Vitest + Testing Library |

## Getting started

### Back-end

```bash
cd backend && composer install
cp .env .env.local   # then set DATABASE_URL in .env.local
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
php bin/console doctrine:fixtures:load        # 10 cryptos, 30 days of history, test accounts
symfony server:start
php bin/console app:update-quotes --watch     # live quote updates
```

### Front-end

```bash
cd frontend && npm install
npm run dev      # development server
npm run test     # test suite
npm run build    # production build
```

---

## Version française

👥 **Projet d'équipe réalisé en formation**, avec [djamel-ouazib](https://github.com/djamel-ouazib).

**BitChest** permet aux particuliers d'acheter et de vendre des cryptomonnaies (Bitcoin, Ethereum…).

**Fonctionnalités :** authentification avec deux rôles (client et administrateur), consultation du marché avec historique et graphiques des cours de 10 cryptomonnaies, achat et vente avec portefeuille et historique des transactions, espace d'administration des utilisateurs (création, modification, suppression), mise à jour automatique des cotations par une commande Symfony.

**Stack :** React 19, Tailwind CSS, Recharts, Symfony 8, API Platform, Doctrine, MySQL 8, PHPUnit et Vitest.

**Installation :** voir la section *Getting started* ci-dessus.
