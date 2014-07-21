##
# Using the ViSH Search API (v1.0)
##  

The ViSH Search API is a REST API for allowing cross-domain searches in a ViSH instance or node. It can be use by third-party applications to search and retrieve data of a ViSH instance. This documentation belongs to the version 1.0 of the ViSH Search API.


## 
## What can be searched?
## 

| Entity        | type          | Description |
| ------------- |:-------------:| ----- |
| **Resource**      | _Resource_ | Search for any type of resource. This is the **default type**. Covers the following entities: 'Excursion', 'Link','Embed','SCORM Package','Web application','Picture','Video','Audio', 'Office document', 'Flash Object' and 'ZIP file'.|
| Excursion      | _Excursion_ | Interactive HTML5 presentations created using the ViSH Editor e-Learning authoring tool ([https://github.com/ging/vish_editor](https://github.com/ging/vish_editor)). |
| Link      | _Link_ | Links to external resources. |
| Embed | _Embed_ | Embed tags or codes of external resources.  |
| SCORM Package | _Scormfile_ | Educational contents provided as SCORM packages.  |
| Web Application | _Webapp_ | Custom web applications.  |
| Picture | _Picture_ | Pictures and photos.  |
| Video | _Video_ | Video files. Including their conversions to HTML5 formats.    |
| Audio | _Audio_ | Audio files. Including their conversions to HTML5 formats.    |
| Office document | _Officedoc_ | Covers text documents (.doc, .docx, .odt), slideshows (.ppt, .pttx) and PDF files.  |
| Flash Object | _SWF_ | Flash objects in SWF format.  |
| ZIP file | _Zipfile_ | Files in ZIP format.  |
