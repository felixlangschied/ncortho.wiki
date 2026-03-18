## T-coffee

#### MAX_N_PID
Example:
```
--ERROR: MAX_N_PID exceded -- Recompile changing the value of MAX_N_PID (current: 260000 Requested: 2346303)
```
This T-Coffee error has been encountered when running ncOrtho on a SLURM scheduler. It can be fixed by installing the
beta version of T-Coffee, as explained in this [discussion](https://groups.google.com/g/tcoffee/c/sO8Kd5NjA5A).
With the beta version of T-Coffee, you can increase the MAX_N_PID value according to your needs.
Include a similar line to the script calling ncOrtho for this:
```
export MAX_N_PID_4_TCOFFEE=4194304
```

#### Core dumped

Depending on your CPU architecture and the conda package of t-coffee that you are using, you may receive a core dumped error or an error starting with `[[: not found`. This issue has been reported to fixed after changing the shebang in the t-coffee wrapper script:

```
# Make sure that you run t-coffee version 13
mamba install t-coffee=13
# Find the wrapper
which t_coffee
# Edit wrapper
sed -i '1s|#!/bin/sh|#!/bin/bash|' /path/to/bin/t_coffee
```