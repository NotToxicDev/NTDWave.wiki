# Welcome to the Java Game wiki!

Java Game is my first game made without a game engine.
It's simple, you dodge the boxes.
every 10 levels, a boss spawns.
Just Survive.

# Installing

## Beta / Full build: <br>

**Reqires JRE 17.**

1. Download the .jar file from github
2. Open the file<br><br><br>

## Dev build (uncompiled): <br>

**Reqires JDK 17 & VSCode Java extension pack**

1. Download the source code from github
2. Unzip the zip file
3. Open it in vscode and press `F5` to run it in vscode.<br><br><br>

# Modding

To mod the game, download the source code and in "Game.java" there is a few lines that say 
```java 
public static String v = GameMeta.ConstructGameMeta(1, 0, "dev", 10); 
public static String m = ""; 
// Construct mod 
// GameMeta.ConstructModMeta("modName", 1, 0, "dev", 1);
```
replace that with 
```java 
public static String v = GameMeta.ConstructGameMeta(1, 0, "dev", 10); 
public static String m = GameMeta.ConstructModMeta("modName", 1, 0, "dev", 1);
```
to init your mod. (this is only so the mod name will show in places that it should)
