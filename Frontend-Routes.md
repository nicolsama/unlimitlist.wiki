### Not logged in: 

* `/`
    + `LoginForm`
    + `Testimonial Grid`
    + `Footer`

### Logged in: 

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

* `/:nodeId + (tagId=???)` 
    + (not a route but noted: request for tag content in the params, same components show as above)
    + `NodeShow` (filtered) 
    + `NodeIndex` (child nodes for `nodeId` filtered)


