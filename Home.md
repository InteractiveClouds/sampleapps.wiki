## DreamFace SampleApps

This repository contains all sample views who can be imported into any DreamFace application using the _studio HomePage -> Help -> Play with samples_ option provided by the DreamFace Studio. Converting one of your existing DreamFace View in a sample App available for all developers is a simple step-by-step process:


1. Git clone the gitHub "sampleapps" repository. For example with the command
> git clone git@github.com:InteractiveClouds/sampleapps.git

2. Go to directory with sampleapps/gcontrols and create there folder with name of your view
_*Important!* The name of the folder must be the same as your view name_

3. Create the following structure of folders and files:
* "your_folder_name"/view/source.json -> *copy in this file the view source*
* "your_folder_name"/view/script.js -> *copy in this file the view script*
* "your_folder_name"/view/styles.css -> *copy in this file the view style*
* "your_folder_name"/resources/-> *copy in this directory all view resources (images, custom js files, ...)*
* "your_folder_name">/thumbnail/"image_url"

4. Then you have to edit file "you_folder_name"/config.json at put following content:<br>
<pre>
 {
  "title": "Sample name", // You can set whatever you want
  "description": "Sample description", // You can set whatever you want
  "thumbnail": "/images/sampleapps/"image_file_with_name_of_view"", // Just put your image name here
  "documentation": "http://www.interactive-clouds.com/documentation/samples/sampleName.html" // path to doc
}
</pre><br>
10) Finally you should to add your image file to: "you_dfx_studio_folder"/src/images/sampleapps/"your_image_file". Then 'grunt build' and that's all.<br>
If you skip this step you will have a default image for you sample.

