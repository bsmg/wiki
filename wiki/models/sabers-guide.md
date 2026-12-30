---
prev: false
next: false
description: Guide for creating Custom Sabers
---

# Custom Sabers Guide

If you would like to create your own custom sabers for Beat Saber you're in the right place.

:::tip NOTE
This guide is targeted at the latest supported version of Beat Saber. While it is not recommended, if you want to create
sabers for versions `1.44.1` and earlier, you need the outdated [MissRaynor's guide](../models/sabers-guide-old.md).  
:::

## Preparation

YOU MUST HAVE:

- An installation of Unity. It is recommended to use the same version of Unity that Beat Saber is on.
  - Start by installing [Unity Hub](https://unity3d.com/get-unity/download). If you need more information check the
    [Unity Installation Guide](https://docs.unity.com/en-us/hub/install-hub)
  - Download the correct version of unity from the [Unity Archive](https://unity.com/releases/editor/archive).
    Click on `All Versions` if you can't find it.
- A verified Custom Saber Unity project, we will be using the [CustomAssetProject](https://github.com/qqrz997/CustomAssetProject).
  Information on how to get the project is detailed in its [README](https://github.com/qqrz997/CustomAssetProject#readme).
- A 3d model file of the saber of your choice. The most common and acceptable file formats are .obj and .fbx files.
  You can download your saber from 3d model hosting/showcase sites like Sketchfab or turbosquid.

Optional:

- A 3D modeling software like Blender is a good free option, or 3dsmax if you have a license for it
  (educational license is fine).
- An image editor such as [Photoshop](https://www.adobe.com/products/photoshop.html), [paint.net](https://paint.net/),
  or [GIMP](https://www.gimp.org/downloads/) all work if you want to make your own saber texture.

## Using the Project

Once you've downloaded the zip, extract its contents to a sensible location, and move over to Unity Hub.

### Unity Hub

First, check that you have the correct version of Unity installed. You can check this in the `Installs` tab on the left.

![Unity Installs](../.assets/images/models/sabers-urp/unity-installs.jpg)

To add the asset project, go to the `Projects` tab and use the add dropdown to add the project from disk.
Locate the folder you extracted the project to and select the folder that contains the project files.

![Add Project](../.assets/images/models/sabers-urp/unity-add-project.jpg)

If you did it correctly the project will appear in the list and display the correct unity version. Clicking on this
will open the project.

![Viewing Unity Project](../.assets/images/models/sabers-urp/unity-projects.jpg)

### Inside the Project

Upon opening the project, you should see something like this:

![Asset Project View](../.assets/images/models/sabers-urp/asset-project.jpg)

The first thing you'll want to do is set up your settings.

- Open settings with the settings button on the overlay or navigating to `Window/BS Asset Project/Project Settings`
- Set your author name and Beat Saber path, which will be used to export the asset straight into your Beat Saber
  installation

That's all for mandatory setup.

![Project Settings](../.assets/images/models/sabers-urp/project-settings.jpg)

### Making the Saber

Now we can start setting up your custom saber. Since this isn't a modeling guide, we're assuming you already have a
3D model ready. Your model is probably in the form of a `.obj` or `.fbx`.

Drag the file into the Asset Explorer to import it. To make a prefab, right-click the model and then
`Create > Prefab Variant`. Double-clicking the prefab will open it in the scene view.

![Model Prefab](../.assets/images/models/sabers-urp/model-prefab.jpg)

To get the right appearance, you'll need to use a material with a shader that is Beat Saber compatible. The project
will have some included, but most people may want to use their own custom shaders. Beat Saber uses the alpha channel to
create bloom post-processing. Normal opaque materials will have an alpha of 1, resulting in pure white.

- Create a material by right-clicking the Asset Explorer and then `Create > Material` then selecting its shader
- Assign the material to your model by either dragging it to the model or selecting the mesh and assigning it directly
  in the inspector
- Your model should be pointing forward, which is in the same direction as the z-axis, or the blue arrow

The example is using a simple unlit shader for the saber handle, and a custom glowing shader for the blade.

![Model Scene](../.assets/images/models/sabers-urp/model-scene.jpg)

We're going to briefly cover making a material for a custom trail. For a simple trail, all you need is an appropriate
monochrome texture, which you could create in an image editing software and then importing it into Unity. Then, use a
trail shader to create a new material using your texture.

![Trail Texture](../.assets/images/models/sabers-urp/trail-texture.jpg)

When you import your trail texture you must set the `Wrap Mode` in its import settings to `Clamp`, otherwise the trail
texture will have edges where you don't want them.

![Trail Import Settings](../.assets/images/models/sabers-urp/trail-clamp.jpg)

Return to the scene view with the back button in the top left, and open Saber Tools from the overlay. From here we can
create a functional template for our custom saber. Assign your prefab and your trail material.

Note that you can have different templates for left and right sabers, but if you want your sabers to be the same, just
use the left saber. Click `Create Template` when you're done.

![Saber Tools Window](../.assets/images/models/sabers-urp/saber-tools.jpg)

The box around the saber is roughly the scale of the default saber in game. You may have to alter the position or scale
of your model slightly to fit the guides.

![Saber Guides](../.assets/images/models/sabers-urp/saber-guides.jpg)

Now you'll notice the saber blade is white, so let's give it some color. Changing the color of the material won't work,
because both of your sabers in game will share the same material and end up the same color (unless that is your desire).

Select the object you want to be colored - it must have a `MeshRenderer` component on it - and in the inspector go to
`Add Component` and find `MaterialColorer`. The idea of this is to allow you to specify any shader property name on any
material on your mesh and apply any color from the player's active color scheme to it.

![Colorer](../.assets/images/models/sabers-urp/colorer.jpg)

You will usually leave the defaults as they are, but remember to change the property name if your shader has a different
name for its main color.

Since this is a left saber we set `Color Scheme Type` to `Left Saber`, which should turn it red. If, like this, you only
have a left saber, when the saber is created in-game, the right saber will use the opposite color scheme color
automatically.

![Colored Blade](../.assets/images/models/sabers-urp/colored-blade.jpg)

It's worth noting that custom trails have their own `TrailColorer` component because we don't have access to the trail's
mesh renderer in Unity. If you created the saber through the Saber Tools, it will have attached a colorer to the trail
already.

### Exporting

Open the exporter window from the overlay. The exporter will look for any `SaberDescriptor` components in the scene and
show them in a list.

![Exporter Window](../.assets/images/models/sabers-urp/exporter.jpg)

By clicking `Select` the object with the descriptor will be selected, use this to check the name,
author name, cover image, and left or right sabers are correct.

![Saber Descritor](../.assets/images/models/sabers-urp/saber-descriptor.jpg)

If there are no issues, clicking `Export` should send the custom saber file over to your game. You can quickly launch
Beat Saber from the overlay to test it.

:::danger IMPORTANT
You should also test your sabers in your VR headset, as the single-pass stereo rendering may have an undesired effect if
you are using your own shaders
:::

![In Game](../.assets/images/models/sabers-urp/in-game.jpg)

**Once you've got your new sabers working**, you can [upload them to BeatMods](https://beatmods.com/create/asset)
if you want to share them with the world.

## Advanced

This section will explain some mechanics that aren't part of the previous section.

### Colorers

The `MaterialColorer` is briefly touched upon in the previous section but there are some more details worth covering.

- `Material Index` is for when the attached `MeshRenderer` has multiple materials.
- This also means you can have any amount of `MaterialColorer` components attached to a single object
- You can select an environment/light color, and enable `Use Color Boost Events`, which will automatically toggle the
  color when the map's lights have a color boost event.
- Multiplier color is always applied to the color given to the property

The `TrailColorer` is very similar to the `MaterialColorer` but the saber trail renderer acts slightly different because
of its mesh's dynamic nature.

- Enabling `Apply To Vertex Color` will not only apply the color to the property, but also to the trail mesh's vertices.
  If there are multiple colorers with this enabled, only the last colorer will matter

### Event Manager

The `EventManager` component can be added to your saber to activate certain triggers i.e. an animation when in-game
events happen. This component should be added to the saber GameObject, but not the root/descriptor.

In addition, there are also the `ComboReachedEvent` and `EveryNthComboFilter` components that have events just like
`EventManager` but also let you specify at what combo or at every number of combo to trigger the event.

### Custom Trail

The `CustomTrail` component can be used any number of times on a saber, and is used to tell the custom saber mod how
to generate a trail.

Each trail has `Top` and `Bottom` transforms. You should create two separate GameObjects and position them where you
want the trail to start and end. This declares the position and width of the trail. The `Length` is the duration in
seconds of how long it takes for the very end of the trail to travel to the saber's present position. The default
saber uses a length of 0.4 seconds.

### Animation

If you want your sabers to play a certain animation, you need to use an `Animator` component. This will allow you to
better manage what animation you're making, in addition to letting you control how the animation transitions/triggers
using the Event Manager. [More information on the animator component can be found in the unity docs here](https://docs.unity3d.com/Manual/class-AnimatorController.html).

### Materials

While it wasn't created for URP, some valuable information on making materials can be found in
[gamesequence's guide to materials](./materials-guide.md).
