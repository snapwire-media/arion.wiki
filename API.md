**Example command**


```json
{
  "input_url": "file://input.jpg",
  "correct_rotation":true,
  "operations": [
    {
      "type": "resize",
      "params": {
        "type": "width",
        "width": 230,
        "height": 2000,
        "preserve_meta": false,
        "sharpen_amount": 120,
        "sharpen_radius": 0.5,
        "quality": 85,
        "watermark":false,
        "output_url": "file://ouput.jpg"
      }
    }
  ]
}
```
The example above generates a single thumbnail with a 230 px width (if the thumbnail height is over 2000 px the height is constrained to 2000 px).  Output sharpening is applied with a radius of 0.5 and a strength of 120 and the final image is saved as a jpeg with 85% quality without any original metadata.    

### Top level parameters

| Type    | Name             | Description                |
| ------- | ---------------- | -------------------------- |
| string  | input_url        | The location of the input file. Currently only supports local files which must be preceded by **file://** prefix |
| boolean | correct_rotation | Reads jpeg EXIF meta data to determine the proper orientation for the image. If **true** image rotation is corrected before producing thumbnail(s) otherwise no rotation is performed. It is recommended to set this to **true**  |
| list    | operations       | A list of operations to be performed on the image |

### Operations

| Type    | Name             | Description                |
| ------- | ---------------- | -------------------------- |
| string  | type             | Operation type. Currently only **resize** |
| string  | params           | Operation parameters |

### Operation Parameters

Parameters for the **resize** operation.

| Type    | Name             | Description                |
| ------- | ---------------- | -------------------------- |
| string  | type             | The type of resize <br>- **width** the thumbnail will be constrained by the width parameter<br>- **height** the thumbnail will be constrained by the height parameter<br>- **square** the thumbnail will be a square crop from the center of the image<br>   |
| integer | width            | When type is **width** or **square** this will be the target width.  When type is **height** this will determine the maximum width of the image |
| integer | height           | When type is **height** this will be the target height.  When type is **width** this will determine the maximum height of the image. When type is **square** this parameter is ignored |
| boolean | preserve_meta    | When set to **true** all EXIF data of the original image is saved and when **false** no EXIF data is saved |
| integer | sharpen_amount    | The amount of sharpening to apply to the thumbnail (must also include radius parameter) |
| float   | sharpen_radius    | The radius of the gaussian filter used to unsharpen the image. If excluded or 0.0 no sharpening is applied (must also include the amount parameter) |
| integer | quality    | The output JPEG quality of the image |