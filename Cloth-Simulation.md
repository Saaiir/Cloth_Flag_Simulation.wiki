# **Cloth plane in Blender**

**Step 1:** Install and open Blender (version 4.4) software or latest. You will see following display.

<p align="center"><img width="800" height="400" alt="0_blend" src="https://github.com/user-attachments/assets/a91b44d3-775f-4d8c-b3d8-4bd2d875aa8d" />    
  
**Step 2:** Select all objects and press `Del`.  
**Step 3:** Right-click anywhere in the viewport, go to **Mesh** → **Plane**.

<p align="center"><img width="800" height="400"  alt="1_blend" src="https://github.com/user-attachments/assets/a5b4e285-2243-46e6-9c2d-1753e2a3df4f" />  
  
**Step 4:** Scale the plane as per requirenment from the **properties** panel.  
  
<p align="center"><img width="800" height="400"  alt="2_blend" src="https://github.com/user-attachments/assets/135edded-0950-4698-a3db-8dc63a1277f0" />

**Step 5:** Select the plane and from top left menu, go to **Edit Mode**. The color of selected plane will change.

<p align="center"><img width="800" height="400"  alt="3_blend" src="https://github.com/user-attachments/assets/929caf8b-fb66-487d-981a-df9b0fe57148" />

**Step 6:** Bring the mouse cursor in the middle and near to top of one side, you will see single line appearing in middle either in vertical or horizontal direction depending upon the selected side.

<p align="center"><img width="800" height="400"  alt="4_blend" src="https://github.com/user-attachments/assets/e2d2a7fd-3c78-4545-82f3-d63bc643b7a9" />

**Step 7:** Rotate the middle mouse button, you will see multiple lines appearing on plane parallel to selected direction. Increase the lines as per requirenment.

<p align="center"><img width="800" height="400"  alt="5_blend" src="https://github.com/user-attachments/assets/d1a6dd07-6aa5-47e7-ae8a-81775d48e04f" />
 
**Step 8:** Now repeat same for other side.

<p align="center"><img width="800" height="400"  alt="6_blend" src="https://github.com/user-attachments/assets/7a1d88f0-66f8-42f4-adf2-ddf6195cef57" />

**Step 9:** From top left menu, go to **Object Mode**. The plane will now have multiple meshes.

<p align="center"><img width="800" height="400"  alt="7_blend" src="https://github.com/user-attachments/assets/240a8bd2-3ae4-4698-aceb-ce5b70412d52" />

**Step 10:** From the `file` menu, go to **Export** → **FBX(.fbx)**.

<p align="center"><img width="800" height="400"  alt="8_blend" src="https://github.com/user-attachments/assets/e01fda9d-0868-46da-a441-01f025eff060" />

**Step 11:** Select the desired folder location to save file at, name the file and then select → **Export FBX**

<p align="center"><img width="800" height="400" alt="9_blend" src="https://github.com/user-attachments/assets/8778a281-4a07-4da9-905e-d1d7151b877d" />

# **Cloth Simulation in Unreal Engine**

**Step 1:** Install and open Unreal Engine (version 5.6.0) software or latest, go to **GAMES** → **Blank**. Select the desired project location, name the project and hit **Create** .

<p align="center"><img width="800" height="400" alt="10_blend" src="https://github.com/user-attachments/assets/2cd3e43e-9771-4011-8b84-c6e6bbc242c2" />

**Step 2:** In the content browser (bottom-left), select the content folder, right-click anywhere in empty panel next to it and select **Import to Current Folder**.

<p align="center"><img width="800" height="400" alt="11_blend" src="https://github.com/user-attachments/assets/4bedd2f6-4cf2-463b-a8cc-db0b6288d689" />

**Step 3:** Choose the **.fbx** file exported earliear from Blender.

<p align="center"><img width="800" height="400" alt="12_blend" src="https://github.com/user-attachments/assets/e9d7963e-305d-4600-a14e-79f4d18038fd" />

**Step 4:** Once done, following window will pop-up.

<p align="center"><img width="800" height="400" alt="13_blend" src="https://github.com/user-attachments/assets/6a6aba07-4b86-4e12-a966-08643af0bbce" />

**Step 5:** Go to **Skeletal Meshes** → **Common Meshes** → **Force All Mesh as Type**. Select **Skeletal Mesh** and hit **Import**.

<p align="center"><img width="800" height="400" alt="14_blend" src="https://github.com/user-attachments/assets/d1545eba-e9f0-404f-a7ff-fbdf12b7137d" />

**Step 6:** Three files will be imported in contents folder with following formats: **Skeletal Mesh**, **Physics Asset**, and **Skeleton**.

<p align="center"><img width="800" height="400" alt="15_blend" src="https://github.com/user-attachments/assets/0183f7c6-cd20-42d8-9139-88e580d86423" />

**Step 7:** Now go to `Edit` menu and select **plugins**.

<p align="center"><img width="400" height="400" alt="16_blend" src="https://github.com/user-attachments/assets/f3e22392-169b-4ff3-8472-84f131cdc704" />

**Step 8:** Type **chaos** and make sure to enable **Chaos Cloth** plugin. If it is not already installed, then install it first.

<p align="center"><img width="800" height="400" alt="17_blend" src="https://github.com/user-attachments/assets/f29725d6-20e4-47ea-a78b-8c9533d73ac7" />

**Step 9:** Now right-click on **Skeletal Mesh** format file and select **Edit**.

<p align="center"><img width="800" height="400" alt="18_blend" src="https://github.com/user-attachments/assets/660755a0-103a-4d9f-be54-b2c05f97ad22" />

**Step 10:** New window will open, displaying imported plane. 

<p align="center"><img width="800" height="400" alt="19_blend" src="https://github.com/user-attachments/assets/b3965cd0-d4ab-45a8-9c9d-1533ee1099aa" />

**Step 11:** Right-click on plane, go to **Create Clothing Data from Section** → **Create**

<p align="center"><img width="800" height="400" alt="20_blend" src="https://github.com/user-attachments/assets/ef413dc3-257e-4a7b-98d9-06c559a91b79" />

**Step 12:** Now, you will see your **file name_Clothing_0** on top left under **Add Clothing** section. Once again Right-click on the plane, go to **Apply Clothing Data** → **file name_Clothing_0 - LOD0**.

<p align="center"><img width="800" height="400" alt="21_blend" src="https://github.com/user-attachments/assets/6bbac35c-4c36-4be0-af84-c1c600143783" />

**Step 13:** Now, select **file name_Clothing_0** from **Add Clothing** section. Click on **Activate Cloth Paint** from top right menu. Once done, it will change to **Dectivate Cloth Paint** button. Whole plane will look colored now.

<p align="center"><img width="800" height="400" alt="22_blend" src="https://github.com/user-attachments/assets/a010799c-e19d-438f-b984-c8775f769034" />

**Step 14:** From the left **config** panel, go to **Brush** and adjust the radius size accordingly. Once done, place the cursor on the plane, you will see circular shape with defined radius size having different color.

<p align="center"><img width="800" height="400" alt="23_blend" src="https://github.com/user-attachments/assets/44f79f1b-5026-4b9b-bea3-e2089a6f25be" />

**Step 15:** Now paint the plane as shown leaving slight areas from any side of choice unpainted.

<p align="center"><img width="800" height="400" alt="24_blend" src="https://github.com/user-attachments/assets/0be27f4c-741a-4007-876e-b079145debb6" />

**Step 16:** Now hit **Deactivate Cloth Paint** button.

<p align="center"><img width="800" height="400" alt="25_blend" src="https://github.com/user-attachments/assets/d946bb99-82a4-4806-975d-1212affd2753" />

**Step 17:** You will now see all areas of plane which were painted, as a simulated cloth.

<p align="center"><img width="800" height="400" alt="26_blend" src="https://github.com/user-attachments/assets/13669c19-623b-4cce-a299-cd43fd0760de" />

**Step 18:** From the side view, it can be seen that cloth is bended and not falling straight. In order to fix this, we need to paint the plane again but this time by increasing **Paint Value**. 

<p align="center"><img width="800" height="400" alt="27_blend" src="https://github.com/user-attachments/assets/a0dac7f1-e8ef-4ff9-82c8-125dc1448a61" />

**Step 19:** From the left **config** panel, go to **Tool Settings** and change **Paint Value** to **600** or above for better results.

<p align="center"><img width="800" height="400" alt="28_blend" src="https://github.com/user-attachments/assets/1f6f1aae-745d-4780-80e6-7b4ca432e0bb" />

**Step 20:** Paint the same areas of plane once again. This will apply new **Paint Value** on plane.

<p align="center"><img width="800" height="400" alt="29_blend" src="https://github.com/user-attachments/assets/533e0ee7-bf9f-4d1a-be4d-9fd266ccbfff" />

**Step 21:** Once done, cloth will fall straight without bending anymore.

<p align="center"><img width="800" height="400" alt="30_blend" src="https://github.com/user-attachments/assets/6d340245-a97e-4f9a-b423-3dd8aacb7ca2" />

**Step 22:** Side view of the same.

<p align="center"><img width="800" height="400" alt="31_blend" src="https://github.com/user-attachments/assets/5b5ab415-edfb-4def-8142-41c4c7998113" />

**Step 23:** Now save and close edit window.

<p align="center"><img width="400" height="400" alt="32_blend" src="https://github.com/user-attachments/assets/cb0e0079-5531-4477-9600-856d76c4fd8a" />

**Step 24:** Now, from the left panel, double-click on **PlayerStart**.

<p align="center"><img width="800" height="400" alt="33_blend" src="https://github.com/user-attachments/assets/f3ba9838-0ec8-4164-b451-726552ed2f0c" />

**Step 25:** Pick and drag **Skeletal Mesh** format file to the viewpoint and adjust the height accordingly.

<p align="center"><img width="600" height="400" alt="34_blend" src="https://github.com/user-attachments/assets/2f86eac4-c492-4800-ba74-d96f645f401a" />

**Step 26:** Cloth is ready to simulate. From top menu, click either on **Play** button or on **3 dots** and hit **Play** button. You will see the cloth simulation falling from horiontal position to vertical position.

<p align="center"><img width="600" height="400" alt="36_blend" src="https://github.com/user-attachments/assets/c8e28a9c-8c0b-46bf-b063-2cd9d7fe0d3f" />

**Step 27:** Now, in order to make it fell on something, add a new component from **Shapes**. In this example, **Sphere** is selected.

<p align="center"><img width="400" height="400" alt="37_blend" src="https://github.com/user-attachments/assets/c2f0862a-8902-42c9-b00f-6a7f7281adf2" />

**Step 28:** Adjust the shape right below the cloth center.

<p align="center"><img width="400" height="400" alt="38_blend" src="https://github.com/user-attachments/assets/765d0f38-033d-4698-a532-8ae5104e2cf2" />

**Step 29:** Now, from the right panel, select the added component. Go to **Physics** section.

<p align="center"><img width="400" height="400" alt="39_blend" src="https://github.com/user-attachments/assets/578598f1-8082-442d-860c-b9016091b032" />

**Step 30:** Go to **Collision Presets** → **BlockAll**.

<p align="center"><img width="500" height="400" alt="40_blend" src="https://github.com/user-attachments/assets/d957faaf-b983-4224-a56a-3ffc77a51720" />

**Step 31:** Similarly, select the cloth name from right panel and go to **Physics** section. Under **Clothing** enable **Collide with Environment** and **Force Collision Update**.

<p align="center"><img width="500" height="400" alt="41_blend" src="https://github.com/user-attachments/assets/98ca1259-a4f8-4436-a788-34efa54a0312" />

**Step 32:** Now right-click on **Skeletal Mesh** format file and select **Edit**. In left **Clothing** panel, go to **Config** → **Cloth Configs** → **ChaosClothConfig** → **Collision Properties**.

<p align="center"><img width="600" height="500" alt="42_blend" src="https://github.com/user-attachments/assets/ba038d94-3e03-4efc-ae2f-45b307ce2eb1" />

**Step 33:** Make **Collision Thickness** value 2 or greater. Enable **Use Self Collision Spheres** and make **Self Collision Sphere Radius** value **10**.

<p align="center"><img width="600" height=500" alt="43_blend" src="https://github.com/user-attachments/assets/109c5b4e-b381-4a5b-92ea-8df61bc8381e" />

**Step 34:** Paint the plane once again but this time from the remaining part which was previously not painted.

<p align="center"><img width="800" height=400" alt="44_blend" src="https://github.com/user-attachments/assets/5915fcdf-7eee-4457-85fa-b183a91a6528" />

**Step 35:** Make sure to enable **None** under **MASKS**. Save and close the edit window.
<p align="center"><img width="800" height=300" alt="45_blend" src="https://github.com/user-attachments/assets/2e2c6bc9-ae5e-4f32-a37d-5ae405470a18" />

**Step 36:** Now select the cloth again, from the right details panel, go to **Physics** section → **Physics** and enable **Simulate Physics**.

<p align="center"><img width="800" height=400" alt="46_blend" src="https://github.com/user-attachments/assets/83bc1387-8503-40dc-b0b2-3a05339934d5" />

**Step 37:** Run the simualtion once again.

<p align="center"><img width="600" height=400" alt="47_blend" src="https://github.com/user-attachments/assets/78fb71da-1682-450f-a478-a205f55b8303" />

**Step 38:** Cloth will fall on the created shape (spherical object in this case) and will deform accordingly.

<p align="center"><img width="400" height=300" alt="48_blend" src="https://github.com/user-attachments/assets/f86d253c-c166-4a6f-9269-544208c492ca" />

**Step 39:** Go to `file` menu and select **Save Current Level**.

<p align="center"><img width="400" height=400" alt="49_blend" src="https://github.com/user-attachments/assets/904c7c2d-f4e1-405b-886d-9edf733f239a" />

**Step 40:** Select folder location, write level name and hit **save**.

<p align="center"><img width="800" height=400" alt="50_blend" src="https://github.com/user-attachments/assets/b49e6232-a8fc-4f7e-b003-1a6fbc0661ca" />

Level will save as **.umap** format.

<p align="center"><img width="800" height=200" alt="51_blend" src="https://github.com/user-attachments/assets/8d24f96e-ccf1-4f2d-84d8-40b9103579db" />

Once saved, two new file formats (**Level** and **HLOD Layer**) will be visible in contents folder.

<p align="center"><img width="800" height=300" alt="52_blend" src="https://github.com/user-attachments/assets/23e73b20-68af-48d2-9819-486e826ac787" />

Exit after hitting **Save Selected**.

<p align="center"><img width="800" height=400" alt="53_blend" src="https://github.com/user-attachments/assets/362d7ab3-9e58-4dc0-b4dc-acf40a89f219" />

 