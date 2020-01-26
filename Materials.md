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
    <tr>
        <td>
            <img src="img/panel-materials_misc.png" alt="misc">
        </td>
        <td>
            <strong>Misc</strong>: common operations
            <ul>
                <li><strong>BackFace On/Off</strong>: toogle backface culling on <a href="https://docs.blender.org/manual/en/latest/render/eevee/materials/settings.html#backface-culling">materials settings</a>, also on viewport shading mode</li>
                <li><strong>Blend Mode</strong>: detect if alpha is used, if so set <code>Alpha Blend</code> to <a href="https://docs.blender.org/manual/en/latest/render/eevee/materials/settings.html#blend-mode">materials settings</a>, <code>Opaque</code> if not</li>
                <li><strong>Name from Object</strong>: autoname materials using the following pattern <code>objName.matID.000</code></li>
                <li><strong>Active texture node</strong>: set active texture node by type (albedo, ORM, Normal, Emissive), useful in Solid » Texture viewport mode, that's why you have a checkbox to autoset viewport shading</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>
            <img src="img/panel-materials_gltf.png" alt="glTF">
        </td>
        <td>
            <strong>Mute textures except</strong>: mute texture nodes depending of your choice, especially useful for texture baking. I except you to use <a href="https://docs.blender.org/manual/en/latest/addons/import_export/io_scene_gltf2.html">glTF material convention</a>.
        </td>
    </tr>
    <tr>
        <td>
            <img src="img/panel-materials_fix.png" alt="Fix">
        </td>
        <td>
            <strong>Fix</strong>: help to avoid wrong setups
            <ul>
                <li><strong>Colorspace</strong>: set <code>sRGB</code> to albedo &amp; emissive, <code>Non-Color</code> to others</li>
                <li><strong>UV links</strong>: check if <code>UV Map</code> &amp; <code>Normal Map</code> nodes are correctly linked to UV mesh channels. It detects Blender default, glTF, and <a href="UVs">ReTiCo</a> UV naming convention.</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>
            <img src="img/panel-materials_reports.png" alt="Reports">
        </td>
        <td>
            <strong>Report</strong>: help to find common material issues, shown on Info popup.
            <ul>
                <li><strong>update selection</strong>: reports will modify your selection when something is spotted.</li>
                <li><strong>to clipboard</strong>: in addition to Info popup, reports will be available in your OS clipboard.</li>
                <li><strong>no Mat</strong>: meshes without any materials.</li>
                <li><strong>1+ Mat</strong>: meshes using multimaterials.</li>
                <li><strong>Shared</strong>: meshes using instanced materials.</li>
            </ul>
        </td>
    </tr>
</table>

## Examples

- Backface culling:

![backface](img/examples/materials-backface.gif)

- Active texture node:

![active texture node](img/examples/materials-active-node.gif)
