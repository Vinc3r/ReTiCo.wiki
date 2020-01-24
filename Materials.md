![materials panel](../img/panel-materials.png)

  - **BackFace On/Off**: toogle backface culling on materials setting, usefull in Look Dev viewport shading mode
  - **Activate texture node**:  set active texture node by type (albedo, ORM, Normal, Emissive), useful in Solid - Texture viewport mode
  - **Name from Object**: autoname materials using the following pattern `objName.matID.000`
  - **Report**: help user to find common material issues
  - glTF workflow:
    - **Mute textures except**: disable some texture nodes, useful for texture baking
    - **Fix**: try to detect some common issues
        - **Colorspace**: check if albedo & emit are using `sRGB` and other maps `Non-Color`
        - **UV links**: check if UV chan name in nodes is the same as mesh UV channel name