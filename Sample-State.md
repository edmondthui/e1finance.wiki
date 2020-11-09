```{
    <div class="text-blue mb-2">entities</div>:  {

        users:  {
            1:  {
                id: 1,
                email: "BobRoss@gmail.com",
                buying_power: 1000000.00,
            }
        },

        portfolio:  {
            "Dividend Investing":  {
                id: 1,
                value: 1000.00,
                portfolio_name: "Dividend Investing"
            },
            "ROTH IRA":  {
                id: 2,
                value: 1500.00,
                portfolio_name: "ROTH IRA"
            }
        },

        slices:  {
            1:  {
                id: 1,
                pie_name: "Financial",
                value: 100.00,
                percentage: .10
            },
            2:  {
                id: 2,
                pie_name: "Industrial",
                value: 200.00,
                percentage: .20
            },
            3:  {
                id: 3,
                pie_name: "Tech",
                value: 700.00,
                percentage: .70
            }
        },

        holding:  {
            1:  {
                stock_id: 1,
                quantity: 10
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