2. **Workspace:** 

As the user selects his mode a file on the server automatically created having all the attributes with their default values defined in 'document.js'

           **Toolbar-top**
                           * _title_
                                  On client action is defined in 'edit-session.js'
                                  UI and server action is being handled in 'app-main.js'

                           * _Languages_ 
                                  On client action is defined in 'edit-session.js'
                                  UI and server action is being handled in 'app-main.js'
                                  Values of languages are fetched from 'modes.js'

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