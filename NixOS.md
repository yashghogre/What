### Features
---
1. It is declarative, it will work the same way for the same input. if it works here, it will work everywhere, if it doesn't work here, it will not work anywhere.

#### Some problems with NixOS
---
1. People with little programming knowledge can't really use NixOS without escaping its configuration file, so our tool can help them use NixOS to its fullest.
2. Configuration often get tedious, users can't find their way in their own configuration.
3. Each package has a name, so to download a new package we first need to search the internet, find the name and then come back write it in config. (we can cut this curve in our tool)
4. Nix docs are not organized and users can't find their way with it

#### Ideas we can implement
---
1. Since managing packages and finding what packages are in the system is tedious, user can ask our tool **what packages are installed in our system** and our tool can answer it. (Users are currently using a roundabout way to find the packages installed in the system)
2. our tool can change the deprecated code in the config file
3. flake files are difficult to understand and explain, we can configure them for the user.
4. Since Nix docs are messed up, we can add a functionality for users to ask the tool about specific function and our tool can explain it
5. ***Add so many UI based customizations for users that love customizations but can't code when it comes to UI part that they are forced to use this*** 
6. ***Also add so many deeper level accurate customizations that users rely on this tool for much deeper customizations***
7. 