## Benchmarks of three build systems: SCons, Waf and Aqualid

SCons version: 2.3.4  
Waf version: 1.8.7  
Aqualid versions: 0.5.3 and 0.6.1

###Test system:  
  **CPU**: Intel(R) Core(R) CPU  i3-2310M  @ 2.1GHz  
  **Hard drive**: SSD SanDisk SDSSDHP064G  
  **Memory**:  4 GB  
  **OS**: Linux 3.19 (ArchLinux)  
  **GCC** version: 4.9.2

Aqualid has support of batch builds - when several targets are built using single builder call.  
Batch builds are marked with **batch**.  
As we can see on the graph below, batch build is significantly faster and uses less memory.

####Memory usage graph for full build of project with 10000 source files:
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/10k_2/bench10k_full.png)

####Memory usage graph for up to date build (no build) of project with 10000 source files:
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/10k_2/bench10k_none.png)

####Memory usage graph for incremental build (one C++ header is changed) of project with 10000 source files:
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/10k_2/bench10k_inc.png)

##Benchmarks of different versions of Aqualid:
Latest Aqualid version has optional support of sqlite. If used an option '--use-sqlite' then sqlite DB will be used instead of internal Aqualid DB.  
Builds with sqlite are marked with **sqlite**.  

####Memory usage graph for projects with 10k files:
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/10k_2/bench10k_aql_full.png)
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/10k_2/bench10k_aql_none.png)
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/10k_2/bench10k_aql_inc.png)

