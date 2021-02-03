[Home](Home)

The starter plugin contains a sample custom tile. [Explore the code here](https://github.com/DiscipleTools/disciple-tools-plugin-starter-template/tree/master/tile).

The heart of creating a tile is in these actions.
```
add_filter( 'dt_details_additional_tiles', [ $this, "dt_details_additional_tiles" ], 10, 2 );
add_filter( "dt_custom_fields_settings", [ $this, "dt_custom_fields" ], 1, 2 );
add_action( "dt_details_additional_section", [ $this, "dt_add_section" ], 30, 2 );
```

[View the extensive documentation for these concepts in the Disciple.Tools developer documentation section.](https://github.com/DiscipleTools/Documentation/blob/master/Theme-Core/field-and-tiles.md)