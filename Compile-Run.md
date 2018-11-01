# Client Side
### UI
<pre><code>
# Added two buttons:
    * Compile
    * Run
# Added one dropdown box
    * Output
# Added one static box
    * Status bar
</code></pre>
### Functionalty
<pre><code>
# Ajax request function for Compile:
* function btnCompile()
          -> Send Client unique ID
          -> sendResponse()
          -> Update the status bar state back to the 'Idle' state
</code></pre>

<pre><code>
# Ajax request function for Run:
* function btnRun()
          -> Send Client unique ID
          -> sendResponse()
          -> Update the status bar state back to the 'Idle' state
</code></pre>
<pre><code>
# Function sendResponse()
          -> update the output on UI
          -> update the Status bar
</code></pre>


