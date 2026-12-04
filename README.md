# Merger: merge many objects and clean up CAD imports in Blender

Merger is a Blender add-on for models with hundreds or thousands of objects, such as CAD imports (STEP, IGES), SketchUp, FBX and marketplace downloads. It merges whole assemblies, links identical copies to one mesh, and finds the separate parts inside a single mesh. That brings the object count down and makes a heavy model easy to move and edit.

![Merger for Blender: simplify complex models in a few clicks](assets/merger-hero.jpg)

**[Get Merger on Superhive](https://superhivemarket.com/products/merger---your-tool-for-simplifying-complex-blender-scenes?ref=8154)**

**[Watch the overview video](https://youtu.be/Ozw36dVX9ag)**

## What it does

- **Merge whole assemblies.** Select an Empty or a collection and join everything under it, however deep the hierarchy goes. Merge into one mesh, one mesh per group, or one mesh per material.
- **Keep the parts you need.** Color each part so every original piece keeps its own material and stays selectable.
- **Find identical copies by shape, not by name.** Twins Finder links them to one mesh, so you edit or texture one and every copy updates.
- **Find the parts inside one mesh.** Parts Finder gives each separate part its own material, ready for texturing.
- **Clean up empty Empties.** Delete Childless Empties removes Empties with nothing under them.
- **Undo in one step.** One Ctrl+Z reverses a whole merge, link or cleanup.

![Merge a whole CAD assembly in one click](assets/merger-merge.jpg)

![Twins Finder links identical meshes to one shared mesh](assets/merger-twins-finder.jpg)

![Parts Finder finds every part inside one mesh](assets/merger-parts-finder.jpg)

## Requirements

- Blender 4.5 or newer

## FAQ

**How do I merge many objects in Blender?**
Select an Empty or a collection in the Merger panel (N key, Merger tab) and choose Merge into One, Merge by Group or Merge by Material.

**Which files does it work with?**
Anything Blender can import or open: STEP and IGES (through an importer add-on), SketchUp, FBX, glTF, OBJ, and marketplace downloads. Merger works on Blender objects, so the original file format does not matter.

**How does it find identical parts if the names are messy?**
It ignores names and compares geometry. Parts with different names but the same shape are matched.

**Will my objects move, and can I undo?**
Merging keeps every part where it was in the world. Every change Merger makes is one undo step.

---

## More Blender add-ons by Andrew Luzhetskyi

- [MapGen](https://superhivemarket.com/products/mapgen?ref=8154): 3D map generator for Blender: stylized 3D maps of real places
- [OpenSet Connect](https://superhivemarket.com/products/openset-connect?ref=8154): 100,000+ free 3D models in a Blender model library
- [ABO Connect](https://superhivemarket.com/products/abo-connect-access-8000-free-high-quality-3d-models?ref=8154): free textured furniture and home decor 3D models for Blender

This repository holds Merger's product page only. The add-on is sold on [Superhive](https://superhivemarket.com/products/merger---your-tool-for-simplifying-complex-blender-scenes?ref=8154) (formerly Blender Market).
