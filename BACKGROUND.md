I have an account - Blockchain Deposit Account

we are trying to create a new feature for this product

Based on one account (HEADER account), I can
- create multiple sub-account numbers
    - these accounts can be created for different individual purposes
        - they might be only for payments purposes
        - they might only be used for receipt with no payment capabilities
        - they might have both of the above
        - reporting can be selected on an individual virtual account basis or across multiple accounts
    - these accounts can be temporary in nature, created with an expiry. Post which, transactions to the accounts should be invalid
    - these accounts can also be subledgered, users can segregrate a portion of the HEADER account to have value reserved for only these accounts to be utilized
    - these accounts can be only different asset nature, CASH, DEPOSIT TOKEN, token assets

Transactions made to these virtual account numbers will be received by the Partner Gateway Platform (PGP), then forwarded to the internal Payment Data Router (PDR) where PDR picks up that these set of virtual account numbers belong to the HEADER account and makes the modification to the transaction processing to credit/debit into the HEADER account instead of the virtual account (which technically don't exist in the eyes of the Banking Partner).

I also need a bit of creative angle and refrain from calling these accounts "virtual accounts".