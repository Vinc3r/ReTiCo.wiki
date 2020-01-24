<table>
<tr>
  <th>Overview</th>
  <th>Description</th>
</tr>
<tr>
  <td style="padding:2px;"><img src="img/panel-materials_global-options.png"></td>
  <td>
    <ul>
      <li>**only selected**: apply Materials operations only on selected objects, or not</li>
    </ul>
  </td>
</tr>
</table>


Overview | Description
--- | :---
![global options](img/panel-materials_global-options.png) | <ul><li>**only selected**: apply Materials operations only on selected objects, or not</li></ul>
![global options](img/panel-materials_misc.png) | <ul><li>**BackFace On/Off**: toogle backface culling (on [materials settings](https://docs.blender.org/manual/en/latest/render/eevee/materials/settings.html#backface-culling), and also on viewport shading mode)</li><li>**Blend Mode**: detect if alpha is used, if so set `Alpha Blend` to [materials settings](https://docs.blender.org/manual/en/latest/render/eevee/materials/settings.html#blend-mode), `Opaque` if not</li><li>**Name from Object**: autoname materials using the following pattern `objName.matID.000`</li><li>**Active texture node**: set active texture node by type (albedo, ORM, Normal, Emissive), useful in Solid » Texture viewport mode, that's why you have a checkbox to autoset viewport shading</li></ul>


- **Report**: help user to find common material issues
- glTF workflow:
  - **Mute textures except**: disable some texture nodes, useful for texture baking
  - **Fix**: try to detect some common issues
    - **Colorspace**: check if albedo & emit are using `sRGB` and other maps `Non-Color`
    - **UV links**: check if UV chan name in nodes is the same as mesh UV channel name