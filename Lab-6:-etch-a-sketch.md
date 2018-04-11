# Part A

**Where in this code does the drawing occur?**

The drawing occurs in the function called newPosition. 
```
    ctx.lineCap = 'round';
    ctx.lineJoin = 'round';
    ctx.fillStyle = ctx.strokeStyle = COLOUR;
    ctx.lineWidth = radius;
    ctx.beginPath();  //begin a adrawing
    ctx.moveTo( previousPosition[0], previousPosition[1] ); // from
    ctx.lineTo( newPosition[0],  newPosition[1]); // to
    ctx.stroke(); // and only draw a stroke
    previousPosition=newPosition; // update to the new position.
```

**What are the inputs to the drawing function?**


```
parser.on('data', function(data) { // on data from the arduino
  if(data=='rst'){  // if its the 'rst' string call reset
    io.emit('reset');
  }else{ // any other data we try to forward by spliting it
    var transmitData = [data.split(',')[0],data.split(',')[1]];
    io.emit('new-pos', transmitData);
  }
```

**How can the screen be cleared?**

The socket receives a reset message prompting the canvas to clear by resetting firstMessage.

```
    socket.on('reset', function() { // on a 'reset' message clean and reset firstMessage
      firstMessage=true;
      ctx.clear();
    });
```


# Part B

**Describe which sensors you are using as inputs and why.**

I'm using two potentiometers as sensors. They are ideal because they can mimic turning knobs like in the original etch-a-sketch and they are significantly smaller than the rotary encoders, which is helpful because the breadboard is small. 

**In what format does the server expect the X & Y values from the Arduino?**

They need to be in string format, as outlined in transmitData.
```
var transmitData = [data.split(',')[0],data.split(',')[1]];
```

**What else does the Arduino need to do? The sensorCode folder has an almost working example.**

Arduino needs to have a set range of X and Y values, interpret the values (and resets) it receives into strings, and write them to the Raspberry Pi. 

**What range of output X & Y values do you need? Is it better to map the values from the inputs to the outputs in the Arduino code, the Node code or Client code ? Why?**

The values need to correspond to screen size, which varies, so it is best to map the values in the Client code. 

**How often do you need to be sending data from the Arduino?**

Data only needs to be sent when there is a change in the data, so when a drawing is currently taking place or when a reset event occurs.

**Include a copy of the Arduino code, and a copy of your Server and client side code.**

Arduino Code
```
const int sensorPinX = A2; // x axis
const int sensorPinY = A4; // y axis
const int buttonPin1 = 2; //clear button
const int buttonPin2 = 4; // color change button

unsigned long targetTime = 0;
const unsigned long interval = 100;

int buttonState1 = 0;
int buttonState2 = 0;

int x = 0;
int y = 0;

void setup() {
  // initialize inputs   
  pinMode(buttonPin1, INPUT);
  pinMode(buttonPin2, INPUT);
  
  pinMode(sensorPinX, INPUT);
  pinMode(sensorPinY, INPUT);
  
  Serial.begin(115200);
}

void loop() {
  if (millis() >= targetTime) {

    targetTime = millis() + interval;

    int buttonState1 = digitalRead(buttonPin1);
    int buttonState2 = digitalRead(buttonPin2);

    if (buttonState2 == HIGH) {
      Serial.println(String("cch"));
    }

    if (buttonState1 == HIGH) { //If button is pressed, reset
      Serial.println(String("rst"));
      x = 0;
      y = 0;
    } 
    else {
      int x_axis = analogRead(sensorPinX);
      int y_axis = analogRead(sensorPinY);
      
      if (x_axis= x or y_axis != y) {
        x = x_axis;
        y = y_axis;
        
        String newdata = String(x_axis) + String(",") + String(y_axis);
        Serial.println(newdata);

        
      }
    }

  }
}
```


Server Code
```
var express = require('express'); // web server application
var app = express(); // webapp
var http = require('http').Server(app); // connects http library to server
var io = require('socket.io')(http); // connect websocket library to server
var serverPort = 8000;
var serialPort = require('serialport'); // serial library
var readLine = serialPort.parsers.Readline; // read serial data as lines

//---------------------- WEBAPP SERVER SETUP ---------------------------------//
// use express to create the simple webapp
app.use(express.static('public')); // find pages in public directory


// start the server and say what port it is on
http.listen(serverPort, function() {
  console.log('listening on *:%s', serverPort);
});
//----------------------------------------------------------------------------//


//---------------------- SERIAL COMMUNICATION --------------------------------//
// start the serial port connection and read on newlines
const serial = new serialPort('/dev/ttyUSB0', {
 baudRate:115200

});
const parser = new readLine({
  delimiter: '\r\n'
});

// Read data that is available on the serial port and send it to the websocket
serial.pipe(parser);
parser.on('data', function(data) { // on data from the arduino
  if(data=='rst'){  // if its the 'rst' string call reset
    io.emit('reset');
  }else if (data == 'cch') {  // if its the 'clr' string call color
    io.emit('changecolor');
  }else{ // any other data we try to forward by spliting it
    var transmitData = [data.split(',')[0],data.split(',')[1]];
    io.emit('new-pos', transmitData);
  }
});
//----------------------------------------------------------------------------//


//---------------------- WEBSOCKET COMMUNICATION -----------------------------//
// this is the websocket event handler and say if someone connects
// as long as someone is connected, listen for messages
io.on('connect', function(socket) {
  console.log('a user connected');
  io.emit('reset'); // call reset to make sure the website is clean

// if you get the 'disconnect' message, say the user disconnected
  io.on('disconnect', function() {
    console.log('user disconnected');
  });
});

```
Client Code 
```

var COLOUR =  '#505050';  // This is the drawing color
var radius = 3;           // Constant radio for the line
var socket = io();        // websocket to the server
var previousPosition=[0,0]; // previous position to draw a line from
var ctx = Sketch.create(); //Creating the drawing context
var firstMessage=true;    // What the first message, to start on the first value

    ctx.container = document.getElementById( 'container' ); //reference drawing canvas
    ctx.autoclear= false; // making sure it stays
    ctx.retina='auto';
    ctx.setup = function() { console.log( 'setup' );} // Setup all variables
    ctx.keydown= function() { if ( ctx.keys.C ) ctx.clear();} // handeling keydowns

    socket.on('reset', function() { // on a 'reset' message clean and reste firstMessage
      firstMessage=true;
      ctx.clear();
    });

    socket.on('changecolor', function() { 
      var r = Math.floor(Math.random() * 256); 
      var g = Math.floor(Math.random() * 256); 
      var b = Math.floor(Math.random() * 256); 
      var rgb = '#' + r.toString(16) + g.toString(16) + b.toString(16);

      COLOUR = rgb; // generates random color when button is pressed https://stackoverflow.com/questions/23095637/how-do-you-do-a-random-rbg-in-javascript

    socket.on('new-pos', function(newPosition) { // handling new sensor values

      //TODO: Map the incoming 10-bit numbers to the height and width of the screen.
      // See https://github.com/soulwire/sketch.js/wiki/API for sketch references
 
      newPosition[0] = map(newPosition[0], 0, 1023, 0, ctx.width*.7);
      newPosition[1] = map(newPosition[1], 0, 1023, 0, ctx.height*.7);

      if(firstMessage){ // if its the first message store that value as previous
        firstMessage=false;
        previousPosition=newPosition;
      }else{ // any other message we use to draw.
        ctx.lineCap = 'round';
        ctx.lineJoin = 'round';
        ctx.fillStyle = ctx.strokeStyle = COLOUR;
        ctx.lineWidth = radius;
        ctx.beginPath();  //begin a adrawing
        ctx.moveTo( previousPosition[0], previousPosition[1] ); // from
        ctx.lineTo( newPosition[0],  newPosition[1]); // to
        ctx.stroke(); // and only draw a stroke
        previousPosition=newPosition; // update to the new position.
       }
    });
```
# Part C
<a href="https://drive.google.com/file/d/1W1gts6dqL2_ZoWvhk6N2eekEtN1w9Dcp/view?usp=sharing">Circuit</a>

I can run the etch-a-sketch briefly, but then it becomes unresponsive and I receive this error, which I have not been able to debug. UnhandledPromiseRejectionWarning: Error: Error: No such file or directory, cannot open /dev/ttyUSB0. Not sure if this has been related to the multiple problems I've faced - malfunctioning Pi, smoking Arduino, etc.