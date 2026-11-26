# Неделя 8 — каркас Liquidity Vault

Сквозной проект курса Solana Builders: **Liquidity Vault** — программа на Anchor, которая принимает токены пользователей в общий «котёл» и выдаёт взамен share-токены (долю).

## В devnet

| | |
|---|---|
| Программа | [`12FLqpW7…`](https://explorer.solana.com/address/12FLqpW7BPwwfLxVk9zUtnK6gHPzNE17K6xBTGwu3jTF?cluster=devnet) |
| Тестовый токен | [`9Lrm9JMw…`](https://explorer.solana.com/address/9Lrm9JMwexmZugKbppwrXa6wQVSXjjjD8cyaDbz88gkG?cluster=devnet) |
| VaultState | [`5LmK6nZt…`](https://explorer.solana.com/address/5LmK6nZtARjtbnvfpdttni5zLq1YXCmhXsi1K48ohbN8?cluster=devnet) |
| Хранилище токенов | [`3PQJrV9C…`](https://explorer.solana.com/address/3PQJrV9CrRnecFETNJZtYqMUmY9iJGCXi3f7WDfXNoJm?cluster=devnet) |
| Share-токен | [`FaSPS7fL…`](https://explorer.solana.com/address/FaSPS7fL5EXMND8wxNCe82nMy9Kvux26Mo8fX5paath5?cluster=devnet) |
| Карточка пользователя | [`31tW29Px…`](https://explorer.solana.com/address/31tW29Px57v4MAheN1Ksg6P1kXTwTkdynVP3ZahcYexE?cluster=devnet) |
| Транзакция `initialize_vault` | [tx](https://explorer.solana.com/tx/29oVb9K5QGSaM4G7DhGqPPLfHhiY9CuvCfbweHQwbWDevaDMsGDuPq132SKHxhnBQjz6mBxpvWRczPo3GoDLdodH?cluster=devnet) |
| Транзакция `create_user_card` | [tx](https://explorer.solana.com/tx/3NnqbwqNHBva4PVn47Acb826GQrrc2SAs7FzwfwzRqXaVsJ4YtXQTFTU1fiqExnsJVfkfP5jaKkjFoeKrsqLMv2J?cluster=devnet) |

## Что сделано

- `initialize_vault` один раз создаёт `VaultState`, хранилище токенов и share-токен.
- `create_user_card` создаёт карточку пользователя. Вторая карточка для того же пользователя невозможна: адрес по тем же seeds уже занят.

## Схема аккаунтов

```
                 ┌──────────────────────────────┐
  admin ───────► │ VaultState  PDA ["vault", mint] │  admin, token_mint, total_tokens, total_shares
                 └──────┬───────────────┬──────────┘
          authority     │               │   mint authority
                        ▼               ▼
   vault_token_account PDA          share_mint PDA
   ["vault_tokens", mint]           ["share_mint", mint]
   (здесь лежат токены)             (квитанции-доли, 6 знаков)

  user ───────► UserCard PDA ["user_card", vault_state, user]   deposited, shares
```

| Аккаунт | Seeds | Владелец / authority | Что хранит |
|---|---|---|---|
| `VaultState` | `["vault", token_mint]` | программа | admin, токен, адреса хранилища и share-токена, `total_tokens`, `total_shares` |
| `vault_token_account` | `["vault_tokens", token_mint]` | PDA `VaultState` | внесённые токены |
| `share_mint` | `["share_mint", token_mint]` | PDA `VaultState` | share-токен (выпускает только программа) |
| `UserCard` | `["user_card", vault_state, user]` | программа | сколько пользователь внёс и сколько у него shares |

Хранилищем и share-токеном распоряжается PDA, у которого нет приватного ключа. Поэтому ни админ, ни кто-то другой не может забрать токены или напечатать shares в обход программы. Адрес карточки вычисляется из адреса пользователя, так что её всегда можно найти без списка всех пользователей.

## Запуск

```bash
npm install
anchor build
npm test                       # 4 тестов на локальном валидаторе
anchor deploy --provider.cluster devnet
ANCHOR_PROVIDER_URL=https://api.devnet.solana.com ANCHOR_WALLET=~/.config/solana/id.json npm run devnet
```

`npm run devnet` создаёт тестовый токен, проходит весь сценарий недели и печатает ссылки на Explorer.

Файлы ключей (`*-keypair.json`, `id.json`) в репозиторий не попадают: они в `.gitignore`.
