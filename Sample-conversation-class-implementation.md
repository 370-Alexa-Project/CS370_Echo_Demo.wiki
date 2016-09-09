## Purpose

This is a very simple implementation for a conversation class to handle a single intent. It also demonstrates how to access a slot in the handleIsThereBlankTodayIntent() method. The purpose of this class was to simply be able to ask Alexa if a certain type of event is happening today. Right now, she is hard coded to always say that there is one.

A new conversation class should be added to the example folder, similar to Jeff's KnockKnockConversation.java file. 

If you are unable to run a new conversation class, make sure that in onSessionStarted() method in the TemplateBaseSkillSpeechlet.java file, you have added a new instance of your class to the supportedConversations array. There should already be at least one line in that method that shows how to do it.

## Code

```java
package com.neong.voice.example;

import com.amazon.speech.slu.Intent;

import com.amazon.speech.speechlet.IntentRequest;
import com.amazon.speech.speechlet.Session;
import com.amazon.speech.speechlet.SpeechletResponse;
import com.neong.voice.model.base.Conversation;


public class CalendarConversation extends Conversation {
	// ADD YOUR INTENT NAME HERE
	private final static String IS_THERE_BLANK_TODAY_INTENT = "IsThereBlankTodayIntent";
		
	// ADD YOUR SLOTS HERE (IF NEEDED)
	private final static String EVENT_SLOT = "event";

	
	// Constructor for the CalendarConversation class.
	// The constructor adds all of the intents to the supportedIntentNames arraylist.
	public CalendarConversation() {
                // Call the constructor of the parent class to initialize state we rely on.
		super();
		
		// SupportedIntentNames is an arraylist in the Conversation class. 
		// Add your intents by writing in a line similar to the one below.
		supportedIntentNames.add(IS_THERE_BLANK_TODAY_INTENT);
	}
	
	
	
	// This function directs the code to get the correct response for Alexa. It compares the
	// intent passed in by the user with the intents that the class can handle, and then determines which 
	// handler function to call in the class that will provide the appropriate response.
	public SpeechletResponse respondToIntentRequest(IntentRequest intentReq, Session session) {
		Intent intent = intentReq.getIntent();
		String intentName = (intent != null) ? intent.getName() : null;
		SpeechletResponse response = null;
			
		// When you write a new intent, add in an else if statement that looks like the one
		// below. See Jeff's code for an example if needed.
		if (IS_THERE_BLANK_TODAY_INTENT.equals(intentName)){
			response = handleIsThereBlankTodayIntent(intentReq, session);
		}
		
		return response;
	}
	
	
	// Intent to handle: IS_THERE_BLANK_TODAY_INTENT
	// Response: At the moment, the function only says "Yep, there is ______ today" where the blank is
	// the slot that the user asked about in their utterance. Obviously, you would want this to actually
	// get information from a calendar and return an appropriate response.
	private SpeechletResponse handleIsThereBlankTodayIntent(IntentRequest intentReq, Session session){
		Intent theIntent = intentReq.getIntent();
		String slotValue = theIntent.getSlot(EVENT_SLOT).getValue();
		
		// The newTellReponse() function returns what Alexa will say. The first parameter is what Alexa will say.
		// For simplity, just keep the second parameter as false for now.
		SpeechletResponse response = newTellResponse(" Yep, there is " + slotValue + " today.", false);
		return response;
	}
}
```