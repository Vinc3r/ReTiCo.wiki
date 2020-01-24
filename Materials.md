<!-- I had to use html for readibility and table organization -->
<table>
  <tr>
    <th>Overview</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>
      <img src="img/panel-materials_global-options.png" alt="global options">
    </td>
    <td>
      <ul>
        <li>
          <strong>only selected</strong>: apply Materials operations only on selected objects, or not
        </li>
      </ul>
    </td>
  </tr>
</table>


Overview | Description
--- | :---
![global options](img/panel-materials_global-options.png) | <ul><li>**only selected**: apply Materials operations only on selected objects, or not</li></ul>
![misc](img/panel-materials_misc.png) | <ul><li>**BackFace On/Off**: toogle backface culling on [materials settings](https://docs.blender.org/manual/en/latest/render/eevee/materials/settings.html#backface-culling), also on viewport shading mode</li><li>**Blend Mode**: detect if alpha is used, if so set `Alpha Blend` to [materials settings](https://docs.blender.org/manual/en/latest/render/eevee/materials/settings.html#blend-mode), `Opaque` if not</li><li>**Name from Object**: autoname materials using the following pattern `objName.matID.000`</li><li>**Active texture node**: set active texture node by type (albedo, ORM, Normal, Emissive), useful in Solid » Texture viewport mode, that's why you have a checkbox to autoset viewport shading</li></ul>
![gltf](img/panel-materials_gltf.png) | <ul><li>**Mute textures except**: mute texture nodes depending of your choice, especially useful for texture baking</li></ul>
![fix](img/panel-materials_fix.png) | <ul><li>**Fix**: <ul><li>**Colorspace**: set `sRGB` to albedo &amp; emissive, `Non-Color` to others</li><li>**UV links**: check if `UV Map` &amp; `Normal Map` nodes are correctly linked to UV mesh channels. It detects Blender default, glTF, and [ReTiCo](UVs) UV naming convention.</li></ul></li></ul>


- **Report**: help user to find common material issues
- glTF workflow:
  - **Mute textures except**: disable some texture nodes, useful for texture baking
  - **Fix**: try to detect some common issues
    - **Colorspace**: check if albedo & emit are using `sRGB` and other maps `Non-Color`
    - **UV links**: check if UV chan name in nodes is the same as mesh UV channel name