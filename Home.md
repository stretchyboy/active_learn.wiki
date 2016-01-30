# Active Learn Redesign

I never finished this but an opportunity to work on it has come up at uni so I'm going to redesign and finish it.

## Aim
Help Y10/11 learners master binary maths techniques with emphasis on the questions that come up on OCR GCSE Computing Exams.

## Usecases
* In classroom possibly with live competition
* At home / project time use
* Formative Assessment
* Feed-back and Feed-forward in exercises
* A multi question type summative mode ??
* Is a quick fire ipsative mode sensible ??

##Subject areas
* Binary Addition
* Binary -> Denary
* Denary -> Binary (conditional subtraction of column values method)
* Denary -> Binary (division and remainder method)
* Binary -> Hex
* Hex -> Binary

## Strategies and justifications
1. Techniques and layouts based on paper based approaches - Relevant to exam
1. Asks random questions (so students can't copy from each other meaning they can help each other but not distribute answers)
1. Actively adapting to the skill levels of the learner whilst drawing them forward, using heuristics derived from exam marks schemes to pitch each subsequent question.
1. It can give hints if stuck - the mistake is highlighted and the nature of the mistake and what to do is shown
1. Scoring based on difficulty of question and number attempts taken and the heuristic score of the question 
1. Exam scoring based on the first answer given to a question and the mark scheme marks available on that question - realistic 
1. Accessible
  1. Disability - 
    1. Dyslexia - font, font size, colour, layout
    1. screen reader?
    1. Answer entry - mouse click , keyboard, writing???
  1. Language - simple English
  1. Device agnostic / Cross Browser
     1. Raspberry Pi Browser
     1. Safari
     1. IE 10/11
     1. Chrome
     1. Firefox
     1. iOS
     1. Android web browser
     1. Firefox OS
     1. The tablets - Windows Surface 
1. Prints out a paper based set of question matched to the student’s performance, to reinforce the link to exam performance
1. Recording in a way the teacher can see. 
  1. Records to a TinCan API Learning Record System ??
  1. Possibly optionally run from a RPi?? local web server with Socket.io for live tracking
    1. Would use names from RPi login user via a classroom launch script "sensible-browser http://whereitis/quiz?user=$USER"
1. I wonder if competition motivation might help (with due regard to not demotivating the ones struggling).


Pen entry would be awesome.