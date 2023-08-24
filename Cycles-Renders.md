ldr_tools_blender is designed to take advantage of Blender's Cycles rendering engine to create photorealistic renders. This guide walks through how to set up and render a basic scene as well as useful tweaks for optimizing render quality.

## Importing the Model


## Camera


## Creating a Backdrop
This step is optional but can help renders feel more believable. A curved backdrop model will catch shadows as well as add soft bounced lighting to the model, recreating the effect of a photography studio. 

Start by adding a plane to the scene with Shift + A > Mesh > Plane. Select the plane and press tab to enter edit mode. Press 2 on the keyboard to enter edge selection mode or click the edge icon. Select and edge of the plane and extrude it twice using the extrude region tool or using the shortcut E+Z. Press tab to exit edit mode or use the mode drop down.

Add a subdivision surface modifier to the plane in the modifiers tab. This will smooth out the transition between faces similar to an actual backdrop. It's also important to right click the plane and select "Shade Smooth" for best results.

This is also a good time to adjust the plane to fill the render. Scale the plane or adjust its vertices or edges in edit mode until they extend past the edges of the rendered region. It's a good idea to make the backdrop model larger than necessary in case the camera needs to be adjusted later. Depending on the camera angle, it may also be helpful to rotate the backdrop to face the camera.

Click the ground plane and add a new material in the materials tab. The default white color is a good starting choice. While it may be tempting to set the color to pure white (1.0, 1.0, 1.0), this is unrealistically reflective. A brightness value of 70-80% will match the brightness of paper or cloth. If the shadows are too dark, increase the environment lighting brightness in the world tab or increase the exposure under Render > Color Management. The backdrop also doesn't have to be white. Colors like black or red can create an intense image that may work well for certain scenes.

## Lighting

## Render Settings
The output tab controls the resolution of the final render. It's important not to set this too high since increasing the resolution has a dramatic impact on render times. For creating high resolution renders, it can be helpful to set the resolution scale to a value like 50% or even 25% when testing. This makes test renders much faster when experimenting with camera or lighting changes. Set the resolution scale back to 100% for the final render. 

## Rendering
Rendering requires a camera to be active. Select the desired camera and press 0 on the numpad to set it as active. This can also be done by right clicking the camera in the scene and selecting "Set Active Camera". When ready to render, hit F12 to render the scene. 

## Color Management

## Transparent Renders