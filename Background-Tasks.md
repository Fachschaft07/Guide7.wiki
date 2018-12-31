Background tasks are tasks executing every few minutes (30 minute for example).

To define a new background task just add you own implementation of the `BackgroundTask` interface in `lib/util/scheduler/task/`.

Fill the `execute` method with what you want to do and add an const constructor.

Finally add the newly created class in the `Tasks` class in `tasks.dart` in the same folder.