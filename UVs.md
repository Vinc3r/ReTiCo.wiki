<!-- I had to use html for readibility and table organization -->
<table>
    <tr>
        <th>Overview</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>
            <img src="img/panel-uvs_global-options.png" alt="global options">
        </td>
        <td>
            <ul>
                <li>
                    <strong>only selected</strong>: apply UVs operations only on selected objects, or not.
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>
            <img src="img/panel-uvs_misc.png" alt="misc">
        </td>
        <td>
            <ul>
                <li><strong>Active 1 or 2</strong>: set UV chan active on meshes.</li>
                <li><strong>Rename channels</strong>: rename UV chan using the following pattern: `UVMap, UV2, UV3, UV...`.</li>
                <li><strong>Box mapping</strong>: apply a box mapping, only on UV1 (create it if not exists), using the MagicUV UVW algorithm (better than the default Cube Projection).</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td>
            <img src="img/panel-uvs_reports.png" alt="reports">
        </td>
            <strong>Report</strong>: help to find common UVs issues, shown on Info popup.
            <ul>
                <li><strong>update selection</strong>: reports will modify your selection when something is spotted.</li>
                <li><strong>to clipboard</strong>: in addition to Info popup, reports will be available in your OS clipboard.</li>
                <li><strong>no UV1</strong>: meshes without any UV chan.</li>
                <li><strong>no UV2</strong>: meshes without UV2.</li>
            </ul>
        </td>
    </tr>
</table>





![uvs panel](img/panel-uvs.png)

- **Active**: make active first or second UV channel, create it if nonexistent
- **Rename channels**: using the following pattern `UVMap`, `UV2`, `UV3`, etc
- **Box mapping**: do a box mapping but using MagicUV algorithm (better than the default one). If user is in edit mode, only selected faces are affected
- **Repot**: give info about objects with missing channels