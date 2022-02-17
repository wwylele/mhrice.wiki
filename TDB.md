The game is constructed in a .net-like framework (think C#), and the TDB (**T**ype **D**ata**b**ase?) data stores information needed for reflection. This is the goldmine where you learn all the data structures of the game.

# How do I get it?

## For Switch
 - Dump ExeFS. Note that the base game an each update patch contains an ExeFS. Obviously the newer patch will have the newer ExeFS and TDB.
 - Find the "main" file in ExeFS
 - Decompress "main" (you can use https://github.com/0CBH0/nsnsotool for this).
 - run `mhrice read-tdb -t main > tdb.cs`

## For PC
 - Just run `mhrice read-tdb -t MonsterHunterRise.exe > tdb.cs` directly.