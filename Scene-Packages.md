Scene wallpapers are represented by a `scene.pkg` file.
This is a proprietary format built like this :

## Header :

| Name            | Type                                                       |
|-----------------|------------------------------------------------------------|
| Package Version | String (string length encoded on 4 bytes at the beginning) |
| Number of files | unsigned int (4 bytes)                                     |
| Files           | x bytes                                                    |

## Each file entry is like this :

| Name                                              | Type                                                       |
|---------------------------------------------------|------------------------------------------------------------|
| Complete file name (from the root of the archive) | String (string length encoded on 4 bytes at the beginning) |
| File offset                                       | unsigned int (4 bytes)                                     |
| File size in bytes                                | unsigned int (4 bytes)                                     |

## Files :

Then you can read each file one by one by reading at the good offset. Note that the offset is relative to the end of the header.