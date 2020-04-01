## Not Logged In 

* `/`
    + `LoginForm`
    + `Testimonial Grid`
    + `Footer`

## Logged In

* `/`
    + `Sidebar`
      + `TopLevelNodeUl`
    + `NodeIndex`
      + `SearchNav`
        + `NodePagination`
        + `ShowCompletedToggle` / `SearchBar` / `SettingsToggle`
        + `NodeIndexUl`
          + `NodeListItem`

* `/:nodeId`
    + `NodeShow`
    + `NodeIndex` (child nodes for `:nodeId`)
      + `NodeListItem`

### Other

* `/:nodeId + (tagId=???)` 
    + (not a route, but noted: request for tag content in the params, same components showing as `/:nodeId`)
    + `NodeShow` (filtered) 
    + `NodeIndex` (child nodes for `nodeId` filtered)


