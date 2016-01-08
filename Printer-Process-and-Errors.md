### Printer Process

We would like to visualize the printer process and for that we need the current index of the array that printer is printing. When we have the index we can accurately visualize the current state. This information is send to the webserver via bluetooth and webserver wraps it to a json file.

Process.json:

  ```json
[
	{
		"letter": "A",
		"index": 10
	}
]
   ```
After receiving this we will visualize the printing stage like below. This image is just for giving an idea. The actual representation will look more realistic.

![](http://i.imgur.com/Or7C5Yv.png) 

If the json file contains the index as 25, then it means that printing is over. As a result the visualization would be the whole letter:

![](http://i.imgur.com/tdBO2qR.jpg)

### Errors

The nxt team has analyzed the possible errors, that might occur during the printing process. There are: "Bricks availability",	"Picking up the brick",	"Brick correctly located","Brick is printed" //TODOfix sentences

 We would like to visualize these errors. The json file that would give us the errors would look as follows:

Errors.json:

  ```json
[
	{
		"Status": "ERROR",
		"Message": "Brick is not available"
	}
]
   ```
Status: error
message: brick is not available


At the example above we can understand that the printer head couldn't be alligned with the correct nipple that brick should attach.

