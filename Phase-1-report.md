## That is the phase 1 of the Big data project
<hr>

<br><br>
# Massive open online course (MOOC) web application
***
# Project of the Principle of Big Data
***
## Report Content
1. Project Describtion
1. Objectives
1. Approaches/Methods
1. Related work and reference
<br><br>

### Project Description

<br>
* Develop a system to store, analyze, and visualize Twitter’s tweets
<br>

### Objectives
<br>
* Collect Tweets using Twitter’s Streaming APIs (e.g., 100K Tweets)
https://dev.twitter.com/docs/streaming-apis
Search online for documentation; feel free to use any online code
* Extract all the hashtags and URLs in the tweets
* Run the WordCount example in Apache Hadoop and Apache Spark on the extracted hashtags/URLs and collect the output and log files from Hadoop. Add a README file.
<br><br>

### Approaches/Methods
* Get the api keys
![](https://github.com/a190884810/CS5540/blob/master/image_1/1.png?raw=true)
<br>

* Collect those tweet with the api 
![](https://github.com/a190884810/CS5540/blob/master/image_1/2.png?raw=true)
<br>

* Store the data and input them into the hdfs
https://github.com/a190884810/CS5540/blob/master/image_1/4.png?raw=true
<br>

* Make directory in local: hadoop fs - mkdir pbproject/input

* Move content record from local to HDFS: hadoop fs - copyFromLocal FileOutput.txt pbproject/input

* To list the records under a registry: hadoop fs - ls pbproject/input

* Directory in HDFS

![](https://github.com/a190884810/CS5540/blob/master/image_1/5.png?raw=true)
![](https://github.com/a190884810/CS5540/blob/master/image_1/6.png?raw=true)
<br>

* Run a Word Count program in Apache Hadoop on the text file and store the output and log files locally.
![](https://github.com/a190884810/CS5540/blob/master/image_1/7.png?raw=true)
<br>

* Output in Hadoop Browser
![](https://github.com/a190884810/CS5540/blob/master/image_1/9.png?raw=true)
<br>

* Then, after running the word count example on Hadoop, now it’s time to run the same word count example using Apache Spark.
* The output obtained from the word count running on Apache Hadoop is almost similar to the output obtained from Apache Spark except the minor differences.
![](https://github.com/a190884810/CS5540/blob/master/image_1/10.png?raw=true)

* Sample Word Count Output
![](https://github.com/a190884810/CS5540/blob/master/image_1/11.png?raw=true)
<br><br>


### Related work and Reference:
Github link： https://github.com/a190884810/CS5540
* http://adilmoujahid.com/posts/2014/07/twitter-analytics/
* https://github.com/heerme/twitter-topics/blob/master/extract-json-to-text-stream.py
* https://www.youtube.com/watch?v=YZnNb0BTrS4&list=PLJNKKS4iwuamrvNVahopRzi urK7XNCc5B&index=3