# IMPORT_GMD Action
The IMPORT_GMD action contains the following information:
* The type of action (IMPORT_GMD)
* `gmd` file data ([GDShare](https://geode-sdk.org/mods/hjfod.gdshare) levels format)
* Optional: The `close` key (close the connection after sending the message)

#### Example
```json
{
  "action": "IMPORT_GMD",
  "gmd": "<?xml version=\"1.0\"?><plist version=\"1.0\" gjver=\"2.0\"><dict> . . . </dict></plist>",
  "close": true
}
```
This will add a new level with gmd data to your local lavels, then close the connection.

[GDShare](https://geode-sdk.org/mods/hjfod.gdshare) | [gmd format](https://fileinfo.com/extension/gmd)