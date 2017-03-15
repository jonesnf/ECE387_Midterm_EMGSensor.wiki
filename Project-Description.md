The Goal:
>Develop a lightweight, low cost, mobile lower body exoskeleton that aids people with walking impairments

Plan of Action (for Midterm prototype):     
>Using an EMG sensor, Arduino Uno, K'nex, and a continuous rotation servo motor, I aim to construct a prototype that will demonstrate how one can build such assistive technology that serves as a stepping stone to implement the previously mentioned design constraints. 

Putting these components together, my EMG sensor should input data into my arduino, with which I then control a servo motor using that data, moving my k'nex to replicate a walking motion.  One concept I intend to use to meet the design requirements, involves me using only one servo motor, to control both the hip and the knee joints.  This differs from the current desigms which utilize two motors that each control a joint.  This will help me lose unwanted weight and price.  


One of the key aspects of this project that I would like to discuss is my EMG Sensor by Advancer Technologies.  Although we won't explore in depth how EMG sensors work, it is a very interesting process that can be studied in detail [here](https://en.wikipedia.org/wiki/Electromyography) and [here](https://imotions.com/blog/electromyography-101/). 

   As an summary, all we need to know is how my EMG sensor, also known as a electromyography sensor, works and how to use it.  How it works? Essentially you are measuring the burst of electrical activity that propagates through your measured muscle and neighboring bones whenever you contract that muscle.  How to use it?  This chip has three Electrodes: two attached to the muscle you plan on measuring, and one attached to a bony part of your limb, serving as a reference point.  The chip is designed to return an analog signal that is "enveloped", in other words, process and amplified for increased accuracy.  

  To see a demo of the prototype, please head over to: [Demo](https://github.com/jonesnf/ECE387_Midterm_EMGSensor/wiki/Demo)
 