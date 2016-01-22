### Printer Process

We would like to visualize the printer process and for that we need the current index of the array that printer is printing. When we have the index we can accurately visualize the current state. This information is send to the webserver via bluetooth and webserver wraps it to a json file.

Process.json:

```json
{
  "status": "printing",
  "letter": "A",
  "index": 10,
  "error": ""
}
```

Possible variables at the json:

```
* status: "waiting" | "printing" | "error"
* letter: "" | "<(string)uppercase letter>"
* index: -1 | <(int)index number>
* error: 0 | <(int)error code>

```

The possible error codes are explained at  [this](https://github.com/CSCWLab2015/nxt/wiki/Status-&-Error-Codes) wiki page of nxt team.

After receiving this we will visualize the printing stage like below. This image is just for giving an idea. The actual representation will look more realistic.

![](http://i.imgur.com/jbJcK3m.jpg) 

If the json file contains the index as 25, then it means that printing is over. As a result the visualization would be the whole letter:

![](http://i.imgur.com/tdBO2qR.jpg)

### Errors

The nxt team has analyzed the possible errors, that might occur during the printing process. There are 4 errors:
* There are not enough bricks
* Printer head could not take the brick
* Brick is not located correctly
* Brick is not stuck on plate

We would like to visualize these errors. We can have this information from the previous json file under error message.
