# Nuggets Finder, v1.0.3 alpha

The extension is delivered as-is and The extension is published under GNU LGPL v3 open source license.

## What this extension contains?
A jar file allowing to identify potential nuggets in analysis results

## In what situation should you install this extension?
Whenever you're looking to highlight the system level capabilities of the platform

## How to
Nuggets Finder's aim is to help identify sequences of calls with interesting findings, links in loops and complexity

**Instructions:**
- Enter connection information
- Define starting points (Typically transactions end-points: tables, REST calls, Queue calls, etc. Entry-points can be used too but search direction need to be reversed in that case)
- Run. Options include metrics to be considered (by health factor), max depth and search direction

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nuggets-finder/master/Screenshots/Running.PNG)

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nuggets-finder/master/Screenshots/Results%20-%20NF.PNG)

Double-click on an element to see the details

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nuggets-finder/master/Screenshots/Details.PNG)

**Additional Features:**
- Filter view with Viewing Options. Easily identify the most relevant nugget by filtering on number of distinct languages, links in loop, chain's length, distinct violations and rules' weights and criticality

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nuggets-finder/master/Screenshots/Filters.PNG)

_Note: Filters can hide all elements (bottom right would display "Showing 0 out of x"). In that case, lower filters to see results (Languages -> 1, Links in Loop -> 0 and Distinct Violations -> 1 should do the trick)_

- Export to Enlighten. Creates an Enlighten view with the transaction snippet and the objects' details

![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.nuggets-finder/master/Screenshots/Results%20-%20Enlighten.png)

## CAST AIP compatibility

### This extension is compatible with:
Any version of CAST

### Supported DBMS servers
Only on CSS 

### Java Version
Java 8 or superior

## Bug Fix List
1.0.3
Bug fix: downward search direction was not working
Added message box when filters are hiding all results

## Download and installation instructions

Please see:  [Extension Link Installation](http://doc.castsoftware.com/display/DOCEXT/Extension+download+and+installation)
