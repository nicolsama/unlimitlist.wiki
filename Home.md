# FullStack Schema

## Name Ideas
* Unlimitlist
* Infi-note
* Fractalist
* Boundless

## MVP features
1. Users can create and edit node lists, and add child nodes lists. 
2. Users can view and edit their own node lists, as well as node lists shared by other users. 
3. Users can search for tags (or click a tag) within their node list to see a filtered outline of tags in relevant nodes. 
4. Users can toggle open and close node items to see their child nodes. 
5. (Bonus) Users can marks node items as complete, and toggle option to view completed nodes in their node lists.


## Tables

###     Users


    column name         | data type | details 
    -----------------------------------------------------------
    id                  | integer   | not null, primary key
    username            | string    | not null, indexed, unique
    email               | string    | not null, indexed, unique
    password_digest     | string    | not null
    session_token       | string    | not null, indexed, unique
    created_at          | datetime  | not null
    updated_at          | datetime  | not null

        -- index on username, unique true
        -- index on email, unique true
        -- index on session_token, unique true

###     Nodes
    column name     | data type | details 
    -----------------------------------------------------------
    id              | integer   | not null, primary key
    body            | string    | not null
    author_id       | integer   | not null, indexed, foreign key
    created_at      | datetime  | not null
    updated_at      | datetime  | not null
    parent_node_id  | integer   | indexed, foreign key
    child_node_id   | integer   | indexed, foreign key

        -- author_id references users
        -- index on author id
        -- parent_node_id references nodes (self referential)
        -- child_node_id references nodes (self referential)
    
###     Tags
    column name     | data type | details 
    -----------------------------------------------------------
    id              | integer   | not null, primary key
    tag             | string    | not null
    node_id         | integer   | not null, indexed, foreign key
    created_at      | datetime  | not null
    updated_at      | datetime  | not null

        -- node_id references nodes
        -- user_id references users
        -- index on :node_id
