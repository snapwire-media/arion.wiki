**Example command**

This generates a single thumbnail with a 230 px width (if the thumbnail height is over 2000 px the height is constrained to 2000 px).  Output sharpening is applied with a radius of 0.5 and a strength of 120 and the final image is saved as a jpeg with 85% quality.  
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
| string  | type             | The type of resize <br>- **"width"** the thumbnail will be constrained by the width parameter<br>- **"height"** the thumbnail will be constrained by the height parameter<br>- **"square"** the thumbnail will cropped into a square<br>   |
| string  | width            | When type is **"width"** or **"square"** this will be the target width.  When type is **"height"** this will determine the maximum width of the image |