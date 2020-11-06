# Abstract
Nowadays, most game engines and for this reason most of the games use euclidean geometry as a base for their development. Euclidean games as we describe them do not bend space and time. As these games continue to get developed, non-euclidean games also started to get popular because things you can do with non-euclidean spaces are more mind blowing and confusing for us to perceive, therefore this creates a great field to discover both for developers and players. Our objective is to create a non-Euclidean game engine that will contain non-Euclidean features to help game developers create their own games using these features as they see fit. In this report we will detail the geometry and methods we will use.

**Keywords:** Non-Euclidean geometry, Game engine, Euclidean geometry

# 1. Introduction
A game engine is created to develop games, just like any other IDE for any particular language programming. It turns the complex task of game development simple, by providing an abstraction layer, which makes a lot of big tasks look very easy, while the game engine does all the hard work in the background. In other words, it is a framework that is designed specifically for the construction and development of video games. [1] Unity, Unreal Engine, Source and many more examples can be given for game engines that are used today. 

Since the conception of the first video game, its visual representation has always been done mainly in the fashion of the Euclidean geometry. Because, we use Euclidean geometry in all aspects of our lives. From our way of perceiving the world and its distances to the form in which we represent a fictitious video game world. [2] Euclidean geometry that most games use is the study of plane and solid figures on the basis of axioms and theorems employed by the Greek mathematician Euclid. [3]

Video games are known for their overwhelming capacity of introducing new concepts by engaging its players to immerse in the game’s “alternative reality”. [2] As game developers were looking for this new concepts to introduce, some of them were interested in the idea of non-Euclidean geometry, which is literally any geometry that is not the same as Euclidean geometry. [4] Thus our objective is to give game developers some tools they can use to develop this type of games. 

This report goes through related works that got developed before and lists software and libraries that can be used to both develop a game engine and implement non-euclidean features.

# 2. Similar and Related Works
There are many works that make use of non-Euclidean geometry. Some of them is listed in the following sections.
## 2.1. Hyperbolica
“Travel through Hyperbolica, a Non-Euclidean curved space like you’ve never experienced before. On this whimsical journey you’ll discover bizarre landscapes, solve puzzles, battle in a snowball fight, navigate a labyrinth, and much more. All with challenges in this strange new world.” [5] is how the game developer of this game explains his work. It is a game in development but the developer of the game shares development logs in video format in his Youtube channel. [6]

![Hyperbolica's Tilemap](https://raw.githubusercontent.com/CankayaUniversity/ceng-407-408-2020-2021-Designing-a-Non-Euclidean-Basic-Game-Engine/main/Images/Hyperbolica.png)
<p align=center>Figure 1 - Hyperbolica’s Tilemap<p>

The game uses Unity Game Engine and creates a hyperbolic geometry by making square per vertex number five instead of four (shown in Figure 1) and by making use of visual tricks and changes on perspective locations of game objects. It is a complex method and is detailed in a development log developer recorded and published on Youtube. [7] He also has other development log videos where he goes into detail of Non-Euclidean geometry and a video where they show a demo of their non-Euclidean game engine. [8] [9]

## 2.2. Antichamber
Game devs say, “Antichamber is a mind-bending psychological exploration game where nothing can be taken for granted. Discover an Escher-like world where hallways wrap around upon each other, spaces reconfigure themselves, and accomplishing the impossible may just be the only way forward.” [10] This game uses Unreal Engine 3 as their game engine. Antichamber uses many camera tricks and uses perspective manipulation to make some mind blowing puzzles to solve. Antichamber makes use of something called a stencil buffer which is an extra data buffer found on modern graphics hardware. [11] There are videos that go into detail about how Antichamber makes use of it. [12]

## 2.3. Superliminal
“Superliminal is a first-person puzzle game based on forced perspective and optical illusions. Puzzles in this game give you a sense of the unexpected. Players need to change their perspective and think outside the box to wake up from the dream.” [13] This game scales objects you interact with according to angular diameter and lets you solve puzzles by scaling objects to different sizes.

# 3. Softwares and Libraries
Many different softwares and libraries can be used to make a non-Euclidean game engine possible. We listed the primary options in the following sections.

## 3.1. Unity
Unity is the world’s leading platform for creating and operating interactive, real-time 3D content, providing the tools to make amazing games and publish them to a wide range of devices. [14] Thus unity is one of the best game engines to make a game project in and Unity uses C# as its scripting language which is a common and easy to use programming language. It does not provide tools for making a game in non-Euclidean geometry and our task will be enhancing it with prefabs, scripts and even add-ons if needed to make a game engine for non-Euclidean projects using tricks on perception. 
## 3.2. OpenGL
OpenGL is the premier environment for developing portable, interactive 2D and 3D graphics applications. Since its introduction in 1992, OpenGL has become the industry's most widely used and supported 2D and 3D graphics application programming interface (API). [15] OpenGL let us write a game engine from scratch giving us the ability to make non-Euclidean rendering the default option however it lacks the uncountable number of tools (i.e. objects, materials, collisions which will be needed to implemented from scratch) Unity provides us with, in exchange for more customization.

# 4. Conclusion
Using non-Euclidean geometry is a new concept that game developers make use of to expand concepts of game development. In our report we analyzed games done in non-Euclidean geometry and features they used to provide us with ways we can implement in our engine. Report also goes through softwares and libraries one can use to code a non-euclidean game engine. 

# 5. References 
[1] Studytonight.com. What Is A Game Engine? | Studytonight. [online] Available at: <https://www.studytonight.com/3d-game-engineering-with-unity/game-engine> [Accessed 6 November 2020].<br>
[2] Guimarães, F. and Mello, V., 2015. Geometry Independent Game Encapsulation For Non-Euclidean Geometries. [ebook] Available at: <https://www.visgraf.impa.br/Data/RefBib/PS_PDF/sib2015filipe/wip-filipe.pdf> [Accessed 6 November 2020].<br>
[3] Encyclopedia Britannica. Euclidean Geometry. [online] Available at: <https://www.britannica.com/science/Euclidean-geometry> [Accessed 6 November 2020].<br>
[4] Encyclopedia Britannica. Non-Euclidean Geometry. [online] Available at: <https://www.britannica.com/science/non-Euclidean-geometry> [Accessed 6 November 2020].<br>
[5] Steam. Hyperbolica. [online] Available at: <https://store.steampowered.com/app/1256230/Hyperbolica/> [Accessed 6 November 2020].<br>
[6] Youtube. Codeparade. [online] Available at: <https://www.youtube.com/channel/UCrv269YwJzuZL3dH5PCgxUw> [Accessed 6 November 2020].<br>
[7] Youtube. 2020. Rendering Hyperbolic Spaces - Hyperbolica Devlog #3. [online] Available at: <https://www.youtube.com/watch?v=pXWRYpdYc7Q> [Accessed 6 November 2020].<br>
[8] Youtube. 2020. Non-Euclidean Geometry Explained - Hyperbolica Devlog #1. [online] Available at: <https://www.youtube.com/watch?v=zQo_S3yNa2w> [Accessed 6 November 2020].<br>
[9] Youtube. 2018. Non-Euclidean Worlds Engine. [online] Available at: <https://www.youtube.com/watch?v=kEB11PQ9Eo8> [Accessed 6 November 2020].<br>
[10] Steam. Antichamber. [online] Available at: <https://store.steampowered.com/app/219890/Antichamber/> [Accessed 6 November 2020].<br>
[11] Wikipedia. Stencil Buffer. [online] Available at: <https://en.wikipedia.org/wiki/Stencil_buffer#:~:text=A%20stencil%20buffer%20is%20an,RAM%20of%20the%20graphics%20hardware> [Accessed 6 November 2020].<br>
[12] Youtube. 2020. How do non-euclidean games work? | Bitwise. [online] Available at: <https://youtu.be/lFEIUcXCEvI?t=540> [Accessed 6 November 2020].<br>
[13] Steam. Superliminal. [online] Available at: <https://store.steampowered.com/app/1049410/Superliminal/> [Accessed 6 November 2020].<br>
[14] Unity. Unity Platform | Unity. [online] Available at: <https://unity.com/products/unity-platform> [Accessed 6 November 2020].<br>
[15] OpenGL. 2020. Opengl Overview. [online] Available at: <https://www.opengl.org/about/> [Accessed 6 November 2020].
