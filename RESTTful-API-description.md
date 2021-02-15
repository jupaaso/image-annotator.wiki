# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 7.5 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>1.75 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>0.75</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: 
The aim is to design and implement Image Annotator Web API (IA Web API) that creates database for images that needs to be annotated or labeled either for private or professional use. Image Annotator can be used to collect and manage images from web for professional or scientific purposes or even for master thesis studies. On private use IA Web API is valuable tool to organize, document and store photographs and most important memories easily for later use. In our design IA Web API includes both "IA Client Application" and "IA REST API".

Using the IA web API, you can easily view images and labels on IA Client Application. This can be extremely helpful to sample and examine your input data, submit changes in labels, or to visualize labels and annotations before submitting them further on AI workflow or database storage.  IA REST API makes it easy for beginners and experts to create image databases and annotation tables for machine learning models and pipelines created on desktop, web, or cloud. For private sector it provides possibility to create labeled photograph database before storage or later use.

The core idea of the Image Annotator Web API is that it is helpful tool for user to create an image database either for private, scientific, or professional use. IA Client Application is image data visualization tool to be used by researchers and engineers to visualize, annotate, and label their image data to be used in ML experiments. IA REST API provides for students and researchers tools to collect and annotate images scrabbed from social media easily and fast. 

Image Annotator Web API toolbox is an open-source software freely available at Github. It can be easily downloaded and installed from Github on python virtual environment on your own computer. IA REST API is RESTful API developed with Python, Flask, Flask-RESTful and Flask-SQLAlchemy.

## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: 
Image Annotator REST API is valuable tool in data science or machine learning engineer toolbox. With IA REST API it is possible to collect image data from web or from folder on your own computer to SQL or non-SQL database. 

Image Annotator REST API main concepts are – 
<li>unique image that is collected – images are for example private images, or images used in scientific studies of hate speech analysis,
<li>annotation and / or label of image – annotations and labels represent image states,
<li>date – date represent image state when image was collected,
<li>location – location represent image state of geographical location of (private) image,
<li>source – source represent image state of the source of (hate speech) image,
<li>user – user and user information represent user stages, and
<li>collections – collection represent images treated with similar stages. 

All concepts described above with relations are the essence of this IA REST API.

Simple diagram presented on link below

[Concepts and relations](https://drive.google.com/file/d/1RfJl779Nw1eJufpdODa3PcJq_8VsCFSX/view?usp=sharing)





## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.75 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.75</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>0.5</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: 
Image-Annotator Client Application is image data visualization tool used by humans that does more than just annotates and labels image data. This app uses all IA REST API resources benefitting all aspects of the IA REST API. Human imports desired image into client either from the web or from existing database, creates annotation which can be for example description on the image, or labels the image, and then send request for IA REST API to add the image into selected database, including image collection id or annotation table id, and including created annotation or created label. This app can utilize also other conceptual functionalities or IA REST API.

Image Annotator includes possibility to collect image data from defined webpage directly to database with IA WebCrawler API, or from Google with IA google REST API. With IA REST API it is possible to create new databases of images for classification purposes, act on resources, create new annotation tables as well as delete images and data from your own image database. For industrial and scientific purposes IA REST API includes possibility to create user account and utilize authentication.

IA Web API communicates between IA Client Application and host server, and creates database for images, delivers operations and requests as well as creates new endpoints, parameters, bodies, and headers for delivered data and annotations. IA REST API delivers requests from IA Client application to the host server, and response from server to the client in JSON format.

With Image Annotator Web API you can
<li>collect image data from Google with IA Google REST API
<li>collect image data from defined webpage with IA WebCrawler REST API
<li>gather images under studies from folder of own computer with IA Home REST API
<li>create new databases or data sets of specially interesting images
<li>collect, manage and annotate personal images with date, location and text labels
<li>annotate images with date, text and language, and for example polarizing positive-neutral-negative, or hate speech – not hate speech labels
<li>create an image dump to include all fetched images – you will never lose any image completely as deleted images that are not used for annotation or labeling, as deleted images will be removed to IA Dump database used for backup
<li>IA Web API includes possibility to create user account and authentication

Canto, image management and organization system is another app that could utilize some of IA REST API functionalities.  [Link to Canto](https://www.canto.com/features/organize/) Depending much of the functionality of our IA REST API, the there is always a change that this kind of commercial provider like Canto could be interested to buy our REST API.


## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: 
Google Cloud's Vision API has resemblance with IA REST API. The Cloud Vision API is a REST API that uses HTTP POST operations to perform data analysis on images you send in the request. The API uses JSON for both requests and responses. Googles API offers powerful pre-trained machine learning models through REST and RPC APIs. Assign labels to images and quickly classify them into millions of predefined categories. Detect objects and faces, read printed and handwritten text, and build valuable metadata into your image catalog. All this is possible with it. 

"Python Client for Google Cloud Vision" is a client to be used for googles services. Link - 
[Python Client for for Google Cloud Vision](https://googleapis.dev/python/vision/latest/index.html)

The cloud-based Microsoft Computer Vison REST API provides developers with access to advanced algorithms for processing images and returning information. By uploading an image or specifying an image URL, Microsoft Computer Vision algorithms can analyze visual content in different ways based on inputs and user choices. The Computer Vision API provides state-of-the-art algorithms to process images and return information. For example, it can be used to determine if an image contains mature content, or it can be used to find all the faces in an image. It also has other features like estimating dominant and accent colors, categorizing the content of images, and describing an image with complete English sentences. Additionally, it can also intelligently generate images thumbnails for displaying large images effectively. 

Microsoft Azure Cognitive services are implemented as REST API's. Microsoft offers access to Microsoft Computer Vision service which is a client for using these services. Link - 
[Microsoft Computer Vision Client Interface](https://docs.microsoft.com/en-us/java/api/com.microsoft.azure.cognitiveservices.vision.computervision.computervisionclient?view=azure-java-stable)




## Resources allocation
|**    Task    ** | **     Student      **|**Estimated time**|
|:--------------: |:---------------------:|:----------------:|
| Git setup       | Merja Kreivi-Kauppinen| 10 x h | 
| Wiki update     | Merja Kreivi-Kauppinen| 4 x h | 
| Studing subject | Merja Kreivi-Kauppinen| 6 x h |
| Git creation    | Juha Paaso            | 10 x h | 
| Wiki update     | Juha Paaso            | 10 x h | 
| Studing subject | Juha Paaso            | 8 x h |