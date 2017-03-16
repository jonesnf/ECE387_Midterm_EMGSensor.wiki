Although this code is not that complex, I will be highlighting some fragments that were very interesting to me.  

  >For a clearer look at my code, I will be breaking it into pieces in order to explain it as best I can.  Click [here](https://github.com/jonesnf/ECE387_Midterm_EMGSensor/blob/master/ECE387_MIDTERM_SM.ino) for the full code.

### Interrupts 
To start, I have never used interrupts with an arduino before, so I learned a lot about how to implement them.  I have given credit to my main man Nick Gammon in [this](https://github.com/jonesnf/ECE387_Midterm_EMGSensor/wiki/Reference-Code) section, who provides a great introduction to interrupts with the arduino.

There are three important sections to make this functionality work.  First:

      volatile int muscData;    
      volatile boolean ADC_DONE;
      volatile int oldVal;
      volatile int newVal = 0;

This creates volatile variables which are just variables that are stored in RAM and not just temporary registers.  The compiler recognizes this keyword and will read/write to this memory location.  This is especially useful when the value of the variable can be changed by something outside of my section of code (such as interrupts).
Next up:

       ADMUX = (0 << REFS1) | (1 << REFS0) | (aPIN & 0x07);                    
        
      ADCSRA |= (1 << ADSC) | (1 << ADIE);      

What this code does is configure our registers within the arduino to utilize the ADC complete interrupts.  Though the ADC complete interrupt is not the normal interrupt selection, it proved more useful than the common external interrupts.  We shift 1's and 0's into our register using predefined values by arduino (REFS1, REFS0, ADSC, and ADIE).  The first write is to our ADMUX register that tells the arduino which reference point we will be using for our A/D transactions (REFS0).  I set REFS1 to 0 just as a double check procedure, however, this is not needed if you don't want to.  Next on the same register, we bitwise OR our reference choice with our pin selection aPIN which is defined by myself earlier in the code.  Finally, we write into the ADCSRA register, setting the ADSC (Start A/D conversion) and ADIE (A/D Complete Interrupt Enable) bits.  Again these can all be found in the arduino datasheet[1]

Finally, my interrupt service routine (ISR):

    ISR(ADC_vect){
        byte low, high;

        oldVal = newVal;

         low = ADCL;                              
         high = ADCH;                        
         muscData = low | (high << 8);            

         newVal = muscData;
  
         ADC_DONE = true;
  
     }

The important thing to takeaway here is the fact that we _must_ read from the lower register (ADCL), which holds the first 8 bits of our data,  before we read from the high register (ADCH), which holds the final two bits.  If we don't our data will not come in correctly or be erased.  

### State Machine

The one thing I would like to highlight with this state machine is the Initialization and Reset process that I setup with my EMG sensor.  One thing that happens upon turning on my sensor is that it goes through a period of 3 seconds of sending high values.  I accounted for this by waiting until `millis()` counted up to 3000 ms.  This is shown in my first state ST_INIT:


       case ST_INIT:
            currentTime = millis();
            (currentTime >= calibTime) ? STATE = ST_IDLE : ST_INIT;
            break;

Next, if I turn off the sensor using the on-board switch, the arduino will obviously detect 0's through the analog pin.  Then once turned back on, the device sends high again for 3 seconds.  I decided to make use of this and implement a reset state that uses `millis()` once again to take note of when I reset the device, adds 3000 ms to that value, and waits until I have reached 3 seconds after reset.  This is shown in the following: 


        if(muscData == 0 && (STATE != ST_INIT || STATE != ST_RST)){
            resetTime = millis();                 // time we reset               
            resetInterval = resetTime + 3000;
            STATE = ST_RST;
        
       }
 

        case ST_RST:
            resetTime = millis();
            (resetTime >= resetInterval) ? STATE = ST_IDLE : ST_RST;
            break;

That is all I wanted to highlight from my code to give the reader a better understanding.  Again the full code can be found [here](https://github.com/jonesnf/ECE387_Midterm_EMGSensor/blob/master/ECE387_MIDTERM_SM.ino)


[1] [Arduino datasheet](http://www.atmel.com/images/Atmel-8271-8-bit-AVR-Microcontroller-ATmega48A-48PA-88A-88PA-168A-168PA-328-328P_datasheet_Complete.pdf)
