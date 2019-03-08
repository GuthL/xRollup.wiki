# Main Contract
## State
* mapping (address => uint128) registeredKeys
* mapping (address => uint128) deposits
* uint256 state

## Events
* KeyRegistered(address, publicKey)
* Deposit(address, publicKey, amount)
* Withdraw(address, publicKey, amount)
* StateUpdated(oldState, newState)
* StateRejected(oldState, rejectedState)

## Functions
### User Related
* registerKeyAndDeposit (amount, tokenAddress, publicKey)

A sender can associate a public key with it's address. Approver listens to this and adds it to it's mapping.

* depositFunds(amount)

User deposits tokens into contract. Approver listens to this and adds to state.

* withdrawFunds(amount)

Can you withdraw a certain amount, or can you only withdraw all your funds?

### State Relater
* getState()

* setState(state) onlyApprover

The approver updates the state often. It's checked via verification function and rejected if wrong

* verifyState(state)

This uses the 'magic verifier' contract