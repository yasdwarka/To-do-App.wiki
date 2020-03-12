**Automatic Jasmine unit testing.**
Tests has been created by using Jasmine.
Jasmine is an open source testing framework for JavaScript.
To start test simply start SpecRunner.html file located in application main directory in test folder.
To create or modify tests open and modify ControllerSpec.js file located in the same directory.


 New tests have to check following cases:

1. **'should show entries on start-up’**
* the ‘todo’ array should be empty, when the application starts

2. **‘should show all entries without "all" route’**
* shows total count of the tasks, array can be empty or filled it with the tasks

3. **‘should show active entries’**
* the completed tasks which are set to false (completed = false)

4. **'should show completed entries'**
* the completed tasks which are set to true (completed = true)

5. **'should highlight "All" filter by default'**
* sets 'all' as default, takes total count, even if it's empty

6. **'should toggle all todos to completed'**
* updates all tasks as completed (model component)

7. **'should update the view'**
* updates the status as completed (view component)

8. **'should add a new todo to the model'**
* adds new task to the list

9. **'should remove an entry from the model'**
* removes todo task (model component), empty array