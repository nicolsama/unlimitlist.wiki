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

* `/:nodeId`
    + `NodeShow`
    + `NodeIndex` (child nodes for `:nodeId`)

* `/:nodeId + (tagId=???)` 
    + (not sure if counts as a route, looks like a get request for tag content in the params, same components show as above)
    + `NodeShow` (filtered for tag) 
    + `NodeIndex` (child nodes for `NodeShow` filtered)


