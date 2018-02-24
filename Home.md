# Gtk Luxor Naive Demo
Just for fun a [Julia](https://julialang.org/) code to try to put  [Luxor](https://github.com/JuliaGraphics/Luxor.jl) demos in a [Gtk](https://github.com/JuliaGraphics/Gtk.jl) canvas

_some demos are adaptation of stolen demos from Luxor_    
_except for the dynamic running clock_

First of all add needed packages
* Pkg.add("Gtk")
* Pkg.add("Luxor")

tested on my Linux Mint 17 (no clue if it work on MacOs or Windows) 

simply clone this repo, enter in the directory either simpledemo or [[nanocad|nanocad demo]]    
then start **Julia** *REPL* and use    
**_include("gtkLuxorDemo.jl")_  or _include("gtkLuxorNanoCad.jl")_**

or more easy, use [**Juno**](http://junolab.org/) open and run the file, saved image will go in plot area