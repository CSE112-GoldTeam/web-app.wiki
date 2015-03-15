## Overview
```
├── app.js              - Simply requires('./routes') to get all routes
└── routes
```
## Routing Structure
```
├── app.js              - Simply requires('./routes') to get all routes
└── routes              - Folder containing routes
    ├── index.js        - Requires all routes from the webapp and api folder
    ├── webapp          - Routes for web app
    │   ├── business    
    │   ├── checkin     
    │   ├── signature   
    │   └── auth        
    ├── webapi          - Routes for the web app API
    └── api             - Routes for REST API
        ├── auth        
        ├── form        
        └── appointment 
```
An example component in `routes/api` or `routes/webapi`
```
business  
├── index.js                - Routes
└── business.controller.js  - Controller for business routes
```
