### Printer Process

We would like to visualize the printer process and for that we need the current index of the array that they are printing. When we have the index we can accurately visualize the current state.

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

