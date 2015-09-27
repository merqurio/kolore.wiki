Creating a site with Kolore it's a fast task. You can consider **Kolore** a unique Flask app, serving two websites. One is the CMS and the other one is the front website. Your work mainly will focus on modifying the existing 'app/front/` site and adding functionalities to the administration page.

In this boilerplate a functional blog is provided both in the admin and front sites. You can modify those files to create your own blog. In a near future the skeleton will include an object creation page in the admin and it's use in the front and a dynamic page manager.
 
__To initiate a project:__
- Create an account at [Google Cloud Console](https://console.developers.google.com/)
- Create a project, and save the project's ID
- Fork the repo
- Install all dependencies
- Get the fork up and running
- Test the deploy to the project you just created

__To modify the site:__

All the endpoints for the front site are at [`app/front/controller.py`](https://github.com/merqurio/kolore/blob/master/app/front/controllers.py) in the form of any [flask](http://flask.pocoo.org/) app:
```python
@front_app.route('route/')
def route():
    return render_template('front-route.html')
```

Create an endpoint for each of the pages you want to serve and return the corresponding html template with the data you want to be dinamically fullfilled.