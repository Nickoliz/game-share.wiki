- entities: {<br/>
  - users: {<br/>
 ```
  1: {
      id: 1,
      email: emailaddress@gmail.com,
     },
  2: {
      id: 2,
      email: demo@gameshare.com,
     },
  3: {
      id: 3,
      email: jondoe@gmail.com,
     },
```
}
  - boardgames: {
```
  1: {
      id: 1,
      owner_id: 1
      year_published: 2020,
      thumb_url: 'https://d2k4q26owzy373.cloudfront.net/150x150/games/uploaded/1565194890891',
      msrp: 99.00,
      sale_price: 90.00
      rank: 108,
      forsale: false,
      fortrade: false,
      forborrow: true,
      conditiond: 'New',
      condition_description: 'Game is brand new, sealed in box.',
      created_at: 202008041224,
      updated_at: 202008041224
     },
  2: {
      id: 2,
      title: "Istanbul",
      year_published: 2007,
      thumb_url: 'https://ddf8d26owzy373.cloudfront.net/150x150/games/uploaded/1565194418468',
      msrp: 34.00,
      sale_price: 30.00
      rank: 17,
      forsale: true,
      fortrade: true,
      forborrow: false,
      conditiond: 'Used',
      condition_description: 'Normal wear, nothing noticable. All components included, nothing missing.',
      created_at: 202008041224,
      updated_at: 202008041224
     },
  3: {
      id: 3,
      title: "Root",
      year_published: 2018,
      thumb_url: 'https://d2k4q26asef8573.cloudfront.net/150x150/games/uploaded/15658468410810',
      msrp: 60.00,
      sale_price: 20.00
      rank: 37,
      forsale: false,
      fortrade: true,
      forborrow: false,
      conditiond: 'Poor',
      condition_description: 'All components included. Cards are bent and worn and box is damaged.',
      created_at: 202008041224,
      updated_at: 202008041224
     },
```
}
  - usercollection{
```
  1: {
      id: 1,
      user_id: 1,
      game_id: 1
     },
  2: {
      user_id: 3,
      game_id: 2,
     },
  3: {
      user_id: 2,
      game_id: 3,
     },
```
}
  - session {
```
  1: {
      username: 'emailaddress@ggmail.com',
      user_id: 1,
     }
```