In behavioural psychophysics experiments it is often critical for observers to maintain a stable head position in relation to the stimulus, both within and across experimental sessions. Further, behavioural performance can be significantly affected by attention and fatigue, so it is important to ensure that observers remain as comfortable as possible throughout an experiment. However, there are few commercially available options for chin rests, and -being a specialist item- those that do exist are often substantially overpriced:
* The [Headspot](https://www.opt.uh.edu/research/uhcotech/headspot/) from the University of Houston’s School of Optometry is a popular and elegantly designed solution, but at $600 (for the basic version, plus $100 for size modifications and up to $300 for shipping) it is not particularly economical, especially for labs that require multiple chin rests. 
* Similarly, the 'Tower Mount' from [SR Research](https://www.sr-research.com/products/eyelink-1000-plus/) ($600) integrates EyeLink video-based eye tracking into a chin rest, but is excessively priced.
* Lighter weight chin rests such as those from [Richmond Products](https://www.good-lite.com/Details.cfm?ProdID=1053) ($247), which are intended for ophthalmic use (where the patient typically remains still) may be too flimsy for repeated use in a behavioural psychophysics setting. 

(Disclaimer: Ophthalmic instruments have utilized this general type of chin-rest design since at least the 19th Century).

<img src="https://user-images.githubusercontent.com/7523776/47596997-c0375000-d958-11e8-94fc-c534bc2899f9.png"  alt="RestEasy" width="320"/>
<img src="https://user-images.githubusercontent.com/7523776/47596996-c0375000-d958-11e8-9c59-10a1b2cb8ea6.png"  alt="RestEasy" width="300"/>

Fortunately, it is relatively easy to produce a chin rest of comparable strength and functionality at a fraction of the cost, without compromising aesthetics and with only minimal user assembly required. The open-source _RestEasy_ design is intended for those who lack either the funds, time, or access to a machine shop to design and produce their own chin rest. All component parts can be ordered online (see below) and fall into two categories: 

**1) Commercially available components**
These include machined, extruded, black-anodized aluminium profile, fittings, machine screws, plastic knobs, nuts and washers. These are available from many vendors worldwide, but for users based in the US, sources are listed below for [Misumi](https://us.misumi-ec.com/), [8020](https://www.8020.net/), and [McMaster-Carr](https://www.mcmaster.com/).

**2) Custom designed plastic components**
The design of the custom components was generated in the open-source CAD package [FreeCAD](https://www.freecadweb.org/), and the original file is provided to allow users to make alterations to fit their specific needs. Additionally, .STL (stereolithography) files ready for immediate 3D-printing can be [downloaded](https://www.thingiverse.com/thing:2968729), which can be sent to either your institution's machine shop or your nearest prototype manufacturer/ 3D-printing service (see links below) for production.


## Materials

### Custom produced plastic parts
There are five custom-designed parts to the RestEasy, that need to be custom manufactured in plastic. The parts can be downloaded from [Thingiverse](https://www.thingiverse.com/thing:2968729) as stereolithography (.stl) files ready for 3D printing, or the [FreeCAD](https://www.freecadweb.org/) (.FCStd) parametric file for further editing. These plastic parts will be the most expensive components, depending on the availability of local prototyping facilities. Since they will be in contact with participants' chin and forehead, they need to be strong and comfortable against the skin. Here are some options for achieving this in ascending order of cost (and summarized in the table below):

**1)	3D printing**
The most straightforward and cheapest solution is to print the CAD files directly on a 3D printer. The ideal materials for this purpose are ABS or PEEK, although parts in contact with subjects’ skin will benefit from finishing (sanding/ epoxy resin) to create a smooth surface over the 3D printed layers. If you do not have access to a suitable 3D printer, you can order 3D prints online from prototyping services such as those listed below.

**2)	Cast Urethane molding**
Cast urethane has material properties similar to hard-tooled production plastics, but is quicker and cheaper than injection molding, making it ideal for low-volume production. High temperature ABS is a good option here for maximum tensile strength and a smooth black finish. The molded components of the commercially available HeadSpot are cast from GT-80R polyurethane, which is also an option.

**3)	Injection molding**
This process involves the production of aluminium or steel molds for each of the parts, and then injecting plastic into them. As a result, it is a more expensive and time consuming option, but it allows for the use of a wider range of resins. It is only recommended for large batch production. 

| Method     | Company            | Material      | Cost      |
| ---------- | ------------------ | ------------- | --------- |
| 3D-print   | [Stratasys](https://www.stratasysdirect.com/)          | ABS           |           |
| 3D-print   | [Impossible Objects](http://impossible-objects.com/technology/) | Carbon-PEEK   |           |
| 3D-print   |    |   |    |
| Cast mold | [FusionPM](www.fusionpm.us) | polyurethane     |      |
| Cast mold | [QuickParts](www.quickparts.com) | polyurethane     |      |
| Cast mold | [Protolabs](www.protolabs.com) | polyurethane     |      |
| Injection-molding | []()     | | |

### Commercially available parts

**1.	Aluminium profile.**
Extruded aluminium profile is easily available, it’s strong, light weight, easy to attach things to (e.g. eye tracking cameras, 3D-glasses, etc.) and is available in anodized matt black, which reduces reflections. For the purpose of the RestEasy, it is recommended to use either 1x1" or 20x20mm profile from one of the manufacturers listed below:

### Metric version
|Manufacturer |Part #               | Description                                      | Quantity | Price (each) |
| ----------- | ------------------- | ------------------------------------------------ | -------- | ------------ |
|Misumi       |HSSTB5-2020-600-TPW  | 20x20mm aluminium profile x 600mm, 15mm M5 holes | 2        | $10.38       |
|Misumi       |HFCB5-2020-B         | Bolt retained black plastic end caps             | 2        | $3.00        |
|Misumi       |HFAFSTA5             | Slider threaded, 35mm long (accepts M3)          | 2        | $10.13       |
|Misumi       |NTLF5                | Three lobed knob with M5 tapped hole             | 4        | $2.35        |


|Manufacturer |Part #               | Description                                      | Quantity | Price (each) |
| ----------- | ------------------- | ------------------------------------------------ | -------- | ------------ |
|8020.net     |[20-2020-Black-FB](https://8020.net/shop/20-2020-black-fb.html#)     | 20x20mm black aluminium profile x 600mm, 15mm M5 holes | 2        | $15.77       |
|McMaster     |[5537T14](https://www.mcmaster.com/#5537t14/=1dcrzkj)         | Snap on black plastic end caps             | 2        | $0.98        |
|McMaster     |           | Slider threaded, 35mm long (accepts M3)          | 2        |              |
|McMaster     |                | Three lobed knob with M5 tapped hole             | 4        | $2.35        |

### Imperial version
|Manufacturer |Part #               | Description                                      | Quantity | Price (each) |
| ----------- | ------------------- | ------------------------------------------------ | -------- | ------------ |
|8020.net     |[1010-S-Black-FB](https://8020.net/shop/1010-s-black-fb.html#) | 1x1" black aluminium profile x 24", 1/4"-20 holes | 2        | $13.47    |
|8020.net     |[2015-Plain](https://8020.net/shop/2015-plain.html) | Bolt retained black plastic end caps             | 2        | $1.20    |
|8020.net     |[6491](https://8020.net/shop/6491.html#product_tabs_additional_tabbed) | Linear bearing pad | 4    | $1.90    |
|8020.net     |[3382](https://8020.net/shop/3382.html)  | 1/4"-20 slide in T-nut  | 4    | $0.21  |
|McMaster  | [91255A545](https://www.mcmaster.com/#91255a545/=1dcsfsg)    | 1/4"-20 button head hex screws, 2" long (10 pack)  | 1    | $8.37  |
|McMaster  | [90770A029](https://www.mcmaster.com/#90770a029/=1dctm7i)    | Alloy 20 Stainless Steel Washer 1/4" (5 pack)     | 1     | $5.56     |
|McMaster    |[57715K44](https://www.mcmaster.com/#57715k44/=1ddrpgh) | Plastic 3-arm knob 1/4"-20 thread, 3/4" long   | 4     | $1.05    |
|McMaster    |[59625K76](https://www.mcmaster.com/#59625k76/=1dds4co) | Plastic 5-arm knob 3/8"-16 thread | 2    | $1.49  |
|McMaster    |[95505A603](https://www.mcmaster.com/#95505a603/=1dds9g1) | Steel hex nuts, 3/8"-16 thread (100 pack) | 1  | $5.76 |
|McMaster    |[2454k71](https://www.mcmaster.com/2454k71) | Plastic 4-arm knob 1/4"-20 thread, 1" long  | 1 | $2.70 |
|McMaster    |[91855a550](https://www.mcmaster.com/91855a550) | Cap nuts, 3/8"-16   | 2  | $1.44 |
|McMaster    |[90101A243](https://www.mcmaster.com/#90101a243/=1dds6md) | Thin lock nuts, 3/8"-16 thread, pack of 25 | 1  | $6.23 | 
|McMaster  | [23015T66](https://www.mcmaster.com/#23015t66/=1dd08af) | Leveling feet 3/8"-16 thread, 3" long (4 pack) | 1   | $5.66  |
|      |      |          | <b>TOTAL =</b> | <b>$76.54</b>   |

### Optional Extras

|Manufacturer |Part #               | Description                                      | Quantity | Price (each) |
| ----------- | ------------------- | ------------------------------------------------ | -------- | ------------ |
|McMaster     |[93762A100](https://www.mcmaster.com/#93762a100/=1ddrxz7) | 1/4" Black-Oxide Steel Sleeve Washer | 4  | $6.35  |
