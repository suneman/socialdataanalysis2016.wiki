This page contains information about the assignments and final project. 
## Assignment 1 & 2

The lectures in this class run over 8 weeks. Each week, we will post a number of **exercises**. After a set of lectures, we will post an **assignment**. The assignment is a subset of the _exercises_. This means that, _if you solve the exercises each week, the assignments will be easy_. Since Assignments 1 and 2 will be written reports (IPython notebooks), summarizing the work contained in exercises preceding it. 

* Assignment 1 is available [**here**](http://nbviewer.ipython.org/github/suneman/socialdataanalysis2016/blob/master/assignments/Assignment1.ipynb). (**_see details regarding Formalia below_**) 
* Assignment 2 will be posted during lecture 8\.

### Groups

* Assignments should be handed in in groups.
* Groups should have 3 members.
* It's preferred that you can work in the same groups throughout the semester.
* All group members should be familiar with every aspect of the assignment. That means, that you can split up the writing, etc, but everyone in the group should be able to solve every exercise. If there's an exercise that you can't solve, talk to your fellow group members, the professor, or one of the TAs about how it's done ... otherwise, you will be missing out.
* It is possible to have fewer than 3 group members, but we judge all reports the same, so being 3 in a group decreases the amount of writing you have to do.

### Formalia regarding assignment 1-2

_We will be grading your .ipynb file, it should be uploaded via [http://peergrade.io/](http://peergrade.io/)_

* For the delivery:

> give the file any name, e.g. `Assignment1.ipynb`
> 
> **make sure that your code runs and renders all images, prints, etc before you save your file and upload**. We recommend restarting the kernel under 'Kernel' and then clicking Cell --\> Run all before uploading. 
> 
> double check that your file renders correctly once you've uploaded it to [http://peergrade.io/](http://peergrade.io/) (you will be able to do this as part of the upload procedure). Remember that you'll be annoyed to get bad evaluations because no-one could see your plots.
> 

* Remember that the Notebook should be anonymous, so don't include your name and student ID.
* To help us navigate the Notebook, it's a good idea to repeat the question you're answering.
* Try to control the length of your notebook. While grading, we look at how you prioritize material and express yourself clearly and succinctly.
* Read the text carefully - make sure you understand the question. And make sure that you answer all sub-questions, etc. (It's easy to miss something, so be thorough).
* Do not make one single program to solve all exercises. Split your code according to the questions
* The notebook is designed to contain your code, so _do_ include it. But do keep it short & neat (minimize long outputs, etc)
* Format your plots properly. Axes must be labeled, make sure there's text explaining the figure, use `%matplotlib inline`, etc.
* Make sure that you use references when they're needed and follow academic standards.
* Be precise, write in objective language (avoid: "I think ...", "In my opinon...", etc) - if you make an observation, support it with data.

## Project Assignments Overview

The point of the Project Assignments is to try out the skills you've learned in the course on your own dataset. We've been working on understanding networks and natural language processing, so the idea is to find a dataset to analyze that will let you show off what you can do.

Here are some example datasets that it might be fun to work with

* Specialized wikis for whatever you're into. E.g. [Wookiepedia](http://starwars.wikia.com/wiki/Main_Page), or one of the Simpsons Wikis.
* IMDb (networks of movies connected by actors), reviews of movies, movie durations, etc.
* City data. Metropolitan cities, like [NYC](https://data.cityofnewyork.us) or [Copenhagen](http://data.kk.dk) like to open up their data to young cool hackers like you.
* [Wikileaks](https://wikileaks.org/index.en.html)
* [Twitter](https://twitter.com)
* More examples can be found in [Jim Bagrow's list](http://bagrow.com/dsv/datasets.html)
* And _new ideas are very welcome_. You should work with something that interests you - that way the project will be much more fun to work on.

> Handing in the assignment: Simply upload to [youtube](http://youtube.com/) (the higher the resolution the better) and submit the link to [peergrade](http://peergrade.io/).
> 

### Project Assignment A

The first part of the final project is a 5 minute movie, which explains the central idea behind your final project.

The movie will be evaluated on how well it explains the central idea behind your final project (what is it?, why is it interesting?), as well as an outline on the elements you'll need to get to your goal - and the implementation plan. But other than that, there are no constraints. And we do appreciate funny/inventive/beautiful movies, although the academic content is most important. Note that we'll display the movie to the entire class.

(The maximum length is 5 minutes, but its OK if the movie is shorter.)

Here are some examples of films. Note that the previous couple of years, [this class has focused on building twitter bots](http://sunelehmann.com/2013/12/04/youre-here-because-of-a-robot/) (and not learning philosophy from Wikipedia), so the example movies are about social bots and not about the type of projects you'll be doing (although it would also be OK to build a twitter bot). But you'll get the idea.

* Watch example 1 [here](https://dtu.coursera.org/02805-001/lecture/43).
* Check out example 2 [here](https://dtu.coursera.org/02805-001/lecture/45).

### Project Assignment B

The deliverables for the Final project will be

* A website/App. Using or displaying an analysis of a dataset. Use this opportunity to choose a dataset that interests you and use the theoretical & visualization tools from the class to understand it!
* A two page report (see below).

The idea is that you can create much more complex, dynamic and interactive analysis (and visualizations) on line. So the app/website is a way for you to present your work in a way that everyone can understand it ... including dynamic visualizations, interactive analysis, etc, etc ... that would not work on a piece of paper. The app/website should be selv-contained and explain your work; a useful rule of thumb for the level of detail is that your mom should be able to understand the general idea.

The report tells us about your considerations in creating the page/app, as well as the technical aspects of the theory you used to analyze, understand, and visualize the data.

### Website/App

This part of the assignment is quite free. It can be as simple as an oldfashioned static web-page, and as complicated as you want it to be. Let your creativity run wild (but keep in mind that this is not a coding class - we still care mostly about content and analysis). We will give you feedback on your vision as part of Project Assignment A. You do not need to attach any code. Simply deliver a link to the app + the report.

For hosting, we recommend using your DTU web-space or a free online service.

Again: getting your code to run remotely is _not_ required (although nice) - the important thing is to show off your work, so a simple, static html page with visualizations & simple explanations is just fine.

### Report

The report will be two pages, otherwise following the same format as assignments. **It must contain four sections** with the following headings & content

* **Motivation**. What is your dataset? Why did you choose that one? What is your goal for the end user's experience? 
* **Theory**. Which theoretical tools did you use? 
* **Implementation**. How did you go about implementing your idea? Which practical tools did you use?
* **Discussion**. Think critically about your creation: what is good?, what is bad?, what is still missing, why? Pay special attention to an analysis of aspects that did not go as expected, failed attempts, etc.

Report format:

* The reports should be formatted according the standard [ACM SIG Proceedings Template](http://www.acm.org/sigs/publications/proceedings-templates). 
* Check that figures display correctly and have a caption. Axes must be labeled, etc.
* Make sure that you use references when they're needed and follow academic standards.
* THE ASSIGNMENT MUST BE IN PDF FORMAT. MS Word and OpenOffice are particularly unpopular; handing in in non-pdf format will negatively influence your grade.