# Frame markers in the production line

##Try 1:

We created 8 markers and we tried 5 of them. You can get 5 stars at most if the tracking can be done successfully and 0 stars if the tracking is not possible. We obtained 5 stars with only 1 marker and 4 stars with another one. And those two successful markers are the ones that we used different combination of lego logos. The others which were just different color combinations we got no stars meaning that they are not trackable. So as a conclusion we decide not to use color combinations as marker.

In detail, we did the following experiments:

* Firstly, if we summarize all the features we get from the markers we created by paint, we can see the features as follows:
![] (https://drive.google.com/open?id=0B0E1whnQF33IcTh5NjZHUXVZakE)
![] (https://drive.google.com/open?id=0B0E1whnQF33IRURaeUJ0bWVVTUk)
 The two markers above resulted  in 0 features, so naturally the have a rating of 0 for augmentability.

* Black and white markers have features but still their augmentable rating is 0.
![] (https://drive.google.com/open?id=0B8oTNR0cDXtDX2g2czUzZ2E5a1k) has the features: ![] (https://drive.google.com/open?id=0B-UKl6-n2t-eb0RMbmdMSHZLdjA)     
![] (https://drive.google.com/open?id=0B8oTNR0cDXtDREttakVZUWszTW8) has the features: ![] (https://drive.google.com/open?id=0B-UKl6-n2t-eSFBhT2M1dUpHQkE)

* We also thought of putting a lego logo on one side for increasing the rating.
![] (https://drive.google.com/open?id=0B0E1whnQF33IbllRTGhiY2Y1Wk0) has the features: ![] (https://drive.google.com/open?id=0B-UKl6-n2t-eUzRqUnI3Q0dUaEU)
This method also did not affect the augmentability rating and it is still 0.

* After that we thought of only using the lego logo at all the grids.
 ![] (https://drive.google.com/open?id=0B0E1whnQF33IZ0VjUFpmcVA0WWs) has the features: ![] (https://drive.google.com/open?id=0B-UKl6-n2t-eTVMzckdsS0ExMEk)
It has augmentable rating of 5, which is perfect, but we have to consider how to vary the logos to make every marker unique. That’s why we tried a different variation like below:
![] (https://drive.google.com/open?id=0B0E1whnQF33IZ0VjUFpmcVA0WWs) has the features: ![] (https://drive.google.com/open?id=0B-UKl6-n2t-eeXdEUm01YUZsdWc)

It has augmentable rating of 4, which seems nice, but we have concerns about how to vary it and its size. If we change the orientation of the lego logos, then they could look the same from different perspectives.

* QR codes are another option to use as markers, but they do not also provide enough features to detect them.
 ![] (https://drive.google.com/open?id=0B0E1whnQF33IQlg1NG02TVIzMEk) has features: ![] (https://drive.google.com/open?id=0B-UKl6-n2t-eV3liSWNRN1laRTA)

 ![] (https://drive.google.com/open?id=0B0E1whnQF33IY2xkZm5yZVZsTjA) has features: ![] (https://drive.google.com/open?id=0B-UKl6-n2t-eUUw0MWpJc2JoaUE)

* Also we have tried the pictures of legos:
 ![] (https://drive.google.com/open?id=0B0E1whnQF33IWU92cHVmbUlxMnM) has features: ![] (https://drive.google.com/open?id=0B-UKl6-n2t-ebzZKbEZoZ1dQWG8) 
 ![] (https://drive.google.com/open?id=0B8oTNR0cDXtDbWRKcWlJQndibkU) has features: ![] (https://drive.google.com/open?id=0B-UKl6-n2t-eTUI3eTZPWjBRbWc)
As it can be easily seen, there are not enough features from legos also.

In conclusion we have discussed our experiments with Constantin and we have come to a decision that we should use either the frame markers supported by Vuforia or the image targets which are generated from `this` website, because lego pieces does not provide enough features for tracking.

After what we discussed today, we decided to use frame markers that vuforia supports as well as image marker that we get from web site that creates arbitrary image markers. We would like to try how that works with tablet with different scales to see which one works best. 

##Try 2:
Try different markers with the tablet. We experimented with markers from different distances. The results were;
for 3 x 3 ; 50cm 
for 4 x 4 ; 70cm
for 5 x 5 ; 75cm and
for 6.4 x 6.4 ; 95cm. 
	We decide that 6.4 is too big and 3.3 is too small. 4 x 4 and 5 x 5 options were suitable and the most suitable one was 5 x 5. We will have our experiments with that.
The plate is of size 6.4 x 4.8.
	The marker can be seen below:


##Try 3:
We experimented several frame markers in the real lego production line and we ended up with the following;
    
* For the printer we will use a frame marker of size 6,4x6,4cm which we will locate on the top of the printer. ![] (http://i.imgur.com/ZoZl8EV.jpg?1)
* For the plates we will use frame markers of size 4,4x4,4cm which we will locate on the side of the plate. ![](http://i.imgur.com/j8v158S.jpg)
* For the warehouse we didn’t decide since the warehouse is not ready yet.(Probably on the top as in the printer.)

As for the frame markers' material, we first printed them in hard paper, cause we thought it will be more stable during the production process but there is a problem with the light reflection so we decided to use the normal paper instead which works much better.

We ended up with the conclusion that during the production process we will have at most 3 visible frame markers at the same time.(one on the top of the printer, one on the side of the current plate and one on the warehouse.)