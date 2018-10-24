## WaveClus
The SCNI uses [WaveClus](https://github.com/csn-le/wave_clus) for offline spike sorting of multichannel extracellular data, implemented in Matlab running on Biowulf (the NIH's high performance computer cluster). For Matlab code, see the NIF repository [SortSpikes](https://github.com/nimh-nif/SortSpikes).

## KiloSort
The SCNI has recently begun using [KiloSort](https://github.com/cortex-lab/KiloSort) for offline spike sorting. The advantage of this approach is that action potentials from neurons too distant from any individual channel to pass the detection threshold can be detected by comparing the shared signal across multiple channels. In this manner, we hope to increase total cell yield without increasing channel count.

Instructions and implementation of KiloSort to run on a single (multi-core) GPU are provided in [KiloTools](https://github.com/ElKatz/kiloTools), and require the following repositories (in addition to Matlab):

* [KiloSort](https://github.com/cortex-lab/KiloSort)
* [npy-matlab](https://github.com/kwikteam/npy-matlab)
* [Phy](https://github.com/kwikteam/phy)
* [spikes](https://github.com/cortex-lab/spikes)
* [sortingquality](https://github.com/cortex-lab/sortingQuality)

