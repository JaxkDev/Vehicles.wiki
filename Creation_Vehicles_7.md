# Stage 7 - Manifest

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

<hr />

**Thats all for *Stage 7* you can now head over to [Stage 8](https://github.com/JaxkDev/Vehicles/wiki/Creation_Vehicles_8)**