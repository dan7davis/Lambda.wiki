# Catching edX Video Events

This page outlines our method of logging edX video interaction data in real time. 

### Approach

By default, edX logs all learner activity in the entire platform and sends it to their own database (where TU Delft receives their weekly data dumps from). The logging approach outlined here has three steps:

1. **Listen** for all XHR (XML HTTP Requests) from the current page
2. **Read** and **parse** that request
3. **Send** the original request along to its intended destination

#### 1. Listening for XHR

The following function listens for XHR and sends along the original request (Steps 1 and 3 above):

```javascript

  (function() {
      var origSend = XMLHttpRequest.prototype.send;
      XMLHttpRequest.prototype.send = function(data) {     
        origSend.call(this,data);
        };
    })();

```

#### 2. Reading and Parsing the XHR

In the above function, we don't do anything with the XHR which we listened for and heard. But we want to know what was inside of that request, so we need to parse it. To do so, fe first create a function to parse XHR with the format used by edX:

```javascript

  function splitParamString(input) {
    if(input == null){
      return {};
    }
    var params = input.split("&");
    var paramObject = {};
    params.forEach(function(element) {
      var keyValue = element.split("=");
      paramObject[keyValue[0]]=keyValue[1];
    });
    return paramObject;
  }

```
