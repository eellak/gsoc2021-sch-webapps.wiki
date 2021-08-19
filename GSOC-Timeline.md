
## Timeline

### Application period (March 9 – April 13)

Got acquainted with the GFOSS sch-webapps project and contacted its mentors.

Created example front-end interface: https://github.com/artemisge/sch-webapps

More work was done during the second phase due to university exams.

### Community bonding period (May 17– June 6)

Added npm packaging for various applications in [Photodentro](https://github.com/photodentro)

Researched about nodejs and collected ideas and knowledge about the project such as downloading, extracting and processing the npm form of the educational applications.


### Phase 1 (June 7 – July 16)

The front-end was implemented in this time period.

More analytically:
- "index.js" file was mainly the focus as its purpose is to make the static html functioning. It supported dynamically created application divs.
- A json file containing all the information of every application downloaded is automatically created and updates its self once an application is added or removed.

### Phase 2 (July 17 – August 23)

The back-end and the documentation were implemented in this time period.

More analytically:
- A menu (sch-webapps.js) for managing applications was implemented and by choosing an available option, it adds/removes an application, displays all applications or starts a local webserver to host the html. (Run it by using the command "npx sch-webapps" withing the file that keeps the apps)
- The developer's helper was implemented during this time.
- It reads the downloaded applications from local disk or from the merged js file (contains all application information) and displays them.
- It can change app-categories by clicking the corresponding category in side menu and redisplaying the correct applications (that belong to the category).
- Html applications can be resized from the side menu. It automatically aligns them to fit the screen.
- Launchers created to run the necessary Windows commands with a single click in the batchfile.
- Documentation fininished during the last week.

### Follow up

Make a presentation about it and maybe help with any problem arising.