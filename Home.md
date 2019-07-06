#Twitter Scraper Mongo

The twitter-scraper-mongo scraper is a timeline scraper for Twitter handles. We are actively developing and building the twitter-scraper-mongo script. Refer to the following for our most up-to-date documentation.

##Auditing Running Collections
###Check if the twitter scraper script is running
In command, run the following line:

    ps -ef | grep python
You should see something that looks like the following:

    root      6773     1  0 Jun11 ?        00:00:00 sudo python3 main.py <scraper name>.txt
The quickest way to see if your collection has tweets is to check Mongo.
###Check MongoDB
1. Check Mongo by opening mongo in command.

    mongo admin

2. Depending upon Mongo security you may need to log in.

    db.auth('username','password')

3. Use the preferred project using and count the tweets  
 
    show dbs
    use <project of interest exactly as it is listed>
    db.TW_cand.count()

NOTE: this last line is slightly different from the STACK command which is _db.tweets.count()_
4. Take a note of the number that prints. If it is more than 0, it has collected, however this does not mean the script is currently scraping. Come back some time later that you can be assured there should be more tweets in the collection. Run through 1-3 again, and check to see if there are more tweets.
---

Distributed under the MIT License:

The MIT License (MIT)

Copyright (c) 2009-2013 University of Washington

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

