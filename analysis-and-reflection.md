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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section. In addition you can get up to 3.0 points due to correct Project management. More detailed evaluation is provided after each heading.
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

1) More details exposed through resources
- For practical purposes, the models and data available in the system were kept to minimum. This meant, for example, using attribute names as "unique identifiers" in the system. To have a proper usable system, identifiers and descriptive names should be kept separate.
- Control information should be made visible in the resources (see point 2 below)

2) Selecting better hypermedia standard or hacking collection+json
- Collection+JSON does not have HTTP methods identification in the standard. Mason or Siren or some other standard would have been better. Now, after all the work is done, I find out that Collection+JSON can also be adapted to include such information but not in the most convenient way. The upside of using Collection+JSON is that since everything is a collection, it is quite easy to implement browsing of such resource.

3) Creating links and shortcuts within the system
- Now the system is pretty crude and you need to click many links to get information you want. This is not very user friendly.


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

I would have made a smaller project. Even though I tried to keep things to a minimum, there was way too much work and there was not enough time to focus on good programming style, or in the end, on client programmin.

I would have selected a better hypermedia format, or hacked Collection+JSON to include control information (entirely possible by using "self"-directed links in items).

I do appreciate learning about how sticking to carefully planned, logical API structures helps when creating the client. Even though I did not have much time to devote to client programming, it quite easy to create general functions to accessing resource information, not dependent on the resource in question.

I would have started studying Javascript, JQuery or possibly React on the side if I had been wise. Studying JS and JQuery while trying to focus on API utilization was a bit silly.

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

Actually it took a long time to get my head around the RESTful ideas. I am still not 100% sure I know everything that Fielding wanted to say in his thesis (for example about caching) but I probably know what is generally meant by making RESTful APIs.

I also had trouble seeing the big picture of the API implementation while creating small bits and pieces for the code. I don't know if there is a better way than just doing things yourself and figuring things out and finding in the end that things were not as difficult as you thought they were.

Also, there must be an easier way to write documentation for APIs, than by hand in service such as Apiary.

I had some familiarity with Django before this course but decided to use Flask because it is probably lighter and good to learn for future purposes. But now I am not entirely sure. The complexity grows when you start making something even moderately big such as an API, and I think I would have been better of with sticking to Django And its restful additions.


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

I have mixed feelings about the course. It was very useful, and I did learn a great deal. However, reading the course book and slides, going through the tutorials and exercises and making the assignment took me about 200 hours, depending of course how you count hours, could also be more if you count in the breaks and moments when you just run out of energy and can't do anythign more.

In 40h working weeks that is 5 weeks. And in practice, periods in University are really just 7 weeks and there is a lot of overhead and wasted time in travel, waiting for lectures, mandatory group work etc so that is pretty close to one full period of work.

It was my own bad that I started the course in the summer but ended up working and not studying, which made the completion period pretty long.

In short: very useful course but just too much work for 5 credits.

The online material was generally good. Sometimes I could not decipher what was meant by certain expressions and the text should be proofread but generally the materials and exercises were gold. I do appreciate that it was possible to complete the project online. It makes things more flexible for use who work.

I would recommend you FORCE students to use a certain hypermedia standard (such as MASON). That would have made things easier. I think you should also force everyone to use the same project structure and that all material would stick to that same structure.

One big critical point: why on earth are you using 2 example cases (Sensorhub and MusicMeta)? That just makes everything more complicated, so as a student you are constantly made to thing of those two AND the assignment topic implementation. I see absolutely no point in having those two.

# Project management
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Project management</strong>
</summary>

<bloquote>
This section should not contain anything. Just be sure that meeting notes and resource allocation are up to date
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Resource allocation was filled for all deadlines: <strong>0.5</strong></li>
	<li>Good meeting notes were taken during each meeting <strong>1.5</strong></li>
	<li>Good time management during the whole course <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

:pencil2: *You do not need to write anything here. Just be sure that your meeting notes and resource allocation are up to date*

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Analysis and reflection| Teemu | ~2h | 
|||| 
|||| 
|||| 
|||| 