Plugins for a project refer to the process of the server discovering tests that relate to the project.

For example, if tests are scattered throughout a project's directory structure but follow a standard naming convention, such as `Test(Capital Letter)____.py`, a plugin can discover and return them to the Windstorm interface so they can be called with the click of a button.

A plugin follows the standard convention:

* Is a Python file (.py)
* Contains the following required method: `find(path=, **kwargs)` for file discovery which returns a tuple of `(directorypath, filename,)` -- Joining directorypath and filename result in the absolute path of that test.
* May contain the optional method `params()` which returns a dictionary of `{param_name : type}` in case the developer wants the user to add in special parameters to enhance the overall functionality.
** EX: `params() // Returns {"extensions": list} so users can have [.pyc, .py] sent to the plugin.`
* May contain the `hints(param_name)` method that returns a dict of html element attributes:
** EX: `hints("extensions") // Returns { "placeholder": "extensions (separated by a comma)" } which gets set to the input element's placeholder attribute`
