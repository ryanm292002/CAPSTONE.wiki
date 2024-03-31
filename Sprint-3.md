# "Deliverable Statement" for the Sprint: A statement or two that defines the purpose of your Sprint
The most important stretch of the project as it wouldnt be smart to leave alot in the fourth sprint in case anything goes wrong. Theres a decent baseline for the front end and backend, all that needs to be done is some additions, adding a sort of rating/scale based on the results and refinement of the front end that was completed in sprint 2. 

I have a front end developed but it just needs some additions + one or two last additions to the front end and spring 4 should be okay.


# "Objectives"  A bullet list of the key objectives for the Sprint

*  2 apis are completed and have been added to the front end
*  add at least a total of 3 apis
*  Test limits a bit further
*  Start to host the tool


# Flask App Setup

References: 
- https://flask.palletsprojects.com/en/3.0.x/tutorial/factory/
- https://www.digitalocean.com/community/tutorials/how-to-create-your-first-web-application-using-flask-and-python-3
- https://medium.com/techcrush/how-to-render-html-file-in-flask-3fbfb16b47f6
- https://www.digitalocean.com/community/tutorials/how-to-make-a-web-application-using-flask-in-python-3
- **https://flask.palletsprojects.com/en/3.0.x/api/#flask.flask**
- https://flask-limiter.readthedocs.io/en/stable/ ( flask limiter package/module documentation) 

- Taking python scripts from individual apis and converting them into one file that combines the individual scripts:
  [See the apps code here](https://github.com/ryanm292002/CAPSTONE/blob/main/workingCODE/app.py)

``` 
    @app.route('/', methods=['GET', 'POST'])  #routes the below code to the index.html file, essentially how the search bar functions on the homepage
    @limiter.limit("3/minute")  # Rate limit: max 3 requests per minute 
    @app.route('/contact')    # Routes to the individual pages, there's also one for the about page
     

```

# Grabbing domain from url (get_domain_from_url):

Reference:
https://docs.python.org/3/library/urllib.parse.html


# VT Function
Reference: 
- (VT package documentation) https://github.com/dbrennand/virustotal-python

This has been setup for awhile now and overall functions well but is also the main reason for the limiting on the application. The current limits set by VT is 4 per min, 500 per day. My application has been tested to run 500 urls in one swoop via excel, it actually seems to run around 120 URLs at once using the following script.


# OTX Function
 Reference:
 - (OTXv2 package documentation) https://github.com/AlienVault-OTX/OTX-Python-SDK

- The OTX script worked well by itself from sprint 2 and was overall easy to integrate into the application. I have the OTX script tested out with the VT script and it seems to function as well counting proper counts of pulses on URLs, its limited in the sense that it too stops when the VT script hits its limit. The limit for OTX is 4000 per day which is a great starting amount for the public app ill be building. 


# Google Safe Browsing Function
Reference:
- (pysafebrowsing package documentation) https://github.com/fhightower/pysafebrowsing
- https://developers.google.com/safe-browsing/v4/usage-limits#:~:text=There%20is%20no%20cost%20for,Safe%20Browsing%20API%20community%20forum.

The Google Safe Browsing API has been simple to setup with the APIs that we already have setup in the previous sprints. Google safebrowsing pretty much detects within their own database whether URLs are malicious or not, and even warns users with the big red warning screen before users visit it. Having this API works great with the tool. Having a malicious rating from google widely affects my risk score rating on the tool.

According to official google documentation there is no limit set on the safebrowsingapi, but i've seen other numbers saying a maximum of 10 per second and even a cap at 10,000. So far google safe browsing is the most scalable option.

This was a great third api to add and focuses on a more categorical rating on the domains/URLs rather than quantities. Google has a wide stretch of data/information based on how many people use google to search the internet therefore has a decent gauge of maliciousness.










