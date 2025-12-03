# ANVi Program
Most of the program is in the description of the repo, but here's some more information.
Using SFML for graphics and I/O and SQLite for database management, ANVi takes the roughly 1.3 million actors that have
existed (as of right now, just for movies in english), and combines them into 1 database, with connections being edges 
that are weighted. 

As of right now, ANVi only goes that far, as the part that wasn't implemented is being created, but there's some more
possibilites, now that the time limit is gone, and it's become a passion project instead of a grade. 

# Future Features
1. Actors include the year that they are actively in a production.
2. The visualization part of ANVi.
3. Have ANVi be easier to start, possibly make it fully on it's own, or at least make it so pages and files open automatically.

# Posible Features
1. Year Slider for total graph display (If it's even possible)
2. Colored based on year. Maybe less saturated as we go back, along with blurry vertices?
3. Edges can be seen individually, or are just thicker, based on total edges and edge weights.
4. Fake 3D? Maybe, this one is a hard one with math.

HOW TO RUN:

1. Download Visual Studio Community 2026 (Link here: https://visualstudio.microsoft.com)
2. Install anything that says C++ in Title, should be ~16.6 Gb
3. Download GitBash (Link here: https://git-scm.com/downloads)
4. Clone repo, open CMakeLists.txt, and wait for it to run.
5. Set the startup button to bin\main.exe
6. Go to https://www.themoviedb.org/?language=en-US
7. Make an account, and get an API key.
8. Put the key in the repo file /assets/config.cfg.template
9. Save that file as config.cfg
10. Run the exe that is created

If you are updating to a new pull: Delete the out file folder and rebuild the project by ctrl+S on CmakeLists.txt

LEGAL DISCLAIMER: ANVi uses TMDB and the TMDB APIs but is not endorsed, certified, or otherwise approved by TMDB.
