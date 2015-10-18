**Example command**

```json
{
  "input_url": "file://input.jpg",
  "correct_rotation":true,
  "operations": [
    {
      "type": "resize",
      "params": {
        "width": 230,
        "height": 2000,
        "type": "width",
        "preserve_meta": false,
        "pre_filter": true,
        "sharpen_amount": 300,
        "sharpen_radius": 0.5,
        "quality": 85,
        "watermark":false,
        "output_url": "file://ouptut.jpg"
      }
    }
  ]
}
```

### Top level parameters

| Type    | Name             | Description                |
| ------- | ---------------- | -------------------------- |
| string  | input_url        | The location of the input file. Currently only supports local files which must be preceded by **file://** prefix |
| boolean | correct_rotation | Reads jpeg EXIF meta data to determine the proper orientation for the image. If **true** the imaged is rotated to produce the thumbnail(s). Otherwise no rotation is performed  |
