# 101 - Viaduct - Circuit Generation

There have been two approaches to execute circuits in previous work.

First, which is used by the overwhelming majority of existing work, is to do static circuit generation. This limits the possible programs that can be compiled to those with statically determined control flow. Thus certain programs e.g. battleship which depend on dynamic inputs for control flow cannot be compiled.

The second is the approach currently used by Viaduct and Wysteria, which is to perform dynamic circuit generation. This works for arbitrary programs but has overhead. In particular, the Viaduct runtime can perform lots of recomputation when executing multiple circuits. RQ5 in the PLDI 2021 paper shows that recomputation in MPC circuits is a big overhead for the ABY back end (see k-means example in particular).

It would be nice if Viaduct can support both of these at once. For simpler programs with statically known control flow, we can use static circuit generation to compile efficient protocols. For more complicated programs with dynamic control flow, the compiler can fall back into a more expensive dynamic circuit generation.

To be able to support this, 

* binding-time analysis: determine which parts of a program are statically known vs dynamically known.


## ABY shared intermediate value outputs
To eliminate the recomputation overhead for the ABY back end, we use ABY library's special features to output secret shares for later use. Currently when a circuit is executed, there is exactly one cleartext output. We can add additional shared output gates that can output a secret share that will be used in a later circuit computation. Thus when the next circuit is built, it can use the saved secret share instead of recomputing the corresponding subcircuit.

e.g. Here the second output should not recompute sum; sum should be saved after the first output
```
val a1, a2 = input alice
val b1, b2 = input bob

val sum = (a1 * b1) + (a2 * b2)

output sum > 100 to alice, bob

// don't recompute sum
output sum * sum to alice, bob
```

The first circuit should look like:
```
tmp1 = MUL_GATE(a1, b1)
tmp2 = MUL_GATE(a2, b2)
sum = ADD_GATE(tmp1, tmp2)
cmp = GT_GATE(sum, 100)
out1 = OUT_GATE(cmp)
out2 = SHARED_OUT_GATE(sum)
exec_circuit()
```

The second circuit should look like:
```
in1 = SHARED_IN_GATE(out2)
in2 = SHARED_IN_GATE(out2)
mul = MUL_GATE(in1, in2)
out1 = OUT_GATE(mul)
exec_circuit()
```

The challenge is to determine which intermediate values to save. We need a live variable analysis to do this properly. The analysis determines that `sum` will be used after the first output, hence its secret-shared value gets saved in `out2`.

### Problems
* The liveness analysis for complex datatypes like arrays will be coarse---we need to track if individual array elements are live, but in all likelihood the analysis can only determine if the entire array is live.

* Relatedly, in some circuits almost *all* of the gates will be live. 

