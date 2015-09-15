All sprites in VGDL have some common properties. These properties can be altered to change the behavior or the look of the sprite. In the rest of the document we divide the properties according to its usage

### Graphics:
**shrinkfactor:** Scale the sprite size. It can take any `float` value, for example: `shrinkfactor=0.5` decrease the sprite size into half, while `shrinkfactor=2` increase the sprite size into double (Default value is `1`).  
**invisble:** Render the sprite as invisible. It can take either `True` or `False` value (Default value is `True`).  
**img:** The image file name which represent the sprite. It can take any `string` value that correspond to a certain image file found in `sprites` folder (Default is `null`).
**color:** If img property is `null`, VGDL will represent the sprite as a colored square. It can take any of the color values (Default is pick random color for each sprite).

### Presence:
**singleton:**  

### Update:
**cooldown:**  
**speed:**  

### Direction:
**orientation:**  
**rotateInPlace:**  

### Examples:

    bullet > Missile img=bullet