Welcome to the Collab_TD wiki!

http://sdl30287.labs.teradata.com:8080

1. **Home-Mode-Menu**: you have to choose a mode (language) and that will provides you a workspace for that particular selected mode. 
      * _init-app.js (home-mode-menu)_
      * _modes.js (all languages)_

2. **Workspace:** 

_**As user selects his mode a file on server automatically created having all the attributes with their default values defined in 'document.js'.**_

           **Toolbar-top**
                           * _title_
                                  On client action is defined in 'edit-session.js'
                                  UI and server action is being handled in 'app-main.js'

                           * _Languages_ 
                                  On client action is defined in 'edit-session.js'
                                  UI and server action is being handled in 'app-main.js'
                                  Values of languages is fetched from 'modes.js'

                          * _Compile-Run and Status-bar_
                                  Jquery Ajax event defined in 'init-app.js'
                                  The response is triggered back in 'app.js'
                                                                                              
                          * _ Viewing_
                                  Increases the number if a new client is added. 'editor.js' 

            **Toolbar-items**
                           - chat {chat.js}
                           - Link
                           - Download
                           - Fork


### Conclusion
             * Database: document
             * Server event handler: app-main, init-app
             * Real-time thing: edit-session