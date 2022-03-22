# How to add dynamic bones to custom skins for the base RoR2 characters

This tutorial assumes you already know how to create a custom skin using [KingEnderBrine's tutorial](https://github.com/risk-of-thunder/R2Wiki/wiki/Creating-skin-for-vanilla-characters-with-custom-model)(specifically the YouTube version) and will use their skin building package as a base. You should also have a little coding knowledge as some small changes have to be made to code for each project.

You will also need your own copy of the [DynamicBones](https://assetstore.unity.com/packages/tools/animation/dynamic-bone-16743) scripts and a basic understanding of how to use them.

You will also need to download and extract the DynamicSkinScripts.zip that is located in this repository.

## Setting Up the Model

There are two ways to add dynamic bones to a model.
The first is to add the bones directly to the base armature. This is used to add physics to parts of the base mesh, things like tails, ears, hair(as part of the same mesh), breasts, etc.

We will call these '_Internal Modifications_'
An example of that looks like this:
![](https://i.imgur.com/WxHWFCo.png)
I usually name the start of these new bones with "Base" so I can easily find them later

The second is to add the bones to a additional mesh that will be attached to the character later. This is used for things like clothes, capes, hair(as a separate mesh), etc.

We will call these '_External Modifications_'
An example of that looks like this:
![](https://i.imgur.com/1VXnYHP.png)
Notice how the skirt is a separate mesh from the base model.

### **Potential Issue: Some characters have weapons that are weighted to bones in the character's armature, like Huntress' bow or Railgunner's Backpack and Rifle. If you are modding a character like this then you will need to also export these meshes from your modified model file as it will have the correct bone positions. Otherwise the weapon may end up skinned to the wrong bones.**

 **NOTES:**
 * **The position of the root bone of the armature for this mesh needs to match the position of the bone we will be parenting it to on the base model.**
 * **The armatures for these needs to have the word 'Armature' in it somewhere, the script uses this to easily find the armature when needed** 



Make sure your mesh has been weighted with the new bones and then export it the same way you would for any other custom ror2 skin.

## Working in Unity

Set up a unity project with KingEnderBrine's skin builder package like you would for a regular RoR2 skin. You can set up most of the SkinModInfo and SkinDefinition like you would for a regular RoR2 skin.

### Setting up the Prefabs
You will need to create prefabs of the new bones/meshes that will be loaded into the game alongside the base model.

**NOTE: Make sure to name your Prefabs something easy to find later**

Drag and drop the model into the hierarchy view, right click on it and click 'unpack completely'.
Next, we need to find the modifications we made and make them into prefabs. Each modification will require it's own prefab.

For Internal Modifications, the prefab should consist of just the bones that were added to the base. So just select the root of the new bones and drag it into the Project window to create a prefab. 

For External Modifications, right click and click 'Create Empty'. Select and drag the armature and mesh for the modification into this new object to parent them to it and drag the object into the Project window to create a prefab.

**NOTE: Make sure to replace the material used by the Mesh Renderer on the mesh for these modifications with a material using the RoR2 shaders**

The end result should look something like this:

![](https://i.imgur.com/QLO2C4c.png)

Make sure to add all of these prefabs to the 'Additional Resources' section of the SkinModInfo that you created.

### Setting up the Dynamic Bones
I won't go into detail about how to set up dynamic bones as there are many tutorials online for that, though I will give some notes for setting it up in the context of this specific application

* Add the Dynamic Bone scripts to the top-most parent object in the model's hierarchy. This lets you move the entire model around to test the all the bones in play mode.
* The DynamicSkins Script doesn't fully support the distribution curves yet. It imports the position of the keyframes, but the weighting and tangents will likely be off
* The DynamicSkins Script does not support distance disable yet.

### Setting up the Code
Press the button to build the dll on the SkinModInfo if you haven't already in order to generate SkinNamePlugin.cs
(SkinName is the name of your mod in SkinModInfo, so if you named it MyAwesomeSkin, the name of the file would be MyAwesomeSkinPlugin.cs)

Drag all the files from DynamicSkinsScripts into the same folder as SkinNamePlugin.cs

Open up ModularDynamicSkinTemplate as we need to make changes to it

**Step 1: Replace Names**
Find the names marked in yellow below. These we have to replace with the ones generated in SkinNamePlugin.cs so copy and paste from there into here.

![](https://i.imgur.com/B9MKInz.png)

Examples of what those names look like in SkinNamePlugin.cs

![](https://i.imgur.com/DtkRx4I.png) 
![](https://i.imgur.com/aW12iFw.png)

**Step 2: This is where the fun begins**

For each modification that you want to make, (You should already have one prefab for each one), you want to add a declaration for it here.

![](https://i.imgur.com/GhAQUvK.png)

Then go down to here:

![](https://i.imgur.com/OTCwpzi.png)

Where we will make some changes to the Modification() constructor for each modification.
* The first value is the name of the prefab. Make sure this matches the name of the prefab that put in 'Additional Resources in the SkinModInfo
* The second value is the name of the bone that we are parenting the prefab to. This is usually something lower case like "pelvis" or "head" and is usually the name of the object the prefab is parented to in the model you have in the Unity Scene. 
* The third value is the name of the body for the character we are replacing. This is the same name as the one passed into the SkinDefinition for your skin. i.e. "MageBody", "CrocoBody", etc.
* The fourth value is whether or not the modification affects the base model. Inner Modifications should be set to true. Outer Modifications should be set to false.
* The fifth value you do not need to touch. leave it as assetBundle.

Next we go to the line below where we are adding the dynamic bone data to the modification. To make this easier I have included a Dynamic Bone Reader script. You should be able to add that to any object in the scene, preferably the one with the dynamic bone script(s) on it, drag and drop a dynamic bone script from the inspector into the bones field and hit the "Print" button which displays a string in the TextArea above that you can copy and past underneath your modification constructors. 
Make sure you assign the correct bone data to the correct modification

And finally, make sure to add the modifications to the modification list by typing 'ModificationList.Add(ModificationName);' for each modification

The end result should look similar to this: 
![](https://i.imgur.com/34ScDLS.png)

NOTE: Make sure that if you are using the root of the prefab as the root for your dynamic bones that they are using the same name as the root of the prefab takes the name of the prefab.

# Building
Everything should be set up and you should be able to hit the build button in your SkinModInfo to finally build the dll and test it.

## Troubleshooting
I'll list some common issues that I came across when working on this and how to fix them.

1.  Model looks like a stick figure when I load it into the game: 

Check the Scale in the Import settings from your modeling software to Unity. Sometimes it's set really small.

2. My Model isn't appearing in game:

Check that you spelled the names of the prefab, parent bone, and body name correctly. There will usually be an exception in the debug log if the mod failed to find any of these

3.  Help, my mesh is all tangled looks like this!
![](https://i.imgur.com/kZOlcwe.png)
This is likely caused by a mismatch between the bone order the mesh expects and what we gave it. If you have an armature in one of your prefabs that splits into two or more children try reordering the children and trying it again.

If you come across any other issues or have some questions about DynamicSkins feel free to ask me on the Risk of Rain 2 Modding Discord. My username there is Minicooper237#4923 