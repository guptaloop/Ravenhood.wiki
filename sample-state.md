```js
{
  entities: {
    stocks: {
      1: {
        id: 1,
        symbol: "LION",
        name: "Lannister Enterprises",
        about: "Lannister Enterprises has recently become the largest company the Realm has ever seen. Their ethics have come in to question in light of recent scandals.",
        c_suite: "Cersei Lannister, Jamie Lannister"
        founded: "era of the First Men",
        hq: "Casterly Rock",
        industry: "consumer staples, defense",
        exhange: "Seven Kingdoms Exchange",
        products: "barley, millet, wheat, weaponry, armor, wildfire",
        employees: 1000000,
        valuation: 20000000
      },
      2: {
        id: 2,
        symbol: "FREE",
        name: "Free Folk, Inc.",
        about: "Free Folk, Inc. was born out of a misunderstanding. Their business continues to shrink due to increasingly fierce competition and geographical conditions.",
        c_suite: "Mance Rayder, Lord of Bones, Tormund Giantsbane"
        founded: "era of the First Men",
        hq: "Hardhome",
        industry: "outdoor gear, defense",
        exhange: "unlisted",
        products: "snowshoes, wall-climbing gear, light weaponry, siege weaponry",
        employees: 10000,
        valuation: 100000
      },
    },
    users: {
      1: {
        id: 1,
        username: "Lord Robyn Arryn",
        gold: 45000
      },
      2: {
        id: 2,
        username: "Lord Petyr Baelish",
        gold: 500500123
      },
    },
    trades: {
      1: {
        id: 1,
        stockId: 1,
        userId: 1,
        order_type: buy
        share_qty: 50,
        price: 750
        
      },
      2: {
        id: 2,
        stockId: 2,
        userId: 2,
        order_type: sell
        share_qty: -1000,
        price: 7.5
        
      },
    },
    holdings: {
      1: {
        id: 1,
        userId: 1,
        stockId: 1,
        gold: 58256
      },
      2: {
        id: 2,
        userId: 2,
        stockId: 2,
        gold: 5825648
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["username/password do not match"],
    tradeForm: ["you are too poor to make this purchase"],
  },
  session: { currentUserId: 2 }
}
```