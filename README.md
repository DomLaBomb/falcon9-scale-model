# Falcon 9 Block 5 Scale Model

A 1:50 scale model of SpaceX's Falcon 9 Block 5, modeled in SolidWorks and 3D-printed. It stands 4'8" tall, the tallest 3D-printed object in the Columbus State University robotics program's history, and is now on permanent display in an engineering classroom.

Three-person team project for Engineering Graphics and CAD, Spring 2026.

![Finished model](media/photos/model_full_height.jpeg)

## Highlights

- **Reverse-engineered dimensions:** SpaceX doesn't publish detailed dimensions, so we estimated them by scaling launch and recovery photos against an object of known size.
- **Landing legs set at 45°**, calculated with trigonometry so the model stands level on its own.
- **Modeled as an assembly:** each section was modeled as its own part and connected with pins and hinges.
- **Every modeling step documented:** sketch-by-sketch screenshots for each part are in [`media/cad-snapshots/`](media/cad-snapshots/).

## Reverse-Engineering the Dimensions

The main challenge was finding accurate dimensions. In one recovery photo, a boom lift of known dimensions stands next to the booster, which gave a reference for converting pixels to real lengths:

$$\text{real length} = \text{pixel length} \times \frac{\text{boom lift's real dimension}}{\text{boom lift's pixel dimension}}$$

I measured the photos in GIMP, then cross-checked details like the grid fins, fairing, and landing legs (open and closed) against close-up photos from other launches. Photo sources are listed at the end of this page.

## Build

| Printed landing legs | Landing legs installed | Middle cylinder |
|---|---|---|
| ![Printed landing legs](media/photos/printed_landing_legs.jpeg) | ![Landing legs close-up](media/photos/landing_legs_closeup.jpeg) | ![Middle cylinder](media/photos/printed_cylinder.jpeg) |

| Full model | Looking up the booster |
|---|---|
| ![Model in lab](media/photos/model_lab.jpeg) | ![Low angle](media/photos/model_low_angle.jpeg) |

## Team and Contributions

![Team with the finished model](media/photos/team_01.jpeg)

**Team:** Dominic Ballacchino, Jonathan Poisson, Ryan Ferraro

| Work | Contributor |
|---|---|
| Full assembly | Dominic Ballacchino |
| Fairing, Interstage, Landing Legs, Stage 2, Telescope, Top Cylinder, Middle Cylinder, 3.2 mm Pin, Long Pin, Bottom Disk | Dominic Ballacchino |
| Tube with Hinges | Ryan Ferraro (initial dimensions and extrusion); Dominic Ballacchino (rebuilt as a revolved feature for easier editing, added the hinges and taper) |
| Merlin 1D engine section (modeled in Onshape) | Jonathan Poisson, incorporating the Bottom Disk to connect the engines to the airframe |
| Fairing drawing | Dominic Ballacchino |
| Telescope and Top Cylinder drawings (CAD and hand-drawn), combined drawing package | Ryan Ferraro |
| CAD snapshots | Dominic Ballacchino |
| Presentation | Jonathan Poisson |

## Repository Contents

| Folder | Contents |
|---|---|
| [`cad/`](cad/) | SolidWorks parts, the full assembly (`Dominic_Assembly.SLDASM`), and part drawings |
| [`drawings/`](drawings/) | PDF drawing package and hand drawings |
| [`media/cad-snapshots/`](media/cad-snapshots/) | Sketch-by-sketch screenshots of each part |
| [`media/photos/`](media/photos/) | Photos of the printed model |

Files were created in SolidWorks 2026 and won't open in older versions of SolidWorks.

## Photo Sources

Reference photos used to estimate dimensions. They are not included in this repository; all rights belong to the photographers.

- **Grid fins:** Pauline Acalin for Teslarati — [photo](https://www.teslarati.com/wp-content/uploads/2019/04/Falcon-9-B1049-Iridium-8-dawn-return-011318-Pauline-Acalin-detail-4-c-2-2048x1161.jpg)
- **Fairing:** Go4Liftoff, Falcon 9 Block 5 SARah-1 launch — [page](https://go4liftoff.com/launch/falcon-9-block-5-sarah-1)
- **Boom lift reference (leg removal):** Ken Kremer for Space UpClose — [photo](https://www.spaceupclose.com/wp-content/uploads/2020/09/IMG_0410_1_Starlink-11_Ken-Kremer.jpg)
- **Landing legs closed:** Ken Kremer for Space UpClose — [photo](https://www.spaceupclose.com/wp-content/uploads/2020/01/3U4A2150_1_SpaceX-Starlink-2_Ken-Kremer.jpg)
- **Landing legs open:** Pauline Acalin for Teslarati — [photo](https://www.teslarati.com/wp-content/uploads/2018/07/F9-B1048-recovery-details-Pauline-Acalin-1c-2048x1365.jpg)

## Contact

Dominic Ballacchino · Aerospace Engineering, Georgia Institute of Technology · [LinkedIn](https://www.linkedin.com/in/dominic-ballacchino)
