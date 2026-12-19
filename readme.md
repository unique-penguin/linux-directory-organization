# Linux directory organization
## My ideas
Current UNIX directory organization is very redundant, so I decided to explore the idea of a new organization.
## Resume
Move everything about system configuration to `usr` and transform it into a shared user.
### Simplifying the usr directory and turning it into a normal user 
The normal system is trying to move `lib`, `bin` and some others directories to `usr`, but inside `usr` there is still `local` that has a similar structure, that I believe should merge with it's father directory, and then be changed to a normal user in the system and moved to `home`, but still maintaining all it's resources available system wide. 
### Normal users sharing files with each other
One positive side effect of having a `usr` that stores the system library is the easier file sharing between users, since the process would be very similar, you could use other users `libraries`, `binaries` and other user directories as if they were normal `/lib` and `/bin`, of course all of this if that user allows it with permissions. 
### The role of root 
I'm still debating if `/home/root` and `/home/user` should merge and have their `configurations` directory permissions very strict, since I can imagine applications that have shared data between users be store inside the new `/home/user` `configurations` directory, maybe some sub-directory permissions be different from the others inside `configurations`? Not sure, so I will leave them as separate users for now. 
### Applications data, configurations, cache and others
In *XDG Base Directory* are defined `.config`, `.cache`, `.local/share` for data and `.local/state` for state, as directories, but I don't agree with some, because I see `.local/share`, `.config` and `.local/state` the same, they are all user specific data with the same purpose, to modify the application on start up, to show the user what it has defined in the previous session, with all this this we can rename `etc` to `configurations` and `var` to `cache`, because that is what they are, in a previous step I already explained that they would move to the new `usr` home, there is also one folder that I believe should be added, `assets` for application specific data that should be created when installing the application, for example, in games this could be backgrounds and/or textures.
### tmp, proc, run and dev
Since, `tmp`, `proc`, `run` and `dev` are virtual filesystems specific to this machine and only exist on that specific session they should stay on `/`, but have a sub-folder with the name a sub-directory with the name of the user to show which files are from what user with permissions set accordingly. I have little experience with these, so if it isn't possible or too convoluted please give other suggestions.
### boot, mnt, media and sys
Mount and media are the same I just merged them. Boot, sys, now system, and mnt, now mounts, are machine specific directories, that are only relevant to this machine, that is why they need to stay on `/`. Mounts should have a sub-directory with the user and all it's mounts would be in there, following it's permissions.
## Configuration
- /
  - homes (this is `home`)
    - user (all it's files are shared with all users by default, shouldn't be used for administration, because even configuration files are shared, possibly leaking important information)
    - root (user administrator, shouldn't share any files)
    - user_name (individual user home folder with it's data)
  - mounts (this is `mnt` and `media`, merged)
  - boot
  - processes (this is `proc`) (virtual filesystem)
  - devices (this is `dev`) (virtual filesystem)
  - temporary (this is `tmp`) (virtual filesystem)
  - running (this is `run`) (virtual filesystem)
  - system (this is `sys`) (virtual filesystem)
- /homes/* directories
  - desktop
  - documents
  - images
  - videos
  - musics
  - projects
  - templates
  - downloads
  - public
  - binaries (this is `bin`)
  - libraries (this is `lib` and `slib`, merged)
  - assets (this where the assets of a program live, example, game's textures, gui files, fonts)
  - data (program's created data, this is `.local/share`, `.local/state` and `.config`, merged)
  - cache (this is `.cache`)
- ~/binaries/* and ~/libraries/* directories
  - architecture_name (directory used to specify what architecture the contents inside were made for)

