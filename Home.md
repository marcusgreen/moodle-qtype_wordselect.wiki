##Goal
To create a Moodle question type that allows a teacher to very easily create text where one or more words are indicated to be the correct answers. The student is presented with the text and can select one or more words and is marked according to if they are correct.

##Description

This question type is designed to ask students to select text according to some criteria. For example "select the verb in the following sentence". Conceptually this is a little like a multiple choice question type (with multiple selectable options). The indicated words (with the delimiting characters around them e.g. [sat])are correct and all other words are incorrect. The current code defines a word as some text with space around it. HTML characters are stripped out first to generate a list of potentially selectable words, meaning it is possible to put words within a table.

Pedagogically this type of question has the advantage of it being possible to give no clue as to which word is to be selected.  You might address the problem by offering four multiple choice options with different words in locations but this will narrow down the selection that the student can possibly make. By making every word selectable the student has little guide as to which is the correct answer.


It has some ideas in common with this question type which was never completed.
https://github.com/jayeshanandani/moodle-qtype_highlightwords
The concept is discussed here

 * https://moodle.org/mod/forum/discuss.php?d=251697
 * https://moodle.org/mod/forum/discuss.php?d=239171
 * https://moodle.org/mod/forum/discuss.php?d=327192
 * https://docs.moodle.org/dev/Search_Question_Type


##H5p working example
A working example of the concept using H5P
https://h5p.org/mark-the-words

To see more about h5p see
https://github.com/h5p/h5p-moodle-plugin

I have got this to display in moodle after doing the editing of the questions on an installation of Wordpress

###Grading

Selecting any incorrect word will cause the question to be graded as only partially correct.

Each incorrectly selected word will deduct a mark down to zero. The reason for this is to discourage a strategy of simply selecting all words. So if you select one correct and one incorrect answer you get zero marks. If you select all incorrect answers you will also get zero marks, etc etc. All answers will be worth one mark, there will be no user setting of mark value.

###Feedback
It may be a good idea to have an option to display the correct answers under some circumstances. This might be done either through icons within the text or by displaying the question text with delimiters in the feedback area.

###Status
The code is currently working as an Alpha version and has been developed under Moodl 3.0/3.1. I will be testing it with the qpractice module.


######TODO
 * Backup/Restore
 * Tests
 * Combined feedback
 * Check (or possibly not check) that something is checked
 * A more sensible version number
 * The ability to include images with with the question text

###Roadmap
 * Feedback according to what word is selected. 
 * Work in the Moodle mobile App

