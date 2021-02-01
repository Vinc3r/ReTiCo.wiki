<!-- I had to use html for readibility and table organization -->

<table>
    <tr>
        <th>Overview</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>
            <img src="img/panel-meshes_global-options.png" alt="global options">
        </td>
        <td>
            <ul>
                <li>
                    <strong>only selected</strong>: apply Meshes operations only on selected objects, or not.
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>
            <img src="img/panel-meshes_misc.png" alt="misc">
        </td>
        <td>
            <strong>Misc</strong>: common operations.
            <ul>
                <li>
                    <strong>Transfer names</strong>: copy Object name to Mesh name, useful when using glTF.
                </li>
                <li>
                    <strong>Copy names to clipboard</strong>: as it says, send objects names to clipboard, using the following pattern: <code>"meshName", "meshName", "meshName"</code>.
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>
            <img src="img/panel-meshes_normals.png" alt="normals">
        </td>
        <td>
            <strong>Normals</strong>: help batch some tasks about normals
            <ul>
                <li><strong>Set autosmooth</strong>: set up smooth shading &amp; autosmooth value.</li>
                <li><strong>Custom normals</strong>: add or delete custom normals</li>
            </ul>
        </td>
        </td>
    </tr>
    <tr>
        <td>
            <img src="img/panel-meshes_reports.png" alt="reports">
        </td>
        <td>
            <strong>Report</strong>: help to find common meshes issues, shown on Info popup.
            <ul>
                <li><strong>update selection</strong>: reports will modify your selection when something is spotted.</li>
                <li><strong>to clipboard</strong>: in addition to Info popup, reports will be available in your OS clipboard.</li>
                <li><strong>Instances</strong>: meshes using instances.</li>
            </ul>
        </td>
        </td>
    </tr>
</table>



## Examples

- Naming:

![naming](img/examples/mesh-naming.gif)

- Autosmooth:

![autosmooth](img/examples/mesh-autosmooth.gif)