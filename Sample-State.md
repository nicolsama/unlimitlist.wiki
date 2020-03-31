
```javascript
{
    entities : {
        
        nodes : {
            1: {
                id: 1,
                body: "art supplies to buy",
                authorId: 14, 
                parentNode: null
            }, 
            
            2: {
                id: 2,
                body: "pump bike tires", 
                authorId: 14,
                parentNode: null
            }, 

            6: {
                id: 1,
                body: "data sources for paper",
                authorId: 15,
                parentNode: null
            }, 


        },


        users : {
            14: {
                id: 14, 
                username: "nicolsama"
                authoredNodes: [1,2,3,4,5,]
            }, 
            15: {
                id: 15, 
                username: "keithonbomb"
                authoredNodes: [ 7,8,9,10,]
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
