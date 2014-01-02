This page documents some of the things that we have to do following kickoff. Some of these may only apply to rookie teams.

## Kit of Parts inventory

After receiving and checking all items in your Kickoff Kit, determine whether there are parts are missing or damaged. If so, use the [FIRST "Replacement Parts Request" system](http://www.usfirst.org/roboticsprograms/frc/kit-of-parts-replacement-parts-process). 
*_IMPORTANT: This is a time limited, one-time only opportunity to submit your Replacement Parts Request. All Replacement Parts Request must be received by 12 pm (noon) ET on Friday, 1/10/14._* 

## Game analysis and question

The official game and season information is available [here](http://www.usfirst.org/roboticsprograms/frc/game-and-season-info).

If we have questions, ask them on the [official Q&A site](https://frc-qa.usfirst.org/Questions.php) (login info for the team is in [TIMS](https://my.usfirst.org/frc/tims/site.lasso)). One individual from each team should be assigned as the team's rules expert, and this person should submit all questions.

## Set up the Wireless Bridge

The wireless bridge from the Kit of Parts needs to be [setup and configured](http://wpilib.screenstepslive.com/s/3120/m/8559/l/91405-programming-your-radio-for-home-use). _Question: How to do this with multiple robots in the lab? I think we pick different wireless network names (SSIDs) for the different robots._

## Set up the Classmate

As a rookie team, we'll get a new Classmate in our Kit of Parts.

### Image the Classmate

See the instructions for using the [rookie USB stick](http://wpilib.screenstepslive.com/s/3120/m/8559/l/92209-imaging-your-classmate-rookie-usb-stick) or for veterans and rookie teams that need to [create an imaging USB stick](http://wpilib.screenstepslive.com/s/3120/m/8559/l/92211-imaging-your-classmate-veteran-rookie-image-download).

### Configure the wireless network

Set up the networking on the Classmate to be compatible with the robot, using [these instructions](http://wpilib.screenstepslive.com/s/3120/m/8559/l/89727-imaging-your-crio).

### Configure Driver Station

Then the already-installed Driver Station software should be [configured](http://wpilib.screenstepslive.com/s/3120/m/8559/l/92377-frc-driver-station-software).

### Verify communication

Verify that the Classmate can communicate with the robot's cRIO and with the joysticks or controllers by [starting the Driver Station and more](http://wpilib.screenstepslive.com/s/3120/m/8559/l/92219-using-the-classmate-with-your-crio). Look out for the [common warnings and errors](http://wpilib.screenstepslive.com/s/3120/m/8559/l/96657-frc-driver-station-errors-warnings).

### Set up the Smart Dashboard

Set up the [Java Smart Dashboard](http://wpilib.screenstepslive.com/s/3120/m/7932) and configure it for our robot. (The configuration of the dashboard may change over time.) Be sure to configure it to launch via the Driver Station's "Java" button.

### Get the Java codebase

_This is optional. It is possible for other computers to build and deploy the code to the robot. However, at events it might be nice to have a full dev environment (including Eclipse) on the Classmate._

Install both [[Java, Eclipse, Git and Ant|Java#install-the-tools]] so that we can get the latest code from GitHub and deploy it to the robot using [[Steps 0 and 1|Java Development Steps#step-0-update-your-master-branch]]. Once installed, set up the local git repository using the Git Bash shell:

```
$ cd ~
$ git clone https://github.com/frc-4931/2014.git frc-2014
$ cd frc-2014
```

### Deploy the latest Java code

Then, when you want to download the latest committed code from GitHub, simply perform the following steps (again, in Git Bash):

```
$ cd ~/frc-2014          # if not already there
$ git checkout master
$ git pull origin master
```

Then build, deploy the code to the robot, and run the code:

```
$ ant deploy run
```

As soon as you see the "`[frcrun] [cRIO] Entering disabled mode!`" line, enable the robot using the Driver Station.

## Other Development Machines

Install the latest NI LabVIEW updates, as described [here](http://wpilib.screenstepslive.com/s/3120/m/8559/l/89639-installing-the-2014-frc-ni-update-for-all-teams). Be sure to uninstall any existing versions first, since the license will be expiring soon. See this [overview of the 2014 applications](http://wpilib.screenstepslive.com/s/3120/m/8559/l/88414-2013-frc-software-component-overview).

## Image the cRIO

Image the cRIO from the Kit of Parts using [these instructions](http://wpilib.screenstepslive.com/s/3120/m/8559/l/89727-imaging-your-crio).

## Configure the camera

The camera from the Kit of Parts needs to be [connected and configured](http://wpilib.screenstepslive.com/s/3120/m/8559/l/89729-configuring-an-axis-camera).

## Prepare for a competition

There are a number of things to do to [prepare for a competition](http://wpilib.screenstepslive.com/s/3120/m/8559/l/98341-preparing-your-control-system-for-competition), including running the robot in practice mode (which basically is `disabled->autonomous->disabled-teleop->disabled`).