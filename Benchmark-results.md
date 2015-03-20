## Benchmarks of three build systems: SCons, Waf and Aqualid

SCons version - 2.3.4  
Waf version - 1.8.4  
Aqualid version - 0.5 and 0.6

###Test system:  
  **CPU**: Intel(R) Celeron(R) CPU  J1900  @ 1.99GHz  
  **Hard drive**: SSD SanDisk SDSSDHP064G  
  **Memory**:  
&ensp;&ensp;&ensp;&ensp;Total:        1752864 kB  
&ensp;&ensp;&ensp;&ensp;Available:    1351256 kB  


### Full build results, total build time / peak memory usage per project size in files:
Tool| 100 |  1000 | 10k | 100k
----|-------|-------------|--------------|--------------
Scons| 30.59 sec / 18992 KiB | 302.33 sec / 77832 KiB | 3258.43 sec / 1085900 KiB | Out of memory error
Waf| 29.83 sec / 14676 KiB | 291.027 sec / 42472 KiB | 3097.93 sec / 724408 KiB | Out of memory error
Aqualid v0.5| 30.58 sec / 13672 KiB | 301.29 sec / 19600 KiB | 3127.54 sec / 126644 KiB | 32796.19 sec / 697184 KiB
Aqualid v0.6| Not tested yet | Not tested yet | 3146.25 sec / 58424 KiB | Not tested yet

####Comments:
&ensp;&ensp;**For project with 100k files Waf failed with error**:
```
    [  9425/101000] Compiling lib_94/class_24.cpp
    Waf: Leaving directory `/home/me/benchmarks/bench1000x100/out'
    Build failed
    Traceback (most recent call last):
      File "/lib/waf3-1.8.4-49677eda8dc0a18b3ab8371496a5bf19/waflib/Context.py", line 344, in exec_command
        p = subprocess.Popen(cmd, **kw)
      File "/usr/lib/python3.4/subprocess.py", line 858, in __init__
        restore_signals, start_new_session)
      File "/usr/lib/python3.4/subprocess.py", line 1394, in _execute_child
        restore_signals, start_new_session, preexec_fn)
    OSError: [Errno 12] Cannot allocate memory

    During handling of the above exception, another exception occurred:

    Traceback (most recent call last):
      File "/lib/waf3-1.8.4-49677eda8dc0a18b3ab8371496a5bf19/waflib/Task.py", line 209, in process
        ret = self.run()
      File "<string>", line 23, in f
      File "/lib/waf3-1.8.4-49677eda8dc0a18b3ab8371496a5bf19/waflib/Task.py", line 178, in exec_command
        return bld.exec_command(cmd, **kw)
      File "/lib/waf3-1.8.4-49677eda8dc0a18b3ab8371496a5bf19/waflib/Context.py", line 351, in exec_command
        raise Errors.WafError('Execution failure: %s' % str(e), ex=e)
    waflib.Errors.WafError: Execution failure: [Errno 12] Cannot allocate memory
```
&ensp;&ensp;**For project with 100k files SCons was silently killed**:
```
  scons: Reading SConscript files ...
```

####Memory usage graph for projects with 10k files:
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/10k/bench10k_full.png)
####And 100k files:
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/100k/bench100k_full.png)

### Results for up to date build:
Tool| 100 |  1000 | 10k | 100k
----|-------|-------------|--------------|--------------
Scons| 1.76 sec / 17208 KiB | 12.035 sec / 63656 KiB | 232.005 sec / 641680 KiB | Out of memory error
Waf| 0.757 sec / 10556 KiB | 1.51 sec / 17412 KiB | 15.7996 sec / 108780 KiB | Out of memory error
Aqualid v0.5| 0.7567 sec / 12884 KiB | 2.26 sec / 15440 KiB | 48.096 sec / 121360 KiB | 490.63968 sec / 1129372 KiB
Aqualid v0.6| Not tested yet | Not tested yet | 10.8 sec / 125344 KiB | Not tested yet

####Memory usage graph for projects with 10k files:
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/10k/bench10k_nop.png)
####And 100k files:
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/100k/bench100k_nop.png)

##Benchmarks of different versions of Aqualid:
####Memory usage graph for projects with 10k files:
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/10k/bench10k_aql_full.png)
![](https://github.com/menify/aqualid/blob/master/examples/benchmarks/results/10k/bench10k_aql_nop.png)

