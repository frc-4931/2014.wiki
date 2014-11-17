Designing the mechanical systems for the robot can be done in several Computer-Aided Design (CAD) programs, such as SketchUp, AutoDesk Inventor, PTC, etc. PTC is a very common CAD package used throughout industry, and extensively at the FIRST Tech Challenge (FTC) level. Like with many CAD programs, PTC files can be exported to be used for 3D printing, other CAD programs, machine shop tooling, etc.

## Advantages
There are several advantages to using PTC CAD for robot design:

* A CAD model allows the designers to see what clearances & how well parts fit (or don't) BEFORE items are purchased or material is cut.
* The team can get a Bill-of-Materials (BOM) automatically from the program.  This makes it easy to place orders and report to the hardware inspectors at competition.
* Mass properties of the robot can be calculated beforehand, things like weight, inertia, etc., before the robot is built.  If the robot is heavy for example, the designers will know earlier - allowing them to refine the design (and avoid wasted parts & materials).
* Multiple developers can collaborate on a single robot, especially when the code is stored on WindChill. This is standard practice for the CAD industry. Anyone can see who changed what parts, see the entire history of all part updates, and keep library parts in a central location.

## Tools

* **PTC Creo** - PTC Creo is the program necessary to create CAD files. This is different than the PTC View, which is often installed on a computer to view CAD files created by someone else.
* **PTC Simulate** - TBS.
* **PTC Direct** - TBS.
* **PTC MathCAD** - TBS.
* **PTC WindChill** - TBS.

### Install the tools

There are several things that must be done one time before you can start CAD'ing on your own computer. You will likely need to install all of these.

1. **Install PTC Creo** - TBS.
2. **Install WindChill** - TBS.
3. **Install MathCAD** - TBS.

### Set up Creo

First, determine where you are going to keep your library parts and robot designs.  Library parts are usually stored separately from the robot design since they are common, stock parts we buy directly from vendors like McMaster Carr or AndyMark.  The robot design is where you assemble custom parts and library parts into a "assembly" that represents some or all parts of the robot.

TBS - Setup source.pro file.

### Set up WindChill

WindChill makes it possible for every developer on the project to have a complete copy of the CAD files and part libraries (including their revision history). WindChill makes it easy for these developers to share their changes and to merge all those changes into the shared _**Libary**_ repository on WindChill. Unfortunately, that means there are a lot of moving parts (and learning to do). Fortunately, once it's set up you can focus on your own steps, which aren't too bad at all.

TBS - WindChill setup.

## Develop the Java projects

Once all of this setup work has been done, it should not have to be done again. That means that from now on, you can edit and design the team's CAD files on your computer.

At any given time, you should only be working on a single project. All the CAD projects are independent of each other, and represent different designs. Current projects are often prototypes, and we'll probably create a single project for each specific robot that Team 4931 builds. That project can evolve as the robot evolves.  We can even take completed, working designs and turn them into "libraries" for use on later robots!

> Remember that we can always "go back in time" (verify - treu with WindChill?).

Let's look at the `DriveTrain` project. This prototype project...

### Making changes

See the WindChill? page for step-by-step instructions to modify the parts/drawings and publish your changes.