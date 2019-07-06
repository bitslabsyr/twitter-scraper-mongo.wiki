Installing STACK
=========

**_This documentation assumes the following:_**

* You know how to use ssh.
* Your server has [MongoDB already installed](http://docs.mongodb.org/manual/installation/).
* You understand how to edit files using vim (“vi”).
* You have rights and know how to install Python libraries.

In addition, this doc is geared towards working on a Linux system (for testing we use Ubuntu). We've tried to link to external documentation where installation diverges if you are using other systems.

## Step 1) Download STACK

First, clone this repo to your local machine:

    sudo git clone https://github.com/bitslabsyr/twitter-scraper-mongo.git

Second, make sure you have all the required packages in _requirements.txt_.

NOTE: We use python 2.7.6 for twitter-scraper-mongo.
