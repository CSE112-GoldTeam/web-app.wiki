## Overview
```
TODO
```
## Routing Structure
```
├── app.js              - Simply requires('./routes') to know all about the routing
└── routes              - Folder containing routes
    ├── index.js        - requires all routes from the webapp and api folder
    ├── webapp          - Routes for web app
    │   ├── business    
    │   ├── checkin     
    │   ├── signature   
    │   └── auth        
    └── api             - Routes for REST API
        ├── auth        
        ├── form        
        └── appointment 
```
An example component in `routes/api` or `routes/webapp`
```
business  
├── index.js                - Routes
└── business.controller.js  - Controller for business routes
```
