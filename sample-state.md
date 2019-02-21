```js
{
  entities: {
    companies: {
      1: {
        id: 1,
        symbol: "LION",
        name: "Lannister Enterprises",
        about: "Lannister Enterprises has recently become the largest company the Realm has ever 
                seen. Their ethics have come in to question in light of recent scandals.",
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
        about: "Free Folk, Inc. was born out of a misunderstanding. By adapting to extreme competition 
                and geographical conditional, they have pioneered the business strategy of disruption 
                through innovation.",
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
        username: "Lord Robyn Arryn"
      },
      2: {
        id: 2,
        username: "Lord Petyr Baelish"
      },
    },
    trades: {
      1: {
        id: 1,
        stockId: 1,
        userId: 1,
        price: 750
        num_shares: 50
      },
      2: {
        id: 2,
        stockId: 2,
        userId: 2,
        price: 7.5
        num_shares: 1000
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