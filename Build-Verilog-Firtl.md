Building Verilog/FIRTL
==========

Get me Verilog
----------
I wrote a module, I want to see the verilog, what do I do? Here's a simple hello world module in a file HelloWorld.scala

```scala
package intro
import chisel3._
class HelloWorld extends Module {
  val io = IO(new Bundle{})
    printf("hello world\n")

}
```

Add the following
```scala
object HelloWorld extends App {
  chisel3.Driver.execute(args, () => new HelloWorld)

}
```

Now you can get some verilog, start sbt:
```shell
$ sbt
> run-main intro.HelloWorld
> [info] Running examples.HelloWorld
> [info] [0.004] Elaborating design...
> [info] [0.100] Done elaborating.
> [success] Total time: 1 s, completed Jan 12, 2017 6:24:03 PM
>
```

or as a single command line:
```shell
$ sbt 'run-main intro.HelloWorld'
```

After either of the above there will be a HelloWorld.v file in the current directory.

You can see additional options with:

```shell
$ sbt 'run-main intro.HelloWorld --help'
```

This will return a comprehensive usage line with available options.

For example to place the output in a directory name buildstuff use

```shell
$ sbt 'run-main intro.HelloWorld --target-dir buildstuff --top-name HelloWorld'
```
