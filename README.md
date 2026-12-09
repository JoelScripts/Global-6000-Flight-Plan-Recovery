# Global 6000 Flight Plan Recovery

A Windows app which prepares SimBrief flight plans for upload to iniBuilds’ Global 6000 in Microsoft Flight Simulator 2024. A .PLN should be produced and uploaded via the EFB Flight Planner within the simulator. The aircraft can then import from Sim EFB.

## Export options

Lat/long (coordinates)

This method exports flight plan navigation points as a series of latitude and longitude values. As previously verified in a test (LSZH-EGCC), the EFB recognised and imported this type of plan for the Global 6000.

Named points

This method exports navigation points using their name. Currently this is unproven – in a test, the simulator EFB failed to recognise this type of plan. The cause for this is as yet unknown.

Whilst using the lat/long method, the aircraft FMS may show points with codes such as LL001. With named points, the intention is that the simulator will recognise and maintain the chart-defined point names. Again, success may vary based on the simulator’s installed navigation data.

## Current status

This repository currently holds just the README and a standardised GitHub issue reporting template for this project. Source code for the app is not yet in the repository.

Another test application has also been developed to analyse the effect of importing a flight plan on the simulator’s EFB route. Pre- and post-import EFB routes can thus be analysed. However, this has not yet been trialled in a simulator. It can be useful in determining if a simulator EFB route has altered. Unfortunately, the simulator API does not provide public access to the cause for which the EFB decided not to recognise a .PLN.

## Reporting a problem

On GitHub, create a new issue of the Bug report type. Note the version of the utilty, simulator build number, export method and at which point in the process the route is having issues. Ideally, also supply the exported .PLN and analysis. Ensure that any images or documents do not contain sensitive information. Never share passwords, tokens or account information.

## Scope and limitations

The app produces a flight plan in a format suitable for import into the simulator’s EFB. It makes no changes to iniBuilds’ aircraft files and does not purportedly have direct or automatic connection with the Global 6000’s FMS. Simulator installed navigation data can also affect the simulator’s ability to recognise named navigation points.

Please note that this project is in no way associated with or backed by Microsoft, iniBuilds or SimBrief.

## License

A license has yet to be chosen for this project. Until this is done, do not presume that code can be re-used or shared.