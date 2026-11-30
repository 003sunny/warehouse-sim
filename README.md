# Warehouse Simulator

A browser-based 3D warehouse bay. Drag racks, pallets, conveyors, crates, vehicles and other assets from the side panel into the scene, then switch physics on and watch them settle and collide.

Built in a single HTML file with [three.js](https://threejs.org/) for rendering and [cannon-es](https://github.com/pmndrs/cannon-es) for rigid-body physics. Asset models load from an open GLB dataset.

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
