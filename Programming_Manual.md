# Programming Manual

The intended use of this manual, is to help owners of HSWatch build their own applications for their watches. Ther are two sections:
1. How to add new Apps to HSWatch - In this section the programmer learns the steps needed to add a new app;
2. HSWatch OS libraries  - In this section is shown the system and library function made available by the HSWatch OS.

## How to add new Apps to HSWatch

### example.h

```
#include "app.h"
#include "tools.h"

class Example: public App {

	public:

		void start();
		void display();
		void but_up_left();
		void but_up_right();
		void but_down_left();
		void but_down_right();
		void bt_receive(char*);
		void timer_1s();
		void exit();

		Example(String,String,const unsigned char*);

	private:

		enum State {loading, page1, page2, page3} state; 

};
```

### example.cpp

```
#include "example.h"

void Example::start(){
}

void Example::display(){
}
		
void Example::but_up_left(){
}
		
void Example::but_up_right(){
}
		
void Example::but_down_left(){
}

void Example::but_down_right(){
}

void Example::bt_receive(char* message){
}

void Example::timer_1s(){
}

void Example::exit(){}

Example::Example(String id_in, String name_in, const unsigned char* logo_in): App(id_in,name_in,logo_in) {
}
```

### logo_app.h

```
    static const unsigned char PROGMEM logo_example[] =
{ 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0xFF, 0x1F, 0xF8, 0xFF, 
  0xFF, 0x1F, 0xF8, 0xFF, 0xFF, 0x1F, 0xF8, 0xFF, 0xFF, 0x1F, 0xF8, 0xFF, 
  0xFF, 0x1F, 0xF8, 0xFF, 0xFF, 0x1F, 0xF8, 0xFF, 0xFF, 0x1F, 0xF8, 0xFF, 
  0xFF, 0x1F, 0xF8, 0xFF, 0xFF, 0x1F, 0xF8, 0xFF, 0xFF, 0x1F, 0xF8, 0xFF, 
  0xFF, 0x1F, 0xF8, 0xFF, 0xFF, 0x1F, 0xF8, 0xFF, 0xFF, 0x1F, 0xF8, 0xFF, 
  0x80, 0x1F, 0x00, 0xFE, 0x80, 0x0F, 0x00, 0x7E, 0xC0, 0x0F, 0x00, 0x7F, 
  0xE0, 0x0F, 0x00, 0x3F, 0xE0, 0x07, 0x80, 0x3F, 0xF0, 0x07, 0x80, 0x1F, 
  0xF0, 0x03, 0xC0, 0x1F, 0xF8, 0x03, 0xC0, 0x0F, 0xF8, 0x01, 0xE0, 0x0F, 
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 
  0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, };
```

### main.cpp

```
//Include App go here
#include "timer.h"
#include "alarm.h"
#include "weather.h"
#include "flashlight.h"
#include "settings.h"
#include "example.h"
```

```
//App Initialization goes here
new Timer("CHR","Chronograph & Timer",logo_timer);
new Alarm("ALA","Alarm", logo_alarm);
new Weather("WEA","Weather", logo_weather);
new FlashLight("FLA","Flashlight", logo_flashlight);
new Settings("SET","Settings", logo_settings);
new Example("EXA","Example", logo_example);
```


## HSWatch OS libraries

### App library

```
static void exit_app();
static void run_app(String);
static App* curr_app();

static App* app_search_by_name(String);
static App* app_search_by_id(String);
static std::list<App*> app_list_show();

void attach_timer();
void detach_timer();
```

### Display library

```
/* Display control */

// Clear the local pixel buffer
void clear(void);

// Write the buffer to the display memory
void display(void);


/* Drawing functions */

// Draw the border of a rectangle at the given location
void drawRect(int16_t x, int16_t y, int16_t width, int16_t height);

// Fill the rectangle
void fillRect(int16_t x, int16_t y, int16_t width, int16_t height);

// Draw a line horizontally
void drawHorizontalLine(int16_t x, int16_t y, int16_t length);

// Draw a XBM
void drawXbm(int16_t x, int16_t y, int16_t width, int16_t height, const uint8_t *xbm);


/* Text Operation */

// Draws a string at the given location, returns how many chars have been written
uint16_t drawString(int16_t x, int16_t y, const String &text);

// Draws a String with a maximum width at the given location.
// If the given String is wider than the specified width
// The text will be wrapped to the next line at a space or dash
// returns 0 if everything fits on the screen or the numbers of characters in the
// first line if not
uint16_t drawStringMaxWidth(int16_t x, int16_t y, uint16_t maxLineWidth, const String &text);

// Specifies relative to which anchor point
// the text is rendered. Available constants:
// TEXT_ALIGN_LEFT, TEXT_ALIGN_CENTER, TEXT_ALIGN_RIGHT, TEXT_ALIGN_CENTER_BOTH
void setTextAlignment(OLEDDISPLAY_TEXT_ALIGNMENT textAlignment);

// Sets the current font. Available default fonts
// ArialMT_Plain_10, ArialMT_Plain_16, ArialMT_Plain_24
// Or create one with the font tool at http://oleddisplay.squix.ch
void setFont(const uint8_t* fontData);
```

### Bluetooth library

```
//Send string in buffer with the declared size throgh Bluetooth
void send_bt(char * buffer, int size);

//Check if Bluetooth is connected or not. Returning 1 if connected and 0 otherwise
bool connected_bluetooth();
```

### Vibrator library

```
//Vibrator pattern structure
// Vibrate for the specified power during the specified time, and define the number of times to repeat
// and pattern size
typedef struct vibrate_pattern{
	unsigned char * power;
	unsigned int * time;
	unsigned char size;
	unsigned char repeat;
}vibrate_pattern;

//Vibrate according to pattern structure
void vibrate(vibrate_pattern pattern);

//Vibrate according to the presented variables
void vibrate(unsigned char * pattern_power, unsigned int * pattern_time, unsigned char size);
void vibrate(unsigned char * pattern_power, unsigned int * pattern_time, unsigned char size, unsigned char repeat);

//Vibrate according to the presented variables and declare an handle to cancel vibration at any time 
void vibrate(unsigned char * pattern_power, unsigned int * pattern_time, unsigned char size, unsigned char repeat, TaskHandle_t * task_h);

//Cancel vibration
void cancel_vibration(TaskHandle_t task);

//Control of the main enabler of the vibration system
int enable_vibrator(int status=-1);
```

### Buzzer library

```
//Buzzer pattern structure
//Buzz for the specified power during the specified time at specified frequency,
//and define the number of times to repeat and pattern size
typedef struct buzzer_pattern{
	unsigned char * power;
	unsigned int * time;
    unsigned int * frequency;
	unsigned char size;
	unsigned char repeat;
}buzzer_pattern;

//Buzz according to pattern structure
void buzz(buzzer_pattern pattern);

//Buzz according to the presented variables
void buzz(unsigned char * pattern_power, unsigned int * pattern_time, unsigned int * frequency, unsigned char size);
void buzz(unsigned char * pattern_power, unsigned int * pattern_time, unsigned int * frequency, unsigned char size, unsigned char repeat);

//Buzz according to the presented variables and declare an handle to cancel buzz at any time 
void buzz(unsigned char * pattern_power, unsigned int * pattern_time, unsigned int * frequency, unsigned char size, unsigned char repeat, TaskHandle_t * task_h);

//Cancel Buzz
void cancel_buzz(TaskHandle_t task);

//Control of the main enabler of the Buzzer system
int enable_buzzer(int status=-1);
```

