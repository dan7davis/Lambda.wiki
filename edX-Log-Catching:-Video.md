# Catching edX Video Events

This page outlines our method of logging edX video interaction data in real time. 

### Approach

By default, edX logs all learner activity in the entire platform and sends it to their own database (where TU Delft receives their weekly data dumps from). The logging approach outlined here has three steps:

1. Listen for all XHR (XML HTTP Requests) from the current page
2. Read and parse that request
3. Send the original request along to its intended destination

#### Listening for XHR

The following function listens for XHR and sends along the original request (Steps 1 and 3 above):

```javascript

  (function() {
      var origSend = XMLHttpRequest.prototype.send;
      XMLHttpRequest.prototype.send = function(data) {     
        origSend.call(this,data);
        };
    })();

```

