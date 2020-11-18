```{
    entities:  {

        users:  {
            1:  {
                id: 1,
                email: "warrenbuffett@gmail.com",
                buying_power: 1000000.00,
            }
        },

        portfolio:  {
            1 :  {
                id: 1,
                value: 1000.00,
                portfolio_name: "Dividend Investing"
            },
            2 :  {
                id: 2,
                value: 1500.00,
                portfolio_name: "ROTH IRA"
            }
        },

        pies:  {
            1:  {
                id: 1,
                pie_name: "Financial",
                value: 100.00,
                percentage: .10,
                holding-ids: [1,2,3,4]
            },
            2:  {
                id: 2,
                pie_name: "Industrial",
                value: 200.00,
                percentage: .20,
                holding-ids: [1,2,3,4]
            },
            3:  {
                id: 3,
                pie_name: "Tech",
                value: 700.00,
                percentage: .70,
                holding-ids: [1,2,3,4]
            }
        },

        holding:  {
            1:  {
                id: 1.
                stock_name: Apple,
                value: 200
            }
        },

        ui:  {
            loading: true / false,
            displayMode: light / dark
        },

        errors:  {
            login: ["Incorrect username and/or password"]
        },

        session:  { currentUserId: 1 }

    }
}