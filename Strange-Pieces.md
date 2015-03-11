Since this project might someday be inherited by another CSE112 class someday it'd be a good idea to list some oddities they'll be likely to find in the code and why we have them:

* **Mobile API and Web API:** Since mobile and web use different sorts of authentication (tokens vs cookies, respectively) we are separating the APIs.
* **brushscript.ttf:** We couldn't get ImageMagick to find system fonts so we just put the font in the main folder.
* **No Partials:** At the time of writing, Hogan with Express does not support partial templates (where you can include a template within another). If you really need them I would recommend switching the templating engine over to Jade

* **Inside routes/webapp/business/index.js:** Several routes that depend on passport on do not work when placed into their own respective js files.