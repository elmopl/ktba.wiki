# Parallel Render

This is a small script that is meant to help with VSE renders.
As Blender does not support multithreaded sequencer renders it is a bit annoying when you have multicore system and only one of those cores is working on rendering your video (note: using this addon for 3D rendering is most likely pointless as Blender fully supports multithreading in that).

## Concept

The idea behind how the script works is pretty straightforward.
It is based on assumption you can just split your VSE sequence into segments that can be rendered in parallel.
Then it starts multiple Blender instances in background and renders in each of those a separate part of sequence.

This addon allows for easy specification of how many parallel instances of Blender you want working at the same time (usually you want as many as many logical cores you have) and into how many (or how long) chunks you want to split your sequence to.

You might be thinking that if you have N cores and want to utilise all of them then you only want to split your sequence into N chunks (one for each instance of Blender).
However having more chunks can have few advantages:

 - If something crashes (or you want to stop mid project) you can have all rendered chunks. Later on you can simply continue with rendering only parts you're missing (to do so uncheck "Overwrite existing files", this will render only files that are not in the output directory)

 - If one section of video is particularly CPU intensive all instances of Blender might finish long time before the one that was unlucky to get the complex part. Having multiple chunks for that sections dynamically allocates new section to idling Blender instances.

## Usage

Once you have you sequence VSE project ready and saved to a file you have to configure the output.

