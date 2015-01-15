Extremely loosely coupled PHP5 MVC framework, done right

Monolyth is designed as an extremely loosely coupled PHP5 MVC framework,
correcting a number of problems (we find) with existing frameworks out there.
Where possible, we have let ourselves be inspired by existing frameworks, both
inside and outside of the PHP world. Where necessary, we chose our own path :)

Due to its extremely decoupled nature, the framework is tiny. All higher level functionality has been moved into separate (sub)modules, which you should be able to replace by one of your own choice, as long as it supports the same interface (or is wrapped to do so). This is a design goal: make everything pluggable.
