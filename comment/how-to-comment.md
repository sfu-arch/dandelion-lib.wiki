How to generate Scala documentation
======

In this page, we describe how to annotate your Scala code with Scaladoc, and then generate developer documentation for your API.

In summary, to generate Scaladoc API documentation, you need to first document your code using Scaladoc tags, and then create the documentation using an `SBT` task or the `scaladoc` command. You can mark up your source code using Scaladoc tags as well as a wiki-like syntax.

As an example you can see look at ALU example:

```scala
/**
 * ALU class supports all the computation operations exist in LLVM
 * to use the class you only need to specify the length of inputs
 * and opCode of your alu.
 *
 * @param opCode  opcode which indicates ALU operation
 * @param xlen    bit width of the inputs
 */

class ALU (val xlen: Int, val opCode: Int) extends Module {
  val io = IO(new Bundle {
    val in1 = Input(UInt(width=xlen))
    val in2 = Input(UInt(width=xlen))
    val out = Output(UInt(width=xlen))
  })

  /**
   * @todo make the ALU template so that it can support both "UInt" and "SInt"
   */


  val aluOp = Array(
      AluOpCode.Add -> (io.in1 + io.in2),
      AluOpCode.Sub -> (io.in1 - io.in2),
      AluOpCode.AND -> (io.in1 & io.in2),
      AluOpCode.OR -> (io.in1 | io.in2),
      AluOpCode.XOR -> (io.in1 ^ io.in2),
      AluOpCode.XNOR -> (~(io.in1 ^ io.in2)),
      AluOpCode.ShiftLeft -> (io.in1 << io.in2(4, 0)),
      AluOpCode.ShiftRightLogical -> (io.in1 >> io.in2(4, 0)),

      /**
       * @note BUG ALERT does not convert back to UInt properly !?
       */

      AluOpCode.ShiftRightArithmetic -> (io.in1.asSInt >> io.in2(4, 0)).asUInt, // Chisel only performs arithmetic right-shift on SInt
      AluOpCode.SetLessThan -> (io.in1.asSInt < io.in2.asSInt),
      AluOpCode.SetLessThanUnsigned -> (io.in1 < io.in2),
      AluOpCode.PassA -> io.in1,
      AluOpCode.PassB -> io.in2
    )

  io.out := CustomAlu(aluOp(opCode))

}

```

You can use SBT to generate Scaladoc API documentation by running the `sbt doc` command in the root directory of your project:

``` shell
$ sbt doc
```

This generates the same API documentation and places it under the `target` directory of your SBT project.
With Scala.2-11 and SBT-0.13, the root file is located at `target/scala-2.11/api/index.html.`

Common Scaladoc tags
-----

Common Scaladoc tags are shown in the following Table:

|   Tag     |   Description     |    Number allowed     |
|-----------|-------------------|-----------------------|
|@author  | The author of the class.    | Multiple tags are allowed.
|@contructor| Documentation you want to provide for the constructor. | One
|@example   | Provide an example of how to use a method or constructor.| Multiple
|@note      | Document pre- and post-conditions, and other requirements. | Multiple
|@param     | Document a method or constructor parameter.| One per parameter
|@return    | Document the return value of a metho.| One
|@see       | Describe other sources of related information. | Multiple
|@since     | Used to indicate that a member has been available since a certain version release.| One
|@todo      | Document "to do" item for a method or class.  |   Multiple
|@version   | The version of a class.   | One

The most useful ones are: 

*   @param
*   @return
*   @todo
*   @note

Scaladoc "wiki" character formatting tags
-----
Common wiki-like tags are shown in the following Table:

| Format    |   Tage example
|   -----   |   ------------
|   Bold    |   """foo"""
|   Italic  |   "foo"
| Link to an external web page  |   [[http://www.sfu.ca/~amiralis/ Mywebsite]]
