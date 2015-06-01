# Basic Web Interaction Using Node.js#

Node.js allows a user to interact with the robot using a web interface. In its current state, the node.js file included in the HROS-1 repository does not work with the index.html page (the buttons on the page call non-existent functions). 

## How it works#
![Interaction Diagram](https://lh3.googleusercontent.com/-a4wujl5-w68wocZ1kaMzKY0jnqf6-cwKpwnEt9OEeg=w720-h400-no)

The node server acts as a web server. The RESTful requests from the user's computer are interpreted by the node.js file, which then communicates to the api_wrapper.so file, which communicates with the CM730 servo controller. The api_wrapper.so file is the link between the web server and hardware controller. The html file appears to have little function because it has no method of communicating with the hardware controller.  

A couple excerpts from the node.js file are included below. The server calls getBatteryVoltLevel



    function getBatteryVoltLevel(){
    // from here, this returns a voltage, possible change to percent
    BatteryLevel = diagnostics.BatteryVoltLevelJS();
    }



    app.get('/diagnostics/battery', function (req, res){
    res.writeHeader(200, {"Content-Type": "text/html"});
    res.write("This is the battery page! Battery: " + BatteryLevel);
    res.end();
    });