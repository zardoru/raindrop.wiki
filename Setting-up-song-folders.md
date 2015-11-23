raindrop is able to handle several file formats. osu!mania, BMS/PMS, BMSON, Stepmania (3.9), O2Jam (ojn/ojm) and Feel The Beats.

config.ini
=====
To set up your songs you need to head to the section of config.ini that says the following.

> [SongDirectories]  
> .. yadda yadda

Lines below the _[SongDirectories]_ header have the following structure:

> Source1 = Directory1  
> Source2 = Directory2  
> ...

And so on.

To effectively set up your song directories, let's say you're using these locations:
* C:\Program Files (x86)\osu!\Songs
* D:\Stepmania\Songs
* D:\BMS
* C:\O2Jam\Music

To effectively set these up, you would use the following under _[SongDirectories]_:

> osu! = C:\Program Files (x86)\osu!\Songs  
> Stepmania = D:\Stepmania\Songs  
> BMS = D:\BMS  
> O2Jam = C:\O2Jam 

The last one is not a mistake; don't add the _[...]/Music_ directory directly, use the parent folder when adding O2Jam songs.
And you're done. Save and fire up raindrop!