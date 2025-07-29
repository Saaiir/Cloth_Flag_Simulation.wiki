# Flag Simulation in Unreal Engine

**Step 1.** Now in the same contents folder, create a new folder. Right-click in the content browser window and select **New Folder**.

<p align="center"><img width="800" height="400" alt="1_flag" src="https://github.com/user-attachments/assets/94f11a46-7045-4912-95f0-d78c96521e52" />

**Step 2.** Name the folder, inside the folder right-click and select **Import to Current Folder**.

<p align="center"><img width="800" height="400" alt="2_flag" src="https://github.com/user-attachments/assets/26b0b03d-86b4-4abd-987c-9abfe4b98c97" />

**Step 3.** Select the same **.fbx** file exported from Blender.

<p align="center"><img width="800" height="400" alt="3_flag" src="https://github.com/user-attachments/assets/05dd3508-2cc5-4e3e-834b-3dc49e03d12e" />

**Step 4.** Under **Skeletal Meshes** section, go to **Common Meshes** and select **Skeletal Mesh**.

<p align="center"><img width="800" height="400" alt="4_flag" src="https://github.com/user-attachments/assets/884efa71-9b81-45e9-b29f-dcf9e3834ae3" />

**Step 5.** **Skeletal Mesh**, **Physics Asset** and **Skeleton** format files will be imported in the folder.

<p align="center"><img width="800" height="400" alt="5_flag" src="https://github.com/user-attachments/assets/f909ac66-5f9a-44d7-8f41-46739541c08c" />

**Step 6.** Now paint the plane as was explained in Cloth Simulation Part.

<p align="center"><img width="800" height="400" alt="6_flag" src="https://github.com/user-attachments/assets/1686c39d-47f2-4688-ab03-b5364b596376" />

**Step 7.** **Deactivate Cloth Paint** to make plane into cloth.

<p align="center"><img width="800" height="400" alt="7_flag" src="https://github.com/user-attachments/assets/9c7bec3f-855c-49e5-b370-8dddadf6e3ac" />

**Step 8.** Double-Click on **PlayerStart** from the right side details window.

<p align="center"><img width="800" height="400" alt="8_flag" src="https://github.com/user-attachments/assets/5d487d2e-1484-4436-9d4e-abad20e490b9" />

**Step 9.** Add the actor component from **Add Component** → **Geometry** (Cylinder is selected in this example).

<p align="center"><img width="800" height="400" alt="9_flag" src="https://github.com/user-attachments/assets/c6eaf3e1-12dd-4a12-af3c-b5e6b3e17390" />

**Step 10.** Select the cylinder, go to **General** section and adjust the **Scale** as per requirenment to make a pole like structure.

<p align="center"><img width="800" height="400" alt="10_flag" src="https://github.com/user-attachments/assets/a6c508cb-fabe-4f6d-8b2a-f6d38fad2930" />

**Step 11.** Now, pick and drag **Skeletal Mesh** format file into 3D viewport.

<p align="center"><img width="600" height="400" alt="11_flag" src="https://github.com/user-attachments/assets/5dee80e0-e82c-47cb-91ce-3c9cbfb8d368" />

**Step 12.** Simulate to see flag falling in one of the direction.

<p align="center"><img width="600" height="400" alt="12_flag" src="https://github.com/user-attachments/assets/0822a05c-6343-4f3d-a006-42f3ddb6dbc0" />

**Step 13.** Turn off simulation and select the flag actor. Press **E**. Direction changing arrows will appear on flag actor.

<p align="center"><img width="600" height="400" alt="13_flag" src="https://github.com/user-attachments/assets/24a93ea5-28c6-4bf6-96ff-7ab8282d31a6" />

**Step 14.** Select and rotate the required arrow in the direction such that it aligns with the pole. 

<p align="center"><img width="600" height="400" alt="14_flag" src="https://github.com/user-attachments/assets/4a6368f5-ef57-4054-83df-92b6255cba0e" />

**Step 15.** In this example, flag is rotated 90 degrees.

<p align="center"><img width="600" height="400" alt="15_flag" src="https://github.com/user-attachments/assets/392eb470-ed23-4d82-b803-286429be3ffc" />

**Step 16.** Now drag the flag such that unpainted area merges into the pole.

<p align="center"><img width="600" height="400" alt="16_flag" src="https://github.com/user-attachments/assets/a97df24b-4f21-43be-b33c-f4af6ced3a93" />

**Step 17.** Now make flag and pole a single body. Select pole and flag, right click and hit **Group**

<p align="center"><img width="800" height="400" alt="17_flag" src="https://github.com/user-attachments/assets/5093873d-aad5-42f4-b4a0-d204503816be" />

Now they will look like a single body which can be moved along togather.

<p align="center"><img width="800" height="400" alt="18_flag" src="https://github.com/user-attachments/assets/daa26b0f-ec60-4180-b5db-55c5500bd617" />

**Step 18.** Run the simulation and flag will fall.

<p align="center"><img width="800" height="400" alt="19_flag" src="https://github.com/user-attachments/assets/7d771eab-f508-471f-bdc8-f7cf10ac5989" />

**Step 19.** Go to `Window`menu and select **Place Actors**.

<p align="center"><img width="800" height="400" alt="20_flag" src="https://github.com/user-attachments/assets/e5cb0a9e-b9e3-4cb7-82f8-c4029c19bca2" />

**Step 20.** Type **wind** and select **Wind Directional Source**.

<p align="center"><img width="800" height="400" alt="21_flag" src="https://github.com/user-attachments/assets/9c02710c-d26e-402b-bafd-d0a37ff632cd" />

**Step 21.** Select wind source and go to **All** section. Find **Wind Directional Source Component** and increase the **speeed**. **10** is set in this example.

<p align="center"><img width="600" height="400" alt="22_flag" src="https://github.com/user-attachments/assets/167a31fe-1f33-49fa-954e-e19927f5e21f" />

**Step 22.** Now simulate again and flag will be flying in the wind direction.

<p align="center"><img width="600" height="400" alt="23_flag" src="https://github.com/user-attachments/assets/5094f4d1-50f6-40ea-b67b-ea50e5e250b0" />

**Step 23.** Go to `File`menu and select **Save Current Level**.

<p align="center"><img width="800" height="400" alt="24_flag" src="https://github.com/user-attachments/assets/85c99685-3511-4604-94c7-ab110ee6896f" />

**Step 24.** Write level name and hit **Save**.

<p align="center"><img width="800" height="400" alt="25_flag" src="https://github.com/user-attachments/assets/fd17caf3-4e6d-478a-95a1-5160ce4d574b" />

**Level** and **HLOD Layer** file formats will appear in same folder.

<p align="center"><img width="800" height="400" alt="26_flag" src="https://github.com/user-attachments/assets/690674f1-4e86-4156-b4b3-9e5e105cd629" />

**Step 25.** Exit after hitting **Save Selected** 

<p align="center"><img width="800" height="400" alt="27_flag" src="https://github.com/user-attachments/assets/c5c81b82-6cc6-4df3-bd29-a23b3b9af13c" />