To achieve the task of creating a widget with a push button that makes an LED blink when pressed, you will need to follow these steps:

# Step 1: Design the Widget in Qt Designer
* Open Qt Designer.
* Create a new widget or dialog without buttons.
* From the widget box, drag and drop a Push Button onto the form.
* Optionally, you can change the button's text to "Blink LED" or similar by changing its text property in the property editor.
* Save the form as `button.ui`.

![image](https://github.com/nvladimus/blink-led-python/assets/10835134/ddba2dc8-3108-489b-a84c-35322085bb8b)

![image](https://github.com/nvladimus/blink-led-python/assets/10835134/ef6d9f43-a92d-47db-86d1-b34512031c5a)

![image](https://github.com/nvladimus/blink-led-python/assets/10835134/44eaa4f3-bbbe-422e-8e13-a1ac3c7669a5)

# Step 2: Write the main code and connect the button widget
You will need to write a Python script that imports the generated `button.ui`file, sets up the widget, and adds functionality to make an LED blink when the button is pressed. 

[button-LED.py](https://github.com/nvladimus/blink-led-python/code/GUI/button-LED.py)
```
import sys
from PyQt5 import QtWidgets
from PyQt5.uic import loadUi
import nidaqmx
from nidaqmx.constants import LineGrouping
import time

class MyWidget(QtWidgets.QWidget):
    def __init__(self):
        super().__init__()
        self.ui = loadUi('./button.ui', self)
        # Connect the button's clicked signal to the blinkLED method
        self.ui.pushButton.clicked.connect(self.blinkLED)
    
    def blinkLED(self):
        # Blink the LED connected to the NI DAQ USB-6211
        with nidaqmx.Task() as task:
            # Adjust "Dev1/port0/line0" according to your setup
            task.do_channels.add_do_chan("Dev1/port1/line0", line_grouping=LineGrouping.CHAN_PER_LINE)
            
            # Turn LED on
            task.write(True)
            time.sleep(1)
            
            # Turn LED off
            task.write(False)

if __name__ == "__main__":
    app = QtWidgets.QApplication(sys.argv)
    widget = MyWidget()
    widget.show()
    sys.exit(app.exec_())
```

# Run the code and play LED
Launch `button-LED.py` from the Anaconda prompt and confirm that pressing the button indeed turns LED on (for how long?).

![image](https://github.com/nvladimus/blink-led-python/assets/10835134/52bad75a-78e4-4511-9e82-8d2820d56b57)

![VID_20240703_162346411-ezgif com-optimize](https://github.com/nvladimus/blink-led-python/assets/10835134/3cc44543-222e-4e5a-b190-c10cdecad6e5)
