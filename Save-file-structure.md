# the .notespace file structure
it is basically a json file.
can be saved in a folder with other content like images.

```json
{
  "name": "space name",
  "notes": [
    {
      "name": "Note name",
      "content": "Note content",
      "position": [x, y]
    }
  ],
  "connections": [
    {
      "from": 0, // note index
      "to": 1 // note index
    }
  ]
}
```