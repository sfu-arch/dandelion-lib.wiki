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

There are four main classes which each test file needs to have them.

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

There are _in_ and _out_ which they are inputs and outputs to TopModule. There are two debug ports _req_ and _resp_ for prboing DRAM.
