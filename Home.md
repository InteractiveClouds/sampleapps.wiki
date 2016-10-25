## DreamFace Sampleapps Repository

This repository contains all sample views who can be imported into any DreamFace application using the _studio HomePage -> Help -> Play with samples_ option provided by the DreamFace Studio. Creating a sample App is a simple step-by-step process:


1. Git clone the gitHub "sampleapps" repository. For example with the command
> git clone git@github.com:InteractiveClouds/sampleapps.git

2. Go to directory with sampleapps data and create there folder with name of you view in directory gcontrols
<b>Important! Name of folder should be the same as yours view name is</b><br>
3) You should to create exactly the same folder structure as in previous examples. But with empty files (or you can copy files and edit then).<br>
4) At "your_folder_name"/view/script.js copy yours view script<br>
5) At "your_folder_name"/view/source.json copy yours view source<br>
6) At "your_folder_name"/view/styles.css copy yours view css<br>
7) At "your_folder_name"/resources/"image_file_with_name_of_view"<br>
8) At "your_folder_name">/thumbnail/"image_file_with_name_of_view"<br>
9) Then you have to edit file "you_folder_name"/config.json at put following content:<br>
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

