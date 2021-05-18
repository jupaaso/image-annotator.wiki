# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: 
As we did not implement personal, private photo part of the application that would be kind of next development area on photo side. Additionally for the photos need to think what would be the best way to proceed with it. Later, after having completed the upload for the photos section (copy paste from image) and also the annotation section (more or less copy paste from image) where photos can be categorized, the next development step would be to create slideshow feature for the client to better present the photos of your chosen category. 

As we still have so many boogies in client application, we see that correcting those is important future work.

Database user model needs to have extra rows as "nick name" and "active/not_active" boolean flag so that user can be deleted without loosing images and annotations loaded by user.

We also did not implement some useful database queries for the images, like images-by, imageannotations-by, imageannotations-by-image as an example. When image database grows and image count increases these features would much improve the search and compare needs of different images and image's annotations. 

As the multiuser environment is not yet clearly presented in our work and would need some improvements on client and instruction side to show what user can do with other user's annotated images now and how it is planned to be in the future. Just to explain and show how users see other's images, and what kind of possibilities they have with those images.



## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: After DL1 with API description and DL2 with database implementation, we should have pruned the API resources to minimum acceptable, and also have the database models on that minimum level also. That would not only have reduced the work load on coding significantly but also on database and resource testing. That maybe would not have that huge impact unless we had not faced difficulties with VScode debugging as we did not get that to work with pytest. That leaved too many boogies to several files, like models.py and resources.py. These boogies effected to testing and client development, as constantly new errors in utils-file or resources file and functions needed to be corrected. That created kind of snowball effect.

We did not know how painful it could be to have and deal with images. Our resource test development and coding stopped completely for three of four weeks, as we could not proceed with problems related to image json content, that was needed for testing image post and put methods. Now we know that without excellent skills on image handling between API and database, it is better to choose a more simpler subject, and most likely gain better grade with that way. We hope that next PWP courses would explain to students what difficulties there can be when dealing with images, and maybe give some instructions or an exercise with image handling especially in resource testing.

We noticed at the end of the project that we should have implement rows for "nickname" and "active/non_active" boolean flag into database, when dealing with user accounts. Deleting a user account with these features in database would succeed better. 

## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: We did not manage to use VScode debugging with pytest. That lead to many hidden errors in utils.py and resources.py files.

We should have chosen GitLab for development environment insted of GitHub, as there project can be all the time connected into GitLab, and debugging works well with VScode. Note! This should be pointed out for students on the coming PWP courses.

We had huge problems with resource_test.py, as we did not get image post and put methods to work properly.

Client development was difficult due to errors in models.py and resource.py files.

Most easiest part of the project was the apiary documentation. Apiary document is basically quite logical to make, and these are some very useful examples for that. 

Most difficult part was to create resource_test.py. Difficulty was generated from the fact that we did not get VScode debugger to work with pytest, and that there was a major problem with image post and put method implementation. 

Pytest was kind of difficulty itself. It still is not completely clear how to generate the test cases for it. This was the first course where pytest was used, so lack of pre-knowledge did not make it any easier.

## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write here your text*


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|         | Merja      |       1 h        | 
|         | Juha       |       5 h        | 
|||| 
|||| 
|||| 
