# Frame markers in the production line

##Try 1:

We created 8 markers and we tried 5 of them. In Vuforia, you can get at most 5 stars if the tracking can be done successfully and 0 stars if the tracking is not possible. We obtained 5 stars with only one marker and 4 stars with another one. And those two successful markers are the ones that we used different combination of lego logos. For the others which were just different color combinations we got no stars which means that they are not trackable. So as a conclusion we decided not to use color combinations as a marker.

In detail, we did the following experiments:

* Firstly, if we summarize all the features we got from the markers we created by paint, we can see the features as it follows:  

![] (http://i.imgur.com/cviC01P.png?1)  

![] (http://i.imgur.com/IO9Mf8Q.png?1)  

 The two markers above resulted in 0 features, so naturally the have a rating of 0 for augmentability.

* Black and white markers have features but still their augmentable rating is 0.  

![] (http://i.imgur.com/kZyEEFn.png?1) has the features: ![] (http://i.imgur.com/SSJ0NF1.png?1)     
![] (http://i.imgur.com/ddPSrjj.png?1) has the features: ![] (http://i.imgur.com/2vSrfFx.png?1)

* We also thought of putting a lego logo on one side for increasing the rating.
![] (http://i.imgur.com/iuNlT61.png?1) has the features: ![] (http://i.imgur.com/zoSpwMh.png?1)  

This method also did not affect the augmentability rating and it is still 0.

* After that we thought of only using the lego logo at all the grids.  

 ![] (http://i.imgur.com/UREMdBp.png?1) has the features: ![] (http://i.imgur.com/KFXauKV.png?1)  

It has augmentable rating of 5, which is perfect, but we have to consider how to vary the logos to make every marker unique. That’s why we tried a different variation like below:  

![] (http://i.imgur.com/5qQjsNn.png?1) has the features: ![] (http://i.imgur.com/kcQnQYw.png?1)  

It has augmentable rating of 4, which seems nice, but we have concerns about how to vary it and its size. If we change the orientation of the lego logos, then they could look the same from different perspectives.

* QR codes are another option to use as markers, but they do not also provide enough features to detect them.  

 ![] (http://i.imgur.com/oJHrwQn.jpg?1) has features: ![] (http://i.imgur.com/4aYym5O.png?1)  

 ![] (http://i.imgur.com/ZtBsouk.jpg?1) has features: ![] (http://i.imgur.com/PRSpYu3.png?1)  

* Also we have tried the pictures of legos:  

 ![] (http://i.imgur.com/VTNxwaz.jpg?1) has features: ![] (http://i.imgur.com/e8vYu2s.png?1)  
 ![] (http://i.imgur.com/mxcLVj4.jpg?1) has features: ![] (http://i.imgur.com/oXXz98i.png?1)  

As it can be easily seen, there are not enough features from legos also.

In conclusion we have discussed our experiments with Constantin and we came to a decision that we should use either the frame markers supported by Vuforia or the image targets which are generated from [this](http://www.brosvision.com/ar-marker-generator/) website that creates arbitrary image markers, because lego pieces does not provide enough features for tracking.


##Try 2:

We tried different markers with the tablet. We experimented the markers from different distances. The results were;
* for marker size 3x3cm ; 50cm distance
* for marker size 4x4cm ; 70cm distance
* for marker size 5x5cm ; 75cm distance and
* for marker size 6.4x6.4cm ; 95cm distance. 

We decide that 6.4x6.4cm is too big and 3x3cm is too small. 4x4cm and 5x5cm options were suitable and the most suitable one was 5x5cm. We will have our experiments with that.
The plate is of size 6.4x4.8cm.
	The marker which we will use can be seen below:  

![] (http://i.imgur.com/LGlA3bs.png?1)  


##Try 3:
We experimented several frame markers in the real lego production line and we ended up with the following;
    
* For the printer we will use a frame marker of size 6,4x6,4cm which we will locate on the top of the printer.  
![] (http://i.imgur.com/m5dlZLE.jpg?1)
* For the plates we will use frame markers of size 4,4x4,4cm which we will locate on the side of the plate.  
![](http://i.imgur.com/Ayly8oH.jpg?1)
* For the warehouse we didn’t decide since the warehouse is not ready yet.(Probably on the top as in the printer.)

As for the frame markers' material, we first printed them in hard paper, cause we thought it will be more stable during the production process but there is a problem with the light reflection so we decided to use the normal paper instead which works much better.

We ended up with the conclusion that during the production process we will have at most 3 visible frame markers at the same time.(one on the top of the printer, one on the side of the current plate and one on the warehouse.)