### Overview:
* [Summary](#summary)
* [Materials](#materials)
     * [Custom produced plastic parts](#custom-produced-plastic-parts)
     * [Commercially available parts](#commercially-available-parts)
* [Assembly](#assembly)
     * [Finishing 3D-printed parts](#finishing-3D-printed-parts)
     * [Part assembly](#part-assembly)

---
### Summary

In behavioural psychophysics experiments it is often critical for observers to maintain a stable head position in relation to the stimulus, both within and across experimental sessions. Further, behavioural performance can be significantly affected by attention and fatigue, so it is important to ensure that observers remain as comfortable as possible throughout an experiment. However, there are few commercially available options for chin rests, and -being a specialist item- those that do exist are often substantially overpriced:
* The [Headspot](https://www.opt.uh.edu/research/uhcotech/headspot/) from the University of Houston’s School of Optometry is a popular and elegantly designed solution, but at $600 (for the basic version, plus $100 for size modifications and up to $300 for shipping) it is not particularly economical, especially for labs that require multiple chin rests. 
* Similarly, the 'Tower Mount' from [SR Research](https://www.sr-research.com/products/eyelink-1000-plus/) ($600) integrates EyeLink video-based eye tracking into a chin rest, but is excessively priced.
* Lighter weight chin rests such as those from [Richmond Products](https://www.good-lite.com/Details.cfm?ProdID=1053) ($247), which are intended for ophthalmic use (where the patient typically remains still) may be too flimsy for extended use in a behavioural psychophysics setting. 

(Disclaimer: Ophthalmic instruments have utilized this general type of chin-rest design since at least the 19th Century).

<img src="https://user-images.githubusercontent.com/7523776/47596997-c0375000-d958-11e8-94fc-c534bc2899f9.png"  alt="RestEasy" width="320"/>
<img src="https://user-images.githubusercontent.com/7523776/47596996-c0375000-d958-11e8-9c59-10a1b2cb8ea6.png"  alt="RestEasy" width="300"/>

Fortunately, it is relatively easy to produce a chin rest of comparable strength and functionality at a fraction of the cost, without compromising aesthetics and with only minimal user assembly required. The open-source _RestEasy_ design is intended for those who lack either the funds, time, or access to a machine shop to design and produce their own chin rest. All component parts can be ordered online (see below) and fall into two categories: 

**1) Commercially available components**
These include machined, extruded, black-anodized aluminium profile, fittings, machine screws, plastic knobs, nuts and washers. These are available from many vendors worldwide, but for users based in the US, sources are listed below for [Misumi](https://us.misumi-ec.com/), [8020](https://www.8020.net/), and [McMaster-Carr](https://www.mcmaster.com/).

**2) Custom designed plastic components**
The design of the custom components was generated in the open-source CAD package [FreeCAD](https://www.freecadweb.org/), and the original file is provided to allow users to make alterations to fit their specific needs. Additionally, .STL (stereolithography) files ready for immediate 3D-printing can be [downloaded](https://www.thingiverse.com/thing:2968729), which can be sent to either your institution's machine shop or your nearest prototype manufacturer/ 3D-printing service (see links below) for production.

The standard version of the _RestEasy_ chin rest clamps to the edge of table surfaces between 0-2" thick, offers adjustable-height chin and forehead rests (up to a maximum determined by the length of aluminum profile used) and is 12" wide. Further variations can be created by editing the CAD file provided.

---
## Materials

### Custom produced plastic parts
There are five custom-designed parts to the RestEasy, that need to be custom manufactured in plastic. The parts can be downloaded from [Thingiverse](https://www.thingiverse.com/thing:2968729) as stereolithography (.stl) files ready for 3D printing, or the [FreeCAD](https://www.freecadweb.org/) (.FCStd) parametric file for further editing. These plastic parts will be the most expensive components, depending on the availability of local prototyping facilities. Since they will be in contact with participants' chin and forehead, they need to be strong and comfortable against the skin. Here are some options for achieving this in ascending order of cost (and summarized in the table below):

**1)	3D printing**
The most straightforward and cheapest solution is to print the CAD files directly on a 3D printer. The ideal materials for this purpose are ABS or PEEK, although parts in contact with subjects’ skin will benefit from finishing (sanding/ epoxy resin) to create a smooth surface over the 3D printed layers. If you do not have access to a suitable 3D printer, you can order 3D prints online from prototyping services such as those listed below. When 3D printing load-bearing parts, consider orienting them on the scanner bed such that the axes that will experience the greatest force are orthogonal to the printer's Z-axis.

**2)	Cast Urethane molding**
Cast urethane has material properties similar to hard-tooled production plastics, but is quicker and cheaper than injection molding, making it ideal for low-volume production. High temperature ABS is a good option here for maximum tensile strength and a smooth black finish. The molded components of the commercially available HeadSpot are cast from GT-80R polyurethane, which is also an option.

**3)	Injection molding**
This process involves the production of aluminium or steel molds for each of the parts, and then injecting plastic into them. As a result, it is a more expensive and time consuming option, but it allows for the use of a wider range of resins. It is only recommended for large batch production. 

| Method     | Company            | Material      | Cost      |
| ---------- | ------------------ | ------------- | --------- |
| 3D-print   | [Stratasys](https://www.stratasysdirect.com/)          | ABS           |           |
| 3D-print   | [Impossible Objects](http://impossible-objects.com/technology/) | Carbon-PEEK   |           |
| 3D-print   | [Re3Tech](https://www.re3dtech.com/3d-composites/3d-onyx-rapid-prototyping/)   | Onyx (carbon-fileld nylon)  |    |
| Cast mold | [FusionPM](www.fusionpm.us) | polyurethane     |      |
| Cast mold | [QuickParts](www.quickparts.com) | polyurethane     |      |
| Cast mold | [Protolabs](www.protolabs.com) | polyurethane     |      |
| Injection-molding | []()     | | |

### Commercially available parts

**1.	Aluminium profile.**
Extruded aluminium profile is easily available, it’s strong, light weight, easy to attach things to (e.g. eye tracking cameras, 3D-glasses, etc.) and is available in anodized matt black, which reduces reflections. For the purpose of the RestEasy, it is recommended to use either 1x1" or 30x30mm profile from one of the manufacturers listed below:

### Metric version (UK / EU)
|Manufacturer |Part #               | Description                                      | Quantity | Price (each) |
| ----------- | ------------------- | ------------------------------------------------ | -------- | ------------ |
|Misumi       |[HFSB6-3030](https://uk.misumi-ec.com/vona2/detail/110302686450/)           | 30x30mm aluminium profile x 600mm, 15mm M8 tapped holes | 2        | €7.32      |
|Misumi       |[HFCB6-3030-B](https://uk.misumi-ec.com/vona2/detail/110302253940/)         | Bolt retained black plastic end caps             | 2        | €2.30        |
|Misumi       |[SBCB8-30](https://uk.misumi-ec.com/vona2/detail/110302280450/)         | M8, 30mm hex screws             | 2        | €1.00        |
|Misumi       |[SPWF8](https://uk.misumi-ec.com/vona2/detail/110300252910/)            | M8 washers  | 2    | €0.19      |
|Misumi       |[HNTT6-5](https://uk.misumi-ec.com/vona2/detail/110302610850/)             | T-slot nuts, M5          | 4        | €0.34       |
|Misumi       |[NTLF5-20](https://uk.misumi-ec.com/vona2/detail/110300518910/)               | Plastic 3-lobed knob with M5 thread 20mm long             | 4        | €1.60        |
|Misumi       |[NCRM6-30](https://uk.misumi-ec.com/vona2/detail/110300518730/)               | Plastic 4-arm knob with M6 thread, 30mm long | 1        | €2.50       |
|Misumi       |[NKSF8](https://uk.misumi-ec.com/vona2/detail/110300518370/)               | Plastic 7-arm knob with M8 thread | 2        | €2.05        |
|Misumi       |[F420813](https://uk.misumi-ec.com/vona2/detail/221006203556/)               | M8 hex nut | 2        | €2.01        |
|Misumi       |[F420610](https://uk.misumi-ec.com/vona2/detail/221006203556/)               | M6 hex nut | 1        | €1.98        |
|Misumi       |[ANE8-100](https://uk.misumi-ec.com/vona2/detail/110300247650/)               | M8 threaded rod, 100mm | 2        | €1.40      |
|Misumi       |[343.3-25-M8-G](https://uk.misumi-ec.com/vona2/detail/221006466850/?KWSearch=levelling%20feet&searchFlow=results2products) | M8 rubber levelling feet | 2   | €5.11        |
|      |      |          | <b>TOTAL =</b> | <b>€35.98</b>   |


### Imperial version (US)
|Manufacturer |Part #               | Description                                      | Quantity | Price (each) |
| ----------- | ------------------- | ------------------------------------------------ | -------- | ------------ |
|8020.net     |[1010-S-Black-FB](https://8020.net/shop/1010-s-black-fb.html#) | 1x1" black aluminium profile x 24", with tapped 1/4"-20 end holes | 2        | $13.47    |
|8020.net     |[2015-Plain](https://8020.net/shop/2015-plain.html) | Bolt retained black plastic end caps             | 2        | $1.20    |
|8020.net     |[3382](https://8020.net/shop/3382.html)  | 1/4"-20 slide in T-nut  | 4    | $0.21  |
|McMaster  | [91255A545](https://www.mcmaster.com/#91255a545/=1dcsfsg)    | 1/4"-20 button head hex screws, 2" long (10 pack)  | 1    | $8.37  |
|McMaster    |[57715K44](https://www.mcmaster.com/#57715k44/=1ddrpgh) | Plastic 3-arm knob 1/4"-20 thread, 3/4" long   | 4     | $1.05    |
|McMaster    |[59625K76](https://www.mcmaster.com/#59625k76/=1dds4co) | Plastic 5-arm knob 3/8"-16 thread | 2    | $1.49  |
|McMaster    |[2454k66](https://www.mcmaster.com/2454k66) | Plastic 4-arm knob 1/4"-20 thread, 1 1/4" long  | 1 | $2.70 |
|McMaster    |[95505A603](https://www.mcmaster.com/#95505a603/=1dds9g1) | Steel hex nuts, 3/8"-16 thread (100 pack) | 1  | $5.76 |
|McMaster    |[6103k172](https://www.mcmaster.com/6103k172) | Leveling feet, 3/8"-16 threaded | 2 | $6.10 |
|McMaster    | [98750a070](https://www.mcmaster.com/98750a070) | 4", 3/8"-16 threaded steel rod | 2 | $2.10 |
|McMaster    |[90101A243](https://www.mcmaster.com/#90101a243/=1dds6md) | Thin lock nuts, 3/8"-16 thread, pack of 25 | 1  | $6.23 | 
|      |      |          | <b>TOTAL =</b> | <b>$76.78</b>   |

### Optional Extras

|Manufacturer |Part #               | Description                                      | Quantity | Price (each) |
| ----------- | ------------------- | ------------------------------------------------ | -------- | ------------ |
|McMaster     |[93762A100](https://www.mcmaster.com/#93762a100/=1ddrxz7) | 1/4" Black-Oxide Steel Sleeve Washer | 4  | $6.35  |

---
## Assembly

### Finishing 3D-printed parts
Depending on the 3D-printing method used, some parts may have expanded or contracted. Additionally, some surfaces may have a rough laminar structure with high friction. To ensure a good fit and minimize mechanical resistance between parts, it may therefore be necessary to manually finish some surfaces. For smoothing surfaces or removing material, sanding and/or filing may help. All of the holes in the plastic parts of this design are through-holes, meaning that they should be big enough for the corresponding threaded parts to pass through easily with little friction. Check the fit of all parts before assembly and if necessary, drill the holes to enlarge them.


### Part assembly
**1. Clamps.** Each of the aluminium profile pieces should have a tapped hole (1/4"-20 thread) 1.5" deep at one end. Insert this end into the square slot on top of the plastic clamp. Insert a 1/4"-20 button head hex screw through the corresponding sized washer, and then up through the hole in the top half of the plastic clamp and screw into the aluminum profile. Next, insert the 3/8"-16 threaded steel rod through the hole in the lower half of the plastic clamp and through a 3/8"-16 hex nut, before screwing on one of the leveling feet. On the lower end of the rod, attach the plastic 5-arm knob. You may wish to place a small drop of super glue around the outer surface of the 3/8"-16 hex nut, just to secure it in place, but be careful not to get any glue on the thread. Repeat this process for the other half of the stand.

**2. Chin rest.** Slide the 1/4"-20 hex nut into the small slot on the side of the chin rest cup that faces the subject. You may need to remove any 3D-printer support materials from inside this slot before hand. You will need to jiggle the hex nut around a little until it's lined up with the hole in the base of the chin cup. Next, line up the groove on the bottom of the chin cup with the groove on the horizontal chin rest support bar. Insert the threaded plastic 4-arm knob through the slot in the chin rest support bar and into the hole in the base of the chin rest cup. With the hex nut lined up, screw the 4-arm knob into it.

**3. Side posts.** For each side of each horizontal support bar, insert one of the plastic 3-arm knobs through the hole on the outer side. On the inside of the post slot, screw the 3-arm knob thread loosely into a slide in T-nut. Next, insert the aluminium profile posts into the post holes, lining the T-nut up with the T-slot of the profile. Once both sides of both horizontal bars are inserted, attach the plastic end caps to the ends of the aluminium profile.

---
### Alternative constructions

One modification that may reduce cost is to use off-the-shelf table clamps designed for microphones (typically with 5/8"-27 threads). Clamps such as the [K&M 270](https://www.bhphotovideo.com/c/product/534714-REG/K_M_23700_500_55_237B_Table_Clamp_Black.html) are sturdily constructed from steel, clamp surfaces up to 1.75" thick and are reasonably priced. Commercially available 5/8"-27 to 1/4"-20 adapters are available, but are typically made from softer metals that will not be strong enough to attach the T-slotted vertical posts to these clamps. We therefore recommend using a [steel adapter](https://www.amazon.com/YUNAWU-Threaded-Female-Adapter-Stainless/dp/B07DLMB3VS).