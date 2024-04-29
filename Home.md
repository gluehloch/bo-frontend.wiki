# Release Overview

## Build tools
* Node: v20.10.0
* npm: 10.2.3

**WARNING**: Ubuntu 18.04.06 does not support a node installation higher than v16.

## UNDER CONSTRUCTION

### Release 1.x.y (betoffice-jweb: release/?.?.?)

### Top
* TODO: Community edition (Registration, Community Groups)

#### Misc
* TODO: Session handling (timeout?)
* TODO: Seperating the app into user and admin parts?
* TODO: User statistics

#### Tipp view
* TODO: Block tipp view, if no server sync / Sync with server without a submit button(?)
* TODO: Nicer mobile view of the tipp form(?)
* TODO: Up and down button to change the tipp.(?)

## RELEASED

### Release 1.6.0 | 29.04.2024 | betoffice-jweb: Tag v1.5.0
* Migration auf 'Spring configuration with annotations'.
* REST Backend kann als Spring-Boot Applikation gestartet werden. Sollte die Round-Trip Entwicklungszeiten minimieren.

### Release 1.6.0 | 22.12.203 | betoffice-jweb: Tag v1.4.1
* CORS Problem gelöst: Alle Rest Endpunkte laufen unter der gleichen URL
* Update auf Spring 6, Hibernate 6 und Java 21

### Release 1.6.0_beta1 | 16.08.2023 | betoffice-jweb: release/1.4.1-SNAPSHOT
* Season/Group/Team management

### Release 1.5.5 | 07.01.2023 | betoffice-jweb: release/1.3.2
* Strict null checkings

### Release 1.5.4 | 31.07.2022 | betoffice-jweb: release/1.3.1
* Small improvements.

### Release 1.5.2 | 26.12.2021 | betoffice-jweb: release/1.3.1
* log4j entfernt.

### Release 1.5.2 | 30.11.2021 | betoffice-jweb: release/1.3.0
* Redirect auf Login Seite, wenn Benutzer nicht angemeldet oder mit fehlender Rolle.

### Release 1.5.1 | 15.08.2021 | betoffice-jweb: release/1.3.0
* Historische Teilnehmerlisten abfragen und anzeigen.

### Release 1.5.0 | 15.08.2021 | betoffice-jweb: release/1.3.0
* Bootstrap 5.

### Release 1.4.0 | 19.07.2021 | betoffice-jweb: release/1.3.0
* Spring Security: Adding Authorization Header.

### Release 1.3.14 | 08.03.2021 | betoffice-jweb: release/1.2.10
* Angular 11

### Release 1.3.13 | 20.12.2020 | betoffice-jweb: release/1.2.10
* Added team logos.

### Release 1.3.12 | 19.12.2020 | betoffice-jweb: release/1.2.9
* FIX #19 Incomplete tipp bug.

### Release 1.3.11 | 14.11.2020 | betoffice-hjwe: release/1.2.9
* Small improvements. Error handling. Incomplete tipp fix part 1.

### Release 1.3.10 | 11.10.2020 | betoffice-jweb: release/1.2.7
* ADDED: Round index to all round-dropdown selections.
* FIX: Reenable the smooth navbar collapsing.
* FIX: Moving from view 'update match' back to the 'matchday'.
* UPDATE: JDK 14, JUnit 5, betoffice-storage prepared for the community features. Removed
  entity relation from game to tipp and the relation from season to user.

### Release 1.3.9 | 27.07.2020 | betoffice-jweb: release/1.2.4
* FIX #15 TimeStamps with time zone problem (Backend uses timezone information. Tomcat server starts with
  time zone 'Europe/Berlin').

### Release 1.3.8 | 27.12.2019 | betoffice-jweb: release/1.2.3
* FIX: Button order: next/last after tipp submit
* FIX: Button layout for view 'update match'.
* FIX: A back button for the view 'edit match'.
* FIX: Next/Last buttons are all 'small'.
* FIX: Admin-View: New layout for the buttons.
* FIX: Issue #11 (Jump to current round on update site.)

### Release 1.3.7 | 08.10.2019 | betoffice-jweb: release/1.2.3
* FIX: Zeitdarstellung um Zeitzone ergänzt.

### Release 1.3.6 | 05.04.2019 | betoffice-jweb: release/1.2.3

* ADD: CSS Loading spinner
* ADD: Cookie information

### Release 1.3.5 | 21.02.2019 | betoffice-jweb: release/1.2.2

* UPDATE: Bootstrap 4.3.1

### Release 1.3.4 | 24.11.2018 | betoffice-jweb: release/1.2.2

* UPDATE: Angular 7
* UPDATE: Smooth animation on nav bar open.

### Release 1.3.4_beta4 | 23.09.2018 | betoffice-jweb: release/1.2.2

* UPDATE: Show warning if user want to leave the tipp view without submit on changes.

### Release 1.3.3 | 08.07.2018 | betoffice-jweb: release/1.2.2

* FIX: for showing overtime and penalty goals at the tipp form.

### Release 1.3.2 | 29.06.2018 | betoffice-jweb: release/1.2.2

* ADD: GameResult-Component for 'GameResult' logic (ko match, overtime, penalty)
* ADD: Interface for modal dialogs.
* UPDATE: Angular 6.0

### Release 1.3.1 | 07.06.2018 | betoffice-jweb: release/1.2.1

* UPDATE: Ranking view with all tipps.
* FIX: If the selected group does not hold the current match day, take the default.

### Release 1.3.0 | 12.05.2018 | betoffice-jweb: release/1.2.0

* UPDATE: Clean up of the small tipp formular.
* UPDATE: Proper viewing of KO games with overtime and penalty.

### Release 1.2.2 | 2018-04-01 | betoffice-jweb: release/1.1.2

* UPDATE: Some minor changes for the tipp formular for small devices.

### Release 1.2.1 (betoffice-jweb: release/1.1.1)

* FIX: Replaced script ref from http to https. Created some trouble to load a non https resource from a https web site.

### Release 1.2.0 (betoffice-jweb: release/1.1.1)

* ADD: Show modal dialog on server errors. Added to the administration board. Needs some fine tuning for mobile devices. Using jquery to close the dialog.
* UPDATE: Navbar auto collapse on small devices. 

### Release 1.1.2 (betoffice-jweb: release/1.1.0)

* FIX: Navbar problems after login and logout.

### Release 1.1.1 (betoffice-jweb: release/1.1.0)

* UPDATE: Again. Some minor changes for the mobile tipp form. Showing the new team shortName instead of the team name.

### Release 1.1.0 (betoffice-jweb: release/1.1.0)

* FIX: Issue #2 (Change preselection of user ranking)
* FIX: Issue #7 (Create or update team information)
* FIX: Some problems with Angular property changes after an initialized view.
* UPDATE: Some minor gui changes for the mobile tipp form.
* ADD: ADMIN. Added team view.

### Release 1.0.5 (betoffice-jweb: release/1.0.0)

* ADD: Added an affiliate link

### Release 1.0.4 (betoffice-jweb: release/1.0.0)

* UPDATE: Preselect last played round of view season.

### Release 1.0.3 (betoffice-jweb: release/1.0.0)

* UPDATE: Some small GUI improvements. Team table coloring. Smaller tables and buttons. 

### Release 1.0.2 (betoffice-jweb: release/1.0.0)

* ADD: Detail user ranking

### Release 1.0.1 (betoffice-jweb: release/1.0.0)

* FIX: Tipp form sorting problem after submit. 

### Release 1.0 (betoffice-jweb: release/1.0.0)

* Angular 2. First release after heavy migration from Angular 1.