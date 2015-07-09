Building tools that use the database
------

This step-by-step tutorial will show how to create a new tool for the LTEF project which uses a database connection.

Let's build a part of the registration mechanism. The functionality is as follows:

1. A teacher creates a course; an access code for the course is generated.
2. ~~A student uses the access code to register for the course.~~ - too similar; only the database part is covered here

#### Creating database tables

To store course data, let's create a DB table `courses` with the fields
* `id` - unique
* `name` - name of the course, e.g. CHE101
* `owner` - teacher's user id
* `code` - access code for the course

To store student endollment, let's create a table `enrollment` with the fields
* `id` - id of the enrollment record
* `userid` - student's user id
* `courseid` - course id

Pyramid's interface to the database defines database tables using Python classes.

In `models.py`, create your classes:
```python
class Course(Base):
    __tablename__ = 'courses'

    id = Column(Integer, primary_key=True)  # Will be auto-filled
    name = Column(Text, unique=True)        # Will need to be unique
    owner = Column(ForeignKey("users.id"))  # Link to another table's column
    code = Column(Text, unique=True)        # Again, needs to be unique


class Enrolled(Base):
    __tablename__ = 'enrollment'

    # Simply linking up two fields from different tables
    id = Column(Integer, primary_key=True)  # Will be auto-filled
    userid = Column(ForeignKey("users.id"))
    courseid = Column(ForeignKey("courses.id"))

```

Each of these classes represents a table entry. DB queries will return objects of these classes. Note that the table names are defined as the attribute `__tablename__` of the classes.

Upon the addition of the above snippet to `models.py`, you will still not be able to store any data in the tables `courses` and `enrollment` since they have not been created. To create the tables, remove the old database file and generate a new one:

```bash
$ rm ltefServer.sqlite
$ initialize_ltefServer_db development.ini
```
**Note**: explicit removal of the database file may not be the best practice, but my setup refuses to initialize the new database otherwise.

**Note**: when your project is set up in a virtual environment, the `initialize_ltefServer_db` script must be called relative to that environment, e.g. `$VENV/bin/initialize_ltefServer_db development.ini`.

#### Creating routes
In `__init__.py`:
```python
# Route to teacher's course creation page
config.add_route('createcourse', '/tools/createcourse')
# Route to student's course sign up page
config.add_route('signup', '/tools/signup')
```

#### Creating page templates

##### Course creation

The teacher's view will show
* A textual feedback from server regarding user's actions (a message)
* A text area for the name of the new course
* A button to invoke course creation
* A list of previously created courses

Create a template file `createcourse.pt`:
```html
<div metal:use-macro="layout">
    <div metal:fill-slot="content">

    <!-- these wrapping divs are used by the templating engine -->
    <!-- to integrate this particular template into the layout template  -->
    <!-- all other stuff goes in here -->

    </div>
</div>
```

Add active elements, nested in the above wrapper:
```html
<div class="row" tal:condition="message">
    <div class="span9">
        <div class="alert alert-info" role="alert">${message}</div>
    </div>
</div>
```
This will display an arbitrary message supplied by the server to the templating engine in the variable `message`. The entire outer div will only appear in the webpage code if the TAL condition (`tal:condition="message"`) evaluates to true (which it will unless `message` is `None`).

Add the "new course" form, including an input field and a button:
```html
<form class="form-inline" action="${request.current_route_url()}" method="post">
    <div class="row">
        <div class="span5">
            <legend>Create a course</legend>
            <input type="text" placeholder="Title" class="myform" name="txtTitle">
            <button class="btn btn-medium btn-primary" type="submit" name="btnCreate">Create</button>
        </div>
    </div>
</div>
```
Note the `name` attributes of the elements. After a successful POST request, the content of the elements will be accessible on the server side via these names.

Finally, add a table to display the courses which the current user already owns:
```html
<table width="50%">
    <tr>
      <td><strong>Course</strong></td>
      <td><strong>Access code</strong></td>
    </tr>
    <tr tal:repeat="course courses">
      <td tal:content="course.name"></td>
      <td tal:content="course.code"></td>
    </tr>
</table>
```
Here, the `tr` with the repeat condition will be replicated by the templating engine as many times as there are items in the server-supplied collection `courses`. The variable `course` iterates over `courses` and will store `Course`-class objects.

#### Creating views

The views are responsible for the data and logic behind the templates.

First, add the DB classes to the imports in `views.py` (otherwise, you can't create objects of these classes):

```python
from .models import (
    # ...other stuff...
    Course, Enrolled,
    )
```

##### Course creation
Add a new view function (with an arbitrary name) and indicate that it handles the route `createcourse`, uses the template `createcourse.pt`, and is only permitted to be viewed by users with credentials `educate`.

```python
@view_config(route_name='createcourse', renderer='templates/createcourse.pt', permission='educate')
def createcourse_view(request):

    # Logic goes in here

    return {"layout" : site_layout(),
            "logged_in" : request.authenticated_userid,
            "courses" : courses,
            "message" : message }
```

The return dictionary keys are the names of the variables we used in the template, and the values are the content of those variables. It remains to create
* the logic to generate those values, and
* the logic to handle POST requests for course creation.

Starting with the latter, add:

```python
    currentuser = DBSession.query(User).filter(User.username == request.authenticated_userid).first()
    message = None
```
Here, we are querying the database for the `User` object of the currently logged-in user. We are also creating an empty return variable for the message.

Determine the presence of the POST request by the existence of a non-null value in the `btnCreate` request parameter (this is the name of our button from the template). Extract the text field content from the parameter dictionary, and generate an access code for the course. Finally, check for existence of a course with this name in the DB (since names are unique), add the new course to the DB, and generate a message for the user.
```python
    # Handle form submission
    if "btnCreate" in request.params:
        new_course_name = request.params["txtTitle"]
        new_course_code = str(uuid.uuid4())[0:11].upper()  # or whatever

        # Store the new course in the database
        if DBSession.query(Course).filter_by(name=new_course_name).first() is None:
            DBSession.add(Course(name=new_course_name, owner=currentuser.id, code=new_course_code))
            message = "Course '" + new_course_name + "' has been added"
        else:
            message = "Course named '" + new_course_name + "' already exists"
```

The last part is to extract a list of courses previously created by the same user (to populate the table in the template). This is a simple select query.
```python
    # Obtain existing courses
    courses = DBSession.query(Course).filter(Course.owner == currentuser.id).all()
```

Result
------
![result](https://dl.dropboxusercontent.com/u/72468076/createcourse.png)