# Linux directory organization
## My ideas
Current UNIX directory organization is very redundant, so I decided to explore the idea of a new organization.
### Simplifying the usr directory and turning it into a normal user 
The normal system is trying to move `lib`, `bin` and some others directories to `usr`, but inside `usr` there is still `local` that has a similar structure, that I believe should merge with it's father directory, and then be changed to a normal user in the system and moved to `home`, but still maintaining all it's resources available system wide. 
### Normal users sharing files with each other
One positive side effect of having a `usr` that stores the system library is the easier file sharing between users, since the process would be very similar, you could use other users `libraries`, `binaries` and other user directories as if they were normal `/lib` and `/bin`, of course all of this if that user allows it with permissions. 
### The role of root 
I'm still debating if `/home/root` and `/home/user` should merge and have their `configurations` directory permissions very strict, since I can imagine applications that have shared data between users be store inside the new `/home/user` `configurations` directory, maybe some sub-directory permissions be different from the others inside `configurations`? Not sure, so I will leave them as separate users for now. 
### Applications data, configurations, cache and others
In *XDG Base Directory* are defined `.config`, `.cache`, `.local/share` for data and `.local/state` for state, as directories, but I don't agree with some, because I see `.local/share`, `.config` and `.local/state` the same, they are all user specific data with the same purpose, to modify the application on start up, to show the user what it has defined in the previous session, with all this this we can rename `etc` to `configurations` and `var` to `cache`, because that is what they are, in a previous step I already explained that they would move to the new `usr` home, there is also one folder that I believe should be added, `assets` for application specific data that should be created when installing the application, for example, in games this could be backgrounds and/or textures.
### tmp, proc and run
I always found it very odd that the `/tmp` was system wide, each user should have their own temporary virtual file system that is deleted on logout and system power off, so other users can't see what you are doing, this could also be said about `/proc` and `/run`, but I find `/tmp` to be more sensitive. I don't have strong ideas on how these 3 can be managed, since I have little experience with `/run` and `/proc`, so any comments on it would be very helpful, but I would like to prioritize user privacy.
## Configuration
- /
  - home (traditional GNU/Linux home folder)
    - user (all it's files are shared with all users by default, shouldn't be used for administration, because even configuration files are shared, possibly leaking important information)
    - root (user administrator, shouldn't share any files)
    - user_name (individual user home folder with it's data)
  - mounts (external filesystems mounted to the system, this is `mnt` and `media` merged)
  - processes (processes running on the system, this is `proc`)
  - devices (devices connected to the system, this is `dev`)
  - boot
  - run
- /home/* directories
  - desktop
  - documents
  - images
  - videos
  - musics
  - projects
  - templates
  - downloads
  - public
  - binaries (executable programs, this is `bin`)
  - libraries (shared libraries, this is `lib` and `slib`)
  - assets (program's required assets)
  - configurations (program's created data, it's old `.local/share`, `.local/state` and `.config` all merged together)
  - cache (program's recreatable data, that can be deleted without issues other than having to recreate them, like scanning the repo)
  - temporary (temporary data that is deleted on user logout or system power off, this is `tmp`)
