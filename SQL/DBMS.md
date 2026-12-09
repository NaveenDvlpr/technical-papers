### Transactions (Readn and Write)

Transaction is a set of SQL statments(A logical unit of work) we run independtily from the original table. We do this to ensure data correctness. Any sudden failure between the statements should not affect the state of the table. 

A transaction generally represent change in the dabase.


We start a transcation with BEGIN command and close it with COMMIT command. It a transcation gets failed, we rollback the trnasaction. No changes were made from the transaction.


##### Transaction states
* Active: Running transaction.
* Partially commited: Changes are in the memory not in the permanent storage
* Commited: Changes made in the memory are saved in the storage.
* Failed: Suddent abort of a running transaction. Failed state cannot be made active again.
* Abort: Killing the transaction or Restarting the transaction.
* Terminated: Free the memory or other resources


##### Schedule
It is a chronological execution sequence of multiple transactions. Ex: T1,T2,T3,T4

**Serial schedule:** Transaction are performed in a linear fashion. A transaciont should be fully complete before moving to the next transaction. Results are consistent. Drawback: Long waiting time.
**Parallel schedule:** Multiple transactions can enter the execution queue. Resources are switched between the transactions. Good throughput.
* Dirted read
* Incorrect Summary (Aggreate functions)
* Lost Update
* Unrepeated read
* Phantom read
 
 ### ACID Properties
* **A** Atomicity  
Either all or none. A failed transaction cannot be resume. It should restart.  
* **C** Consistency  
Before the transactions starts and after the transaction ends the state of the variable should be same.
 * **I** Isolation
 Converting parallel schedule to serial schedule. Because serial schedule is consitent.
 * **D** Durability
 Changes made to the database should be permanent(Saving in the permanent storage).



 ### CAP Theorem
* Consistency: All nodes have a cosistent view of data
* Availability: Responding to the user inputs.
* Partition tolerance: Ability to operate after a network partition.

In distributed system, we can only guarantee either consistency or availability.

### Indexing
Reduces the I/O cost. Storing a hash of block is called indexing. Prvoides faster searching of the data.

* Sparse Indexing - Every record is not included. One key for one block. Only for sorted data. Use primary index for key. We need to search one block per search. Helpful for ranged queries.
* Dense Indexing - Every record is included. Used on unsorted data. Supports random access.
* Clustered Indexing
* Non-Clustered Indexing
* Multi-Level indexing


### Triggers
Whenever there is an event happens, we can trigger something to happen.

```
CREATE TRIGGER  before_event BEFORE UPDATE ON table_name FOR EACH ROW SET coulumn = expression_or_val;
SHOW TRIGGERS;
```

### Locking mechanism
It is a way that the SQL Server manages the transaction concurrency and it ensures the integrity of the data in the database, as it force every transaction to pass the ACID test.

### References
[DBMS - Video Tutorials](https://www.youtube.com/watch?v=kBdlM6hNDAE&list=PLxCzCOWd7aiFAN6I8CuViBuCdJgiOkT2Y)
