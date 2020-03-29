# FullStack Schema

## MVP features: 
1. 



## Tables: 

    Users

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

    Nodes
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
    
    Tags
    column name     | data type | details 
    -----------------------------------------------------------
    id              | integer   | not null, primary key
    tag             | string    | not null
    node_id         | integer   | not null, indexed, foreign key
    user_id         | integer   | not null, indexed, foreign key
    created_at      | datetime  | not null
    updated_at      | datetime  | not null

        -- node_id references nodes
        -- user_id references users
        -- index on [:node_id, :user_id], unique: true