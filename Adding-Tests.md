**Automatic Jasmine unit testing.**
In this Jasmine dubbing process was required to add some tests to already written ones. New tests have to check following cases:

1. **'should show entries on start-up’**
* the ‘todo’ array should be empty, when the application starts

2. **‘should show all entries without "all" route’**
* shows total count of the tasks, array can be empty or filled it with the tasks

3. **‘should show active entries’**
* the completed tasks which are set to false (completed = false)

4. **'should show completed entries'**
* the completed tasks which are set to true (completed = true)

5. **'should show the content block when todos exists'**
* create a list of the tasks, when they exist

6. **'should highlight "All" filter by default'**
* sets 'all' as default, takes total count, even if it's empty

7. **'should toggle all todos to completed'**
* updates all tasks as completed (model component)

8. **'should update the view'**
* updates the status as completed (view component)

9. **'should add a new todo to the model'**
* adds new task to the list

10. **'should remove an entry from the model'**
* removes todo task (model component), empty array