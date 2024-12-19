# Figma
* Wireframe drafts: [link](https://www.figma.com/design/TZ4qU0PNmMv3T6EpesSrL9/Untitled?node-id=0-1&t=YDWa9ESpm9XSREbE-1)
* Mockup: [link](https://www.figma.com/design/TZ4qU0PNmMv3T6EpesSrL9/Voyageur?node-id=79-2&m=dev)

# Links for Stand-up meetings and retrospectives

**Links for meetings and team retrospectives**
* Link to Stand-up meeting sheet: [link](https://docs.google.com/spreadsheets/d/1Z_1zkbmxl5ORhbqyKV48oZZLaYofHcVD0Jq6DxlAu30/edit?usp=sharing)
* Link to Team Retrospectives sheet: [link](https://docs.google.com/spreadsheets/d/1t7chCCHs88_c2HT3fEIbrnh-LVP8rRUc6GZB9ZF4_bY/edit?usp=sharing)

**Links to Individual Retrospectives**
* Bogdan Cirje: [link](https://docs.google.com/spreadsheets/d/1xppRXqZJmAWJTVky5uyObIXS-BkCytON/edit?usp=share_link&ouid=111071015726744335984&rtpof=true&sd=true)
* Mircea Gavrizi: [link](https://docs.google.com/spreadsheets/d/13lV92cUnR_7w_hPBtY-Q3xe0fONEgIXZltpAQfjfe2c/edit?usp=sharing)
* Andreea Ghinescu: [link](https://docs.google.com/spreadsheets/d/12cd7pyhXmLesUoI-LBA8eXu3dDoXhTOy/edit?usp=sharing&ouid=112475525794555409153&rtpof=true&sd=true)
* Mihai Indreias: [link](https://docs.google.com/spreadsheets/d/1BqRZxUeSD_1K4AYQ3g6_8T4pQoZIGFij/edit?gid=1762136904#gid=1762136904)
* Ioana Jianu: [link](https://docs.google.com/spreadsheets/d/1KE5qtsojhhbOe-MWNsaGny5QtwLSHM2sk3CvsKUcYfQ/edit?gid=1314718216#gid=1314718216)
* Eleonora Kazda: [link](https://docs.google.com/spreadsheets/d/12B6z7p7I6kSsEHS3JZ_wXNpeB9JAGsKuTtDUk-G5gVU/edit?usp=drive_link)
* Andrei Pana: [link](https://docs.google.com/spreadsheets/d/1rlpm1wF5ValT1jtyoXD3irvR9wqfHt9d/edit?usp=sharing&ouid=112475525794555409153&rtpof=true&sd=true)

# Product Owners and Scrum Masters
**1st Sprint**
* PO - `Ioana Jianu`
* SM - `Mircea Gavrizi`

**2nd Sprint**
* PO - `Mihai Indreias`
* SM - `Andreea Ghinescu`

**3rd Sprint**
* PO - `Andrei Pana`
* SM - `Eleonora Kazda`

**4th Sprint**
* PO - `Bogdan Cirje`
* SM - `Ioana Jianu`

**5th Sprint**
* PO - `Mircea Gavrizi`
* SM - `Mihai Indreias`

**6th Sprint**
* PO - `Andreea Ghinescu`
* SM - `Andrei Pana`

**7th Sprint**
* PO - `Eleonora Kazda`
* SM - `Bogdan Cirje`

**8th Sprint**
* PO - `Ioana Jianu`
* SM - `Mircea Gavrizi`

**9th Sprint**
* PO - `Mihai Indreias`
* SM - `Andreea Ghinescu`

**10th Sprint**
* PO - `Andrei Pana`
* SM - `Eleonora Kazda`

# Architecture Diagram
<img width="1228" alt="architecture_diagram" src="https://github.com/user-attachments/assets/e5683a32-8673-4282-bebb-91d9a16e1784" />


Also found in the [resources](https://github.com/swent-t16/Voyageur/blob/main/resources/architecture_diagram.png) folder in our project

# APK and release

The apk and release for the M1 can be found [here](https://github.com/swent-t16/Voyageur/releases/tag/M1-Release)

The apk and release for the M2 can be found [here](https://github.com/swent-t16/Voyageur/releases/tag/M2-RELEASE)

The apk and release for the M3 can be found [here](https://github.com/swent-t16/Voyageur/releases/tag/M3Release)


# Informal functionalities doc
This is a way to keep track of any ideas for functionalities in a readable centralized place: [link](https://docs.google.com/document/d/1vlmdVZyAsqgVJzNPp9dbrPp1BeGaCN23IWkVhl5zbT0/edit?tab=t.0)

# 10.11.2024: Meeting - Limited Access to Gallery

This meeting took place in order to establish the behaviour of our app when the user grants limited access only to the gallery (this is both available for the AddTripScreen and EditProfileScreen). The Android Default picker (when the user chooses Limited Access) allows the user to select only some photos, but when pressing "Allow", the gallery photo picker is still opened (it displays the full gallery, even though our app doesn't have access to it), since we are using the android default photo picker.
 

# 02.10.2024: First meeting - Decisions

**Collaboration**
* join the discord server
* weekly online Stand-Up meetings on Monday and Wednesday in the evenings (exact time TBD in that day depending on everyone's schedule) 
* creation of the WhatsApp group of the team
* SM and PO will be changed in a circular order in each sprint

**Code review process** - everyone will assign one teammate to review with the following priorities
1. Assign the person with the most context on that portion of the code
2. Otherwise, we will respect a circular order, i.e. every time A assigns B, B assigns C ... H assigns A
3. Complex mergers or potential conflicts will be discussed during dedicated small meetings

**Branch naming conventions** - `feat/feature-name`, `fix/bug-description`, `refactor/refactor-description`

**Other**
* Each member should work around 17h per week on the project - use the time budget example in the project's README for an indicative schedule 


