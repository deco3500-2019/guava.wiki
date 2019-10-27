# 1.0 Poster 
<img width="900" src="https://user-images.githubusercontent.com/22660101/67634277-610e7180-f905-11e9-826e-604c454ba34c.png" />


# 2.0 Summary  
<p align="justify">
Learning a language can be a very daunting process at any age, with the need for persistence and motivation in order to become proficient. A language learner’s attitude can have a positive or negative impact on their learning, as well as their motivating and demotivating factors [7]. The two leading motivations were the learners interest in the target language (integrative orientation) and the involvement of the practical benefits that learning a language comes with (instrumental orientation) [1]. 
</p>

<p align="justify">
It was evident that repetitive learning experiences with no optimal challenge or novelty typically lead to low motivated behaviour and thus negative learning experiences, preventing learners fro solidifying their understanding of their new language. We developed an application that aims to  assist language learners to find those motivating factors whilst learning, not only just to see progression within the language, but with the added motivation of food as a result. 
</p>

<p align="justify">
As stated from a study of the virtual immersion with language learners in London, “knowledge of culture is critical to success in English as a Foreign Language (EFL)” [7]. We envisioned the language learner immersing themselves not only just within the language through the language but also with the culture. The learner is able to learn new dishes from such countries as well as learning facts about the food and the language. 
</p>

<p align="justify">
As many learners desire but struggle to visit a country with the learning language, our application allows the opportunity to be presented with a further insight into the everyday life of that culture. The cultural immersion is intended to allow the language learner to gain their knowledge through observation, participation and engagement. Our aim was to improve their attitude toward the language with a positive, tangible outcome, (the recipe they’ve completed) as well as the ability to receive immediate feedback for improvement.
</p>

# 3.0 Process 
The steps we took to get to the final prototype.


## 3.1 Brainstorming
<p align="justify">
The team had several potential domains we were interested in, and narrowed the focus down to a specific area to research. Immersive learning and food as motivation stood out as topics that were the most appealing across the group.
</p>

## 3.2 Initial Research
<p align="justify">
Our initial research then looked at ways we could combine both of those topics, allowing us to define the problem space better before moving forward with suggestions for it.
</p>

<p align="justify">
From our proposal, two major impedances to language learning stood out, the motivation for learners to approach new languages [1] and the environments they learned in [2]. Perhaps there was a way space could be used to create an environment that works for users?
</p>

<p align="justify">
Initially, our understanding of immersion and how we could use it as a part of our system, was through the idea of “being surrounded by the language” in a literal sense… In our final prototype instead, the immersion comes from spending time participating in culture
</p>



## 3.3 Learner Interviews
<p align="justify">
Through her connections at the linguistics school, Aizel conducted Interviews with language learners to understand what their experience was. The team then analysed the quotes from those interviews to see what learners valued, prioritised, and were aware about with regards to their process of learning new languages
</p>

<p align="justify">
Some users found themselves engaging more when they absorbed the culture alongside the language they were learning. There was context associated with what they learnt, as they could see the situation and attach words to it. Moving forward from the point of making a space work for users, perhaps we could make a dedicated spot / activity that users associate with learning, which they could integrate into their everyday routine.
</p>

## 3.4 Prototype 1: Google Assistant Prototype
<p align="justify">
Parallel to our interviews, Lachlan worked on a prototype that would let us have a system that users could talk to and that would respond to the. However, the scripted nature and google translate being inaccurate / sloppy with pronunciation meant that putting it in front of users would have had very unpredictable responses. 
</p>

## 3.5 Prototype 2: Cue Cards Assisted Prototype
<p align="justify">
Around this stage, the Decision had been made to use Malay as the language that was being learned. The benefits of this was having a native speaker on the team who themselves had experience engaging with Malaysian culture, and so would be able to provide a clear picture of the feeling / goals the system would deliver on
</p>

<p align="justify">
This prototype used physical cue cards alongside an interface that encouraged users to break down sentences into words, and further break down words into syllables, before pronouncing them
</p>

## 3.6 User Testing Session
<p align="justify">
A session to see what parts of the prototype needed to be cut or refined, and understand how learners would perceive the learning experience when delivered more interactively than simply reading a word on the screen in no context. A simple situation is provided.
</p>

## 3.7 Final Prototype
<p align="justify">
A prototype incorporating feedback from user testing, and involving a more practical scenario of completing a recipe, within specific limitations. This prototype has the context of creating  a recipe, with words, concepts and context similar to one that would be found in an everyday situation in a normal kitchen.
</p>


# 4.0 Prototypes
Our attempts to create a system that would tell us more about the problem space and learners.
## 4.1 Google Home Prototype
<p align="justify">An experiment to see how we could use existing speech recognition to teach words to users… Unfortunately not used in final prototype or tested at all…</p>

This prototype had several critical limitations: 
* It couldn’t code-switch well between languages - that is to say, it would mix formal and informal translations
* Couldn’t recognise alternate pronunciations
* It’s own pronunciations wouldn’t be accurate
* Slang and everyday words wouldn’t always be recognised either 
* Default playback of words often inaccurate due to being machine generated

## 4.2 Cue Cards Assisted Prototype
This prototype was a simple system that “said” words out loud when users clicked certain prompts
* Provided an understanding of how interface and feedback should work
* Words from everyday situations used for cue cards, but not 

## 4.3 Final Prototype
![finalprototype](https://user-images.githubusercontent.com/22660101/67637729-261e3500-f929-11e9-8bbc-182adc01b821.jpg)

![GuavaFinalPrototypewithoutlines-01](https://user-images.githubusercontent.com/22660101/67637475-cd4d9d00-f926-11e9-81b9-b3afd93f4734.png)



## 4.3.1 Interface
<p align="justify">An improved version of the previous interface, but this time with an actual, complete process and steps to follow in a specific order.</p>

## 4.3.2 Feedback Mechanism 
<p align="justify">
A simple prototype consisting of 3 LEDs and 3 buttons was created on an Arduino Uno. When users attempted the pronunciation correctly, an LED would light up as feedback that they were correct. The number of LEDs corresponds to the 3 attempts that the user gets in the interface. Each button controls a separate LED where pressing it toggles the LED’s state between Low and High (on and off), allowing the LEDs to be reset relatively quickly.
</p>



## 4.3.3 Augmented Reality Display
A display that shows the names of the foods in another language.when a phone hovers over a QR code associated with specific food.


## 4.3.4 Ingredients

<p align="justify">
Iced tea, grass jelly, coconut jelly, water
Chosen because they did not require heat or sharp utensils
Readily available, didn’t require long wait times and / overseas delivery
Similar to local recipe without needing preptime / overnight processes
Recipe variant being one that requires ten minutes at most to complete, to keep the session short and interesting (the team believes that sustaining interest can be troublesome if something is too complex and the learner feels like they hit a brick wall)
“Slapped together” recipes are very popular in Malaysian culture, ingredients one wouldnt expect to go together are often mixed to provide a refreshing escape from the heat and humidity
</p>

# 5.0 User Testing 
<p align="justify">
User testing was completed with the cue cards assisted prototype described in 4.2. The users were provided with the deck of cue-cards and the learning interface where they tested learning one sentence in Malay. These users had backgrounds in learning languages before either individually through apps like Duolingo or through courses offered in school or university. 
Aims of user testing: 
* Understanding the user’s learning process
* Testing whether the focus pronunciation was preferable to existing systems
* Failing fast: finding the problems and gaps quickly (low fidelity) to get the best feedback for the final prototype
</p>

<p align="justify">
Insights: 

* Users thought there was something wrong when they couldn’t see the “Play” button for the next word after attempting the previous word once.
* Users all agreed that having the interface on a tablet would be better, as they would not risk having a laptop so close to their “food” and use the tablet when looking up recipes in their daily life.
* Users liked having to repeat the words separately but said having feedback from the system would be more useful. Their suggestions are below:
   * A coloured rating system like maybe red, yellow and green, or aiming to “fill” all the lights up.
   * Record the user’s utterance so they can listen back to it, or rate how similar it is to a native speaker. 
</p>

<p align="justify">

Improvements made: 

* Introduced the LED Feedback mechanism according to the user’s feedback.
* Added more information about the language in a “Fun Fact” format above the sentence activity.
* Swapped out the cue cards for real life ingredients and AR to view the names for the ingredients in Malay.
</p>

# 6.0 Future Steps
<p align="justify">
While our final prototype was made to be used by learners aiming to solidify their language skills, rather than pick up a language from the start, we learned we needed to :
</p>

<p align="justify">
 All segments of the final prototype encompassed in one tablet application with the following improvements:
</p> 

* Image recognition for the AR word-popup aspect instead of using QR codes and predetermined ingredients
This would allow users to show any ingredients to the camera to find out the matching word in their target language.
* More languages and learning concepts
The current prototype only has grade school level tasks, and short four word sentences. Offering more languages allows the system to reach the goal of providing a safe “place” that the user can practice their language of choice in, and the advancement of tasks allows for a longer period of user engagement. If the user feels that they are stagnating then they would likely stop using the system, so keeping up with their progress by increasing the complexity of sentences and information they learn, both about the language and the culture/recipe will help prevent this from happening.
* Developing for tablet first.
User testing revealed that a tablet was the device most likely to be found in a kitchen setting. From the team’s perspective, it is also the perfect size for the learning interface and much more well-equipped for the system since it requires a camera, speakers,
* More advanced feedback system via rating the speaker or playing back their utterances
The existing LED feedback system would still be implemented since it encourages the speaker’s participation and engagement. Calculating the similarity to a native speaker would require much more data and resources than the team has access to at the moment, so the alternative is to allow the user to be their own critic instead and play back their attempts so they can compare it to the voice recordings available.



# 7.0 Work Distribution
<p align="justify">
Task breakdown amongst the team. Naturally, every member was expected to contribute to the initial research and documentation throughout the process, but more specialised / detailed work is described here.
</p> 

* Aizel: User research, user testing, logo, LED feedback mechanism
* Amraj: Learning interface (interim + final), providing the voice recordings of pronunciations
* Jessica: Research, poster, documentation
* Lachlan: Google Home prototype exploration, AR prototype 


# 8.0 References
[1] S. Course, “Motivation for Language Learning: After All We Have Been Studying These since Primary School,” Int. J. Lang. Educ. Teach., vol. 6, no. 1, pp. 496–513, Mar. 2018.
 
[2] I. Waragai, T. Ohta, M. Raindl, and S. Kurabayashi, “An Experience-Oriented Language Learning Environment Supporting Informal Learning Abroad,” Educ. Technol. Res., vol. 36, no. 1–2, pp. 179–189, 2013.
 
[3] Kristen Sullivan, “Reconsidering the Assessment of Self-Regulated Learning in Foreign Language Courses,” Stud. Self-Access Learn. J., vol. 5, no. 4, pp. 443–459, 2014.
 
[4] K. Schwienhorst, “The ‘third place’ – virtual reality applications for second language learning,” ReCALL, vol. 10, no. 1, pp. 118–126, May 1998.
 
[5] S. Kavanagh, A. Luxton-Reilly, B. Wuensche, and B. Plimmer, “A Systematic Review of Virtual Reality in Education,” Themes Sci. Technol. Educ., vol. 10, no. 2, pp. 85–119, 2017.
 
[6] K. Csizér and P. J. Kormos, “The Relationship of Intercultural Contact and Language Learning Motivation among Hungarian Students of English and German,” J. Multiling. Multicult. Dev., vol. 29, no. 1, pp. 30–48, Jan. 2008.
 
 
[7] Y. Shih, "A virtual walk through London: culture learning through a cultural immersion experience", Computer Assisted Language Learning, vol. 28, no. 5, pp. 407-428, 2013. Available: 10.1080/09588221.2013.851703.


