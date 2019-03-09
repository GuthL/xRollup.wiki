## Endpoints
* getstate
* withdraw
* transfer

## Internal Functions
### State / Proof Related
* prove(hashes)

Prove the inclusion of data in the state

* setState(newState)

### ERC20 Logic
These mimic the ERC-20 functions. This is where the snark logic is called

* transfer(from, to, amount)
* deposit(to, amount)
* withdraw(to, amount)

## Logging
The server should have records of what has happened in the system. These are analgolous to Ethereum events.
* Deposit
* Withdraw
* Transfer
* StateUpdated
* StateError