# Linux directory organization
## My ideas
Currently I find GNU/linux organization not perfect. Let's see what ideas I have about it.
I would like to follow the original UNIX design of having a central computer with terminals, with each terminal having a login for a user to connect.
Let's also think that a home folder of a user is portable between system, so you can download it to a hard drive and install it an new organization's central computer.
Since a user can have it's own libraries and binaries, let's allow users to share them with others, let's also move merge `/usr` and `/usr/local` and make it a user of the system,
this way people can use it's resources like of any other user.

## Configuration
- /
  - home (traditional GNU/Linux home folder) 
    - user (it's resources are shared by the system, anything inside it can be read and executed by any user, but it shouldn't be used to manage the system)
    - root (administrator of the system, can be any named user, root is just convention)
    - user_name (individual user home folder with it's data)
  - mounts (external filesystems mounted to the system)
  - processes (processes running on the system)
  - devices (devices connected to the system)
  - run
  - boot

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
  - binaries (executable programs)
  - libraries (shared libraries)
  - assets (program's required assets)
  - configurations (program's created information)
  - cache (program's recreatable data)
  - temporary (temporary data that is deleted on user logout or system power off)
