The game is constructed in a .net-like framework (think C#), and the TDB (**T**ype **D**ata**b**ase?) data stores information needed for reflection. This is the goldmine where you learn all the data structures of the game.

# How do I get it?

 - Dump ExeFS. Note that the base game an each update patch contains an ExeFS. Obviously the newer patch will have the newer ExeFS and TDB.
 - Find the "main" file in ExeFS
 - Decompress "main" (you can use https://github.com/0CBH0/nsnsotool for this).
 - Search for string "TDB" in the binary. There might be many match. You can also look for a more accurate pattern `"TDB\0\x46\0\0\0"` (the \x46 is the version and might change in future updates)
 - Starting from "TDB" (inclusive), extract all data till the end to a file `tdb.bin` (or whatever file name you like).
 - run `mhrice read-tdb -t tdb.bin > tdb.cs`
 - Enjoy reading `tdb.cs`. It is formatted like C# classes definition.