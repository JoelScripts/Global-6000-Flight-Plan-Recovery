Global 6000# Global 6000 Flight Plan Recovery

A tool to create SimBrief flight plans which can be loaded into the iniBuilds Global 6000 aircraft for Microsoft Flight Simulator 2024.

A .PLN file is produced which can then be loaded using the simulators EFB Flight Planner and subsequently imported into the aircrafts Sim EFB – to load the flight plan.

Note: This is neither associated with nor supported by Microsoft, iniBuilds or SimBrief.

Export options

Latitude/longitude

Route points are exported using latitude and longitude information.

As noted earlier, a test route (from LSZH to EGCC) was recognised and imported by the simulator EFB for the Global 6000. Waypoint labels such as LL001 may appear in the aircraft’s FMS for these types of points.

Named waypoints

Route points are exported using their names to try to retain the waypoint names defined on charts.

However, it has not been verified that this option works. For one test, the simulator did not recognise the flight plan. Performance may also depend on the navigation database installed in the simulator.

Using the tool

1. Generate a flight plan using SimBrief.

2. Export the flight plan using this tool to produce a .PLN file.

3. In Microsoft Flight Simulator 2024, load the .PLN file using the simulators EFB Flight Planner.

4. Then use the Global 6000s Sim EFB to import the simulators flight plan.

Menus may differ depending on both aircraft and simulator versions.

Project

Apart from this README and a standard template for raising issues on GitHub, the source code for this tool is not at present published in this project.

Another tool can compare flight plans prior to and following import of a plan into the sim. However, this has not yet been tested in the simulator. Furthermore, the simulator does not provide a public interface detailing the criteria used to determine whether or not to accept a .PLN file for import.

Restrictions

This tool:

– generates a flight plan file for use with the simulators EFB

– does NOT alter iniBuilds aircraft files

– does NOT interface with, or automatically programme, the Global 6000s FMS.

Recognition of named waypoints may depend on the simulators installed navigation database. As mentioned, import functionality may also change with new versions of both the simulator and aircraft plus any updated navigation databases.

Report issues

Raise an issue using the ‘Bug report’ option in this project. Provide (where possible):

– Version of this tool – Simulator version – Which export option was used – At which point the procedure had an issue – Both the exported .PLN file and flight plan analysis.

Prior to uploading any files or images, edit them to eliminate any personal or confidential information. Never post passwords, access keys or other login information.

## License

MIT. Full details are provided in the LICENSE file.

© 2026 JoelScripts.
