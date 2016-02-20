# LANGUAGE LEARNING TEAM:

Project: Lexolingo:

members: Phoebe Miller, Mathew Silva, Adarsh Binani, Daniel French, Antonio Recalde Russo.



## SPECIFICATIONS:

Goals:
-- Primary: 
    - Improve software for teaching Japanese/Chinese vocabulary.
    - Integrate functionality from existing projects into a single project
        -- Lingolearn
        -- Open fluency
        -- Xenogloss
    - Create improvements by adding new features.
    - Select one project as a platform, and integrate all other projects into it.


## Special Requirements:
1) flashcards should have images and audio: 
    Anki supports pictures and audio and deck editing by student
    see: https://ankiweb.net/shared/info/1217051330 for format
    
2) A confuser feature - 
    Instructor can create the cards with alternate pronunciation or text, so the English will be the same,
    but the foreign text will have variations.
    LingoLearn uses fixed lists of alternate Kanji

3) Dictionary -
    A popup dictionary activated by clicks on individual words in the flashcard.

## Base system

### Data Source
#### External imports
    Direct import of anki decks into the system using a converter.
    Load from a flat file - 2/3 columns (csv)
    Keep Track of flashcard source (for tracking - comment?)

#### Local Storage
    Instructor can create and edit the decks and the cards
    Students can create and edit own decks 

### Student sign up
    Students sign up and are approved by instructor 
    Instructor send out invitations to student


### Courses
    Instructor designs course
    #### Lesson
    What to show students in the deck
    #### Quiz
    Automated grading for multiple choice
    Fill in the blank and grammar quizes

    #### Student Progress



## DEVELOPMENT PLAN:
-----------------

This team shall chose an existing project (Xenogloss, LingoLearn, or OpenFluency) as a platform, and integrate the other projects' functionality into it.
The choice will be made based on the following factors:
    - Technical relevance: How the project's technology stack leverages the strong points and possible shortcomings of these technologies. Namely, is the tool appropriate for the job, and how hard is it for developers to start working with it.
    - Transferable design: How easy or time consuming it is to transfer the functionality from each project to a different one.
    - Ease of installation: How easy it is to install each application given the current design.
    - Extensibility: How easy is it to extend/create new functionality given the current design.
    - Design: Is the design/architecture worth using.








## TEST PLAN:
----------

Usability Testing
Unit and Integration Testing
System and Performance Testing








## RELEASE PLAN:
-------------
    [something here...   ]







## ANALYSIS:
---------

OPEN FLUENCY:
- Key features: 
    -- Images and sounds created by instructors or students.
    -- Load simple text file as flash card “deck”
    -- Optional timed quiz questions so students have less time to look up words (cheat)

- Summary: 
    Open fluency relies of multi-sensory memory stimulation in order to achieve greater efficiency in language learning. This results in active learning as opposed to routing memorization. Open Fluency is open to all languages, but currently focuses only on Japanese. It provides content customization, student learning progress tracking, and collects data for language acquisition research.
- Technology:
    Language: Groovy 2.4  (check)
    Framework: Grails 2.3.7 (check)
- Installation:
    Easy installation. Simply run a .bat file.
- Design and Extensibility:
    - Back end:
        -- The use of the Grails framework makes it easy to incorporate new functionality. The base project is very well written, and easy to understand.
        -- Given the current team knowledge, the learning curve to start adding meaningful content is almost 0 due to the fact that Groovy is very easy to learn for Java developers.
    - Front end:
        -- Uses twitter, bootstrap, css, jquery, d3.
        Very nice UI, but needs to be more intuitive.

Potential issues:
    - The project is written in Grails version 2.3.7. The latest version is 3.1.1. The team must resolve whether it is possible/convenient to migrate the open fluency project to the 3.1.1 version.
    - Some unit tests are not passing, which may entail some debugging.




Xenogloss
- Key features:
    •   Built-in dictionary accessible for learning but not tests
    •   Control order, multiple choice/fill-in-blank questions with semi-automated grading
    •   Include notes after review scores on answers, custom scoring, etc.

- Summary: 
    Xenogloss provides a customizable learning environment, that employs state of the art vocabulary acquisition techniques, supporting live, in place lookup of characters and words. It produces associated annotations, examples and related words from a database. The application has a "word rank" functionality which distinguishes vocabulary based on how useful a word is. Additionally, Xenogloss  streamlines the grading process for instructors by associating identical student responses to test questions, such that instructors can grade all students’ identical responses at once. Xenogloss gives instructors and researchers access to useful statistics that reflect the student progress and learning. Xenogloss' practice algorithm is loosely based on the one used by SuperMemo, which purportedly achieves a 95% retention rate in learning foreign languages.

Technology:
    MySQL database (tables primarily InnoDB)
    PHP implementing RESTful API, outputting JSON
    Current front end: HTML, CSS, Javascript/JQuery
    Requires PHP >= 5.3 and MySQL >= 5.
    Vanilla PHP.


Installation:
    Easy installation, however, it requires separate steps for installing the Application, Database. 

Design and Extensibility:
    Xenogloss is a RESTful application. There is virtually no coupling between the back end and front-end services.
    Xenogloss' front end uses simple HTML5, CSS, and Javascript. The back end is written in vanilla PHP.
    According to Xenogloss' Milestone 3 report, system and performance testing was not done extensively since features of the application were still being worked on and refined at the time of delivery. It Features an extensive API. The back-end communicates to with the front-end end via JSON.
    Not all APIs exposed by back-end are currently used by front-end. The design document encourages a review of the API to see how to make further use of otherwise unexposed APIs.
    Xenogloss is language neutral. It is not designed exclusively for Chinese and/or Japanese.
    

Potential issues:
    - API's require reviewing. Much of the functionality is not being used by the front end. May have to cherry pick which API functions should stay. 
    - Searching for a word in the dictionary is slow. 





Lingolearn 
- Key Features  
    •   “Confusers”. Variations on long vowels, small tsu, similar kanji, kanji/kana boundaries
    •   Loads simple text file enabling use of existing Anki flash card “decks” for textbooks


- Summary
    LingoLearn employs an innovative approach to learning a foreign language by combining the traditional techniques of flashcards and spaced repetition with the concept of “confuser” characters. These confuser characters are generated by manipulating the Japanese kanji, hiragana, and katakana to generate similar looking answer choices.  Through the use of these confuser characters we seek to present students with answer choices that look similar enough to test to make sure they have learned the word in question. 

Technology:
    LingoLearn uses Java as its main programming language.
    Google Web Toolkit (GWT) is used to power the presentation and service layers 
    Google App Engine (GAE) and Google Datastore to implement the persistence layer. 

Installation:
 [ something here... ]

Design and Extensibility:
    Based on LingoLearn's final report, there were many issues related to the choice of development tools. Particularly, the Google App Engine. They state that a lot of time was lost in configuration due that the team was unfamiliar with the technologies chosen. It is advised to learn from their experience and avoid these issues in this current project (Capstone-LexoLingo-2016).
    
    Strong points:
    The flashcards in LingoLearn support multiple alphabets for a single card. A single flashcard has a kanji, hiagana, and katakana translation.
    The confuser code doesn't appear to have dependencies on the app engine code so it shouldn't be too difficult to port it to other platforms.

Potential issues:
    Requires a gmail account in order to register for the application.
    The toolset may create some configuration issues during development.




## DEVELOPMENT PLAN DECISION:
--------------------------

The team decides to use Open-Fluency as a platform for integrating all Applications (Xenogloss, OpenFluency, LingoLearn) into a single application. This decision was made based on the following factors:

- Team knowledge:   (best: Open Fluency)

    OpenFluency is the best match to our existing knowledge (all developers know Java). 
    The Groovy and Grails framework has a virtual 0 (zero) learning curve for Java developers. The LexoLingo project is also written in Java, however, upon reading LingoLearn's  final report on page 25 under "bad decisions" 

    (    -- "Google Web Toolkit has some limitations that were difficult for us to deal with at times." 
        -- "...the Model-View-Presenter framework proved difficult to understand at first as it is somewhat different than a traditional MVC framework." 
        -- "...The use of technologies that were new to most of us came with many open questions about which Java libraries were the best, most current, and most compatible."      ..italics, gray)

        we decided not to opt to use LingoLearn as a platform for our project. 

    

- Ease of Installation: (best: Open Fluency)

    One of the requirements of this project is that the resulting software should be easy to setup. Open Fluency's architecture is be far the best in terms of installation. 


- Extensibility:  (best: OpenFluency)

    Both OpenFluency and Xenogloss can easily incorporate the other projects functionalities as their own. However, OpenFluency provides richer front-end, and back-end features which would be more difficult to transpose into Xenogloss than the other way around. 


- Technical relevance:
    OpenFluency uses the Grails framework, which is an excellent tool to accomplish the task at hand. We plan on migrating the current OpenFluency project to the latest version of the Grail framework.

- Design: 
    [something here...   ]




PROPOSED TECHNOLOGY STACK AND VERSIONS:
---------------------------------------
    Grails 2.x
    Java 1.7
    MySQL 5.x(production backend)
    Anki card format for imports




