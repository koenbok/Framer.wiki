# Framer Changes
 
#### Upgrading

Unfortunately we cannot automatically upgrade all your Framer projects with this release. This is mainly due to the new point support, rendering us unable to guess your desired pixel ratios and recalculate them across all your documents.
 
So if you open an older Framer project, it will continue to work as expected, but the Design tab will be disabled until you manually update your project.

#### Manual upgrade

* Create a new project and save it.
* Copy over the app.coffee file from your old to the new project.
* Convert all your x, y, width and height values from point to pixels
  * Option 1: keep everything as-is. One point will become one pixel.
  * Option 2: use our utility. Paste the following on the bottom of your document where ratio is the point to pixel ratio (in this case 2x).
  * Utils.scaleRatio(Framer.CurrentContext.layers, 2)
  * Option 3: manually divide all the x, y, width and height values in your document by hand so they are expressed in points.
