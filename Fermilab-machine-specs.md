# The Fermilab GPVMs
Fermilab has 15 GPVMs (General Purpose Virtual Machines) for users to do their work on. There are also 2 build machines to be used for building code on.

To connect to these machines simply ssh like: 
```bash
ssh -KY <user>@dunegpvmXX.fnal.gov
``` 
or 
```bash
ssh -KY <user>@dunebuildXX.fnal.gov
```
and replace `<user>` with your Fermilab username, and `XX` with the machine number. The `-K` forwards your kerberos ticket with your session. The `-Y` is for X-11 forwarding.

You can copy this bash function into your `~/.bashrc` 
```bash
function fnal() { ssh -KY <user>@dunegpvm$@.fnal.gov; }
```
and then use it like
```bash
~ $ fnal 12
```
to ssh to any of the GPVMs without typing out the whole ssh command every time.


## GPVMs
**NOTE:** **DO _NOT_** build code on these machines. Doing so slows down the machine for everyone else using it. For building code purposes please use one of the two build machines (located near the bottom of this page). The build machines both have 16 cores, so can build your code faster anyway!

`dunegpvm01` (as of 21/01/2020):
```
OS: SLF 6.7 (Ramsey)
Arch: x86_64          RAM: 9.66 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 0.95 0.97 0.98
```

`dunegpvm02` (as of 21/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 9.60 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 0.0 0.03 0.08
```

`dunegpvm03` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 9.60 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 0.0 0.04 0.05
```

`dunegpvm04` (as of 21/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 9.60 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 4.12 4.17 4.16
```

`dunegpvm05` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 9.60 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 1.26 1.1 1.07
```

`dunegpvm06` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 9.60 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 0.0 0.01 0.05
```

`dunegpvm07` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 9.60 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 1.03 1.07 1.06
```

`dunegpvm08` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 9.60 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 1.97 1.96 2.02
```

`dunegpvm09` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 9.60 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 3.41 3.58 3.66
```

`dunegpvm10` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 9.60 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 0.0 0.02 0.05
```

`dunegpvm11` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 11.57 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 8.44 8.46 8.45
```

`dunegpvm12` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 11.57 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 7.26 6.45 6.37
```

`dunegpvm13` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 11.57 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 4.88 4.87 4.68
```

`dunegpvm14` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 11.57 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 0.02 0.03 0.05
```

`dunegpvm15` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 11.57 GB
Cores: 4              Swap: 2.00 GB
Virtual: rhev
Load avg: 1.11 1.04 1.03
```

## Build machines
**NOTE:** These machines are for building code only. Do not run interactive jobs on these machines.

These machines have 16 cores, so feel free to use `-j 16` when building to speed it all up!

`dunebuild01` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 11.57 GB
Cores: 16             Swap: 5.00 GB
Virtual: physical
Load avg: 0.98 1.2 1.06
```

`dunebuild02` (as of 22/01/2020):
```
OS: SLF 7.7 (Nitrogen)
Arch: x86_64          RAM: 31.00 GB
Cores: 16             Swap: 5.00 GB
Virtual: physical
Load avg: 0.0 0.01 0.05
```