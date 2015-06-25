##
# Using the ViSH Search API (v1.0)
##  

The ViSH Search API is a REST API for allowing cross-domain searches in a ViSH instance or node. It can be use by third-party applications to search and retrieve data of a ViSH instance. This documentation belongs to the version 1.0 of the ViSH Search API.


## 
## What can be searched?
## 

The ViSH Search API allows to search for different types of resources. Only the _public_ resources are indexed by the ViSH search engine.

| Entity        | type          | Description |
|:-------------:|:-------------:|:-----|
| **Resource**      | _Resource_ | Search for any type of resource. This is the **default type**. Covers the following entities: 'Audio', 'Embed', 'Excursion', 'Flash Object', 'Link', 'Office document', 'Picture', 'SCORM Package', 'Video', 'Web application', 'Workshop', 'Writing' and 'ZIP file'.|
| Audio | _Audio_ | Audio files. Including their conversions to HTML5 formats.    |
| Embed | _Embed_ | Embed tags or codes of external resources.  |
| Excursion      | _Excursion_ | Interactive HTML5 presentations created using the ViSH Editor e-Learning authoring tool ([https://github.com/ging/vish_editor](https://github.com/ging/vish_editor)). |
| Flash Object | _Swf_ | Flash objects in SWF format.  |
| Link      | _Link_ | Links to external resources. |
| Office document | _Officedoc_ | Covers text documents (.doc, .docx, .odt), slideshows (.ppt, .pttx) and PDF files.  |
| Picture | _Picture_ | Pictures and photos.  |
| SCORM Package | _Scormfile_ | Educational contents provided as SCORM packages.  |
| Video | _Video_ | Video files. Including their conversions to HTML5 formats.    |
| Web Application | _Webapp_ | Custom web applications.  |
| Workshop | _Workshop_ | Collections of resources and activities sequenced in a specific way.   |
| Writing | _Writing_ | Paragraphs of text written using a HTML Text Editor.  |
| ZIP file | _Zipfile_ | Files in ZIP format.  |

&nbsp;   
Besides resources, more entities can be searched through the ViSH Search API. Only the public information of these entities is available.

| Entity        | type          | Description |
|:-------------:|:-------------:|:-----|
| Category | _Category_ | Collections of resources.  |
| Event | _Event_ | Scheduled events.  |
| User | _User_ | Users of the ViSH instance.  |


&nbsp;   

## 
## How to build a query
## 

The root URL of the ViSH Search API is **/apis/search**. So, for the ViSH instance http://vishub.org, the ViSH Search API is available at **http://vishub.org/apis/search** . Several options (or search params) are available to perform the searches.


| Param        | Description        | Default Value |  Value example |
|:-------------:|:-------------:|:-----:|:-----:|
| _n_ | Maximum number of results. The maximum value allowed for this param is _200_ and the minimum _1_. When pagination is active (i.e. when the search option _page_ is present), this param specifies the number of results per page. | _20_ | _100_ |
| _q_ | Keywords or search terms to perform the query. If it is not provided the search engine will return all items.  | _-_ | _biology_ |
| _id_ | Identifier of the entity to be retrieved. When this option is present, the rest of the search options are ignored. The API will retrieve only if present the entity with the identifier _id_ . | _-_ | _Link:42@vishub.org_ |
| _page_ | This option is used to perform searches with pagination. The value of _page_ will be the page to be requested. In this case the option _n_ will specify the results per page. The maximum number of results when using pagination is limited to 5000. | _-_ | _1_ |
| _sort_by_ | Allows to sort the search results. If it is not provided the search engine will sort the results by relevance. The following options are available: _'ranking'_ (combination of popularity and quality) , _'popularity'_ (based on usage statistics like the visit, like or download count), _'modification'_ (date of modification), _'creation'_ (date of creation), _'visits'_ (frequency of visits), _'favorites'_ (likes received in the platform) and _'quality'_ (quality ratings given by users and reviewers).  | _-_ | _ranking_ |
| _type_ | Search only for entities of the type _type_ (look at the previous section to see what type of entities can be searched).  | _Resource_ | _Excursion,Scormfile_ |
| _startDate_ | Search only for entities created after _startDate_.  | _-_ | _2-5-2014_ |
| _endDate_ | Search only for entities created before _endDate_.  | _-_ | _2-5-2014_ |
| _language_ | Search resources by language. The param _language_ represents a language code as defined by [ISO-639:1988](http://wiki.xbmc.org/?title=List_of_language_codes_(ISO-639:1988)). | _-_ | _en_ |
| _license_ | Search resources by license. The param _license_ should be one of the following [license keys](https://github.com/ging/vish/wiki/ViSH-License-Keys). | _-_ | _cc-by-nc_ |
| _qualityThreshold_ | Search resources rated higher than _qualityThreshold_ in a 0-10 scale. Non-evaluated resources have a preliminary quality score value of 5.  | _-_ | _7_ |
| _tags_ | Search resources tagged with these specific tags or keywords.  | _-_ | _HTML,javascript_ |
| _age_min_ | Search resources targeted for age ranges in which the higher age limit is higher than _age_min_.  | _-_ | _14_ |
| _age_max_ | Search resources targeted for age ranges in which the lower age limit is lower than _age_max_. This filter can be combined with  _age_min_. If both filters are included, ViSH will search for resources whose age range overlaps with the [_age_min_,_age_max_] range.  | _-_ | _18_ |

&nbsp;   

## 
## Query examples
## 

The root URL of the ViSH Search API is **/apis/search**. So, for the ViSH instance http://vishub.org, the ViSH Search API is available at **http://vishub.org/apis/search** . Next, some API usage examples are provided.


| Query        | Description        | 
|:-------------:|:-------------:|
| _/apis/search?q=biology&type=Excursion,Picture&n=100_ | Search for _Excursions_ and _Pictures_ related to _biology_. Return the first _100_ results.  |
| _/apis/search?q=biology&n=100&sort_by=popularity_ | Search the 100 most popular resources related to biology. Remember that _Resource_ is the default type. |
| _/apis/search?q=biology,chemistry,maths<br>&type=Excursion&language=es&n=100&sort_by=creation_ | Search the 100 latest Excursions created, that are in Spanish and are related to biology, chemistry or maths. |
| _/apis/search?startDate=1-12-2013&endDate=31-12-2013&qualityThreshold=4_ | Search for the resources created during December 2013 with a minimum quality score value of 4. Return the first 20 results. |
| _/apis/search?type=User&sort_by=popularity&n=3_ | Get the 3 most popular users in the ViSH instance. |
| _/apis/search?id=Excursion:400@vishub.org_ | Retrieve the entity with the universal identifier "Excursion:400@vishub.org". If the entity is not present in the ViSH instance, it will return an empty object. |

&nbsp;   

## 
## Search Results Information
## 

Search results are delivered in JSON format. The delivered JSON object has several fields together with an array which contains all the results found. The following table lists all these fields:

| Field | General description |
|:-------------:|:-------------:|
| _total_results_ | The total number of matches. |
| _total_results_delivered_ | The total number of results delivered in the current response. |
| _total_pages_ | Number of pages available. Only provided when pagination is active. |
| _page_ | The index of the current page. Only provided when pagination is active. |
| _results_per_page_ | The number of results per page. Only provided when pagination is active. |
| _results_ | An array containing all the results found. The following section explains it in detail. |


&nbsp;   

## 
## Understanding the Search Results
## 

The _results_ field in the search results provided by the ViSH Search API is an array containing all the results found. Each result is a JSON object representing a ViSH entity.
The data available for each type of entity are different. However, some fields are common to all or several entities. The following table summarizes the main fields that can be encountered in the search results.

| Field | General description | Value example | Availability |
|:-------------:|:-------------:|:-----:|:-----------:|
| _id_ | The global identifier of the entity. The attached example identifies the _Excursion_ with local id _560_ of the ViSH instance or node _vishub.org_ . | _Excursion:560@<br>vishub.org_ | All entities |
| _type_ | The type of entity.  | _Excursion_ | All entities |
| _created_at_ | Date of creation.  | _24-11-2013_ | All entities |
| _title_ | The title of the entity (the name for users).  | _The Higgs Particle_ | All entities |
| _description_ | A description of the entity.  | _A brief history of Higgs particle discovery through ideas and experiments_ | All entities |
| _tags_ | A list of keywords or tags of the entity. Some tags are used to catalog the resources. See the [ViSH catalogue](http://vishub.org/catalogue) for more info. | _["Physics", "Higgs", "CERN", "LHC"]_ | All entities |
| _url_ | Absolute URL to access the entity in the ViSH instance.  | _http://vishub.org/<br>excursions/560_ | All entities |
| _url_full_ | Absolute URL to access the content of the resource. The resource can be displayed in external websites by embedding this URL via iframe.  | _http://vishub.org/<br>excursions/560.full_ | Only available for resources provided in web-ready formats such as Excursions, SCORM Packages, Web Applications or Pictures among others. |
| _file_url_ | Absolute URL to access the resource file. This URL allow to download the resource.  | _http://vishub.org/<br>excursions/560.scorm_ | Only available for downloadable resources. Excursions can be downloaded in SCORM format. |
| _author_ | The author or owner name of the entity.  | _Margarett Klocko_ | All entities but User |
| _author<br>_profile_url_ | The profile URL in the ViSH instance of the author of the entity.  | _http://vishub.org/<br>users/margarett-klocko_ | All entities but User |
| _language_ | Language of the entity. It should be a language code as defined by [ISO-639:1988](http://wiki.xbmc.org/?title=List_of_language_codes_(ISO-639:1988)). | _en_ | Any entity (resource, user, ...) with a specified language. |
| _license_ | License under which the resource was published ([see licenses supported by ViSH](https://github.com/ging/vish/wiki/ViSH-License-Keys)). | "Public Domain" | All resources but Links and Embeds |
| _avatar_url_ | An image URL to represent the entity.  | _http://vishub.org/<br>pictures/2731.jpeg_ | Resources and Users. |
| _visit_count_ | The number of visits.  | _1891_ | All entities but User |
| _like_count_ | The number of likes/favorites given by the users in the ViSH instance.  | _126_ | All entities but User |
| _download_count_ | The number of downloads of the resource.  | _2_ | All downloadable resources |
| _occupation_ | The occupation or area of expertise of a user.  | _Education_ | User |
| _loModel_ | Learning Object Model. Internal structure of the resource. Allows to break down the resource (Learning Object) in other Learning Objects with lower granularity. Include additional metadata as well. See [ViSH Editor wiki](https://github.com/ging/vish_editor/wiki/Introduction-to-Vish-Editor-Presentations-structure) for more info. | _{JSON object}_ | Excursion |
| _reviewers<br>_qscore_ | Rating given by reviewers in a 0-10 scale. The used quality metrics depends on the criteria and configuration of the specific ViSH instance.  | _6.8_ | All resources evaluated by reviewers |
| _users<br>_qscore_ | Rating given by users of the ViSH instance in a 0-10 scale. The used quality metrics depends on the criteria and configuration of the specific ViSH instance. | _8.3_ | All resources evaluated by users |
| _start_date_ | Start date of a Event. | _11-02-2014 08:45_ | Event |
| _end_date_ | End date of a Event. | _11-02-2014 10:45_ | Event |
| _streaming_ | Boolean that indicates if the Event provides a streaming. | _true_ | Event |
| _embed_ | Embed tag to insert the streaming of an event. | _\<embed\><br>...<br>\</embed\>_ | Events with streaming |
| _sources_ | Additional sources for multimedia resources. Include the conversions to HTML5 formats performed by the ViSH instance. | _[{"type":"video/webm", "src":"http://vishub.org<br>/videos/86.webm"} , {"type":"video/mp4", "src":"http://vishub.org/<br>videos/86.mp4"}]_ | Video and Audio |
| _age_range_ | The target age range of a resource. | _15-17_ | All resources |


&nbsp;   

## 
## Web Application Example
## 

The ViSH platform provides a simple web application as an example of usage of the ViSH Search API. This web application consists in a HTML file with some JavaScript and CSS code. It is available on the ViSH repository at http://github.com/ging/vish/tree/master/extras/searchApp . This application allows to search on several ViSH instances using the filters and search options explained in this document using a simple UI (User Interface). To try it, just open the _search.html_ file with a web browser. This application has been developed to orientate and help third-party applications to use the ViSH Search API.
&nbsp;  

[[/images/ViSHSearchAPI_webapp.png]]  