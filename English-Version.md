# What is Easy3DScore app?

Easy3DScore is a scoring app for 3D archery, field archery and target archery.

App includes built-in 3D archery scoring systems ( IFAA, IBO, ASA ) and scoring systems for WA, FITA and NFAA target faces.
Built-in scoring systems can be modified to fit your needs. New scoring systems can be easily added. You can share scoring systems, and import scoring systems shared by others.

Archery events can be saved to event history for later review/analysis. The app provides detailed statistics for every archer. Statistics are available by scoring zone, target, and target distance. Statistics for target distance require use of a course with target distance information included. Event summary can be shared as PDF file which are can be displayed on most devices, or you can share full event results for import into the app.

You can create courses for use with 3D archery in the app. Course data includes course name, address and target information (description, distance, notes). Target info is displayed when scoring a target. You can easily share courses with other archers, and import courses shared by others. 

App supports backup of all app data and settings to a file. Backup files can be restored on current or new device.

App runs on iOS and iPadOS devices with OS 15.5 or higher, but is optimized for use on iPhones.

No internet connection is needed. FAQs are built-into the app.


## Link to App Store
[Easy3DScore in App Store](https://apps.apple.com/de/app/easy3dscore/id6444725362?l=en)

# Frequently Asked Questions (FAQs)

A guide to using the app structured as questions and answers. 
Check it out to understand features of the app. FAQs are also built-into the app.

Click here for [Frequently Asked Questions](https://github.com/dsasp/Easy3DScoreSupport/wiki/FAQ-english).

# Outlook

I am continually improving Easy3DScore on a best-can-do basis. 
App development and support is taking place in my spare time, i.e. 
responses or bug fixes may take some time.

Thank you for your patience

# Privacy Information

All data is stored locally on the device. User can delete data at any time. Removing the app does erase all user data.
There is no automated transfer of data to other devices, but user can manually transfer selected data to
other devices, or import data into the app. App does not require internet access *).

*) App can be used offline w/o any restrictions. Using in-app-purchases, in-app-rating or check for updates requires internet access. 

# Reporting Issues
<p>
In case app does not work as expected there are 2 options to report an issue.
</p>
<p>
<ul>
<li>Use the contact E-Mail available from the app 'About' screen, or</li>
<li>Open an issue in this GitHub repository (if you know how to use GitHub)</li>
</ul>
</p>
Please put the following information into the email / issue:
<ul>
<li>Description of issue along w/ a description of the scenario (flow of actions) causing the issue.</li>
<li>App version (see About screen)</li>
<li>iOS/iPadOS version (Settings -> General -> About -> iOS version)</li>
</ul>

# Change History

- v1.0.0 initial version, published in App Store on 2022/12/17
- v1.0.1 bug fixes
- v1.0.2 bug fixes
- v1.0.3 
   - event history added
   - WA/FITA scoring systems added
   - bug fixes
- v1.0.4
  - User interface for target navigation improved
  - Issue on devices running iOS 15 fixed (target score selection do not work).
- v1.1.0
  - Extended Settings  
  - New setting 'Accelerate Scoring', optimize scoring for scoring systems with more than one arrow per end 
  - improved score checks, minor user interface updates
- v1.1.1
  - Added means to share event summary from event history 
- v1.1.2
  - New setting to enable automatic move to next target when scoring is completed.
- v1.1.3
  - New setting to enable voice announcement of scores.
- v1.1.4
  - Event statistics now showing max achievable score and percentage achieved by archer. 
  - Issue in exported/shared event reports (some data was missing) fixed. 
  - Minor updates to improve usability and updates to built-in help.
- v1.1.5
  - NFAA 5-spot and single-spot scoring systems added. Template scoring systems removed. 
  - Improved score selection if many scoring zones / many arrows per end. Less scrolling required.
- v1.2.0
  - Bug fixes
  - Support reordering of courses
  - Internal optimizations
- v1.2.1
  - Bug fixes
- v1.3.0
  - Support to Capture/view course target information and course address. Share/import courses.
- v1.3.1 
  - improved event history/details view
  - minor improvements in help info, localization issues fixed
- v1.3.2
  - improved event statistics, stats for targets added
  - minor adaptations of user interface, issues fixed
- v1.3.3
  - fix bug in english translation of shared event result (pdf)
  - enhance target information, new text field to add notes for target
- v1.3.4
  - autosave event state, support restore/resume event if app was terminated by iOS
- v1.3.5
  - improved event stats, distance-based stats added 
- v1.3.6
  - minor user interface improvements, built-in FAQs updated
- v1.4.0
  - improved target stats, added scores for individual arrows per target
- v1.5.0
  - in-app-purchases for donation to support development, app remains free w/o functional restrictions
- v1.5.1 
  - event history improvements. Include scoring system and archer scores in overview, search function added.
  - bug in exported/shared event records (if more than 30 targets) fixes
- v1.5.2
  - support for update of event history records (change name of a saved record, change name of archers and bow information in record). 
  - display event duration
- v1.6.0
  - support scoring systems with negative arrow scores
- v1.7.0
  - support sharing/import of scoring systems
  - support sharing/import of multiple courses (previous version support single course only) 
  - bug fixes and minor modification of user interface
- v1.7.1
  - improved sharing of records from event history
  - support for importing event records
  - improved course editing
  - bug fixes and minor modification of user interface
- v1.8.0
  - support for sharing of full event results (previous version support sharing of PDF summary only).
  - support for importing event result records
  - support deletion of targets from any position in course (previous versions support removal of last target only).
  - support rearranging targets in course
  - improved editing of scoring systems
  - user interface improvements and bug fixes
- v1.8.1
  - introduces app manager
    - create backup of app data and settings in a file
    - restore app data and settings from a backup file
    - reset settings (retaining app data)
    - restore built-in scoring systems
  - new event settings
    - show target distance on scoring screen
    - show archer totals on scoring screen
  - fix issue in PDF event summary reports
- v1.8.2
  - support change of settings during event
  - fix crash when running app on MacOS (systems w/ Apple Silicon CPU only)
- v1.9.0
  - improve bow information, support adding multiple bows, w/ more detailed bow info, per archer
  - fix crash when selecting a country while editing a course (does not happen on all devices).
- v1.9.1
  - improve archer statistics for target zones. Stats now showing hits in a zone per arrow.
- v1.9.2
  - user interface improvements (country selection for course, multiline target notes, event exit dialog) 
- v1.9.3
  - support special scoring
- v1.9.4
  - internal improvements, FAQs improved
- v1.9.5
  - fix voice announcement for special scores
  - support negative special scores
- v1.9.6
  - improve event statistics layout
  - fix issue in pdf report when using special scoring
- v1.9.7
  - always save event on exit
- v2.0.0
  - Easy3DScore free version now has limitations. Easy3DScore Pro offers full functionality and is available as in-app purchase.
  - Support for export of archer scores as comma-separated values (CSV) - Easy3DScore Pro only
  - bug fixes and minor updates of user interface
- v2.1.0
  - Better support for target archery. Support custom target faces.
  - New built-in scoring systems
  - Restore missing built-in scoring systems (retain existing scoring systems)
- v2.1.1
  - Fix round statistics issue. Statistics for rounds using custom scoring system (multiple arrows and specific arrow scores only) may show incorrect value for max achievable points in round.
- v2.2.0
  - Adaptations for iOS 26 (Liquid Glass design) and minor optimizations
- v2.3.0
  - New NFAS scoring systems added 
  - Rotate archers, automatically change order of archers when switching target.
- v2.3.4
  - Fix intermittent issue with voice announcement (stops working after interruption like incoming call) 
  - Add button to check for updates to About screen