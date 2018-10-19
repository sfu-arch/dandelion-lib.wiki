# How to write test bench for Dandelion accelerator?

Dandelion test cases are written on top of chisel's peek poke tester. To have better understanding about how does peek poke tester works you can read the following documentation. [chisel peek poke tester](https://github.com/ucb-bar/chisel-tutorial/wiki/writing-scala-testbenches)

In this tutorial we walk trough steps to write test cases for Dandelion generated accelerator.
We start by looking at a simple test case:

```c
unsigned test01(unsigned a, unsigned b){
    return  a * b;
}
```

In this example, function `test01` accepts two inputs: `a`, `b` and then returns their multiplication. We assumed that user has built an accelerator for this function. In order to test the accelerator, the interface matters. For instance we used TAPAS to generate and accelerator for function _test01_. The interface looks like the following:

```scala
abstract class test01DFIO(implicit val p: Parameters) extends Module with CoreParams {
  val io = IO(new Bundle {
    val in = Flipped(Decoupled(new Call(List(32,32))))
    val MemResp = Flipped(Valid(new MemResp))
    val MemReq = Decoupled(new MemReq)
    val out = Decoupled(new Call(List(32)))
  })
}
```

The interface of the accelerator should have the following elements:

```scala
   val io = Flipped(Decoupled(new Call(List(32, 32))))
```

It should be 1)Decoupled and 2)uses Call node. The call node accepts a list of elements and the value of each elements represent the bid width. For instance in this example, each input of Call is 32 bit.

There are two IO ports for sending and receiving memory requests to the cache. And there is an output IO port which uses the Call node and each elements inside the list represents an output.
This interface is standardize across the nodes, and any accelerator should use the same interface.


## Top Module
The overall architecture of a top module looks like:

![Top Module](./figure/TopModule.svg)

There are four main elements that each test file needs to contain.

1. Top module IO which has the overall structure of top module
2. Top module definition which has the overall design of accelerator with _cache_ and _DRAM_.
3. TestMain file contains peek poke functions.
4. Tester file which is needed to run the main test file

The top module IO has the following ports:

```scala
class cilk_for_test01MainIO(implicit val p: Parameters) extends Module with CoreParams with CacheParams {
  val io = IO(new CoreBundle {
    val in = Flipped(Decoupled(new Call(List(32, 32, 32))))
    val req = Flipped(Decoupled(new MemReq))
    val resp = Output(Valid(new MemResp))
    val out = Decoupled(new Call(List(32)))
  })
}
```

There are _in_ and _out_ which they are inputs and outputs to TopModule. There are two debug ports _req_ and _resp_ for probing DRAM values.

The next class is the actual definition of `TopModule`. As it can be seen in the [figure](Top Module) there are pieces in the TopModule that user needs to add to the design for simulation. We explain each of these elements in the following:

1. DRAM
2. Cache
3. Memory Arbiter
4. Accelerator
5. IO Interface
6. Debug port


### DRAM
In Dandelion there is a simplified implementation `AXI Interface` with _Nasti Interface_. The DRAM model follows the same protocol of `AXI Lite`. In real design however, user doesn't need to include the DRAM model and instead he can add the NastiIO port to the list of IO port for the top module. And then connect the IO port to an AXI bus.
To instantiating a DRAM the following line is needed:

```scala
val memModel = Module(new NastiMemSlave) // Model of DRAM to connect to Cache
```

There are two implimentation of DRAM:
1. NastiMemSlave
2. NastiCustomMemSlave

In the first implementation we have used `Mem()` module from chisel primitives. There are two challenges with using chisel's Memory modle:
  1. The Mem() is not optimized for different FPGA vendors and it doesn't necessarily map to BRAMs.
  2. There is no interface to initialize the memory before simulation. Therefore, the user needs to initialize the memory before running the actual simulation.

To overcome these issues, we have defined another DRAM model which uses our custom verilog model of memory. As a result using _$readmem_ function from verilog we can initialize the memory before simulation. Moreover, we can use memory models that are guaranty they map to BRAMs at the synthesis phase.

### Cache
Dandelion library contains an implementation of cache module. This implementation has been taken from riscv-sodor repository which is an educational implementation of RISC-V ISA. User can uses other cache models as long as the cache interface is _Nasti_.

### Memory Arbiter
The task of memory arbiter is to arbitrate across different modules who try to access memory. For instance in our example, there are two modules who try to access memory. One is the cache and the second one is debug port. The intention of _Debug Port_ is accessing memory from out side of TopModule. Debug port is useful when user needs to investigate specific addresses during simulation.

Another use case of using an arbiter is user can set up multiple accelerators at the same time, and they can talk with each other trough cache. But their access needs to be arbitrated.

Keep in mind, since debug port is directly connected to the cache, reading values during simulation can pollutes the cache and makes the simulation inaccurate.

### Accelerator
Accelerator module is the computation core of the design. Accelerator can have any design, specifically generated by TAPAS. But in order to be connected to TopModuleIO port the interface needs to be defined as `Call()` and to connect to memory arbiter module memory request and response line they have to use `MemReq()` and `MemResp()` interafces.

### IOPort
IOPort has the following break down:
1. in : for input arguments to the top module -- peek during simulation.
2. req : Memory request from outside of top module. -- Debug port
3. resp : Memory response from outside of top module. -- Debug port
4. out : Output port from top module -- poke during simulation.
