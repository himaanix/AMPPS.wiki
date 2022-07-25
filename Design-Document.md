AMPPS Design Document

Introduction/Overview: 

The problem to solve is that reporting Frames Per Second (FPS) performance is a cumbersome process that requires manually cloning three game projects, compiling and running a few levels.

AMPPS will be a python & lua based system, that automatically clones a list of projects, compiles the engine, loads a set of levels, collects performance related metrics, e.g. FPS, and reports results using with graphs, pie charts, etc,

The AMPPS will be a standalone github repository. Engineers will clone the repository and a single script will be available to run the whole performance collection suite.
The AMPPS should be customizable and configurable. There will be a way to define a “recipe” for what game projects to clone, compile and execute. Also what data to collect and report should be configurable.
At its core, the AMPPS will be an automation layer that runs on top of the ScriptAutomation Gem. https://github.com/o3de/o3de/tree/development/Gems/ScriptAutomation 

Problem Statement: 
Functional Requirements: Clones list of projects, compiles engine, runs asset processor, loads sets of levels, collects performance metrics, and reports results in graphical format. 

Non-functional Requirements: The scripts should run on top of the ScriptAutomation Gem and Python which uses the Game Launcher of each project to load levels which then collects the performance data from JSON files. The scripts should be organized in the same way that Automated Benchmark suite is set up. The first should launch the benchmarking script and monitor its logs for completion, and the second is the benchmarking script that loads samples and collects metrics. There should also be an option to either have a fresh build when the script is run, or to have incremental builds. 

These scripts will be used to have a more streamlined approach to collecting performance data, and with the help of visual representations of the data, important patterns will reveal areas that need to be worked on further. 

Existing Systems & Prerequisites:
The script will work with the Script Automation Gem in O3DE, and will need to have projects specified in the settings.json file that need to be cloned have data collected for. The script automation gem will be used to expose functions that can be used in the lua based scripts. The data will also be collected in a CSV file, and if graphs need to show data over time, then this data will also need to be present for the scripts to access. 
The graphs will be drawn using matplotlib, so the user needs to have this installed on their machine.

Implementation Details:

In the first phase of the project there will be a script that clones specified game projects.

In the second, there will be a python script builds and compiles the projects. This script will need to build and compile the Asset Processor and the Editor, and only after the two are finished should it begin to build and compile the given levels. The script then launches a lua script that launches the levels and collects the performance data. The latest data will stay in the folders of the project until the next test, and will also be copied to the CSV file that is stored locally on the machine.This script will largely follow the structure of the script with similar functionality in ASV. 

In the last phase of the project there will be a script that loads the existing data and generates graphics to visualize the data. This script will also be able to be accessed outside of the main orchestration script. 

Implementation Plan: 
The project will be split into three phases: Developing the main orchestration script, developing script to load collected metrics, cloning game projects. 

Future Functionality: 

Some future goals for this project are finding a way to make AMPPS work with Jenkins, and another is to have the data shown over time, and specify date ranges to show to help the visualizations of patterns in the performance. A goal for further down the line is to switch the way the data is handled from a CSV file to a database since after multiple tests the amount of data will become unwieldy for a CSV file. 



