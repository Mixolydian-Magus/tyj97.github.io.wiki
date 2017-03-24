# The Making of the Webcomic Database (WCDB)
## Slam Dunk Team Members:   
Tyler James   
Evan Noe   

## Introduction   
The members of Slam Dunk Team are both passionate about webcomics - the amount of time and effort poured into these by their creators is admirable, and the quality of the art, humor, and storylines all tend to be fairly high. However, scouring the internet, we became aware of a problem: nowhere was there a definitive source of information on various webcomics, even less so for their authors. No, webcomics were instead left to toil away in anonymity, waiting for people to stumble upon them through word of mouth or internet searches, while other media revel in the success brought upon them by their respective wikis or databases.

This had to stop. So we hit the lab and returned with this - the foundations for a database dedicated to logging webcomics and their authors, as well as the genres they encompass. As the first of its kind, we hope the Webcomic Database can fill a much-needed niche in the annals of the internet.

## Use Cases   
We suspect the WCDB will be useful in the following situations:
* A webcomic fan can use the WCDB to learn more about the history of their favorite comic, or about the author that created it.
* A user who is new to webcomics can, instead of having to go around asking people for webcomic recommendations, browse the WCDB to find one that looks interesting.
* An aspiring webcomic creator can use the WCDB for inspiration, especially by browsing the various pages on genre housed on the site.
* A researcher looking to study webcomics, instead of having to navigate to each individual comic or each author’s respective social media account, can simply click around the WCDB to gain all the information they need.

## Structure   
The database's overall structure is sort of a cross between Wikipedia and IMDB. Users can navigate directly to one of three different pages depending on if they're attempting to learn about a genre, author, or comic. These pages contain tables which link directly to a variety of different pages depending on their specific dedicated content, and then these individual pages tend to link both directly to each other and back to the table. A navbar at the top always allow the user to navigate to a different table, the home page, or the about page.   
### Comic Pages   
Probably the most efficient way to gain information is to access a page about a webcomic itself. Comic pages contain details such as the plot (if applicable), major characters (again, if applicable), and the overall style and direction of the comic. It also contains links to the author of the comic and any genres the comic encompasses, as well as containing an external link to take users directly to the original comic itself.
### Author Pages   
Author pages contain primarily biographical information about a webcomic author. An author page will also typically list any influences that the author has cited as having an effect on their work, as well as any controversies the author may have found themself embroiled in. Of course, it will also contain a list of comics the author has worked on, as well as the genre or genres of said comic.   
### Genre Pages   
Genre pages are typically the shortest pages, primarily containing a brief description of the genre as it pertains to webcomics. They also contain a list of examples of comics using the genre - and, of course, these lists link to the comics' respective pages on the WCDB.

## Coding, Development, and Tools   
Every page of the site was initially written using HTML5. A bare-bones skeleton was written first, primarily being used to finalize the research and content as well as being used to create a rough layout. The navbar was then inserted into each page; rather than being a separate file, the navbar is a few specific lines of HTML that has been inserted into every page on the site.

CSS was all applied in-line, rather than using internal or external style sheets. This was primarily to have finer control over each aspect of the page. For comic and author pages, colors were selected that matched the primary color of the source website; otherwise, background colors were mostly arbitrary. The text is entirely in Helvetica and uses default font sizes.

There is exactly one element of JavaScript on the site: the Random Page button, located at the bottom of each of the 12 article pages as well as the splash page. The button uses a function which hard codes each article page into a matrix, then randomly selects one of the pages and navigates the user to that page. Should the function happen to select the page the user is already on, it will automatically run again until it selects a page other than the one the user is currently on.

## A Rough Development Timeline
After an organizational schedule was drafted, we got to work. While one team member drafted a rough style guide, the other member began researching and inputting raw data into HTML files. This data was eventually shaped according to the style guide and became the initial version of the article pages.

The next step was refinement. A second pass was made at the article pages, adding images and hyperlinks. At the same time, tables were compiled to connect the articles, and a navbar composed to connect the tables.

The final steps were to create the about page, the splash page, and finally the Random Page button. After that, it was simply a matter of "push it and pray".

## Hosting   
The WCDB is hosted using the free GitHub Pages hosting service. A GitHub repository was created using specific naming conventions. When combined with a free URL generated using a website called Namecheap, this service allows us to host the site directly from the repository. Each page of the site is simply stored in a properly-named HTML document on the master branch of the repository. Site images are also stored on the repository.