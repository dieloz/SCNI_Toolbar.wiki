To take advantage of the SCNI's immersive virtual-reality dome projection environment, we wanted to record both neural signals and eye position (in screen-centered coordinates) in head-free animals. This poses several technical challenges that we are currently working to address:
1) Head direction signals (in world-centered coordinates) must be integrated with eye direction signals (in head-centered coordinates) in order to compute gaze direction in world-centered coordinates online.
2) The head-mounted video eye-tracking apparatus must be sufficiently light and robust for extended use by chaired animals.
3) 

### 1) Integrating head and eye direction signals
To address the first issue, we turned to Pupil Labs for eye tracking, and Optitrack for head tracking. 


### 2) A light-weight head-mounted eye tracker for NHPs
The SCNI typically uses 'Primate mount' EyeLink II cameras from SR Research in neurophysiology rigs. However, while these cameras were intended to be potentially worn head-mounted on human subjects, they are relatively large and heavy, thus obstructing the visual field and putting strain on the wearer. We therefore opted to use a new open-source system from Pupil Labs. Many of the camera specs are comparable to those of the EyeLink II (see below), but the hardware are substantially smaller and lighter. This allows them to be discretely mounted below the eye with a direct line of sight - thus avoiding the need for cumbersome and delicate hot mirrors, while still minimizing occlusion of the subject's visual field. 


|                    | SR Research EyeLink II | Pupil Labs          |
| ------------------ |-----------------------:| -------------------:|
| Sampling frequency | 	               500 Hz |              200 Hz |
| Gaze accuracy      |                0.5 deg |             0.6 deg |
| Gaze precision     |               0.01 deg |            0.08 deg |
| Camera Latency     |                   3 ms |              4.5 ms |
| Weight             |                  XXX g |                32 g |
| Cost               |                 $20,000|               $2,000|

