When OmniFaces is included in multiple WARs of the same EAR, its CDI features may work in only one of those WARs.
This comes from how CDI handles extensions in an EAR, not from OmniFaces.
The background is explained in [CDI behaved unexpectedly in EAR](https://balusc.omnifaces.org/2013/10/cdi-behaved-unexpectedly-in-ear-so.html).

The solution is to not use an EAR: deploy each WAR on its own.
