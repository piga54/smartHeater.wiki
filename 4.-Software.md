# Software
This documentation will explain how to create GUI and how to control water temperature.

## Software for Creating GUI

The GUI of the application includes 4 main blocks which are temperature curve, monitor, automatic controller and manual controller.

### Setting Layout
[QWidget](http://doc.qt.io/qt-4.8/qwidget.html) class is used to provide interface objects for all components in GUI. First of all, [QHBoxLayout](http://doc.qt.io/qt-4.8/qhboxlayout.html) and [QVBoxLayout](http://doc.qt.io/qt-4.8/qvboxlayout.html) are used to set the frame. The temperature curve is at the left side of the screen while other components are at right side. 

The layout of GUI is shown as follow:

Figure 1: Smart Water Heater layout

In Figure 1, use [QwtPlot](http://qwt.sourceforge.net/class_qwt_plot.html) and [QwtPlotCurve](http://qwt.sourceforge.net/class_qwt_plot_curve.html) to plot the water temperature curve.
Moreover, buttons in automatic controller are created to change the water temperature by controlling heater.
[QwtKnob](http://qwt.sourceforge.net/class_qwt_knob.html) is created for manual controller, the aimed temperature can be set here.
Furthermore, use [QwtThermo](http://qwt.sourceforge.net/class_qwt_thermo.html) to create a thermometer to show temperature.
Leveraging [QGroupBox](http://doc.qt.io/qt-4.8/qgroupbox.html), thermometer and controllers can be places in different boxes. 
In addition, [setStyleSheet](http://doc.qt.io/qt-4.8/stylesheet-examples.html) is used to set the background of components.


### Block 1: Temperature Curve
This block is to plot the water temperature in a graph. First, set the axis of the plot (temperature-time). To plot the temperature in real time, the function `timerEvent( QTimerEvent * )`is called frequently. As the temperature value is read in the function `double test (double *a)`, a pointer is used to store the data. Afterwards, using `double inVal =test(&a);` to put temperature value to a variable "inVal", then plot the value in graph, every input will make the curve move one step to left side. Therefore, the temperature can be plotted in real time.

### Block 2: Monitor
As it is said in the title, this block is for monitoring purposes. It contains a LED (made with a Push Button) that indicates whether the heater is on or off, a label displaying the current temperature, and a thermometer.

### Block 3: Automatic Controller
In this block, [QPushButton](http://doc.qt.io/qt-4.8/qpushbutton.html)s are created to control the water temperature. There are three buttons for setting a desired temperature: 20°C, 40°C, and 60°C. For example, Button1 is created as: `     QPushButton *Button1 = new QPushButton(tr("20\260C"));`. The signal of Button1 is created as : `connect(Button1,SIGNAL(clicked()),SLOT(startProcess1()));`. When click the Button1, a temperature value will be set to 20 in function `startProcess1()`. Then, the output signal will be sent to heater. If the water temperature is less than 20 degrees, the status of heater will be on. If it is less than 20 degrees, the status will be off. Therefore, the water can remain about 20 degrees. There is also a *TURN OFF* button for turning off the heater immediately no matter what.

### Block 4: Manual Controller
[QwtKnob](http://qwt.sourceforge.net/class_qwt_knob.html) is used to create a new knob and users can manually set the aimed water temperature, the range is set from 0 to 80 degrees. Here, the current value of the knob is also displayed in the screen which is easier for users to see the specific temperature.

## Software for Controlling Heater
This part will explain how to send signals to heater and control the water temperature.

The function timerEvent( QTimerEvent * ) is used to control heater. First, to send signals to heater, the WiringPI library should be set up and GPIO 18 is for output. Then, use "if...else" statement to compare the current water temperature and aimed temperature. For instance, a user wants to use water of 40 degrees, when choosing this option, the current temperature, which equals to "inVal", is compared with 40. If it is less than 40 degrees, using digitalWrite(1,1); to send turn on signal to the heater. If not, using digitalWrite(1,0); to turn off the heater.

