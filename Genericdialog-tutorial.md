[GenericDialog](http://rsbweb.nih.gov/ij/developer/api/ij/gui/GenericDialog.html) is a powerful ImageJ class that allows us to easily create nice dialogs to configure a plugin. This tutorial will give a short overview on how to use [GenericDialog](http://rsbweb.nih.gov/ij/developer/api/ij/gui/GenericDialog.html).

## Create a first example

* Start ImageJ and select the menu entry **[Plugins > New > Plugin]**.
* Replace the existing code with
```java
import ij.*;
import ij.gui.*;
import ij.plugin.*;

public class My_Plugin implements PlugIn {
    private static String title = "Example";
    private static int width = 512;
    private static int height = 512;

    public void run(String arg) {
      GenericDialog gd = new GenericDialog("New Image");
      // If a label contains an underscore, GenericDialog will replace it by a blank
      gd.addStringField("Image_Title: ", title);
      gd.addNumericField("Image_Width: ", width, 0);
      gd.addNumericField("Image_Height: ", height, 0);
      gd.showDialog();
      if (gd.wasCanceled()) return;
      title = gd.getNextString();
      width = (int)gd.getNextNumber();
      height = (int)gd.getNextNumber();
      IJ.newImage(title, "8-bit", width, height, 1);
   }
 }
```
* Select **[File > Compile and Run]** at the _My_Plugin.java_ window or press **[Strg]+[R]**.
* Save the new plugin as `My_Plugin.java`.
* The plugin will now be started.
* Restart ImageJ to install the Plugin to the menu **[Plugins]**
* Select **[Plugins > Macros > Record...]**
* Select **[Plugins > My Plugin]** and create a new image
* The window _Recorder_ will show a new line comparable to `run("My Plugin", "image_title=Example image_width=512 image_height=512");`
* Select **[Plugins > New > Macro]**
* Paste the line `run("My Plugin", "image_title=Example image_width=512 image_height=512");`
* You may edit the macro to change title, width or height
* Select **[Macros > Run Macro]** press **[Strg]+[R]**

## Advanced usage of GenericDialog

Will be added soon...