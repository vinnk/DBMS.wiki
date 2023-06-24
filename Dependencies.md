1. Trivial: x->y (when y is a subset of x)
            example: abc->b
                     {Emp_id, Emp_name}->{Emp_id}

2. Non-trivial: x->y (y is not a subset of x)
                example: college->location
                         emp_name->emp_id
                
3. Multi-valued: multiple independent multi-valued attributes
                 example: product->

4. Transitive: (partial dependency) 
              if college->location and location->year therefore, college->year