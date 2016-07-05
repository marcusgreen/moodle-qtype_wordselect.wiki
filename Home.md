##Goal
To create a Moodle question type that allows a teacher to very easily create text where one or more words are indicated to be the correct answers. The student is presented with the text and can select one or more words and is marked according to if they are correct.

##Description

This question type is designed to ask students to select text according to some criteria. For example "select the verb in the following sentence". Conceptually this is a little like a multiple choice question type (with multiple selectable options). The indicated words (with the delimiting characters around them e.g. [sat])are correct and all other words are incorrect. A word as some text with space around it. HTML characters are stripped out first to generate a list of potentially selectable words, meaning it is possible to put words within a table.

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

The marking is designed to discourage a strategy of "select all words so you are bound to 
select all the right words". Each incorrectly selected word will deduct a mark down to zero.
For example, selecting one correct and one incorrect mark will result in zero marks. Selecting one correct and
two incorrect will also result in zero. A count of all incorrect marks is deducted from a count of
all correct marks unless there is a negative result, in which case the mark is set to zero.

An attempt will be graded as correct if all correct and no incorrect words are selected. If any  
incorrect words are selected it will be marked as partially correct. In interactive mode the penalty
defined in the editing form will be applied with each new check/attempt. This defaults to 33.33%

###Feedback
If the quiz has the right answer display selected, square braces will be shown around any unselected
correct words. The square braces are not related to the default characters used in the editing interface.
This is designed to allow the user to see the correct responses within the text rather than look at the feedback
area (an approach used in some other question types).

###Images
Images will work in the question type if they are pasted into the text editor. This means they get saved and 
backed up as encoded text.

###Sample questions
The question type comes with a set of sample questions in xml format.

###Status
The code is currently working as an Alpha version and has been developed under Moodl 3.0/3.1. I have tested it briefly with the Question Practice module and it seems to work. https://github.com/marcusgreen/moodle-mod_qpractice
 
######TODO
 * Backup/Restore: Seems to be working 
 * Tests: Behat tests created, may do some phpunit ones
 * Combined feedback: Working



###Roadmap
 * Feedback according to what word is selected: Only if it can be done with no/minimal syntax required
 * Work in the Moodle mobile App: Probably not any time soon. It appears to work fine on standard mobile browsers.
 * A way of marking some words unselectable. Only if it can be done with no/minimal syntax required
 * Flexibility in assigning penalties. This is just a concept, I have no real ideas on this.

