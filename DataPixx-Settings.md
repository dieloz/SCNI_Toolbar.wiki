The Datapixx Settings window enables users to easily load, edit, and save channel mappings for the [DataPixx2](http://vpixx.com/products/tools-for-vision-sciences/display-drivers/datapixx2/) from VPixx. These variables are saved to the `Params.DPx` structure. The upper panel automatically detects whether the Datapixx toolbox is installed on the local machine, and whether a DataPixx box is currently connected. 

<img src="https://user-images.githubusercontent.com/7523776/41602762-8bd39856-73a9-11e8-86fc-5eb94423dd4e.png" alt="SCNI_DatapixxSettings GUI" width="600" height="900"/><caption>Figure 1. SCNI_DataPixxSettings GUI window</caption>

***

## Top panel

The top panel contains six control elements. On the right hand side, coloured boxes indicate whether: 
1. The Datapixx Matlab functions are saved to the Matlab path on the local machine
2. The DataPixx2 hardware is connected and powered on
3. The DataPixx2's digital out is connected directly to a TDT RZ2's digital in, via DB25 cable
4. The DataPixx2 is connected to an [SCNI Interface Box](https://github.com/MonkeyGone2Heaven/SCNI_Toolbar/wiki/SCNI-Interface-Box)

The first two states are automatically detected when the GUI window is opened. The third and fourth are user selectable via the tickbox to the left. Selecting TDT connection automatically assigns digital out channels 9-23 to TDT, and overrides assignment of those channels to any other output. Selecting an interface box connection (as opposed to directly connecting the DataPixx 2 digital output to the TDT RZ2 digital input) automatically assigns analog input channels 0-5 to EyeLink II (per the internal wiring of the interface box), and reconfigures the output channels (increasing the number of available bits from 13 to 16).

The two toggle buttons below the VPixx logo are used to select whether video and audio signals are being routed through the DataPixx2 hardware or not. As of 2018, the DataPixx2's DVI-D input is not capable of handling resolutions above 1080p at 60Hz, and even at that resolution, it is not capable of displaying full color images with gaze position overlay for the experimenter. For this reason, the default setting is for video signal to bypass the DataPixx2.

## Data panels

The edit box on each of the analog panels allows for the user to set a default ADC or DAC sample rate (samples per second). For each available channel, the drop-down menus allow the user to either:
1. select one of the pre-existing input/output types (the channel number will turn green)
2. select 'none' to indicate not to use the channel (the channel number will turn grey)
3. select 'add new' to add a new input/output type to the drop-down menu

## Hardware I/O

The analog and digital inputs and outputs are accessed through 3 female DB25 connectors located on the rear panel of the DataPixx2. The pin outs for these connectors are provided in the DataPixx2 manual and shown in the tables below:


<table>
  <tr>
  <th>

<table  id="analog-io" style="width:33%;float:left">
  <tr style="font-size: 12px;">
    <th colspan="4">ANALOG I/O</th>
  </tr>
  <tr>
    <th><sub>Pin</sub></th><th><sub>Description</sub></th> <th><sub>Pin</sub></th><th><sub>Description</sub></th> 
  </tr>
  <tr>
    <td><sub>1</sub></td><td><sub>ADC0</sub></td>  <td><sub>14</sub></td><td><sub>ADC1</sub></td> 
  </tr>
  <tr>
    <td><sub>2</sub></td><td><sub>ADC2</sub></td> <td><sub>15</sub></td> <td><sub>ADC3</sub></td> 
  </tr>
  <tr>
    <td><sub>3</sub></td><td><sub>ADC4</sub></td> <td><sub>16</sub></td><td><sub>ADC5</sub></td> 
  </tr>
  <tr>
    <td><sub>4</sub></td><td><sub>ADC6</sub></td> <td><sub>17</sub></td><td><sub>ADC7</sub></td> 
  </tr>
  <tr>
    <td><sub>5</sub></td><td><sub>ADC8</sub></td> <td><sub>18</sub></td><td><sub>ADC9</sub></td> 
  </tr>
  <tr>
    <td><sub>6</sub></td><td><sub>ADC10</sub></td> <td><sub>19</sub></td><td><sub>ADC11</sub></td> 
  </tr>
  <tr>
    <td><sub>7</sub></td><td><sub>ADC12</sub></td> <td><sub>20</sub></td><td><sub>ADC13</sub></td> 
  </tr>
  <tr>
    <td><sub>8</sub></td><td><sub>ADC14</sub></td> <td><sub>21</sub></td><td><sub>ADC15</sub></td> 
  </tr>
  <tr>
    <td><sub>9</sub></td><td><sub>REF0</sub></td> <td><sub>22</sub></td><td><sub>REF1</sub></td> 
  </tr>
  <tr>
    <td><sub>10</sub></td><td><sub>GND</sub></td> <td><sub>23</sub></td><td><sub>+5V VDC**</sub></td> 
  </tr>
  <tr>
    <td><sub>11</sub></td><td><sub>DAC0</sub></td> <td><sub>24</sub></td><td><sub>DAC1</sub></td> 
  </tr>
  <tr>
    <td><sub>12</sub></td><td><sub>DAC2</sub></td> <td><sub>25</sub></td><td><sub>DAC3</sub></td> 
  </tr>
  <tr>
    <td><sub>13</sub></td><td><sub>GND</sub></td> <td colspan="2"><sub>shield*</sub></td>
  </tr>
</table> 


</th>
<th>

<table style="width:33%;float:left">
  <tr>
    <th colspan="4">DIGITAL IN</th>
  </tr>
  <tr>
    <th><sub>Pin</sub></th>
    <th><sub>Description</sub></th> 
    <th><sub>Pin</sub></th>
    <th><sub>Description</sub></th> 
  </tr>
  <tr>
    <td><sub>1</sub></td>
    <td><sub>Digital In 0</sub></td> 
    <td><sub>14</sub></td>
    <td><sub>Digital In 1</sub></td> 
  </tr>
  <tr>
    <td><sub>2</sub></td>
    <td><sub>Digital In 2</sub></td> 
    <td><sub>15</sub></td>
    <td><sub>Digital In 3</sub></td> 
  </tr>
  <tr>
    <td><sub>3</sub></td>
    <td><sub>Digital In 4</sub></td> 
    <td><sub>16</sub></td>
    <td><sub>Digital In 5</sub></td> 
  </tr>
  <tr>
    <td><sub>4</sub></td>
    <td><sub>Digital In 6</sub></td> 
    <td><sub>17</sub></td>
    <td><sub>Digital In 7</sub></td> 
  </tr>
  <tr>
    <td><sub>5</sub></td>
    <td><sub>Digital In 8</sub></td> 
    <td><sub>18</sub></td>
    <td><sub>Digital In 9</sub></td> 
  </tr>
  <tr>
    <td><sub>6</sub></td>
    <td><sub>Digital In 10</sub></td> 
    <td><sub>19</sub></td>
    <td><sub>Digital In 11</sub></td> 
  </tr>
  <tr>
    <td><sub>7</sub></td>
    <td><sub>Digital In 12</sub></td> 
    <td><sub>20</sub></td>
    <td><sub>Digital In 13</sub></td> 
  </tr>
  <tr>
    <td><sub>8</sub></td>
    <td><sub>Digital In 14</sub></td> 
    <td><sub>21</sub></td>
    <td><sub>Digital In 15</sub></td> 
  </tr>
  <tr>
    <td><sub>9</sub></td>
    <td><sub>Digital In 16</sub></td> 
    <td><sub>22</sub></td>
    <td><sub>Digital In 17</sub></td> 
  </tr>
  <tr>
    <td><sub>10</sub></td>
    <td><sub>Digital In 18</sub></td> 
    <td><sub>23</sub></td>
    <td><sub>Digital In 19</sub></td> 
  </tr>
  <tr>
    <td><sub>11</sub></td>
    <td><sub>Digital In 20</sub></td> 
    <td><sub>24</sub></td>
    <td><sub>Digital In 21</sub></td> 
  </tr>
  <tr>
    <td><sub>12</sub></td>
    <td><sub>Digital In 22</sub></td> 
    <td><sub>25</sub></td>
    <td><sub>Digital In 23</sub></td> 
  </tr>
  <tr>
    <td><sub>13</sub></td>
    <td><sub>GND</sub></td> 
    <td colspan="2"><sub>shield*</sub></td>
  </tr>
</table>

</th>
<th>

<table style="width:33%;float:left">
  <tr>
    <th colspan="4">DIGITAL OUT</th>
  </tr>
  <tr>
    <th><sub>Pin</sub></th>
    <th><sub>Description</sub></th> 
    <th><sub>Pin</sub></th>
    <th><sub>Description</sub></th> 
  </tr>
  <tr>
    <td><sub>1</sub></td>
    <td><sub>Digital Out 0</sub></td> 
    <td><sub>14</sub></td>
    <td><sub>Digital Out 1</sub></td> 
  </tr>
  <tr>
    <td><sub>2</sub></td>
    <td><sub>Digital Out 2</sub></td> 
    <td><sub>15</sub></td>
    <td><sub>Digital Out 3</sub></td> 
  </tr>
  <tr>
    <td><sub>3</sub></td>
    <td><sub>Digital Out 4</sub></td> 
    <td><sub>16</sub></td>
    <td><sub>Digital Out 5</sub></td> 
  </tr>
  <tr>
    <td><sub>4</sub></td>
    <td><sub>Digital Out 6</sub></td> 
    <td><sub>17</sub></td>
    <td><sub>Digital Out 7</sub></td> 
  </tr>
  <tr>
    <td><sub>5</sub></td>
    <td><sub>Digital Out 8</sub></td> 
    <td><sub>18</sub></td>
    <td><sub>Digital Out 9</sub></td> 
  </tr>
  <tr>
    <td><sub>6</sub></td>
    <td><sub>Digital Out 10</sub></td> 
    <td><sub>19</sub></td>
    <td><sub>Digital Out 11</sub></td> 
  </tr>
  <tr>
    <td><sub>7</sub></td>
    <td><sub>Digital Out 12</sub></td> 
    <td><sub>20</sub></td>
    <td><sub>Digital Out 13</sub></td> 
  </tr>
  <tr>
    <td><sub>8</sub></td>
    <td><sub>Digital Out 14</sub></td> 
    <td><sub>21</sub></td>
    <td><sub>Digital Out 15</sub></td> 
  </tr>
  <tr>
    <td><sub>9</sub></td>
    <td><sub>Digital Out 16</sub></td> 
    <td><sub>22</sub></td>
    <td><sub>Digital Out 17</sub></td> 
  </tr>
  <tr>
    <td><sub>10</sub></td>
    <td><sub>Digital Out 18</sub></td> 
    <td><sub>23</sub></td>
    <td><sub>Digital Out 19</sub></td> 
  </tr>
  <tr>
    <td><sub>11</sub></td>
    <td><sub>Digital Out 20</sub></td> 
    <td><sub>24</sub></td>
    <td><sub>Digital Out 21</sub></td> 
  </tr>
  <tr>
    <td><sub>12</sub></td>
    <td><sub>Digital Out 22</sub></td> 
    <td><sub>25</sub></td>
    <td><sub>Digital Out 23</sub></td> 
  </tr>
  <tr>
    <td><sub>13</sub></td>
    <td><sub>GND</sub></td> 
    <td colspan="2"><sub>shield*</sub></td>
  </tr>
</table>

</th>
</tr>
</table>


![VPixx DataPixx2](https://user-images.githubusercontent.com/7523776/29924997-f256e050-8e2c-11e7-9ea9-d76e9d53d4bb.png)