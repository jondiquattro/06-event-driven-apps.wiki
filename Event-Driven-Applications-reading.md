Event Driven Applications 

To use make an event you will have to import the events module:

const EventEmitter = require('events').EventEmitter
const myEventEmitter = new EventEmitter;

Event Driven Applications pair well with Object Oriented Programmig and good Software Engineering principles (low coupling for instance) because it allows you to decouple function for instance:

function aHelper(){
//do stuff
}

function needsHelp(){
aHelper();
}


This code which has to functions coupled together could become difficult to troubleshoot the more complex either one of them become, and instead of coupling you could use events to link the functions.

function aHelper(){
//on.('needsHelp', needsHelp)
//do stuff
}

function needsHelp(){
emit('needsHelp')
}

When the listener in ahelper hears the event from needsHelp it will execute, which makes for a less coupled program.