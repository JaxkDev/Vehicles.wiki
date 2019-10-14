# Stage 8 - Coding

### THIS STAGE IS VERSION SPECIFIC, THIS HAS BEEN UPDATED FOR `Vehicles v0.0.2` and nothing else.
<hr />

<br />

**_Step 1_**
- Great news, your at the last stage before you can see and use your new vehicle !
- Firstly you probably want to work off the blank class that comes with the plugin.
- Download this file into `plugin_data/Vehicles/` ([FILE LINK](https://raw.githubusercontent.com/JaxkDev/Vehicles/master/resources/Vehicles/BLANK.php))
- Rename the file to the name of your vehicle (_no spaces_) eg `MyCar.php`
- Because of the loading process the class name must be the exact same as the file name so on L(ine).25 change `BLANK` to your file name in my case its `MyCar`.

![ClassName](https://cdn1.imggmi.com/uploads/2019/10/14/5a4040cfdfddf14ae35429d21d4f23fb-full.png)

- Now, down on L.42 this string is the name used when listing/registering/spawning the vehicle so essentially what the user will have to type to spawn it (_NO SPACES, USE `-` to split_), in my case its going to be something like `My-Car`.

![CommandName](https://cdn1.imggmi.com/uploads/2019/10/14/38b737c732423eb9671398aed6a30427-full.jpg)

- Now on L.47 this string is important !
- It must be the exact same name you put inside the `Design_Manifest` (_NOTE, you can make multiple vehicle class's that use the same design_)

![DesignManifestHL](https://cdn1.imggmi.com/uploads/2019/10/14/7d491c118df1d779946eb8423b21c6e8-full.png)

- So for me as shown above my design name is `My-Car-Design` so that's what i put here:

![DesignName](https://cdn1.imggmi.com/uploads/2019/10/14/bb143722a8bb34333008714964aa0629-full.png)

- So go ahead and save the file, and start the server with PM-MP Debug enabled, you should see this:

![LoadedExternal](https://cdn1.imggmi.com/uploads/2019/10/14/b8fe39a50065168c0c0ea5c60e552dab-full.jpg)

![InGamePrev](https://cdn1.imggmi.com/uploads/2019/10/14/120e20bad69a0613b0b8553b9f8fa557-full.png)

### If you get errors its because you didnt read Stage 8 carefully (the stage's are correct i ran through them myself.)

<hr />
<br />

**_Step 2_**
- **THE LAST STEP !**
- If you tried to sit or drive in the previous stage you would have noticed that you cant, because the size is 0,0 (not there).
- So we need to adjust all the values:
- Obviously the scale shown in that picture is the default `1` and that's a bit small, so lets leave that at `2.5` on L.38
- The values are hard to be determined and near impossible to be accurate but for width and height i have used `0.7` (_you will notice the shadow appear and the tag to be on top not in the vehicle_) on L.26/27
- Because my vehicle has no room for passengers we will not add a passenger seat so you can remove L.34 (_Unless you think you can squish a person behind the driver..._)
- So now go ahead and try it in-game.
- Pretty cool right, drive-able at least.
- The last two things i will tell you about is the Y on the driver position is slightly high, so we can lower it to about `-0.3` on L.33 you have to change the vector (_format: X,Y,Z_):

![DriverPos](https://cdn1.imggmi.com/uploads/2019/10/14/c8df304aaa289633227f9d82039471d7-full.png)

# Notice: If your having problems and cant relate clearly i have uploaded the vehicle i made onto the wiki repo [here](https://github.com/JaxkDev/VehiclesWiki)

<hr />
<br />

**Step 3**

- This stage is only required if you change the model after trying it out in-game.
- Do you remember the number on the end of the geometry name, `geometry.MyCar.1` thats there because the client cache's the geometry data so if you changed the geometry and tried to see it in game it will still be using the old geo data/model.
- So when editing the model and trying it, CHANGE THE NUMBER on both the geometry file and the `design_manifest.json`
(_I increment the number by one_)

<hr />

**Thats all the stages completed, Congratulations !**

<hr />

_If you have any suggestions/issues regarding the wiki please open a issue [here]
(https://github.com/JaxkDev/VehiclesWiki/issues/new)_