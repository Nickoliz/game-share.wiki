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
  - GET `/api/games/trending`
- Single Game
  - GET `/api/games/:id`
- Games by Search Term
  - GET `/api/games/:searchterm`
- Games for sale
  - GET `/api/games/sale`
  - GET `/api/games/sale/:searchterm`
  - POST `/api/games/sale`
  - PATCH `/api/games/sale/:gameinstanceid`
- Games for trade
  - GET `/api/games/trade`
  - GET `/api/games/trade?title=:searchterm`
  - PATCH `/api/games/trade/:gameinstanceid`
- Games for borrow
  - GET `/api/games/borrow`
  - GET `/api/games/borrow?title=:searchterm`
  - PATCH `/api/games/borrow/:gameinstanceid`

Categories
-------
- Games by Category
  - GET `/api/category`
- Games by publisher

Publisher
------
- Games by Publisher
  - GET `/api/publisher`

Designer
------
- Games by Designer
  - GET `/api/designer`

Mechanics
------
- Games by Mechanic
  - GET `/api/mechanic`