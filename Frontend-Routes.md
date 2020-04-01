## Not Logged In 

* `/`

    + `LoginForm`
    + `Testimonial Grid`
    + `Footer`

## Logged In

* `/`

    + `Sidebar`

      + `TopLevelNodeUl`
        + `TLNodeLi`

    + `NodeIndex`

        + `NodePagination`
        + `SearchNav`
          + `ShowCompletedToggle` / `SearchBar` / `SettingsToggle`

        + `NodeIndexUl`
          + `NodeLi`

* `/:nodeId`

    + `Sidebar`
      + `TopLevelNodeUl`
        + `TLNodeLi`

    + `NodeShow`
    + `NodeIndex` (child nodes for `:nodeId`)
      + `NodeLi`

### Other

* `/:nodeId + (tagId=???)` 
    + (not a route, but noted: request for tag content in the params, same components showing as `/:nodeId`)



