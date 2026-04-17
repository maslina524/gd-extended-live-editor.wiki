# IMPORT_GMD Action
The IMPORT_GMD action contains the following information:
* The type of action (IMPORT_GMD)
* `gmd` file data ([GDShare](https://geode-sdk.org/mods/hjfod.gdshare) levels format)
* Optional: The `close` key (close the connection after sending the message)

#### Example
```json
{
  "action": "IMPORT_GMD",
  "gmd": "<?xml version="1.0"?><plist version="1.0" gjver="2.0"><dict><k>kCEK</k><i>4</i><k>k18</k><i>96</i><k>k23</k><i>5</i><k>k109</k><s>0</s><k>k110</k><s>0</s><k>k2</k><s>OneShot</s><k>k4</k><s>H4sIAAAAAAAA . . .</s><k>k5</k><s>maslina524</s><k>k101</k><s>0,0,717,775,138,2052,0,0,0,0,0,0,0,0,0,0,0,0,0,0</s><k>k11</k><i>6084</i><k>k13</k><t /><k>k21</k><i>2</i><k>k16</k><i>1</i><k>k80</k><i>296401</i><k>k72</k><t /><k>k73</k><t /><k>k83</k><i>43</i><k>k27</k><i>6084</i><k>k43</k><t /><k>k45</k><i>723097</i><k>k50</k><i>47</i><k>k47</k><t /><k>k48</k><i>11525</i><k>k104</k><s>723097</s><k>k105</k><s>551</s><k>kI1</k><r>3.06152</r><k>kI2</k><r>-10.2529</r><k>kI3</k><r>0.231637</r><k>kI5</k><i>7</i><k>kI7</k><i>-1</i><k>kI6</k><d><k>0</k><s>0</s><k>1</k><s>0</s><k>2</k><s>0</s><k>3</k><s>0</s><k>4</k><s>0</s><k>5</k><s>0</s><k>6</k><s>0</s><k>7</k><s>0</s><k>8</k><s>0</s><k>9</k><s>0</s><k>10</k><s>0</s><k>11</k><s>0</s><k>12</k><s>0</s><k>13</k><s>0</s><k>14</k><s>0</s><k>15</k><s>0</s></d></dict></plist>",
  "close": true
}
```
This will add a new level with gmd data to your local lavels, then close the connection.

[GDShare](https://geode-sdk.org/mods/hjfod.gdshare) | [gmd format](https://fileinfo.com/extension/gmd)