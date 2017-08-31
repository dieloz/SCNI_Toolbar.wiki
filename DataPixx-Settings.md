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