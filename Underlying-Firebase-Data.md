I have included a couple of screenshots of the Firebase database which this application retrieves data from.

I have used Firebase similar to a relational database in this case.  Each wildflower record has a number of related wildflowerImage records and they are joined on a field.

The join looks like the following:
       
    wildflower.scientifcName = wildflowerImage.flower_name

*** 

# Wildflower

![firebase_wildflower](https://i.imgur.com/2AtqKAD.png)

***

# Wildflower Image

![firebase_wildflowerImage](https://i.imgur.com/mQNIExM.png)

***