# Stage 7 - Manifest

### THIS STAGE IS VERSION SPECIFIC, THIS HAS BEEN UPDATED FOR `Vehicles v0.0.2` and nothing else.
<hr />

<br />

**_Step 1_**
- Great news, you have successfully modelled your first vehicle, but its not in the game _yet_.
- Lets start by exporting the files from BlockBench, once you have everything ready go to `File->Export->Export Bedrock Geometry` as shown below:

![ExportButton](https://cdn1.imggmi.com/uploads/2019/10/11/8881acefd1f6efbd9f5c58ae9ae54164-full.png)

- Now go into the directory where your PocketMine-MP installation is and then into `plugin_data/vehicles/designs` you should see a few .json files in there this is where you can save the geometry file like shown:

![ExportPath](https://cdn1.imggmi.com/uploads/2019/10/11/23a1a7fe90dd6b8622fac7a28e183ef0-full.png)

- Now to save the 'Texture'/'Design' you probably didnt save the texture in that directory you just saved the geometry so go ahead and save again but by right clicking then `Save As` so you can save it in the right directory,

![ExportTexture](https://cdn1.imggmi.com/uploads/2019/10/11/67856e724011cd6af92320177cb4edfe-full.png)

- Then going to the exact same folder save it (_NOTICE You wont see any other png files because the defaults are provided as json for servers without GD library installed._)

![ExportTexturePath](https://cdn1.imggmi.com/uploads/2019/10/11/555a9cde1f0db3270b9433d102ab7064-full.png)

<hr />
<br />

**_Step 2_**
- Congratulations your so close to finishing your first vehicle.
- You can now close BlockBench and open your chosen IDE and open the `vehicles` folder in `plugin_data`.
- (_I will be using [PHP-Storm](https://www.jetbrains.com/phpstorm/) but you can use anything._)
- Open up your geometry file you saved in Step 1 it should look exactly like this if you followed the guide completely:

![GeometryData](https://cdn1.imggmi.com/uploads/2019/10/11/00d70442cabf17ab7596d869eb165500-full.png)

- Alright leave that file open we will need it later, for now go and open `Design_Manifest.json`.
- Right at the bottom you should see this part:

![EmptyManifest](https://cdn1.imggmi.com/uploads/2019/10/13/623762d4cb63c810bf318c8d66b1d707-full.png)

- Now we need to add another entry to the array for our new design so make a new one that should look like this (blank):

![BlankMnaifestEntry](https://cdn1.imggmi.com/uploads/2019/10/13/556b8ee4c3dd2bfd22bcf8226fd1a7c8-full.jpg)

- Right each of those values are different and mean different things:
- name: "Unique name of the design, eg 'My-Car-Design'"
- designId: "A random UUID, eg '4e8c757b-63e2-476c-8560-1c0d19d4cb7b'" (_You can generate one by going to [here](https://www.uuidgenerator.net/) and copying the long UUID it generates._)
- designFile: "The file name your texture/UV map is in, eg 'MyCar.png' in my case."
- geometryName: "the name inside the geometry file next to the word `identifier`, eg 'geometry.MyCar.1' in my case."
- geometryFile: "The file name which you should have already opened, eg 'MyCar_Geometry.json' in my case."

- By putting this all together it should look like this:

![FilledManifest](https://cdn1.imggmi.com/uploads/2019/10/13/09a6d78c07d980dc93312f01bcd79ecf-full.png)

- Now, go into `pocketmine.yml` at the very first directory where plugin_data is.
- And enable debug by changing the level to 2:

![PMMPDebug](https://cdn1.imggmi.com/uploads/2019/10/13/585eb2e5303f11645eeef8b20303b1f7-full.jpg)

- Now save the files you modified and start the server.
- If you get this showing:

![LoadedDesign](https://cdn1.imggmi.com/uploads/2019/10/13/fd68b3c28974482129fcfc6af050dfd0-full.png)

- Its working, if not go back and check everything.
<hr />

**Thats all for *Stage 7* you can now head over to [Stage 8](https://github.com/JaxkDev/Vehicles/wiki/Creation_Vehicles_8)**