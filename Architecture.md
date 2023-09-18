DBMS Architecture: DBMS design or client/server architecture.
       determines the interaction of the user and the db.

The architecture depends on the number of users.

Schema: is the blueprint of the structure of the db.

TYPES:
  1 Tier(1-level): client, server and db on the same machine, direct interaction/connection and no interface  //not secure
  2 Tier(2-levels): client and servers are on different machines, interacting throungh APIs(ODBC, JDBG). over the network   //easy to maintain, not secure
                    not effecient for large number of users
  3 Tier(3-levels): additional application server at the server side, to connect to the db.

  3 schema architecture: enables multiple users to access the same data with persolanized view, storing the underlying data once. //data abstraction
                         DATABASE->INTERNAL LEVEL(physical schema) -> CONCEPTUAL/LOGICAL LEVEL(conceptual schema)->EXTERNAL LEVEL->USER