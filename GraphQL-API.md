## Requests

- All requests MUST be made to the `/graphql` endpoint.
- All requests MUST be made using HTTP `POST`.
- All requests MUST set the `Content-Type` header to `application/json`.

## Schema

```graphql
# source: https://arionum-api-dev.pxgamer.xyz/graphql
# timestamp: Tue Apr 23 2019 15:48:45 GMT+0100 (British Summer Time)

"""An account"""
type Account {
  """The id or address of the account"""
  id: ID!

  """The public key registered with the account"""
  publicKey: String

  """The block id that the account was created on"""
  block: String!

  """The current balance of the account"""
  balance: Float!

  """The alias registered with the account"""
  alias: String
}

type AccountPagination {
  """List of items on the current page"""
  data: [Account]

  """Number of total items selected by the query"""
  total: Int!

  """Number of items returned per page"""
  per_page: Int!

  """Current page of the cursor"""
  current_page: Int!

  """Number of the first item returned"""
  from: Int

  """Number of the last item returned"""
  to: Int
}

"""A block"""
type Block {
  """The id of the block"""
  id: ID!

  """The account id that generated the block"""
  generator: String!

  """The height of the block"""
  height: Int!

  """The date that the block was created on"""
  date: String!

  """The nonce registered with the block"""
  nonce: String!

  """The signature registered with the block"""
  signature: String!

  """The difficulty registered with the block"""
  difficulty: Int!

  """The argon generation data registered with the block"""
  argon: String!

  """The number of transactions registered with the block"""
  transactions: Int!
}

type BlockPagination {
  """List of items on the current page"""
  data: [Block]

  """Number of total items selected by the query"""
  total: Int!

  """Number of items returned per page"""
  per_page: Int!

  """Current page of the cursor"""
  current_page: Int!

  """Number of the first item returned"""
  from: Int

  """Number of the last item returned"""
  to: Int
}

"""A masternode"""
type Masternode {
  """The public key of the masternode"""
  publicKey: String!

  """The block height that the masternode was created on"""
  height: Int!

  """The IP address registered with the masternode"""
  ip: String!

  """The height of the last block that the masternode won"""
  lastWon: Int

  """The timestamp that the masternode was last blacklisted"""
  blacklist: Int

  """The number of failed requests for the masternode"""
  fails: Int

  """The current status of the masternode"""
  status: Int
}

type MasternodePagination {
  """List of items on the current page"""
  data: [Masternode]

  """Number of total items selected by the query"""
  total: Int!

  """Number of items returned per page"""
  per_page: Int!

  """Current page of the cursor"""
  current_page: Int!

  """Number of the first item returned"""
  from: Int

  """Number of the last item returned"""
  to: Int
}

"""A mempool transaction"""
type Mempool {
  """The id of the mempool transaction"""
  id: ID!

  """The height of the mempool transaction"""
  height: Int

  """The source address of the mempool transaction"""
  src: String!

  """The destination address of the mempool transaction"""
  dst: String!

  """The value of the mempool transaction"""
  val: Float!

  """The fee total for the mempool transaction"""
  fee: Float!

  """The signature of the mempool transaction"""
  signature: String!

  """The version type for the mempool transaction"""
  version: Int!

  """The message for the mempool transaction"""
  message: String

  """The public key for the source of the mempool transaction"""
  publicKey: String!

  """The peer address that the mempool transaction originated at"""
  peer: String!
}

type MempoolPagination {
  """List of items on the current page"""
  data: [Mempool]

  """Number of total items selected by the query"""
  total: Int!

  """Number of items returned per page"""
  per_page: Int!

  """Current page of the cursor"""
  current_page: Int!

  """Number of the first item returned"""
  from: Int

  """Number of the last item returned"""
  to: Int
}

type Query {
  account(id: ID, alias: String, publicKey: String): Account
  accounts(page: Int, limit: Int): AccountPagination
  block(id: ID): Block
  blocks(page: Int, limit: Int): BlockPagination
  masternode(publicKey: String, ip: String): Masternode
  masternodes(page: Int, limit: Int): MasternodePagination
  mempool(id: ID): Mempool
  mempools(page: Int, limit: Int): MempoolPagination
}
```