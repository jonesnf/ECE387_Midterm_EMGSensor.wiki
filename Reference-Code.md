To help with getting introduced to interrupts with the arduino, Nick Gammon has made a fantastic page and even has some starter code as well that can be found [here](http://www.gammon.com.au/interrupts).


The code I specifically used from him is the following: 

        ADMUX = bit (REFS0) | (adcPin & 0x07);


       ISR (ADC_vect)
       {
         byte low, high;
  
         low = ADCL;
         high = ADCH;

         adcReading = (high << 8) | low;
         adcDone = true;  
       }


     if (!adcStarted)
     {
       adcStarted = true;
       ADCSRA |= bit (ADSC) | bit (ADIE);
      } 

He does a fantastic job with basic starter code, and explaining why we must do certain things.  This code is taken from his section called 	
"Read the Analog-to-Digital converter asynchronously"