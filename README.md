# GDIM 31 Final: 3D
## Devlogs
### Milestone 1
I think the biggest problem for me was figuring out what the flow of the code was (as in what to code first, what I need to do, so basically planning). When I was coding for the Katamari and the Collectables, I was very confused on 
implementing the Collect method, as it was connected to the OnTriggerEnter method. I think the biggest issue I had was to figure out what I needed to call, how to do the trigger, and then debugging them. I didn't realize that I needed to actually assign the variables _rigidBody and _colliders first in the Start() method for the Collectables class, which I found out because of an error in the console. 
When I saw that it was a _colliders was an array, everything clicked for me. See, at the start, for my collectables I was using the ones in the models folder (no relevant components), not the prefabs folder (which mostly have 2 colliders in them). When I then used the correct ones, I noticed that they had two colliders, one of which had isTrigger enabled. 
This helped me realized that "Oh, I needed to use these all along, so my Katamari class's trigger actually work (instead of having one collider on the objects that would just make them fall into the ground if isTrigger was true), and then since there are multiple colliders, I need to foreach to disable all the ones in the array". 

### Milestone 2
A problem that occured was that the gekkos were glitching out. The problem was due to my terrain. See, my terrain near the center is extremely bumpy, so the code that 
calculates to where the gekko should run could not find a spot on the navmesh for it to go. I tried to solve this by changing the value in NavMesh.SamplePosition from 1.0f to 5.0f, since it would change where it detects, but it didn't really work. My thought process from here was to compare to the finished product.
I went to go and check the professor's finished project, and sure enough, the same bug occurs when you chase the gekko toward the bumpy uneven land. So, I just made my gekkos near flat land, and made the land flatter to minimize this issue. 


## Playtesting Reports
### Milestone 1
#### Report 1
Pretty well done. You got all the criteria for this milestone. I don't know if this is intended or not (I'm doing the 3D project) but your donuts disappear seemingly when they hit another object after being kicked (again if that's how it supposed to work just ignore this). There are the 2 random dots on the UI on the top left, just nitpicking honestly.  But yeah overall well done.

#### Report 2
Your game meets all the criteria for rubric 1 and it works as intended, so no problems there. There are some improvements I think that could be made. When I go to the very right side to kick the cake, there's no way for me to get out, so you might want to move the platform right above and left the cake a bit lower, or maybe increase the jump height.

### Milestone 2
#### Report 1
Hi! Your build seems to be working fine, except for some issues. 
 I get a little note on the top of the screen "ReferenceError: unityProfiler is not defined", but I don't know if that's relevant on your side or my side. 
Your music cuts out after a while. (I would assume this is because it isn't looped)
The NPC gameobject is not deleted after it hits something and is supposed to explode. 
Additionally, you need to add more obstacles. In Milestone 1, it says to have "multiple different obstacles". 

In regards on how to add an explosion vfx, you should create a ParticleSystem, and add the provided explosion material in the assets (or you could make your own). Then, you should tweak the particlesystem settings to your liking, and add an audiesource to play an explosion sound (that is also provided, or you can make your own). Then you make it a prefab, and attach it to your script componenets on the NPCS. 

#### Report 2
Hi! Your game seems to work, and meets the criteria. I love how you made it so you need to kick the brick wall to get to the cake (lowkey took me a while to figure that out LOL). Good work!

## Open-Source Assets
- [Ground textures and skybox](https://assetstore.unity.com/packages/3d/environments/landscapes/mountain-stylized-fantasy-environment-307488)
- [Quirky animals and animations](https://assetstore.unity.com/packages/3d/characters/animals/quirky-series-free-animals-pack-178235)
- [Building and RPG objects](https://assetstore.unity.com/packages/3d/environments/landscapes/rpg-poly-pack-lite-148410)
- [Dust cloud texture](https://assetstore.unity.com/packages/vfx/particles/fire-explosions/free-stylized-smoke-effects-pack-226406)
- [Sound effects](https://assetstore.unity.com/packages/audio/sound-fx/rpg-essentials-sound-effects-free-227708)
- [Jazz music](https://freesound.org/people/Mrthenoronha/sounds/518918/)