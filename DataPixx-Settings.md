The Datapixx Settings window enables users to easily load, edit, and save channel mappings for the [DataPixx2](http://vpixx.com/products/tools-for-vision-sciences/display-drivers/datapixx2/) from VPixx. The upper panel automatically detects whether the Datapixx toolbox is installed on the local machine, and whether a DataPixx box is currently connected. 

<img src="https://user-images.githubusercontent.com/7523776/29924551-51532b60-8e2b-11e7-8018-da38566f7f20.png" alt="SCNI_DatapixxSettings GUI" width="600" height="900"/><caption>Figure 1. SCNI_DataPixxSettings GUI window</caption>

***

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
    <td><sub>1</sub></td><td><sub>ADC0</sub></td> <td><sub>14</sub></td><td><sub>ADC1</sub></td> 
  </tr>
  <tr>
    <td>2</td><td>ADC2</td> <td>15</td> <td>ADC3</td> 
  </tr>
  <tr>
    <td>3</td><td>ADC4</td> <td>16</td><td>ADC5</td> 
  </tr>
  <tr>
    <td>4</td><td>ADC6</td> <td>17</td><td>ADC7</td> 
  </tr>
  <tr>
    <td>5</td><td>ADC8</td> <td>18</td><td>ADC9</td> 
  </tr>
  <tr>
    <td>6</td><td>ADC10</td> <td>19</td><td>ADC11</td> 
  </tr>
  <tr>
    <td>7</td><td>ADC12</td> <td>20</td><td>ADC13</td> 
  </tr>
  <tr>
    <td>8</td><td>ADC14</td> <td>21</td><td>ADC15</td> 
  </tr>
  <tr>
    <td>9</td><td>REF0</td> <td>22</td><td>REF1</td> 
  </tr>
  <tr>
    <td>10</td><td>GND</td> <td>23</td><td>+5V VDC**</td> 
  </tr>
  <tr>
    <td>11</td><td>DAC0</td> <td>24</td><td>DAC1</td> 
  </tr>
  <tr>
    <td>12</td><td>DAC2</td> <td>25</td><td>DAC3</td> 
  </tr>
  <tr>
    <td>13</td><td>GND</td> <td colspan="2">shield*</td>
  </tr>
</table> 


</th>
<th>

<table style="width:33%;float:left">
  <tr>
    <th colspan="4">DIGITAL IN</th>
  </tr>
  <tr>
    <th>Pin</th>
    <th>Description</th> 
    <th>Pin</th>
    <th>Description</th> 
  </tr>
  <tr>
    <td>1</td>
    <td>Digital In 0</td> 
    <td>14</td>
    <td>Digital In 1</td> 
  </tr>
  <tr>
    <td>2</td>
    <td>Digital In 2</td> 
    <td>15</td>
    <td>Digital In 3</td> 
  </tr>
  <tr>
    <td>3</td>
    <td>Digital In 4</td> 
    <td>16</td>
    <td>Digital In 5</td> 
  </tr>
  <tr>
    <td>4</td>
    <td>Digital In 6</td> 
    <td>17</td>
    <td>Digital In 7</td> 
  </tr>
  <tr>
    <td>5</td>
    <td>Digital In 8</td> 
    <td>18</td>
    <td>Digital In 9</td> 
  </tr>
  <tr>
    <td>6</td>
    <td>Digital In 10</td> 
    <td>19</td>
    <td>Digital In 11</td> 
  </tr>
  <tr>
    <td>7</td>
    <td>Digital In 12</td> 
    <td>20</td>
    <td>Digital In 13</td> 
  </tr>
  <tr>
    <td>8</td>
    <td>Digital In 14</td> 
    <td>21</td>
    <td>Digital In 15</td> 
  </tr>
  <tr>
    <td>9</td>
    <td>Digital In 16</td> 
    <td>22</td>
    <td>Digital In 17</td> 
  </tr>
  <tr>
    <td>10</td>
    <td>Digital In 18</td> 
    <td>23</td>
    <td>Digital In 19</td> 
  </tr>
  <tr>
    <td>11</td>
    <td>Digital In 20</td> 
    <td>24</td>
    <td>Digital In 21</td> 
  </tr>
  <tr>
    <td>12</td>
    <td>Digital In 22</td> 
    <td>25</td>
    <td>Digital In 23</td> 
  </tr>
  <tr>
    <td>13</td>
    <td>GND</td> 
    <td colspan="2">shield*</td>
  </tr>
</table>

</th>
<th>

<table style="width:33%;float:left">
  <tr>
    <th colspan="4">DIGITAL OUT</th>
  </tr>
  <tr>
    <th>Pin</th>
    <th>Description</th> 
    <th>Pin</th>
    <th>Description</th> 
  </tr>
  <tr>
    <td>1</td>
    <td>Digital Out 0</td> 
    <td>14</td>
    <td>Digital Out 1</td> 
  </tr>
  <tr>
    <td>2</td>
    <td>Digital Out 2</td> 
    <td>15</td>
    <td>Digital Out 3</td> 
  </tr>
  <tr>
    <td>3</td>
    <td>Digital Out 4</td> 
    <td>16</td>
    <td>Digital Out 5</td> 
  </tr>
  <tr>
    <td>4</td>
    <td>Digital Out 6</td> 
    <td>17</td>
    <td>Digital Out 7</td> 
  </tr>
  <tr>
    <td>5</td>
    <td>Digital Out 8</td> 
    <td>18</td>
    <td>Digital Out 9</td> 
  </tr>
  <tr>
    <td>6</td>
    <td>Digital Out 10</td> 
    <td>19</td>
    <td>Digital Out 11</td> 
  </tr>
  <tr>
    <td>7</td>
    <td>Digital Out 12</td> 
    <td>20</td>
    <td>Digital Out 13</td> 
  </tr>
  <tr>
    <td>8</td>
    <td>Digital Out 14</td> 
    <td>21</td>
    <td>Digital Out 15</td> 
  </tr>
  <tr>
    <td>9</td>
    <td>Digital Out 16</td> 
    <td>22</td>
    <td>Digital Out 17</td> 
  </tr>
  <tr>
    <td>10</td>
    <td>Digital Out 18</td> 
    <td>23</td>
    <td>Digital Out 19</td> 
  </tr>
  <tr>
    <td>11</td>
    <td>Digital Out 20</td> 
    <td>24</td>
    <td>Digital Out 21</td> 
  </tr>
  <tr>
    <td>12</td>
    <td>Digital Out 22</td> 
    <td>25</td>
    <td>Digital Out 23</td> 
  </tr>
  <tr>
    <td>13</td>
    <td>GND</td> 
    <td colspan="2">shield*</td>
  </tr>
</table>

</th>
</tr>
</table>

![VPixx DataPixx2](https://user-images.githubusercontent.com/7523776/29924997-f256e050-8e2c-11e7-9ea9-d76e9d53d4bb.png)