# About

About the Shuttle Tracker
The Shuttle Tracker is [open source](https://github.com/wtg/shuttletracker) and maintained by the [Web Technologies Group](https://webtech.union.rpi.edu/) of the Rensselaer Union Student Senate for the benefit of the student body. It is also an active [RCOS](https://rcos.io/) project, and dozens of students have contributed to it through RCOS in previous semesters.

# How it works

The shuttles at RPI are equip with iTrak GPS trackers. The trackers update the iTrak api when the Shuttle moves a certain distance or has a significant change in direction. The Shuttle Tracker application pulls the iTrak data every 3 seconds by default, however there is not always a change in data this often.

The code for the updater can be seen [here](https://github.com/wtg/shuttletracker/blob/master/updater/updater.go)