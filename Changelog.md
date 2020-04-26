# Changelog for releases


### Changes in version 2.0.0

We introduced component separation in this version to segregate among Report, Dashboard and Tile. This is a major change from < 2.0.0 releases.

### Imports

Below is how the import statement should look like.

`<2.0.0`

    import Report from 'powerbi-report-component';

`>=2.0.0`

    import { Report, Dashboard, Tile } from 'powerbi-report-component';

version >=2.0.0 doesn't have a default export instead to have better API design and separation of concerns we have refactored it to named exports i.e, Report, Dashboard, Tile.

Refer to updated README to make required changes.
 


