Issue - max virtual memory areas vm.max_map_count on Windows 11 with Docker on wsl

Solution - 
open powershell
wsl -d docker-desktop
sysctl -w vm.max_map_count=262144

