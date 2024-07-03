This code does the following:
* Import the nidaqmx package (which contains API for NI DAQmx devices).
* Define the main function that will execute the pulse sending.
* Within the main function, use a with statement to create a task. This is necessary for resource management and ensures that the DAQmx resources are properly released when the operation is complete.
* Configure a digital output channel on the specified pin (P1.0).
* Use a for loop to iterate 10 times, each time:
    * Writing a True value to the channel to set the pin high.
    * Waiting for 1 second.
    * Writing a False value to the channel to set the pin low.
    * Waiting for another second before the next iteration.
* Add a check to ensure the script is executed directly (not imported as a module).
* Call the main function if the script is executed directly.

[blink-10x.py](https://github.com/nvladimus/blink-led-python/code/scripts/blink-10x.py)
```
import nidaqmx
from nidaqmx.constants import LineGrouping
import time

def send_pulses():
    with nidaqmx.Task() as task:
        # Configure digital output channel
        task.do_channels.add_do_chan("Dev1/port1/line0", line_grouping=LineGrouping.CHAN_PER_LINE)
        
        for _ in range(10):
            # Set pin high
            task.write(True)
            time.sleep(1)
            
            # Set pin low
            task.write(False)
            time.sleep(1)

if __name__ == "__main__":
    send_pulses()
```

![VID_20240703_1445114652-ezgif com-crop](https://github.com/nvladimus/blink-led-python/assets/10835134/49a3527f-6be5-4db7-a6a9-dda7fb5806b6)
