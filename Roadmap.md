## Language Extensions

### Availability Labels

Necessary to support more complicated replication schemes (e.g. quorum replication) and crypto with availability guarantees (e.g. MPC with output fairness).

### Delegation

Extend source language and label inference algorithm.

See [Silei's writeup](files/silei-delegation-writeup.pdf "Silei delegation writeup") for more information.

### Persistence

Allow storage of data to persist across multiple executions of a Viaduct program.

Possible implementations:

* input/output to "fake" hosts. To read persisted value `x`, do `input x`; to write to `x`, do `output e to x`.

### Placement Annotations

Some protocols that support offloading storage, like ORAM or SGX, would need annotations to indicate programmer intent to offload storage to a particular machine.

## Cost Profiling

### Circuit Optimizations

### Static Circuit Generation

Current implementation of ABY back end incurs overhead because of dynamic circuit generation. Can avoid this overhead cost by statically generating the circuit ahead of timeDoing this would involve partially evaluating the compiled program to unroll loops and whatnot.

### Multiple Outputs

Current implementation of ABY back end can only support execution of circuits with one output gate, whic (see `k-means` example in PLDI 2021 paper). 

## New Backends

### Hash-and-Salt

Can store salted hashes of data. The host performing storage should not be able to access the cleartext value of the data. The protocol can support equality checks between salted hashes and cleartext data.

Motivated by the password example, where the natural implementation is to store the password as a salted hash.

### ORAM

What are the labels?

Also need to find a library implementation. Might be easy enough to implement on our own.

### Malicious MPC

Need to find a library. SCALE-MAMBA is it's own virtual machine, unfortunately; maybe there is a library implementation of SPDZ?

### Trusted Enclaves (SGX) 
