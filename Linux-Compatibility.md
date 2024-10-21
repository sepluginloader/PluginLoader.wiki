**Transpiler patches are not guaranteed to work on Linux**

The reason is that the IL on Linux is somewhat different, the reason for this has not been investigated yet.

Since the transpiler patches depend on the actual IL code, they may fail to produce valid output. It causes SE to abruptly crash at the CLR level, which cannot be caught in C#, therefore it does not produce usable logs. It usually happens while starting the game.

The proper solution would be to [detect that the plugin is running on Linux](https://github.com/viktor-ferenczi/performance-improvements/blob/c45bbdcaae98352bdfb69a8491712a3b1783c8dc/Shared/Tools/WineDetector.cs). Your plugin either has to disable the transpiler patches and any features which depend on them or make the transpiler patches work properly in both cases. 

You would have to [record the original IL code](https://github.com/viktor-ferenczi/performance-improvements/blob/c45bbdcaae98352bdfb69a8491712a3b1783c8dc/Shared/Tools/TranspilerHelpers.cs) on Linux or run your IDE in Wine to use its decompiler to see the IL code and test your transpiler directly.

It would approximately double the effort required to write and maintain those patches over subsequent game versions.