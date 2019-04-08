# API Version 1

### Accounts

Retrieve a list of accounts:

```http
GET /1/accounts
```

Retrieve a single account:

```http
GET /1/accounts/{address}
```

### Aliases

Retrieve a list of aliases:

```http
GET /1/aliases
```

Retrieve a single account by its alias:

```http
GET /1/alias/{alias}
```

### Blocks

Retrieve a list of blocks:

```http
GET /1/blocks
```

Retrieve a single block:

```http
GET /1/blocks/{block_id}
```

### Faucet

Retrieve details about the faucet account:

```http
GET /1/faucet
```

Retrieve details including the outgoing transactions:

```http
GET /1/faucet?withTransactions=true
```

Retrieve the faucet accounts balance:

```http
GET /1/faucet/balance
```

### Masternodes

Retrieve a list of masternodes:

```http
GET /1/masternodes
```

Retrieve a single masternode:

```http
GET /1/masternodes/{public_key}
```

### Mempools

Retrieve a list of mempools:

```http
GET /1/mempools
```

Retrieve a single mempool transaction:

```http
GET /1/mempools/{transaction_id}
```

### Transactions

Retrieve a list of transactions:

```http
GET /1/transactions
```

Retrieve a single transaction:

```http
GET /1/transactions/{transaction_id}
```