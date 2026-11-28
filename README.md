# nmap_project

A desktop viewer for nmap scan results, written in C++17 with SFML.

It loads an nmap scan saved as XML, reads each host and its open ports, and draws the hosts as a network map. An analysis view lets you enter a host IP address and see its open ports.

## Features

- Parses nmap XML output with TinyXML2
- Draws the scanned hosts as a network map in an SFML window
- Dashboard with Visualize, Analyze and Help views
- Port analysis: enter an IP address to list the open ports found for that host
- File picker for choosing the scan file

## Requirements

- CMake 3.10 or newer and a C++17 compiler
- SFML 2.5 (graphics, window, system)
- TinyXML2
- nmap, to produce the scan files

## Build

```sh
mkdir build
cd build
cmake ..
make
```

## Usage

Save a scan as XML, then run the program and choose that file:

```sh
nmap -oX scan.xml 192.168.1.0/24
./nmap_project
```

Only scan networks you own or have permission to test.
