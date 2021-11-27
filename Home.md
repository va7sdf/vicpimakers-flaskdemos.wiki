# Flask on Raspberry Pi

## Introduction
* **What is Flask?**
	* [Flask](https://flask.palletsprojects.com/en/2.0.x/) is a [microframework](https://en.wikipedia.org/wiki/Microframework) for web development with Python.
	* 'micro' means that Flask is relatively simple, yet can be extended using other modules, such as:
		* [Flask-SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/) for database connections and interactions.
		* [WTForms](https://wtforms.readthedocs.io/) for easily integrating forms with robust validation.
		* [Flask-Login](https://flask-login.readthedocs.io/) for authentication and access control.
	* Flask isn't opinionated, leaving decisions to the developer.
	* Flask is quite configurable, but the defaults tend to be sensible - especially for simple apps.
	* Flask has few conventions.  One that is required here is the location of the template (and static) files - these are typically located in the application's source tree.  For example:

			.
			├── app.py
			├── templates
			|	└── *.html
			└── static
				├── *.css
				└── *.jpg|*.png 

	  As the complexity of a project grows, so might the directory structure.  There are other possible layouts but most have the `template` and `static` directories in the root. 

* **Why Flask on the Raspberry Pi?**

	* Flask is a fast and easy-to-learn way to host simple web sites and scales well to larger.
	* Flask can be used to provide [RESTful API](https://en.wikipedia.org/wiki/Representational_state_transfer) endpoints and handle the requests.  This is useful for Mobile apps or sites that rely on [AJAX](https://en.wikipedia.org/wiki/Ajax_(programming).
	* Python and Raspberry Pi go hand-in-hand.


* **What is my background with Flask?**

	* I still consider myself a newbie with Flask and competent with Python.
	* I mainly develop with Flask at work.
	* I have no experience with Django or other Python frameworks.


* **What is covered here?**
    * Flask and environment setup.
    * The following demos:
    	* A typical "Hello World!" app to understand the basics.
		* A simple website (page) to integrate jinja2 templates.
		* A pseudo-RESTful app.
		* A slightly more complex website that implements forms with WTForms.

      An attempt will be made to demonstrate how these apps can be transformed for real world application, where possible.


* **What's not covered here?**

	* [jinja2](https://jinja2docs.readthedocs.io/) templates and debugging <sup>*</sup>
	* Database interaction <sup>*</sup>
	* Static files (CSS, JavaScript, images, etc...) <sup>*</sup>
	* Sessions
	* Deploying to a [WSGI](https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface) compliant web server 
	* Security
	* IPv6 (though Flask supports it)

    <sup>*</sup> These topics were covered in detail by Greg Horie's excellent presentation last June.  (A PDF of Greg's presentation can be found here: https://vicpimakers.ca/wp-content/uploads/2020/06/Flask_for_Newbies.pdf.)


* **How can I play along?**

	* Visit http://the-demo.website:5000/ when Flask is serving the app.
	* Download the source code and experiment with it after the presentation.  (This presentation is a demonstration of Flask and you're not expected to follow along.)
	* Please ask questions!


* **Any final words?**

	* The demonstrations are hosted on a virtual machine running [Debian "buster" 10.11](https://www.debian.org/releases/buster/).
	* No JavaScript will be hurt when running these apps.

 
## Requirements

* Python 3.x with PIP and virtual environment modules

	* Verify python3, and required modules are installed

			dpkg-query -W python3 python3-pip python3-venv | column -t

	* Install any missing packages

			sudo apt install python3 python3-pip python3-venv

* Git [OPTIONAL]

	* Verify git is installed

			dpkg-query -W git

	* Install git if missing

			sudo apt install git

## Download Examples

* Git clone:

	This will clone a copy to `vicpimakers-flaskdemos`

		git clone https://github.com/va7sdf/vicpimakers-flaskdemos.git

* Zip file:

	Download the file:

		wget https://github.com/va7sdf/vicpimakers-flaskdemos/archive/refs/heads/master.zip

	Extract the file and rename the directory to `vicpimakers-flaskdemos`
		
		unzip master.zip; mv vicpimakers-flaskdemos-master vicpimakers-flaskdemos

## Setup the Environment

1. Change current directory to `vicpimakers-flaskdemos`

		cd vicpimakers-flaskdemos

1. Which python3 is being used?

		which python3

1. Which Python modules are available?

		python3 -m pip list

1. Create a Python virtual environment

		python3 -m venv venv

   Note: There are other similar modules to create virtual environments.  This method is the one I'm most familiar with and is mentioned in the Python documentation on ("Virtual Environments and Packages"](https://docs.python.org/3/tutorial/venv.html) page.

1. Initialize the virutal environment

		source venv/bin/activate

1. Now, which python3 is being used?

		which python3

1. Now, which Python modules are available?

		python3 -m pip list

1. Install Flask module and its dependencies, and WTForms library

		python3 -m pip install Flask Flask-WTF

   Note: Most deployments of virtual environments rely on a _requirements.txt_ file, specific to the app, that contains a list of modules to install via PIP.  Since these demos are relatively small and don't rely on too many modules, the modules used here are specified on the command line.

1. Verify Flask and others were installed

		python3 -m pip list

## Demo One : "Hello World!"

This demonstration is your typical "Hello World!" implementation.

1. Change current directory to `1-hello-world`

		cd 1-hello-world

1. Start the app

		python3 app.py

	-- or --

		flask run [--host="::"]

1. Visit http://localhost:5000/ to view the page

1. Stop the app

		CTRL-C

### Demo One : Code

**app.py**
```python
# import required modules
from flask import Flask

# instantiate flask object
app = Flask(__name__)

# register a URL with a function
@app.route("/")         # route decorator
def hello():            # view function
    message = "<p>Hello World!</p>"
    return message      # return message to browser

if __name__ == "__main__":

    # run the app [do not use run() in a porduction setting]
    app.run(host='::')  # host='::' for IPv6 and IPv4 support
```

## Demo Two : Simple Web Page

This page will display some information about a fictitious house, with a pond and three monitored doors.  (The values displayed are randomized.)  This is to demonstrate the ability to leverage Python on the server side and then Flask to display the results.  In the real world, the randomization would be replaced by code to connect to a thermometer and the door sensors.

1. Change current directory to `2-simple-webpage`

		cd 1-hello-world

1. Start the app

		python3 app.py

1. Visit http://localhost:5000/ to view the page

1. Stop the app

		CTRL-C

### Demo Two : Code

**app.py**
```python
import random
from flask import Flask, render_template

app = Flask(__name__)

def door_status():
    """
    Return a random door status
    """
    return random.choice(['open','closed'])

def pond_temp():
    """
    Return a random water temperature in Fahrenheit between 35 °F
    and 85 °F (the survivable range for koi fish) and its equivalent
    in celsius
    """
    temp_f = round(random.uniform(35,85),1)
    temp_c = round((temp_f - 32) / 1.8, 1)
    return (temp_f, temp_c)

@app.route("/")
def house_info():
    # render the template and with the optional
    # context (variable, value pair(s))
    return render_template('house_info.html',
                           front_door = door_status(),
                           back_door = door_status(),
                           garage_door = door_status(),
                           pond_temp = pond_temp())

if __name__ == "__main__":
    app.run(host='::')
```

**templates/house_info.html**
```html
<!DOCTYPE html>
<html>
<body>

<h1>House Information</h1>

<p>Front door: {{ front_door }}</p>
<p>Back door: {{ back_door }}</p>
<p>Garage door: {{ garage_door }}</p>

<p>Pond temperature: {{ pond_temp[0] }}°F ({{ pond_temp[1] }}°C)</p>

</body>
</html>
```

## Demo Three : Simple (REST) API

[REpresentational State Transfer](https://en.wikipedia.org/wiki/Representational_state_transfer) (REST) is an architectural style for communicating between systems on the web.  The common HTTP methods for communication are:

* GET - to fetch data
* POST - to add new data
* PUT - to update existing data
* DELETE - to delete existing data

This hackish example demonstrates a partial implementation of REST API (without any authorization or authentication).  It serves to demonstrate that you can retrieve (GET) data in [JSON](https://en.wikipedia.org/wiki/JSON) format and send JSON data (POST).  These actions can be made by any client that understands how to communicate with REST API.  [cURL](https://en.wikipedia.org/wiki/CURL) will be the client for this example.

The [Flask-RESTful](https://flask-restful.readthedocs.io/) module could have been used here but it adds a layer of abstraction, hiding the details and increaing the complexity.  Authorization or authentication is also beyond the scope of this demonstration.

For example, you could design a mobile app that communicates via REST API to display the temperature of a pond or send a minimum and maximum temperature.  The values sent to the server could be used by some code that acts on those values.

1. Change current directory to `3-simple-api`

		cd 3-simple-api

1. Start the app

		python3 app.py

1. Retrieve a resource (GET)

		curl http://localhost:5000/pond-temp

1. Create a resource (POST)

		cURL syntax: curl -X POST -H "Content-Type: application/json" -d '{ "farenheit_min" : 40, "farenheight_max" : 75 }' http://localhost:5000/pond-temp

  Note that one could argue that the method to send the JSON data should be PUT as POST is meant to add a new resource and PUT to update an existing resource.  Since we aren't storing the data and haven't defined how the data is to be used, we'll stick with POST.

1. Stop the app

		CTRL-C

### Demo Three : Code

**app.py**
```python
import random
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.route("/pond-temp", methods=['GET'])
def get_pond_temp():
    """
    Return JSON data containing random water temperature in Fahrenheit
    between 35 °F and 85 °F (the survivable range for koi fish) and its
    equivalent in celsius

    cURL syntax: curl http://localhost:5000/pond-temp
    """
    temp_f = round(random.uniform(35,85),1)
    temp_c = round((temp_f - 32) / 1.8, 1)
    return jsonify({'fahrenheit': temp_f, 'celsius': temp_c })

@app.route("/pond-temp", methods=['POST'])
def set_pond_temp():
    """"
    Demonstrate receiving JSON data

    cURL syntax: curl -X POST -H "Content-Type: application/json" -d '{ "farenheit_min" : 40, "farenheight_max" : 75 }' http://localhost:5000/pond-temp
    """
    print(request.get_json())
    return '', 204

if __name__ == "__main__":
    app.run(host='::')
```

## Demo Four : Contact Form

This incorporates WTForms module to display form controls and validate submitted data.

1. Change current directory to `4-contact-formi`

		cd 4-contact-form

1. Start the app

		python3 app.py

1. Visit http://localhost:5000/ to view the page

1. Stop the app

		CTRL-C

### Demo Four : Code

**form.py**
```python
from flask_wtf import FlaskForm
from wtforms import StringField, SubmitField, TextAreaField
from wtforms.validators import DataRequired, Email

# Define the form with validators
class ContactForm(FlaskForm):
    name = StringField(label='Name',
                       validators=[DataRequired()])
    email = StringField(label='Email',
                        validators=[DataRequired(),
                        Email(granular_message=True)])
    message = TextAreaField(label='Message',
                            validators=[DataRequired()])
    submit = SubmitField(label="Send")
```

**app.py**
```python
from flask import Flask, render_template
from form import ContactForm

app = Flask(__name__)

# Execute the following in a Python interpreter to generate a random
# secret key:
# >>> import secrets
# >>> secrets.token_hex(16)

# DO NOT HARD CODE YOUR SECRET KEY,
# for demonstration purposes only
app.secret_key = '2283fe9058fe7c38c1ca61c55c5540ed'

@app.route("/", methods=["GET", "POST"])
def contact_form():

    # instantiate form
    form = ContactForm()

    # validate form input on POST
    if form.validate_on_submit():
        name = form.name.data
        email = form.email.data
        message = form.message.data

        return render_template('thank_you.html', name=name, email=email, message=message)

    return render_template('contact_form.html', form=form)

if __name__ == "__main__":
    app.run(host='::')
```

**templates/contact_form.html**
```html
<!DOCTYPE HTML>
<html>
<head>
    <title>Contact Form Example</title>
</head>
<body>
    <div class="container">
        <h1>Contact Us</h1>

        <!-- BEGIN ERROR MESSAGE -->
        <p>
            {% for error in form.email.errors %}
            <span style="color: red;">[{{ error }}]</span>
            {% endfor %}
        </p>
        <!-- END ERRORS MESSAGE -->

        <!-- BEGIN FORM -->
        <form method="POST" action="{{ url_for('contact_form') }}">
            <!-- CSRF protection -->
            {{ form.csrf_token }}
            <!-- form controls -->        
            <p>{{ form.name.label }}<br>{{ form.name }}</p>
            <p>{{ form.email.label }}<br>{{ form.email }}</p>
            <p>{{ form.message.label }}<br>{{ form.message }}</p>
            <!-- form submit button -->
            {{ form.submit }}
        </form>
        <!-- END FORM -->

    </div>
</body>
</html>
```

**templates/thank_you.html**
```html
<!DOCTYPE HTML>
<html>
<head>
    <title>Thank You</title>
</head>
<body>
    <div class="container">
        <h1>Thank You</h1>
        <p>Name: {{ name }}</p>
        <p>Email: {{ email }}</p>
        <p>Message: {{ message }}</p>
    </div>
</body>
</html>
```

## Conclusion

Thank you for attending and participating in this presentation.  You should now have a basic understanding of Flask.  More importantly, you should be able to see how Flask might relate to one or more of your Raspberry Pi Projects.

Please feel free to contact me by email, meetup@celesta.ca, or on our Slack channel.