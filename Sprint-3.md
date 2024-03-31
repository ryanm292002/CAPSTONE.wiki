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


# OTX Function
 Reference:
 - (OTXv2 package documentation) https://github.com/AlienVault-OTX/OTX-Python-SDK


# Google Safe browsing function 









