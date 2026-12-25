<!-- SECOURSES:START -->
<div align="center">

# 2D Tile Map Pathfinding in C#: Precompute Every Route Once

**C# and SQL Server program that calculates the shortest path from every tile to the nearest goal of a real 2D MMORPG, so the server needs no runtime search.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/videos/instant-pathfinding-no-runtime-calculation-precompute-every-tile-of-a/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=jRTA0iLjv6M"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **Course materials by Dr. Furkan Gözükara.** The lectures are free to watch. More files, apps and direct support are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions about using the materials? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).

This .NET 6 program by Dr. Furkan Gözükara precomputes pathfinding for 2D tile maps with multiple goals. It was made for MonsterMMORPG, a browser game with fixed maps, to guide players to the closest hunting area.

The whole program is written live in a long video, including the mistakes: running out of memory, walking in circles, duplicate paths and a memory leak in the thread pool.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=jRTA0iLjv6M"><img src="https://img.youtube.com/vi/jRTA0iLjv6M/maxresdefault.jpg" width="100%" alt="Instant Pathfinding, No Runtime Calculation: Precompute Every Tile of a Real 2D MMORPG in C#"></a><br><a href="https://www.youtube.com/watch?v=jRTA0iLjv6M"><b>Instant Pathfinding, No Runtime Calculation: Precompute Every Tile of a Real 2D MMORPG in C#</b></a><br><a href="https://furkangozukara.com/videos/instant-pathfinding-no-runtime-calculation-precompute-every-tile-of-a/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=MFk6x-r6HEw"><img src="https://img.youtube.com/vi/MFk6x-r6HEw/maxresdefault.jpg" width="100%" alt="Stop Cheaters in Your Online Game: Keep the Data on the Server, Never in the Client (C#, .NET 6)"></a><br><a href="https://www.youtube.com/watch?v=MFk6x-r6HEw"><b>Stop Cheaters in Your Online Game: Keep the Data on the Server, Never in the Client (C#, .NET 6)</b></a><br><a href="https://furkangozukara.com/videos/stop-cheaters-in-your-online-game-keep-the-data-on-the-server-never/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 💡 The idea

The maps of the browser game MonsterMMORPG never change, so a path has to be calculated only once. The program walks through every tile of a map, finds the shortest way to the nearest monster area and saves the map, the current tile, the next direction and the path in a table. At runtime the server reads the next step from the table.

- A tile is 16 by 16 pixels, a standard map has 64 columns and 64 rows
- The shape type of a tile says if a player can walk there and if monsters appear there
- The search supports many goals at once, because any monster tile is a valid target

## ⚙️ How the search became fast

1. A small direction object stops a path from walking backwards.
2. A branch ends as soon as it is longer than the best path so far.
3. A `HashSet` of path hashes removes duplicates.
4. `Parallel.ForEach` and tasks use several processor cores.
5. Results go to SQL Server in large batches.

The final version covers every walkable tile with about 400 to 500 MB of memory.

## 🗂️ Files

- [database.sql](database.sql): the tables with one example map and sample results for SQL Server
- [MainWindow.xaml.cs](Pathfinding%20Project/Pathfinding%20Project/MainWindow.xaml.cs): the search itself
- [DbConnection.cs](Pathfinding%20Project/Pathfinding%20Project/DbConnection.cs): reading maps and writing routes
- [PublicExtensions.cs](Pathfinding%20Project/Pathfinding%20Project/PublicExtensions.cs): helper methods
- [Pathfinding Project.sln](Pathfinding%20Project/Pathfinding%20Project.sln): open this in Visual Studio 2022

Run `database.sql` first, then set your server in `DbConnection.cs` and start the WPF program.

## 🎬 Important moments of the video

- 0:01:05 Map system
- 0:05:13 Database design
- 0:40:20 Recursive movement
- 0:48:08 Debugging the path search
- 3:34:08 Debugging the memory leaks

All chapters are on the [video page](https://furkangozukara.com/videos/instant-pathfinding-no-runtime-calculation-precompute-every-tile-of-a/).

More from SECourses: [all apps and tutorials](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses)

## 📖 Guides on furkangozukara.com

- [C# .NET Based Business Applications Coding Videos](https://furkangozukara.com/playlists/c-net-based-business-applications-coding-videos/): Real-world C# .NET coding videos: build business and utility applications, batch image converters, multiplayer game servers.
- [C# Programming (Expert/Master) Object Oriented (OOP) Full Course 👨‍💻 (FREE)](https://furkangozukara.com/playlists/c-programming-expert-master-object-oriented-oop-full-course-free/): A free expert-level C# object oriented programming (OOP) course, given as a university course.
- [C# .NET Core Programming: Tips - Guides - Best Practices - Tutorials](https://furkangozukara.com/playlists/c-net-core-programming-tips-guides-best-practices-tutorials/): Welcome to our C# .NET Core Programming playlist!

## 🧩 Related SECourses apps and posts

- **[C# Async Await Synchronization: Multithreaded Programming in .NET Core](https://www.patreon.com/posts/77858916)**: C# source code that shows how to achieve synchronization in async await multithreaded programming on .NET Core, with an example project using SemaphoreSlim. ([guide](https://furkangozukara.com/apps/c-async-await-synchronization-multithreaded-programming-in-net-core/))

## ❓ Questions and answers

**When should I precompute paths instead of using a runtime search?**

When the map is fixed and many players ask for directions. One table lookup then replaces a search for every step.

**Is this the A* algorithm?**

No. It is a recursive brute-force search with limits, run once in advance for every tile.

**Can I use it for my own tile map?**

Load your map into the `routes`, `map` and `shapes` tables of `database.sql` and mark the walkable and goal tiles by shape type.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

<!-- SECOURSES:END -->
