Transactions: logical unit of processing
- read
- write

States of Transcation (state transaction diagram)
- active state
- partially coomitted
- comitted state
- failed state
- terminated state

Problems
- dirty read problem (read write problem)
- lost update problem (

Concurrency control protocol
1. lock-based 
  - shared lock (read lock)
  - exclusive lock (write lock)

two phase locking protocol
- growing phase (lock cannot be released until transaction reaches the end of execution)
- shrinking phase (all locks are released after transaction)

strict two phase locking protocol (won't release lock until transaction comits)

2. timestamp-based (time at which transaction enters a system)

