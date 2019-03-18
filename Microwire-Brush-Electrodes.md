### Contents
* [Electrode Development](https://github.com/MonkeyGone2Heaven/SCNI_Toolbar/wiki/Microwire-Brush-Electrodes#electrode-development)
* [Ide-McMahon Microdrive (2014)](https://github.com/MonkeyGone2Heaven/SCNI_Toolbar/wiki/Microwire-Brush-Electrodes#ide-mcmahon-microdrive-2014)
* [Microdrive cap with embedded connectors (2017)](https://github.com/MonkeyGone2Heaven/SCNI_Toolbar/wiki/Microwire-Brush-Electrodes#microdrive-cap-with-embedded-connectors-2017)
* [Chamber base with detachable connector casing (2018)](https://github.com/MonkeyGone2Heaven/SCNI_Toolbar/wiki/Microwire-Brush-Electrodes#chamber-base-with-detachable-connector-casing-2018)
* [Multi-nanodrives](https://github.com/MonkeyGone2Heaven/SCNI_Toolbar/wiki/Microwire-Brush-Electrodes#multi-nanodrive)
* [References](https://github.com/MonkeyGone2Heaven/SCNI_Toolbar/wiki/Microwire-Brush-Electrodes#references)

### Electrode development
The microwire 'brush' array electrodes that are now commonly used in the SCNI were initially developed in collaboration with Igor Bondar and first reported by [Bondar et al., 2009](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0008222). The concept is to take a bundle of insulated microwires and insert them into the brain through a guide tube. As the electrode tip is lowered, the individual wires splay out in the tissue, allowing for stable isolation of extracellular spiking activity for a local population of neurons over long time periods. Each microwire consists of a nickel-chromium-aluminum core of 12.5 µm diameter, insulated with polyimide by the manufacturer (‘IsaOhm’, Isabellenhuete, Germany). These electrodes are currently commercially available from [MicroProbes, MD](https://microprobes.com/products/multichannel-arrays/mba) in lengths from 2.5 mm to 120 mm.

<dl><img src="https://microprobes.com/images/products/mc/mba/mba-main-header.png" width=700> 
</br><b>Figure 1.</b> Chronic "microwire brush array" manufactured by MicroProbes, MD. 
</dl>

While this basic electrode design continues to be used in the SCNI, we are continuing to develop the implant hardware that houses the electrode, mircrodrive, and connectors. A chronically implantable microdrive designed by David Ide and David McMahon at the NIH was first published by [McMahon et al., 2014](https://www.physiology.org/doi/10.1152/jn.00052.2014) and is currently available commercially from [Hybex](http://hybex.com/portfolio/chronic-microdrive/). 

<dl><img src="https://user-images.githubusercontent.com/7523776/41604948-608d24a0-73ae-11e8-80d9-72db5f19a0d5.png" width=700> 
</br><b>Figure 2.</b> Coronal MR image and micro-CT showing an implanted chronic microwire multielectrode and an illustration of the 'brush' tip (MR image courtesy of McMahon et al., 2014). 
</dl>

### Microwire brush tip development notes
In order to improve our cell yield per implant, we attempted moving from 64-channel bundles to 128-channel bundles several years ago. However, our experience was that 128-channel bundles do not produce comparable yield to 64-channel bundles, possibly due to the mechanical properties of the increased bundle size. We subsequently reverted to using 64-channel bundles, but also miniaturized the microdrive design in order to obtain between 128-256 channels per implant using multiple 64-channel bundles.

During our tests to discern why the 128-channel bundles might not be working as well as we had hoped, Dr Kenji Koyano performed a series of tests, producing microwire bundles with a variety of tip designs, and inserting them into gelatin as a simulated brain tissue medium. His observations of how the individual microwires deflect upon entering the gelatin are show below (Figure 3). The results suggest that a non-flat tip shape and active pre-splaying of the wires prior to insertion in the guide tube both improve splaying of the wires in tissue. 

<dl><img src="https://user-images.githubusercontent.com/7523776/42116058-abdcaeea-7bc3-11e8-901c-2a8a1ef0c610.png" width=700> 
</br><b>Figure 3.</b>Simulations of microwire brush tip trajectories in tissue. Columns show different brush tip preparations. Top row shows the state of the array tip prior to insertion in the guide tube. The second and third rows show the gradual deflection of individual microwires with distance emerged from the guide tube tip. (Figure courtesy of Dr. Kenji Koyano). 
</dl>


---

## Ide-McMahon Microdrive (2014) 

This original design for a chronically implantable microdrive was conceived by David Ide (SI) and David McMahon (SCNI), and was published in [McMahon et al., 2014](https://www.physiology.org/doi/10.1152/jn.00052.2014). The drive itself consists of three Ultem disks, stacked on three ceramic rods, with a single central PEEK drive screw. Turning the screw (accessible from the top of the drive) advances or retracts the central drive disk, to which the electrode shaft is clamped. The drive mounts to a cylindrical (19mm diameter) Ultem chamber base via two nylon screws, and is protected by an Ultem cap, which attaches via four brass set screws. 

<dl><img src="https://user-images.githubusercontent.com/7523776/42400195-a625ec16-813e-11e8-856b-a3141b8b0e41.jpeg" width=700>

The original design was CNC machined from Ultem rods by the Section on Instrumentation at NIH. Since the design was published, it is now also manufactured by [Hybex Innovations](http://hybex.com/portfolio/chronic-microdrive/) (Canada) with improved materials and minor modifications, and retails for $742.00 each. As a lower cost alternative, we also provide .stl files for 3D-printing this version of the microdrive [here](https://www.thingiverse.com/thing:3501708), and a list of additional parts needed for assembly below:

| Supplier | Part # | Description  | Quantity | Cost  |
| -------- | ------ | ------------ | -------- | ----- |
| Misumi | [CSHLWH-PEEK-M4-16]() | M4, 15mm PEEK socket cap hex screw | 1    | $2.30  |
| McMaster | [27175A512](https://www.mcmaster.com/#27175a512/=1dol2kj) | M4 x 0.7 mm through-hole tap | 1 | $15.71 |
| McMaster | [27175A112](https://www.mcmaster.com/#27175a112/=1dol3mz) | 4-40 through hole tap | 1 | $13.49 |
| Grainger | [53MM63](https://www.grainger.com/product/WIDIA-GTD-0-80-Tap-53MM63) | 0-80 thread tap | 1 | $20.30 |
| McMaster | [87065K42](https://www.mcmaster.com/#87065k42/=1do0pph) | 1/8" alumina ceramic rod, 12" | 1  | $20.94  | 
| McMaster | [92482A264](https://www.mcmaster.com/#92482a264/=1do0t1r) | 0-80 thread, 5/32" brass round-head slotted screws | 4   | $8.57 per 25 |
| McMaster | [92942A718](https://www.mcmaster.com/#92942a718/=1do0i6x) | 4-40 thread, 5/16" Nylon Pan Head Slotted Screws | 2    | $6.04 for 100  |
| McMaster | [92991A105](https://www.mcmaster.com/#92991a105/=1do0vsv) | 4-40 thread, 3/16" Brass Cup-Point Set Screws | 4   | $6.63 for 50 |



## Microdrive cap with embedded connectors (2017)
This cap is intended to protect the original cylindrical version of a chronically implanted microdrive, as described above. It additionally houses four 32-channel (36-pin) Omnetics connectors, allowing for up to 128-channel electrodes. It is intended for use with microwire brush arrays, as described by McMahon et al (2014) and currently sold by [MicroProbes](https://microprobes.com/products/multichannel-arrays/mba), and any low-profile headstage that uses Omnetics 32-channel nano connectors (including [Intan RHD2164 64-channel boards](http://intantech.com/RHD2164_amp_board.html)).

<dl><img src="https://user-images.githubusercontent.com/7523776/42586897-1d56c85c-8507-11e8-85f6-88f95bd753a2.png" width=300>

The additional screws used to assemble this cap are as follows:

| Supplier | Part # | Description  | Quantity | Cost  |
| -------- | ------ | ------------ | -------- | ----- |
| McMaster | [94609A848](https://www.mcmaster.com/#94609a848/=19vdkco)   | 10-32 Thread Size, 1/8" Long nylon round head slotted screw | 1       | $6.84 per 100    |
| McMaster | [96295A705](https://www.mcmaster.com/#96295a705/=1dol05j) | Low-Profile, M3 x 0.5 mm Thread, 3 mm Long Nylon Cheese Head Slotted Screws | 4    | $8.16 per 100 |
| McMaster | [92991A106](https://www.mcmaster.com/#92991a106/=1dol13w) | 4-40 Thread, 1/4" Long Brass Cup-Point Set Screws | 8 | $6.08 per 50 |

</dl>

The .stl files for 3D-printing can be downloaded from [Thingiverse](https://www.thingiverse.com/thing:2968645). We have had good results printing prototypes of this design on the SCNI's FormLabs Form2 printer. For stronger materials that can be autoclaved prior to implantation, we've outsourced printing of the parts in carbon-PEEK ([Impossible Objects](http://impossible-objects.com/products-services/)) and Ultem 1010 ([Stratasys](http://www.stratasys.com/materials/search/ultem1010)). It should be noted that, despite earlier reports to the contrary (e.g. [Mulliken et al.,(2015)](https://www.sciencedirect.com/science/article/pii/S0165027014004324)), carbon-PEEK is now considered unsuitable for MR-compatibility due to it's conductivity.

---

## Chamber base with detachable connector casing (2018)
This design extends the footprint of the original cylindrical chamber, but in doing so provides sufficient space to place a detachable connector block, which holds up to four 32 channel Omnetics connectors (for 2x 64 channel bundles, or 1x 128 channel bundle). Making the connector block detachable facilitates electrode replacements, while keeping the connector block independent of the microdrive cap makes replacement of broken caps easier.

Since the design is asymmetric, [two versions are provided](https://www.thingiverse.com/thing:2996902) (denoted by suffix A or B on the .stl files), allowing the electrode to be located either anterior-lateral, anterior medial, posterior-lateral, or posterior-medial, depending on your needs. Either version of the connector casing and cap can be used in order to angle the connectors in such a way as to maintain easy access (e.g. avoiding headposts). The base (i.e bottom surface) of the chamber base can be further customized prior to printing by applying boolean subtraction of either a skull model, or some approximation of the skull surface.

The spacing between the Omnetics connectors has been selected to accommodate connection of a pair of [Intan RHD2164 64-channel headstages](http://intantech.com/RHD2164_amp_board.html). There re two options for installing the Omnetics connectros in the casing: 
1) When placing your microwire brush array order with MicroProbes, specify that the epoxy on the back of the Omnetics connectors must not exceed the width of the connector itself in order to be able to space adjacent connectors correctly.
2) Arrange to send MicroProbes the 3D-printed connector casing in advance, so that they can epoxy the Omnetics connectors directly into the casing with the correct spacing.

<dl><img src="https://user-images.githubusercontent.com/7523776/42398508-17e92bc6-8138-11e8-8cd1-991649a02d16.gif" width=320>
<img src="https://user-images.githubusercontent.com/7523776/42398119-92cd88e8-8136-11e8-818d-564873949bcb.png" width=320> 
</dl>

We outsource printing of these parts in Ultem 1010 - a high-strength heat-resistant plastic, which retains MR-compatibility whilst still allowing us to steam autoclave the parts prior to implantation. The current cost for a single implant (chamber base, connector case, and microdrive cap) from Stratasys is $338, although savings can be made for larger orders, and also by customizing the chamber base to better fit the skull prior to ordering.

The 3D printed parts should be sanded to ensure a smooth fit between surfaces in contact with each other. The small (1mm diameter) holes for the guide tube and ground wire may need to be drilled to ensure there is sufficient clearance (depending on the tolerances of the printing method). Additionally, six holes on the top surface of the chamber base should be tapped with a 4-40 closed-end tap (red circles on the above diagram), while the six holes in the sides of the cap should be tapped with a 4-40 through-hole tap. 

The parts required for finishing and assembly of the connector casing are available from McMaster -Carr as follows:

| Part Number   | Description     | Quantity      | Cost     |
| ------------- | --------------- | ------------- | -------- |
| [93939A714](https://www.mcmaster.com/#93939a714/=1dlkuka) | 4-40 thread, 1/4" nylon Narrow Fillister Head Slotted Screws  | 8 per chamber   | $5.99 for 100     |
| [92942A718](https://www.mcmaster.com/#92942a718/=1do0i6x) | 4-40 thread, 5/16" Nylon Pan Head Slotted Screws | 2    | $6.04 for 100  |
| [95862A533](https://www.mcmaster.com/#95862a533/=1dqmvzu) | 1/4"-20, 11/32" Long Slotted Nylon Plastic Flat-Tip Set Screws | 1 | $7.80 per 100 |
|[27175A218](https://www.mcmaster.com/#27175a218/=1dqn65l) | 1/4"-20 Closed-End Hole Tap for plastic | 1 | $12.44 |
| [27175A112](https://www.mcmaster.com/#27175a112/=1dlkxcx) | 4-40 Through-Hole Threading Tap for plastic | 1 | $13.49 |
| [27175A212](https://www.mcmaster.com/#27175a212/=1dlkxwl) | 4-40 Closed-End Hole Threading Tap for plastic | 1 | $13.49 |
| [2546A23](https://www.mcmaster.com/#2546a23/=1dlkz1b) | Tap Wrench handle   | 1 | $17.88 |
| [4692A73](https://www.mcmaster.com/#4692a73/=1dll0n6) | 240-grit sand paper | 1 | $10.77 for 15 |
| [30565A211](https://www.mcmaster.com/#30565a211/=1dll3qr) | 1mm diameter drill bit | 1 | $1.79 |

---
### Multidrive
The concept for the multidrive -an even smaller drive system than the original microdrive described in McMahon et al. (2014)- was inspired by the [EDDS Array Drive](https://microprobes.com/products/multichannel-arrays/edds). The need for targeting multiple sites in close proximity to each other in the same hemisphere lead to development of the multidrive. The drive screws are PEEK 4-40 thread machine heads, which pass through a 3D-printed thermoplastic drive shuttle. The wings of the shuttle keep it locked inside the drive shaft, while a channel on the front surface allows close mating with the electrode shaft, which is epoxied directly to it. 

| Part Number   | Description     | Quantity      | Cost     |
| ------------- | --------------- | ------------- | -------- |
| [94735A713](https://www.mcmaster.com/#94735a713/=1c61h10) | Phillips, 2-56 Thread, 3/4" Long nylon pan head screws | One per drive | $5.70 per 100 |
|[27175A111](https://www.mcmaster.com/#27175a111/=1dqn799) | 2-56 Thread, Through-Hole Threading Tap for plastic | 1 | $20.29 |

---
### References
* Bondar IV, Leopold DA, Richmond BJ, Victor JD, Logothetis NK (2009). [Long-Term Stability of Visual Pattern Selective Responses of Monkey Temporal Lobe Neurons.](https://doi.org/10.1371/journal.pone.0008222)
* McaMahon DBT, Afuwape OAT, Ide DC, Leopold DA (2014). [One month in the life of a neuron: longitudinal single-unit electrophysiology in the monkey visual system.](https://doi.org/10.1152/jn.00052.2014)
* Mulliken GH, Bichot NP, Ghadooshahy A, Sharmab J, Kornblith S, Philcock M, Desimone R (2015). [Custom-fit radiolucent cranial implants for neurophysiological recording and stimulation.](https://doi.org/10.1016/j.jneumeth.2014.12.011)
* Englitz B, David S, Depireux DA, Shamma SA (2011). [The Array Drive : Optimizing the Yield and Flexibility of Chronic, Multielectrode Array Recordings](http://www.open-ephys.org/multielectrode-array-drive/)