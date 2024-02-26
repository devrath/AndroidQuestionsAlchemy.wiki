`Contents`
* [What are Activities in Android](https://github.com/devrath/AndroidQuestionsAlchemy/wiki/Activities,-Tasks,--Stacks-and-using-launch-modes-in-Android#what-are-activities-in-android)
* [What is a Stack](https://github.com/devrath/AndroidQuestionsAlchemy/wiki/Activities,-Tasks,--Stacks-and-using-launch-modes-in-Android#what-is-a-stack)
* [What is a Task](https://github.com/devrath/AndroidQuestionsAlchemy/wiki/Activities,-Tasks,--Stacks-and-using-launch-modes-in-Android#what-is-a-task)
* [Some Questions on Mind](https://github.com/devrath/AndroidQuestionsAlchemy/wiki/Activities,-Tasks,--Stacks-and-using-launch-modes-in-Android#some-questions-on-mind)
* [Launch Modes](https://github.com/devrath/AndroidQuestionsAlchemy/wiki/Activities,-Tasks,--Stacks-and-using-launch-modes-in-Android#launch-modes)
* [Single Task with Affinity](https://github.com/devrath/AndroidQuestionsAlchemy/wiki/Activities,-Tasks,--Stacks-and-using-launch-modes-in-Android#single-task-with-affinity)


# `What are Activities in Android`
* An activity is one of the components in Android that is equivalent to a screen that the user views
* We also call it a presentation layer.

# `What is a Stack`
* An Android application can have any number of activities.
* We would have activities stacked one above the other.
* Consider the scenario
  * In the very beginning, We open activity `A`, Then we add `B`, and then `C`. So the resultant stack is `A->B->C`
  * The `C` is on the top of the stack now.
  * If we press the back button, `C` is popped from the stack and the result of the stack would be `A->B`

# `What is a Task`
* The stack that contains the group of activities that is arranged in a `LIFO` manner is called a task.

# `Some Questions on Mind`
* If I do not want to push the activities on the existing stack, Can I create a new stack?
* Can I manipulate the activities that want to push onto to stack based on a preference?
* If we have somewhere have the activity exists in the stack, Can I re-use it?

# `Launch Modes`
* We can manipulate the way the activities are organized in the stack using the launch modes.
  * [_Standard_](https://github.com/devrath/AndroidQuestionsAlchemy/wiki/Activities,-Tasks-&-Stacks-%E2%80%90-Introduction#launch-mode---standard)
  * [_SingleTop_](https://github.com/devrath/AndroidQuestionsAlchemy/wiki/Activities,-Tasks-&-Stacks-%E2%80%90-Introduction#launch-mode---singletop)
  * [_SingleTask_](https://github.com/devrath/AndroidQuestionsAlchemy/wiki/Activities,-Tasks,--Stacks-and-using-launch-modes-in-Android#launch-mode---singletask)
  * [_SingleInstance_](https://github.com/devrath/AndroidQuestionsAlchemy/wiki/Activities,-Tasks,--Stacks-and-using-launch-modes-in-Android#launch-mode---singleinstance)


## `Launch Mode - STANDARD`
* Here, When we use this type of launch mode, a new `instance` of activity is created and stacked on top of another activity, if another activity already exists.
* There can be the possibility of `multiple instances` of `activity` being in the `task/stack`. This is because each time a new `activity` is added a new `instance` of the activity is created.  

## `Launch Mode - SINGLETOP`
* Here when we use this type of launch mode, It ensures that no 2 instances of the same activity exist immediately one on top of another.
* So there can be 2 instances in the same `task/stack` but only that they just should not be on top of another.
* If there comes a scenario, Where it occurs that they have to be on top of one another, Then instead of being on top `onNewIntent()` is being triggered on the below activity so ensuring only one activity is on the top.
* Consider the scenario
  * `A` -> `B` -> `C` -> `D`
  * `D` is the top of the activity in the stack which has `SingleTop` as launch mode.
  * Now `D` is launched again the resultant order will be `A` -> `B` -> `C` -> `D` again with `onNewIntent()` triggered on the `D` activity.

## `Launch Mode - SINGLETASK`
* Here say the order of the activities is `A` -> `B` -> `C` -> `D` on the stack.
* Now if I launch `B` again, Then the `C` -> `D` are removed from the stack, and `onNewIntent()` is triggered on the `B` activity.
* So `SingleTop` is like a `SingleTask` with extra privileges.

## `Launch Mode - SINGLEINSTANCE`
* If an activity is launched as `single instance`, It will be the only activity in that task.
* Any activity opened by this will open in a separate task.
#### `Example`
* Let us assume there are 4 activities `A`,`B`,`C`,`D` out of which `B` will be the single-instance
* A is added, Now it will be the only activity in the stack --> Now there is just one stack existing and this task is in the foreground
* B is added, This starts a new task with `B` in it. This puts the new task in the foreground and the previous task in the background.
* C is added, This will bring the task that contains `A` in it to the foreground and add `C` to it.
* D is added, This will add the `D` on top of `A` and `C`
* The final result will be
  * `A`->`C` -> `D`
  * `B`
* Notice the `Single Instance` ensures that only one instance of `B` exists on a task.


# `Single Task with Affinity`
* Let us assume there are 4 activities `A`, `B`, `C`, and `D` out of which `B` will be the single-instance & with a task affinity.
* `A` is launched --> It is launched in a `task1`.
* `B` is launched --> It is launched in a `task2`.
  * Now both tasks have single activities respectively.
  * But now `task2` is in the foreground.
* Now If I launch `C` --> It is added on top of `B`.
* Now again press home and forcefully get `task1` to the foreground. In the next launch `D` will be added on top of `A`
* Now I am in `task1` and say I launch `B` --> This will result in removing of `C`and `B` is on top and this task will be bought to foreground because its `singletask`







