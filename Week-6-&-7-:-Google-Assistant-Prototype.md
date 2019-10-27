### 1.0 Background

<p align="justify">
One of the first prototype ideas was to make a Google Assistant Action that had users interact with either a smartphone or other google assistant device, to walkthrough step of cooking a meal in a conversational style.
</p>
 

 ### 2.0 Usage

<p align="justify">
The user would be prompted with words in a different language which they would then repeat to test their pronunciation. The technology was rather unknown, so before creating too much of an idea for the prototype we tested with basic conversations to see if the idea was possible. Unfortunately, the assistant doesn't have a good way of changing between languages within an action, and the process for making actions isn't well suited for making artificial conversations, without extensive testing. For these reasons, this prototype was scrapped before further development.
 </p>

### 3.0 Input

<p align="justify">
Google Assistant Actions run off of intents made in Dialogflow, which take inputs from the user to select the correct intent, resulting in the Google Assistant completing any set actions or responses. Three intents were made, an intro intent to start the conversation and two follow-up intents that activate after receiving the correct response from the user.</p>
<p align="center">
  <img width="500" src="https://user-images.githubusercontent.com/22660101/67629187-89bf4880-f8be-11e9-995b-1c6365da825c.png">
</p>

<p align="justify">Within each of the intents, a training phrase was set that the users had to input to move the conversation along and get the next part of the recipe. As a quick prototype, the user was first given the ingredient in German, and then was asked to say the ingredient in English. After the user gives the correct response, the assistant confirms what they said is correct, then tells them what they need to do with the ingredient. After that, the assistant prompts the user with another ingredient in German.</p>

![Training Phrases](https://user-images.githubusercontent.com/22660101/67629215-ede20c80-f8be-11e9-9609-e828289ebc46.png)


### 4.0 Primary Benefits of Prototype

<p align="justify">
A strength of creating this prototype with Google Assistant Actions is that testing can happen quickly and is instantly built and sent to connected Google Devices. Actions can be tested straight in the browser by typing the inputs into a conversation tab on the side of the website.</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/22660101/67629216-ede20c80-f8be-11e9-89c7-c9af4fd36f76.png">
</p>

<p align="justify">
The prototype can also be tested on any device that uses the same Google account, for example my phone, allowing for quick development and testing, as well as easy demonstrations.</p>
 
 
 

