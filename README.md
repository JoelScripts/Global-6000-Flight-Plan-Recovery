# Global 6000 Flight Plan Recovery

A tool for creating SimBrief flight plans that can be loaded into the iniBuilds Global 6000 for Microsoft Flight Simulator 2024.

The tool creates a `.PLN` file. Load it using the simulator’s EFB Flight Planner, then import the plan into the Global 6000 using **Import from Sim EFB**.

> This project is not associated with or supported by Microsoft, iniBuilds, or SimBrief.

## Export options

### Latitude/longitude

Route points are exported with latitude and longitude coordinates.

A test route from LSZH to EGCC was recognised and imported by the simulator EFB for the Global 6000. Coordinate waypoints may appear in the aircraft’s FMS with labels such as `LL001`.

### Named waypoints

Route points are exported using their waypoint names, with the aim of retaining the names shown on charts.

This option is experimental and has not been verified. In one test, the simulator did not recognise the flight plan. Results may depend on the navigation database installed in the simulator.

## Using the tool

1. Generate a flight plan in SimBrief.
2. Enter your SimBrief Pilot ID in the tool and fetch the plan.
3. Choose an export option and save the `.PLN` file.
4. In Microsoft Flight Simulator 2024, load the file using the EFB Flight Planner.
5. In the Global 6000’s Sim EFB, import the simulator’s flight plan.

Menus may differ between simulator and aircraft versions.

## Project status and limitations

The tool:

- Generates a flight-plan file for the simulator’s EFB.
- Does not alter iniBuilds aircraft files.
- Does not directly control or program the Global 6000’s FMS.

Named waypoint recognition may depend on the simulator’s navigation database. Import behaviour may also change after simulator, aircraft, or navigation-data updates.

A separate diagnostic tool was created to compare flight plans before and after import. It has not yet been tested successfully in the simulator. The simulator does not provide a public interface for the built-in planner’s `.PLN` acceptance criteria.

The source code for this tool is not currently published in this repository. This repository contains the README and a standard GitHub issue template.

## Reporting an issue

Use the [GitHub issue tracker](https://github.com/JoelScripts/Global-6000-Flight-Plan-Recovery/issues) and choose **Bug report**.

Where possible, include:

- Utility version
- Simulator version
- Export option used
- The step where the problem occurred
- The exported `.PLN` file and any flight-plan analysis

Remove personal or confidential information from files and screenshots before uploading. Never post passwords, access keys, or other login details.

## License

MIT. See the [LICENSE](LICENSE) file for details.

© 2026 JoelScripts.
