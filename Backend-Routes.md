Users
-------
- Sign up
  - POST `/api/users`

Session
-------
- Log in
  - POST `/api/session`
- Logout
  - DELETE `/api/session`
- Current user
  - GET `/api/session/current`

Board Games
------
- Trending Games
  - GET `/api/boardgames/trending`
- Single Game
  - GET `/api/boardgames/:id`
- Games by Search Term
  - GET `/api/boardgames/:searchterm`
- Games for sale
  - GET `/api/boardgames/sale`
  - GET `/api/boardgames/sale/:searchterm`
  - POST `/api/boardgames/sale`
  - PATCH `/api/boardgames/sale/:gameinstanceid`
- Games for trade
  - GET `/api/boardgames/trade`
  - GET `/api/boardgames/trade?title=:searchterm`
  - PATCH `/api/boardgames/trade/:gameinstanceid`
- Games for borrow
  - GET `/api/boardgames/borrow`
  - GET `/api/boardgames/borrow?title=:searchterm`
  - PATCH `/api/boardgames/borrow/:gameinstanceid`
