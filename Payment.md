For our minimal viable product, we decided to avoid dealing with payments directly, and instead manage the pot and debts in order to facilitate the transactions required at the end to "cash out".

### Challenges with payment APIs
* Almost all networks charge a transaction fee, meaning that if we charged at each failed event, the pot wouldn't get all the money that was paid, resulting in edge cases where the profit is counteracted by the fees, through no fault of the user who may have successfully completed the entire goal.
* In order to hold the pot until the end, we would need to open up a merchant bank account and deal with a host of problems such as insurance and taxes.

### Distribution Algorithm
* We decided instead to focus on the distribution algorithm instead, and instruct the users on how to get their money outside of the app.
* We found that users wanted to minimize the amount of transactions and their confusion, so we decided to go with a model where all the users pay their debts to the highest scoring user at the end, so that now the top user has the whole pot, and then they simply have to divide it up equally between everyone.
* We were able to simplify this model even more by syncing the state of debt logs between all users, so that each user knows what they are expecting, so that we could customize our instructions for a particular user, and not have them worry about the rest of the transactions.
* It turned out this was still a little abstract, so we then simplified it to take into account their share of the pot and their debt, so that each user only has to preform one transaction with the winner, either requesting money if their `share - debt` was positive, or pay the winner if it was negative. 
* This, along with a brief explanation of what their share of the pot is and their debt is helped make it clear why they are paying / requesting the amount that they need to, without them having to think about the transactions of others behind the scenes.

<img src="https://github.com/dragland/GoalPost/blob/master/wiki/screen_complete_cashout.png" width="40%">

### Integration with Facebook cash
* A potential solution that we didn't get the time to fully explore would have been facebook cash, since we already authenticate each user with an account, and this would remove the burden of managing a bank account away from us.