# Warehouse Simulator

A browser-based 3D warehouse bay. Drag racks, pallets, conveyors, crates, vehicles and other assets from the side panel into the scene, then switch physics on and watch them settle and collide.

![Warehouse simulator](shots/app.png)

Built in a single HTML file with [three.js](https://threejs.org/) for rendering and [cannon-es](https://github.com/pmndrs/cannon-es) for rigid-body physics.

**Asset credit:** 3D models are NVIDIA SimReady assets, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). They're loaded at runtime from a public GLB mirror and aren't stored in this repo.

## Open it

**Live demo:** https://003sunny.github.io/warehouse-sim/

Or open `index.html` in a modern browser. Libraries load from a CDN, so you need an internet connection.

## Controls

| Key | Action |
|---|---|
| Space | Toggle physics |
| J | Operate an asset's moving parts |
| R | Rotate the selected asset |
| Del | Delete the selected asset |

"Clear all" empties the bay. On a phone, the menu button opens the asset panel.
