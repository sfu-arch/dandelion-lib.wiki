Hello Example
======

In this page we describe basic component of a `chisel/scala` project including:

1. project folder structure
2. sbt config file
3. chisel/scala application
4. chisel output
<br></br>

Project folder structure
-------
Chisel is a library for Scala and SBT is a build tool for building scala projects.
Therefore, in order to be able build scala projects using sbt we have to follow a common layout for every projects.

In the foloowing page [SBT Directory Structure](http://www.scala-sbt.org/0.13/docs/Directories.html) you can find standard layout for sbt projects.
In summary for each project we have to have following tree:

```
PROJECT
    src/
        main/
            scala/                  <Main Scala sources>
            java/                   <Main Java sources>
            resources/              <Files to include in main jar file>

        test/
            scala/                  <test Scala sources>
            java/                   <test Java sources>
            resources/              <files to include in test jar here>
        
        project
            build.properties        <mentioning required sbt version for the project>

    build.sbt                       <Build commands> 
```


Get Verilog/FIRTL
----
Here we have explained how to explicitly get verilog or FIRTL file: [Build Verilog/FIRTL](build-verilog-firtl)
