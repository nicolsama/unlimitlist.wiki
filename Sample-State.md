```javascript
{
    entities: {
        
        nodes: {
            3: {
                id: 3,
                body: "art supplies to #buy",
                authorId: 14,
                parentNodes: null, 
            }, 
            
            4: {
                id: 4,
                body: "pump #bike tires", 
                authorId: 14,
                parentNodeId: null
            },

            5: {
                id: 5,
                body: "oil paints",
                authorId: 14,
                parentNodeId: 3, 
            }, 
            
            6: {
                id: 6,
                body: "gamsol",
                authorId: 14,
                parentNodeId: 3, 
            }, 

            7: {
                id: 7,
                body: "stretcher bars",
                authorId: 14,
                parentNodeId: 3, 
            }, 

            8: {
                id: 8,
                body: "cerulean tube",
                authorId: 14,
                parentNodeId: 5, 
            }, 
            
            9: {
                id: 9,
                body: "food to #buy",
                authorId: 14,
                parentNodeId: null, 
            } 

        },

        users: {
            14: {
                id: 14, 
                username: "nicolsama", 
                authoredNodes: [3, 4, 5, 6, 7, 8, 9]
            }

        tags: {
            1: {
                id: 1, 
                tag: "#buy", 
                node_ids: [ 3, 9 ] 
            },
            2: {
                id: 2, 
                tag: "#bike", 
                node_ids: [ 4 ] 
            }
        }
    },

    ui : {
        loading : true/false,
    },

    session : {
      currentUserId : 14,
    },

    errors: {
      login: [Please enter your email.]
    },
}
```