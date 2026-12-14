# MCRealm

[MCRealm](https://github.com/MCRealm)

World management plugin.

### Overview

This document outlines the concept of the MCRealm architecture.  
It is a network structure divided into multiple parallel universes, or sharded universes, that are entirely independent of one another.

### What it is

MCRealm is an environment divided into several different realms.  
Each realm is completely isolated, ensuring absolute data separation.  
Character data, inventories, economic progress, and gameplay statistics are strictly confined to that specific realm alone.

### How it works
A single realm can contain multiple sub worlds within itself.  
However, when a player enters any world within a specific realm, all their data is completely bound to that exact realm.  
Farming, building a house, or obtaining items in Realm A will have absolutely zero impact on the player's character in Realm B.  
If a player moves to a different realm, it is exactly like starting a brand new game in another universe.

### Summary

MCRealm is an architecture focused on the absolute data isolation of each individual universe.  
It is ideal for managing segmented player groups, running seasonal servers, or providing private worlds where data from different realms never intertwines or mixes.

Projects here are built with AI agent support.
