Atomicity (either all or none: transaction, no partial execution)
COnsistancy (once the transaction is executed, it should move from one consistent state to another) 
Isolation (the result of a transacton should not be visible to other transactons before it commits)
Durability (after successful transactons the changes in database should persist even in time of system failure)

- used to maintain integrity of database during transaction processing

Schedule (series of operations)
- concurrent (parallel transactions-> inconsistancy of data)
- serial (the other transaction is started only after the completion of the previous one)